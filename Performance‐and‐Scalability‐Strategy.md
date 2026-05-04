# ⚡ 성능 및 확장 전략
 
> MoMent HPA 오토스케일, Redis 분산 락, DB 인덱스 등 성능·확장 전략 문서  
> 프로젝트 기간: 2026.04.19 – 2026.06.19
 
---
 
## 1. EKS HPA 오토스케일 전략
 
방학·입학 시즌 또는 모집 오픈 시점에 사용자 요청이 집중될 수 있으므로, Backend API Pod에 HPA를 구성하여 자동 수평 확장을 적용한다.
 
### HPA 구성
 
| 대상 | 기준 메트릭 | 최소 Pod | 최대 Pod | 적용 목적 |
|---|---|---|---|---|
| Backend API | **CPU 70%** | 2 | 10 | 사용자 API 요청 증가 대응 |
| AI Service | **CPU 75%** | 1 | 4 | AI 검색·요약 요청 증가 대응 |
| Batch Worker | **CPU 70%** | 0 | 3 | 배치 처리량 증가 대응 |
 
### NodeGroup별 스케일 전략
 
| NodeGroup | 인스턴스 | 노드 수 범위 | 목적 |
|---|---|---|---|
| backend-nodegroup | t3.large | 2~6 | 사용자 API 요청 안정 처리 |
| batch-nodegroup | t3.large | 0~3 | 배치 실행 시만 확장, API와 분리 |
| ai-nodegroup | t3.xlarge / g4dn.xlarge | 0~2 | AI 연산 부하 분리, GPU 확장 가능 |
| ops-nodegroup | t3.medium | 1~2 | 배포·모니터링 도구 안정 운영 |
 
### 비용 최적화 효과
 
- HPA 자동 축소로 비사용 시간 컴퓨팅 비용 절감
- Batch Worker는 배치 실행 시에만 0 → N으로 확장 (평소 0 유지)
- AI GPU NodeGroup은 기본 0개, AI 추론 검증 시에만 0~2개 확장
---
 
## 2. Redis 분산 락 전략
 
선착순 예약 동시성 제어를 위해 ElastiCache Redis SETNX 기반 분산 락을 사용한다.
 
### 적용 배경
 
MoMent는 방학·입학 시즌에 동일 프로그램에 수백 건의 동시 예약 요청이 발생할 수 있다. 정원 초과 예약 0건 달성이 핵심 목표.
 
### SETNX 기반 락 동작 흐름
 
```
① 사용자 예약 요청 수신
    ↓
② Redis SETNX Lock 획득 시도
   (Key: lock:program:{programId}, TTL: 짧게 설정)
    ↓
③-A Lock 획득 성공
   → RDS Transaction으로 정원 확인 + 예약 처리
   → 처리 완료 후 Lock 해제
    ↓
③-B Lock 획득 실패
   → 예약 불가 응답 즉시 반환
```
 
### Redis 활용 전략
 
| 사용 영역 | 처리 내용 | Redis 활용 방식 |
|---|---|---|
| 선착순 예약 | 동일 프로그램 동시 신청 제어 | SETNX 기반 분산 락 |
| 추천 결과 캐싱 | 동일 조건 추천 요청 반복 처리 | TTL 기반 Cache |
| 토큰 제어 | 로그아웃/탈퇴 토큰 차단 | Token Blacklist |
| AI 결과 캐싱 | 동일 조건 반복 AI 호출 최소화 | 캐시 키: 자녀 프로필 해시 + 검색 파라미터, TTL 6시간 |
 
### 재시도 정책
 
- Lock TTL을 짧게 설정하여 미해제 방지
- Lock 획득 실패 시 즉시 예약 불가 응답 반환 (재시도 없음)
- 최종 정원 확인은 **RDS Transaction 기준**으로 처리 (Redis는 1차 필터 역할)
---
 
## 3. DB 인덱스 전략
 
프로그램 검색, 맞춤 추천, 예약 조회처럼 조회 조건이 많은 API는 PostgreSQL 복합 인덱스와 QueryDSL 동적 쿼리를 함께 최적화한다.
 
### 자주 조회되는 컬럼 인덱스 설계
 
