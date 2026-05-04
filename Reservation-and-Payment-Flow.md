# 💳 선착순 신청 · 결제 플로우 설계

> MoMent의 신청·결제 플로우는  
> **선착순 신청 → 좌석 임시 점유 → 토스페이먼츠 결제 → 신청 확정** 흐름으로 구성됩니다.
>
> 핵심은 결제 연동 자체보다  
> **동시 신청 제어, 결제 실패 처리, 좌석 복구, 환불 흐름**을 안정적으로 관리하는 것입니다.

---

## 📌 설계 목적

교육·돌봄 프로그램은 모집 정원이 제한되어 있기 때문에  
여러 사용자가 동시에 신청해도 **잔여 좌석이 초과 차감되지 않아야 합니다.**

| 문제 상황 | 처리 방향 |
|---|---|
| 여러 사용자가 동시에 신청 | Redis 분산 락으로 프로그램 단위 동시성 제어 |
| 결제 중 사용자 이탈 | 좌석 임시 점유 후 만료 처리 |
| 결제 실패 또는 취소 | 신청 실패 처리 및 좌석 복구 |
| 결제 승인 성공 | 신청 확정 및 결제 완료 저장 |
| 확정 후 취소 요청 | 결제 취소/환불 후 좌석 복구 |

---

## 🔁 전체 처리 흐름



<p align="center">
  <img width="420" alt="Image 2026년 5월 4일 오후 12_37_44" src="https://github.com/user-attachments/assets/fb9aaefe-d396-4afe-9560-a21b782cd428" />
</p>


---

## 🔒 선착순 신청 흐름

선착순 신청은 프로그램 단위로 Redis Lock을 사용합니다.

```text
lock key = application:program:{programId}
```

| 단계 | 처리 |
|---|---|
| 1 | 앱에서 신청 요청 |
| 2 | API 서버가 Redis Lock 획득 시도 |
| 3 | Lock 획득 성공 시 잔여 좌석 확인 |
| 4 | 잔여 좌석이 있으면 신청 정보 DB 저장 |
| 5 | `remain_capacity` 임시 차감 |
| 6 | DB 트랜잭션 완료 후 Redis Lock 해제 |
| 7 | Lock 획득 실패 시 409 응답 처리 |

```text
Lock 획득 성공
  → 신청 생성 진행

Lock 획득 실패
  → 409 CONFLICT 응답
  → "현재 다른 사용자가 신청 처리 중입니다."
```

---

## 🪑 좌석 임시 점유 정책

신청이 생성되었다고 바로 최종 확정되는 것은 아닙니다.  
결제가 완료되기 전까지는 **좌석 임시 점유 상태**로 관리합니다.

| 상황 | 처리 |
|---|---|
| 신청 생성 | 잔여 좌석 1개 임시 차감 |
| 결제 대기 | `seat_locked_until`까지 좌석 유지 |
| 결제 승인 | 좌석 확정 |
| 결제 실패 | 좌석 복구 |
| 결제 취소 | 좌석 복구 |
| 결제 시간 만료 | 자동 복구 대상 처리 |

---

## 💳 토스페이먼츠 결제 흐름



<p align="center">
  <img width="520" alt="결제과정단계" src="https://github.com/user-attachments/assets/80dea764-9492-446f-9952-6ca4d3a0cc3b" />
</p>


<br>



| 값 | 설명 |
|---|---|
| `orderId` | 서버에서 생성한 주문 ID |
| `amount` | 서버에 저장된 결제 금액 |
| `paymentKey` | 토스 결제 인증 후 발급되는 결제 식별 키 |

> 결제 승인 시 클라이언트에서 전달된 금액을 그대로 신뢰하지 않고,  
> 서버에 저장된 결제 금액과 반드시 비교합니다.

---

## 🧯 결제 실패 시 롤백 처리

결제 실패 또는 사용자의 결제창 이탈이 발생하면  
임시 점유한 좌석을 다시 복구해야 합니다.

```text
결제 실패 발생
  ↓
payment 상태 FAILED 또는 CANCELLED 저장
  ↓
application 상태 FAILED 또는 CANCELLED 변경
  ↓
remain_capacity 복구
  ↓
사용자에게 실패 결과 반환
```

