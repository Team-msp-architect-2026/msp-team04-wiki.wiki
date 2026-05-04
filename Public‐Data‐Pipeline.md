# 🗂️ 공공데이터 파이프라인 설계
 
> MoMent 공공데이터 수집 및 Spring Batch 처리 파이프라인 설계 문서  
> 프로젝트 기간: 2026.04.19 – 2026.06.19
 
---
 
## 1. 전체 파이프라인 흐름
 
MoMent는 교육·돌봄·지원금 관련 공공데이터를 주기적으로 수집하여 서비스 추천과 검색에 활용한다.
 
```
① EventBridge Scheduler (정기 실행 트리거)
    ↓
② Lambda 실행 (수집 함수 시작)
    ↓
③ 공공데이터 API 호출 (외부 데이터 수집)
    ↓
④ S3 Raw Bucket 저장 (원시 데이터 보관)
    ↓
⑤ SQS 메시지 발행 (배치 처리 이벤트 전달)
    ↓
⑥ Spring Batch 실행 (후속 배치 처리)
    ↓
  RDS PostgreSQL Upsert + OpenSearch Vector Index 갱신
    ↓
  실패 시 → SQS DLQ (Dead Letter Queue)로 격리 → Slack 알림
```
 
---
 
## 2. 공공데이터 API 목록 및 수집 대상
 
| 데이터 종류 | 출처 | 갱신 주기 | 활용 AI 기능 |
|---|---|---|---|
| 서울시 공공 교육·돌봄 프로그램 | 서울 열린데이터광장 | 일 1회 | AI-001 추천, AI-004 혜택 매칭 |
| 정부 지원금 정보 (아이돌봄, 바우처 등) | 복지로 OpenAPI | 주 1회 | AI-004 혜택 매칭, AI-002 리포트 |
| 지역 육아지원기관 정보 | 육아종합지원센터 | 월 1회 | AI-001 추천, 내 주변 찾기 |
| 기관별 프로그램 모집 정보 | 외부 스크래핑 + 자체 입력 | 실시간 | AI-001, 모집 중 화면 |
 
---
 
## 3. EventBridge / Lambda 수집 구조
 
### 스케줄 구성
 
| 작업 | 실행 주기 | Target |
|---|---|---|
| 공공데이터 수집 | 매일 새벽 3시 | Lambda |
| 마감 임박 알림 | 매일 오전 9시 | Lambda |
| 모집 상태 갱신 | 6시간마다 | Lambda |
| 배치 실행 요청 | 수집 완료 후 | SQS |
 
### Lambda 처리 내용
 
- **Runtime**: Python 3.12 또는 Node.js 20
- **책임 범위**: 공공데이터 API 호출 → 응답 검증 → S3 저장
- **실패 처리**: 재시도 후 DLQ에 적재 + CloudWatch Logs에 기록
---
 
## 4. Spring Batch Job 설계
 
Spring Batch를 선택한 이유:
- 기존 Java/Spring Boot 기술 스택과의 일관성
- 재시작 가능성 (특정 Step 실패 시 해당 Step부터 재시작)
- 청크 기반 처리로 메모리 효율 확보
### Reader / Processor / Writer
 
| 단계 | 컴포넌트 | 설명 |
|---|---|---|
| 읽기 (Read) | S3ItemReader | S3에서 원시 JSON 청크 단위 읽기 (chunk-size: 100) |
| 처리 (Process) | ItemProcessor | 중복 제거 / 날짜 형식 표준화 / 주소 정규화 / 빈값 처리 |
| 저장 (Write) | JpaItemWriter | PostgreSQL 배치 삽입 (Upsert: `ON CONFLICT DO UPDATE`) |
 
### Batch 실행 방식
 
Spring Batch Job Pod는 SQS 메시지를 polling하거나 KEDA ScaledJob 방식으로 실행.
 