| 테이블 | 인덱스 대상 | 목적 |
|---|---|---|
| program | region, age_group, category, status | 맞춤 추천/프로그램 필터 조회 |
| application | user_id, child_id, program_id, application_status | 신청 내역 및 활성 신청 중복 확인 |
| payment | application_id, payment_status | 결제 상태 조회 |
| review | program_id, created_at | 프로그램 후기 조회 |
| notification | user_id, is_read, created_at | 알림 목록 조회 |
 
### N+1 방지 전략 (Fetch Join, BatchSize)
 
- **N+1 방지**: `fetch join` 또는 DTO Projection 사용
- 연관 엔티티를 한 번의 쿼리로 함께 로딩
- 대량 연관 데이터는 `@BatchSize` 설정으로 IN 쿼리 배치 처리
### 느린 쿼리 분석
 
- `EXPLAIN ANALYZE`로 실행 계획 확인
- 인덱스 미적용 Full Scan 구간 확인 후 복합 인덱스 추가
---
 
## 4. QueryDSL 동적 쿼리 설계 방향
 
사용자가 선택한 조건(나이, 지역, 예산, 카테고리 등)에 따라 WHERE 절이 동적으로 구성되어야 한다.
 
```java
// 예시: 동적 조건 기반 프로그램 검색
BooleanBuilder builder = new BooleanBuilder();
 
if (region != null) builder.and(program.region.eq(region));
if (ageGroup != null) builder.and(program.ageGroup.eq(ageGroup));
if (category != null) builder.and(program.category.eq(category));
if (maxBudget != null) builder.and(program.price.lte(maxBudget));
if (status != null) builder.and(program.status.eq(status));
 
queryFactory.selectFrom(program)
    .where(builder)
    .orderBy(program.createdAt.desc())
    .fetch();
```
 
- `null` 조건은 자동으로 WHERE 절에서 제외
- 복합 인덱스와 함께 사용하여 최적 실행 계획 유도
---
 
## 5. 추천 엔진 점수 계산 성능 고려사항
 
### 처리 레이어 구성
 
| Layer | 처리 방식 | 특성 |
|---|---|---|
| Layer 1 | 규칙 기반 필터링 (나이·지역·예산 조건 DB 필터) | 빠른 사전 필터, RDS 쿼리 |
| Layer 2 | 벡터 유사도 검색 (임베딩 기반 pgvector) | 의미 유사 프로그램 후보군 추출 |
| Layer 3 | LLM 랭킹 및 설명 생성 (Claude Sonnet) | 매칭률 계산 + 추천 사유 생성 |
| Layer 4 | 결과 캐싱 (Redis TTL 6시간) | 동일 조건 재요청 시 캐시 반환 |
 
### 추천 TOP3 선정 기준
 
- `total_score` 내림차순으로 상위 3개 선정
- 동점 시 `score_distance` 높은 항목 우선 (거리 가깝고 저렴한 프로그램 선호)
- 모집 마감된 프로그램(`remain_capacity=0`)은 TOP 3에서 제외
### 성능 목표
 
| 지표 | 목표값 |
|---|---|
| 추천 API 응답 시간 | p50 500ms 이하 |
| 선착순 예약 정원 초과 건수 | 0건 |
| Redis Lock 성공률 | 측정 대상 (Grafana 대시보드) |
 
---
 
## 6. 부하 테스트 계획 (Locust)
 
### 핵심 테스트 시나리오
 
| 시나리오 | 가상 사용자 | 목표 |
|---|---|---|
| 선착순 예약 동시성 | 100명 동시 예약, 정원 10명 | 정원 초과 예약 0건 달성 |
| 추천 API 성능 | 50명 동시 호출 | p50 응답 500ms 이하 |
 
### 모니터링 항목
 
Grafana 대시보드에서 실시간 확인:
- EKS Pod 스케일링 상태
- Redis Lock 성공률
- DB 쿼리 응답 시간

---

<div align="center">

[◀ 🚀 설치 가이드](./설치-가이드) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ⚡ 성능 및 확장 전략 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 👨‍👩‍👧 [페르소나 & 유저 스토리 ▶](./Persona-&-User-Story) 

</div>