| 실패 상황 | application 상태 | payment 상태 | 좌석 처리 |
|---|---|---|---|
| 결제 인증 실패 | `FAILED` | `FAILED` | 복구 |
| 사용자가 결제 취소 | `CANCELLED` | `CANCELLED` | 복구 |
| 결제 시간 만료 | `FAILED` | `EXPIRED` | 복구 |
| 결제 승인 실패 | `FAILED` | `FAILED` | 복구 |

---

## 🕒 만료 복구 흐름

사용자가 결제창에서 이탈하거나 결제를 완료하지 않으면  
`seat_locked_until` 기준으로 자동 복구합니다.

```text
1. 결제 미완료 신청 조회
2. seat_locked_until 만료 여부 확인
3. application 상태 FAILED 처리
4. payment 상태 EXPIRED 처리
5. remain_capacity 복구
```

> 만료 복구는 스케줄러로 주기적으로 실행하여  
> 결제 대기 상태 좌석이 오래 묶이지 않도록 처리합니다.

---

## ↩️ 환불 처리 흐름

결제 승인 후 사용자가 신청을 취소하면 
결제 취소/환불 처리 후 좌석을 복구합니다.



<p align="center">
  <img width="520" alt="환불처리" src="https://github.com/user-attachments/assets/c38417a9-a61b-4ee3-ba1b-55d1c77936a8" />
</p>


<br>


| 상황 | 처리 |
|---|---|
| 결제 전 취소 | 신청 취소 후 좌석 복구 |
| 결제 승인 후 취소 | 결제 취소/환불 후 좌석 복구 |
| 이미 취소된 신청 | 중복 취소 방지 |
| 환불 실패 | 신청 상태 유지 후 관리자 확인 필요 |

> 환불은 단순 상태 변경이 아니라  
> 결제 취소 결과가 정상 처리된 뒤 좌석을 복구하는 흐름으로 관리합니다.

---

## 🔄 신청·결제 상태 관리

신청과 결제는 서로 다른 상태를 가지지만,  
최종적으로는 **결제 결과에 따라 신청 상태와 좌석 복구 여부가 결정**됩니다.

| 상황 | application 상태 | payment 상태 | 좌석 처리 |
|---|---|---|---|
| 신청 생성 | `PENDING` | - | 임시 차감 |
| 결제 준비 완료 | `PAYMENT_READY` | `READY` | 유지 |
| 결제 승인 성공 | `CONFIRMED` | `APPROVED` | 확정 |
| 결제 실패 | `FAILED` | `FAILED` | 복구 |
| 결제 취소 | `CANCELLED` | `CANCELLED` | 복구 |
| 결제 시간 만료 | `FAILED` | `EXPIRED` | 복구 |
| 확정 후 환불 | `CANCELLED` | `CANCELLED` | 복구 |

> 상태 관리는 결제 결과와 좌석 수를 일관되게 맞추기 위한 기준입니다.

---

## ⚙️ 운영 포인트

| 항목 | 설명 |
|---|---|
| Redis Lock TTL | 락 미해제 상황 방지 |
| DB 트랜잭션 | 신청 생성과 좌석 차감을 하나의 트랜잭션으로 처리 |
| 금액 검증 | 결제 승인 전 서버 저장 금액과 요청 금액 비교 |
| 중복 처리 방지 | 이미 처리된 결제는 재처리하지 않음 |
| 좌석 복구 | 실패·취소·만료 시 반드시 실행 |
| 환불 흐름 | 결제 취소 성공 후 신청 취소 및 좌석 복구 |

---

## 🔗 Related Documents

- [📄 API Specification](./API-Specification)
- [🗄️ ERD Document](./ERD-Document)
- [🔍 Filtering & Recommendation Engine](./Filtering-Recommendation-Engine)
- [💡 Tech Stack Decision](./Tech-Stack-Decision)

---

<div align="center">

[◀ 🔍 필터링 & 추천 엔진 설계](./Filtering-Recommendation-Engine) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 💳 신청 · 결제 플로우 설계 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [🗄️ ERD 문서 ▶](./ERD-Document)

</div>