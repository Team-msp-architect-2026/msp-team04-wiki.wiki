# 🔍 필터링 & 추천 엔진 설계

> MoMent 추천 엔진은 자녀 프로필과 보호자가 입력한 조건을 기반으로  
> 프로그램을 필터링하고, **규칙 기반 가중치 점수**로 추천 순위를 계산합니다.

---

## 📌 추천 엔진 개요

MoMent는 단순히 프로그램 목록을 보여주는 것이 아니라,  
부모가 직접 비교해야 하는 조건을 점수화하여 **우리 아이에게 더 적합한 프로그램**을 우선 추천합니다.

| 구분 | 내용 |
|---|---|
| 추천 대상 | 교육·돌봄·공공 프로그램 |
| 주요 입력값 | 자녀 나이, 지역, 예산, 이동 조건, 온라인 여부, 고민 키워드 |
| 계산 방식 | 규칙 기반 가중치 점수 계산 |
| 정렬 기준 | 최종 추천 점수 높은 순 |
| 결과 활용 | 맞춤 추천 목록, AI 맞춤 추천 TOP3, 프로그램 상세 추천 이유 |

---

## 💡 규칙 기반 점수 계산 방식 선택 이유

| 이유 | 설명 |
|---|---|
| 설명 가능성 | 어떤 기준 때문에 추천됐는지 항목별로 설명 가능 |
| 일관성 | 같은 조건이면 같은 추천 결과 반환 |
| 검증 용이성 | 점수 계산 로직을 테스트 코드로 검증 가능 |
| 운영 안정성 | 외부 AI 호출 실패와 관계없이 추천 결과 제공 가능 |
| 비용 절감 | 추천 조회마다 생성형 AI 호출 불필요 |

---

## 🧮 가중치 점수 계산 공식

추천 점수는 아래 가중치 기준으로 계산합니다.

```text
Score =
  Distance × 0.30
+ Cost × 0.25
+ Public Priority × 0.20
+ Age Match × 0.15
+ Availability × 0.10
```

| 항목 | 가중치 | 설명 |
|---|---:|---|
| Distance | 30% | 지역·거리 적합도 |
| Cost | 25% | 예산 대비 비용 적합도 |
| Public Priority | 20% | 공공·무료 프로그램 우선 |
| Age Match | 15% | 자녀 연령과 프로그램 대상 연령 일치 |
| Availability | 10% | 모집중 여부 및 잔여석 |

---

## 🧩 필터 항목별 계산 로직

| 필터 항목 | 계산 기준 |
|---|---|
| 지역 | 선택한 자치구와 프로그램 지역이 일치하면 높은 점수 |
| 예산 | 무료 또는 입력 예산 범위 안에 있으면 높은 점수 |
| 이동 수단·시간 | 도보/차량 이동 가능 범위 안이면 높은 점수 |
| 온라인 여부 | 온라인 허용 여부에 따라 온라인·오프라인 프로그램 포함 여부 결정 |
| 고민 키워드 | 자녀 고민과 프로그램 태그가 일치하면 추천 이유와 보정에 활용 |
| 신청 가능 여부 | `is_recruiting=true`, `remain_capacity>0`이면 높은 점수 |

---

## 🧒 연령별 체크리스트 기준

| 연령 구간 | 핵심 체크리스트 | 추천 우선 방향 |
|---|---|---|
| 영유아 3~5세 | 언어·사회성 | 놀이 기반, 언어 발달, 사회성 프로그램 |
| 초등 저학년 6~9세 | 돌봄·학습 | 방과후 돌봄, 기초 학습, 학습 습관 형성 |
| 초등 고학년 10~13세 | 자기주도·진로 | 자기주도 학습, 진로 탐색, 심화 활동 |

> 연령대는 DB에 직접 저장하지 않고,  
> `child_profile.birth_date` 기준으로 서비스에서 계산합니다.

---

## ⭐ 커뮤니티 후기 별점 반영 로직

후기 별점은 기본 추천 점수를 보정하는 요소로 사용합니다.

| 데이터 | 반영 방식 |
|---|---|
| 평균 별점 | `rating_avg`가 높을수록 보정 점수 증가 |
| 후기 수 | `review_count`가 많을수록 신뢰도 증가 |
| 후기 키워드 | 추천 이유와 상세 설명에 활용 |

```text
Final Score = Base Score + Review Bonus

단, 최종 점수는 최대값을 초과하지 않도록 제한
```

---

## 🔁 추천 처리 흐름


<p align="center">
  <img width="520" alt="Image 2026년 5월 4일 오후 12_18_04" src="https://github.com/user-attachments/assets/f9ce2a6f-2a5f-4b53-b3c8-226200732d27" />
</p>

---

## 🛠️ QueryDSL 동적 쿼리 설계

추천 조건은 사용자마다 선택 여부가 다르기 때문에  
고정 SQL이 아니라 **QueryDSL 동적 쿼리**로 처리합니다.

| 조건 | 처리 방식 |
|---|---|
| 지역 선택 | 선택한 경우에만 `region` 조건 추가 |
| 예산 선택 | 선택한 경우에만 `price`, `is_free` 조건 추가 |
| 온라인 여부 | 선택 값에 따라 온라인/오프라인 조건 분기 |
| 수업 방식 | 선택한 경우에만 `class_type` 조건 추가 |
| 모집 상태 | 기본적으로 `is_recruiting=true` 조건 적용 |

```text
조건이 있는 필터만 where 절에 추가하고,
선택하지 않은 필터는 쿼리 조건에서 제외합니다.
```

> 이를 통해 불필요한 조건문을 줄이고,  
> 다양한 필터 조합을 하나의 추천 조회 로직에서 처리할 수 있습니다.

---

## ⚡ 성능 고려

| 항목 | 처리 방식 |
|---|---|
| 동적 필터링 | QueryDSL 기반 조건 조합 |
| 반복 조회 | Redis 캐시 적용 가능 |
| 거리 계산 | MVP는 지역/좌표 기반, 추후 거리 검색 고도화 |
| 추천 결과 | `ai_recommendation` 테이블 저장 |
| 후기 점수 | `rating_avg`, `review_count` 캐싱 |

---

## 🔗 Related Documents

- [📄 Project Overview](./Project-Overview)
- [❗ Problem Definition](./Problem-Definition)
- [⚙️ Functional Specification](./Functional-Specification-Requirements)
- [📄 API Specification](./API-Specification)
- [🗄️ ERD Document](./ERD-Document)

---

<div align="center">

[◀ ⚙️ 기능 정의서 / 요구사항](./Functional‐Specification‐Requirements) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🔍 필터링 & 추천 엔진 설계 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [🖼️ 화면 설계서 ▶](./Screen-Design-Specification)

</div>