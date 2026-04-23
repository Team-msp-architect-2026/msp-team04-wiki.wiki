# 🔍 필터링 & 추천 엔진 설계

---

## 📌 Overview

MoMent의 추천 시스템은 단순 리스트 제공이 아닌  
**사용자 상황에 맞는 최적의 선택을 제안하는 의사결정 지원 시스템**입니다.

사용자의 자녀 프로필과 선택한 필터 조건을 기반으로  
각 프로그램에 점수를 부여하고, 이를 기준으로 정렬하여 추천합니다.

---

## ⚙️ Recommendation Process

추천 흐름은 다음과 같습니다:

1. 자녀 프로필 입력 (연령, 지역, 예산, 이동거리 등)
2. 고민 태그 선택 (학습 / 돌봄 / 정서 등)
3. 조건에 맞는 프로그램 필터링
4. 각 항목에 점수 계산
5. 점수 기반 정렬 및 추천 결과 반환

---

## 🧩 Filtering Logic

초기 단계에서 불필요한 데이터는 제거합니다.

### 필터 조건

- 연령 구간 (3 ~ 5 / 6 ~ 9 / 10 ~ 13)
- 지역 (서울시 구 단위)
- 예산 범위
- 이동 거리 / 시간
- 온라인 가능 여부

👉 조건을 만족하지 않는 데이터는 추천 대상에서 제외됩니다.

---

## 🎯 Scoring Algorithm

각 프로그램은 아래 가중치 기반 점수로 평가됩니다.
```
Score = Distance × 0.30
+ Cost × 0.25
+ Public Priority × 0.20
+ Age Match × 0.15
+ Availability × 0.10
```

---

## 📊 Scoring Factors

| 요소 | 설명 |
|------|------|
| Distance | 사용자 위치와 프로그램 간 거리 |
| Cost | 예산 대비 비용 적합성 |
| Public Priority | 공공 프로그램 우선 여부 |
| Age Match | 자녀 연령과 프로그램 적합도 |
| Availability | 신청 가능 여부 (모집중 여부) |

---

## 🔧 Example Scoring

| 항목 | 점수 |
|------|------|
| 거리 적합 | 0.8 |
| 비용 적합 | 0.7 |
| 공공 여부 | 1.0 |
| 연령 적합 | 0.9 |
| 신청 가능 | 1.0 |

👉 최종 점수:
```
Score = 0.8×0.3 + 0.7×0.25 + 1.0×0.2 + 0.9×0.15 + 1.0×0.1 = 0.86
```

---

## 🗺️ Map Integration

추천 결과는 카카오맵 기반으로 시각화됩니다.

- 공공 프로그램 → 🔵 파란색
- 모집중 → 🟢 초록색
- 민간 → 🟠 주황색
- 마감 → ⚪ 회색

👉 사용자는 지도에서 직관적으로 선택할 수 있습니다.

---

## ⚡ Performance Optimization

### 1️⃣ Query Optimization
- PostgreSQL + QueryDSL 활용
- 동적 조건 쿼리 처리

### 2️⃣ Caching
- Redis 활용 추천 결과 캐싱
- 반복 조회 시 DB 부하 감소

### 3️⃣ Batch Processing
- 공공데이터 사전 적재
- 실시간 API 호출 최소화

---

## 🚀 Scalability

- EKS 기반 오토스케일링 (HPA)
- 트래픽 증가 시 추천 API 수평 확장

---

## 💡 Why This Approach?

기존 서비스는 단순 검색 중심이지만  
MoMent는:

- 조건 기반 필터링
- 가중치 기반 추천
- 실행(예약)까지 연결

👉 **검색 → 추천 → 실행까지 이어지는 구조**

---

## 🔗 Related Documents

- [📄 Project Overview](./Project-Overview)
- [❗ Problem Definition](./Problem-Definition)
- [👤 Persona & User Story](./Persona-User-Story)
- [⚙️ Functional Specification](./Functional-Specification-Requirements)

---

<div align="center">

[◀ ⚙️ 기능 정의서 / 요구사항](https://github.com/Team-msp-architect-2026/msp-team04/wiki/Functional%E2%80%90Specification%E2%80%90Requirements) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🔍 필터링 & 추천 엔진 설계 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [🖼️ 화면 설계서 ▶](./Screen-Design-Specification) 

</div>