```
Lambda → S3 Raw Bucket 저장 → SQS 배치 실행 메시지 발행
    → Spring Batch Job Pod (SQS polling 또는 KEDA ScaledJob)
    → S3 Raw 데이터 읽기 → 정제 → RDS PostgreSQL Upsert
    → OpenSearch Vector Index 갱신 (의미 검색용)
```
 
---
 
## 5. 배치 스케줄 전략
 
| 수집 대상 | 실행 주기 | 비고 |
|---|---|---|
| 공공데이터 전체 수집 | 매일 새벽 3시 | 트래픽이 적은 시간대 선정 |
| 모집 상태 갱신 | 6시간마다 | 모집 마감 임박 알림 연동 |
| 마감 임박 알림 | 매일 오전 9시 | 사용자 Push 알림 연동 |
| 임베딩 배치 처리 | 신규 프로그램 누적 후 일 1회 | 비용 절감 목적 (60%+) |
 
---
 
## 6. 실패 처리 전략 (재시도, DLQ)
 
### SQS / DLQ 구성
 
즉시 응답이 필요하지 않은 작업은 SQS 기반 비동기 구조로 처리.
 
| Queue | 용도 | DLQ |
|---|---|---|
| moment-notification-queue | 신청 완료, 결제 완료, 마감 임박 알림 처리 | moment-notification-dlq |
| moment-batch-queue | 공공데이터 수집 후 Batch 실행 요청 | moment-batch-dlq |
| moment-ai-task-queue | AI 요약·추천 후처리 요청 | moment-ai-task-dlq |
| moment-alert-queue | 장애·비용 알림 처리 | moment-alert-dlq |
 
### SQS 설정값
 
| 항목 | 설정값 |
|---|---|
| Queue Type | Standard Queue |
| Visibility Timeout | 30~120초 |
| Message Retention | 4일 |
| DLQ Retention | Source Queue보다 길게 설정 |
| maxReceiveCount | 3~5회 |
| Encryption | SSE-SQS 또는 KMS |
| 접근 제어 | Producer / Consumer IAM Role 분리 |
 
### DLQ 재처리 흐름
 
```
메시지 처리 실패 (maxReceiveCount 초과)
    → DLQ로 메시지 이동
    → CloudWatch Alarm 감지 (DLQ 메시지 1건 이상)
    → SNS → Lambda → Slack 알림 발송
    → 운영자 확인 후 DLQ Redrive로 재처리
```
 
---
 
## 7. S3 데이터 저장 구조
 
### 버킷 구분
 
| 버킷명 | 용도 |
|---|---|
| `moment-raw-data-{env}` | 공공데이터 원시(Raw) 데이터 저장 |
| `moment-static-{env}` | 정적 리소스 |
| `moment-terraform-state` | Terraform State |
 
### 파티셔닝 방식
 
```
moment-raw-data-prod/
└── {data-source}/          # 데이터 출처 (예: seoul-open-data)
    └── {YYYY-MM-DD}/       # 수집 날짜 파티션
        └── {HH}/           # 수집 시간
            └── raw-data.json
```
 
### 수명 주기 정책
 
- Raw 데이터 30일 후 S3 IA(Infrequent Access) 전환
- 90일 후 자동 삭제
- 스토리지 비용 단계적 절감
---
 
## 8. 중복 적재 방지
 
- `external_source + external_id` 복합 유니크 인덱스로 중복 적재 방지
- Spring Batch JpaItemWriter: `ON CONFLICT DO UPDATE` (Upsert 방식)

---

<div align="center">

[◀ 📊 데이터 모델 및 ERD](https://github.com/Team-msp-architect-2026/msp-team04-wiki/wiki/ERD) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🗂️ 공공데이터 파이프라인 설계 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [🤖 LLM 아키텍처 설계 ▶](https://github.com/Team-msp-architect-2026/msp-team04-wiki/wiki/LLM-Architecture)

</div>