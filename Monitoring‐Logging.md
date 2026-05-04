# 📈 모니터링 및 로깅 설계
 
> MoMent Prometheus + Grafana + Loki + CloudWatch 기반 모니터링·로깅 설계 문서  
> 프로젝트 기간: 2026.04.19 – 2026.06.19
 
---
 
## 1. 전체 모니터링 스택 구성 개요
 
```
[메트릭 수집]
AWS Managed Services → CloudWatch (ALB, RDS, ElastiCache, Lambda, SQS)
EKS Pod / App     → Prometheus (Kubernetes Service Discovery, 30초 간격)
 
[시각화]
Prometheus + CloudWatch + Loki → Grafana Dashboard
 
[로그 수집]
EKS Pod 로그 → Promtail (DaemonSet) → Loki → Grafana
 
[알림]
CloudWatch Alarm / Grafana Alert → SNS Topic → Lambda → Slack 채널
```
 
### 알림 경로 분리 기준
 
| 알림 경로 | 대상 |
|---|---|
| **CloudWatch Alarm** → SNS → Lambda → Slack | ALB, RDS, ElastiCache, Lambda, SQS 등 AWS Managed Service 지표 기반 알림 |
| **Grafana Alert** → SNS → Lambda → Slack | EKS Pod, Backend API, AI Service, Batch Job 등 애플리케이션·쿠버네티스 지표 기반 알림 |
 
---
 
## 2. Prometheus 메트릭 수집 대상 및 수집 주기
 
### 설치
 
`kube-prometheus-stack` Helm 차트로 Prometheus + Alertmanager + Exporter 일괄 설치.
 
### 수집 대상
 
| 수집 대상 | 수집 방식 | 수집 주기 |
|---|---|---|
| EKS Pod 전체 | Kubernetes Service Discovery 자동 수집 | 30초 |
| Backend API | Spring Actuator `/actuator/prometheus` 엔드포인트 (JVM, HTTP 요청, 커스텀 비즈니스 메트릭) | 30초 |
| EKS 노드 | Node Exporter (DaemonSet) | 30초 |
| Kubernetes 오브젝트 상태 | kube-state-metrics | 30초 |
| PostgreSQL | PostgreSQL Exporter | 30초 |
| Redis | Redis Exporter | 30초 |
 
---
 
## 3. Grafana 대시보드 구성 계획
 
### Data Source 연결
 
- **Prometheus** (EKS, 애플리케이션 메트릭)
- **CloudWatch** (AWS Managed Service 메트릭)
- **Loki** (로그 조회)
### 대시보드 구성
 
| 대시보드 | 주요 지표 |
|---|---|
| EKS Cluster | 노드 CPU/메모리, Pod 수, 재시작 횟수 |
| Backend API | HTTP 요청 수, 응답 시간 (p50/p95/p99), 5xx 에러율 |
| AI Service | AI 요청 수, 응답 시간, Timeout/Fallback 발생률 |
| RDS | Connection 수, Read/Write Latency, CPU 사용률 |
| Redis | Memory 사용률, Lock 성공률, Hit/Miss 비율 |
| ALB | 요청 수, 5XX 에러율, 응답 시간 |
| Batch | 수집 성공/실패 건수, 처리 시간 |
| Business | 추천 클릭률, 예약 신청 건수, AI 리포트 생성 수 |
 
---
 
## 4. CloudWatch 메트릭 수집 및 Alarm
 
### EKS Container Insights
 
EKS Container Insights를 활성화하여 Pod 레벨 CPU/메모리, 재시작 횟수 수집.
 
### CloudWatch Alarm 설정
 
| 알람 조건 | 임계치 | 알림 경로 |
|---|---|---|
| RDS CPU 사용률 | 70% 초과 5분 지속 | SNS → Lambda → Slack |
| ALB 5XX 에러율 | 1% 초과 | SNS → Lambda → Slack |
| EKS 노드 메모리 | 80% 초과 | SNS → Lambda → Slack |
| DLQ 메시지 발생 | 1건 이상 | SNS → Lambda → Slack |
 
---
 
## 5. Loki + Promtail 로그 집계 설계
 
### 구성
 
- **Promtail** 또는 **Grafana Alloy**를 DaemonSet으로 배포
- Pod 로그를 `namespace`, `app`, `env` 기준 label로 수집
- Error 로그는 Grafana Alert Rule과 연결하여 장애 조기 감지
### 수집 대상 로그
 
| 대상 | 수집 로그 내용 |
|---|---|
| Backend API | API 요청, 에러, 인증, 예약 처리 로그 |
| Spring Batch | 데이터 수집, 정제, 저장 성공/실패 로그 |
| AI Service | 검색, 요약, Reranker, Timeout 로그 |
| ArgoCD | Sync 성공/실패 로그 |
| Ingress / ALB | 요청 경로, 응답 코드, 지연 시간 |
 
---
 
## 6. Alert Rule 설계
 
### Grafana Alert 대상
 
| 대상 | Alert 조건 |
|---|---|
| Backend API | 5xx 에러율 증가, 응답 시간 p95 초과 |
| EKS Pod | CrashLoopBackOff, Restart 횟수 증가 |
| AI Service | Timeout 증가, Fallback 발생 증가 |
| Batch | 수집 실패, 정제 실패 |
| Redis | Lock 실패 증가, Memory 사용률 초과 |
| RDS | Connection 수 증가, Read/Write Latency 증가 |
 
---
 
## 7. SNS → Lambda → Slack 알림 파이프라인 설계
 
### SNS Topic 구성
 
| SNS Topic | 용도 |
|---|---|
| moment-critical-alert-topic | 즉시 대응이 필요한 장애 |
| moment-warning-alert-topic | 지속 관찰이 필요한 경고 |
| moment-cost-alert-topic | 비용 초과 알림 |
| moment-batch-alert-topic | 배치 실패 및 DLQ 알림 |
 
### 알림 파이프라인
 
```
[CloudWatch Alarm 발생]
또는
[Grafana Alert 발생]
    ↓
SNS Topic (critical / warning / cost / batch)
    ↓
Lambda 함수 (알림 내용 가공 및 포맷팅)
    ↓
Slack 운영 채널 메시지 전송
```
 
---
 
## 8. 장애 복구 시나리오
 
| 장애 시나리오 | 자동 복구 | 예상 RTO | 복구 방법 |
|---|---|---|---|
| EKS 노드 장애 | 자동 | 5~10분 | Auto Scaling 노드 교체 + Pod 재스케줄 |
| RDS Primary 장애 | 자동 | 1~2분 | Multi-AZ Failover → Standby 승격, Spring Boot DB 연결 재시도 |
| Redis 장애 | 부분 자동 | 1~3분 | Replica 승격 + 예약 기능 서킷 브레이커 적용 |
| 배포 실패 | 자동 | 2~5분 | Readiness Probe 미통과 시 Rolling Rollback / ArgoCD 이전 Commit 복구 |
| AZ 전체 장애 | 자동 | 5~15분 | 타 AZ 리소스로 자동 전환 (Multi-AZ NodeGroup) |
| DDoS 공격 | 자동 | 즉시 | WAF Rate Limit |
 
---
<div align="center">

[◀ 🚀 설치 가이드](./설치-가이드) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 📈 모니터링 및 로깅 설계 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 👨‍👩‍👧 [페르소나 & 유저 스토리 ▶](./Persona-&-User-Story) 

</div>