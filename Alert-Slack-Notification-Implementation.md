# 🚨 Alert / Slack 알림 구현

> 🚨 MoMent 장애 감지 및 Slack 알림 구현 문서  
> 📊 기준: PrometheusRule + Alertmanager + CloudWatch Alarm + SNS + Lambda + Slack  
> ☸️ 대상: Dev / Prod EKS 및 AWS Managed Service  
> ✅ 목적: 서비스 장애, 성능 저하, AWS 리소스 이상 상태를 감지하고 Slack으로 운영 알림 전송

---

## 🧭 0. 구현 요약

MoMent는 EKS 애플리케이션 상태와 AWS Managed Resource 상태를 함께 감지하기 위해 알림 구조를 두 계층으로 나누어 구현하였다.

| 알림 계층 | 주요 구성 | 감지 대상 |
|---|---|---|
| EKS / Application 알림 | PrometheusRule, Alertmanager, Slack Webhook | Pod, Deployment, Service, Application Metric |
| AWS Managed Resource 알림 | CloudWatch Alarm, SNS, Lambda Slack Notifier | ALB, RDS, Redis, OpenSearch, Lambda, SQS |

최종 알림 흐름은 다음과 같다.

| 구분 | 흐름 |
|---|---|
| EKS / Application | Prometheus Metric 수집 → PrometheusRule 조건 평가 → Alertmanager 라우팅 → Slack 알림 |
| AWS Managed Resource | CloudWatch Alarm 발생 → SNS 전달 → Lambda Slack Notifier 변환 → Slack 알림 |

MoMent의 알림 구현은 단순히 메시지를 보내는 것이 아니라, 장애 발생 시 담당자가 Slack에서 알람명, 심각도, 사유, 담당자, 지표를 확인하고 Grafana Dashboard와 Runbook으로 이어갈 수 있도록 구성하는 것을 목표로 한다.

---

## 🎯 1. 구현 목적

Alert / Slack 알림 구현의 목적은 장애를 빠르게 인지하고, 장애 원인을 추적할 수 있는 운영 흐름을 만드는 것이다.

### ✅ 1.1 해결하려는 문제

| 문제 | 기존 방식의 한계 | 구현 방향 |
|---|---|---|
| 장애 인지 지연 | 콘솔이나 대시보드를 직접 확인해야 함 | Slack 알림으로 즉시 인지 |
| 알림 기준 불명확 | 어떤 장애가 중요한지 구분하기 어려움 | Critical, High, Medium 기준으로 분류 |
| Kubernetes와 AWS 장애 분리 부족 | Pod 장애와 RDS, ALB 장애를 한 흐름에서 보기 어려움 | Prometheus Alert와 CloudWatch Alarm 병행 |
| 메시지 가독성 부족 | 단순 텍스트 알림은 대응에 필요한 정보가 부족함 | 알람명, 설명, 심각도, 사유, 담당자, 지표를 표준화 |
| Secret 관리 위험 | Slack Webhook 원문이 Git에 노출될 수 있음 | Secrets Manager와 External Secrets로 Webhook 관리 |
| Dev / Prod 혼동 | 개발 알림과 운영 알림이 섞일 수 있음 | 환경별 Alert Rule, Alertmanager, Webhook Secret 분리 |

---

## 🧭 2. 구현 방식 선택 배경

MoMent는 EKS 위에서 Backend API, AI Service, Batch Worker를 실행하고, AWS Managed Resource로 ALB, RDS, Redis, OpenSearch, Lambda, SQS를 사용한다.

따라서 모든 알림을 하나의 도구로 처리하기보다 감지 대상에 맞게 알림 계층을 분리하였다.

| 영역 | 선택한 방식 |
|---|---|
| EKS / Pod / Deployment / Application Metric | PrometheusRule |
| Kubernetes Alert Routing | Alertmanager |
| AWS Managed Resource Metric | CloudWatch Alarm |
| AWS Alarm Fanout | SNS |
| Slack 메시지 변환 | Lambda Slack Notifier |
| Slack Webhook Secret | AWS Secrets Manager + External Secrets |

---

## ⚖️ 3. 알림 방식 비교

MoMent는 여러 알림 방식을 비교한 뒤, Kubernetes 영역은 PrometheusRule + Alertmanager, AWS Managed Resource 영역은 CloudWatch Alarm + SNS + Lambda 방식으로 분리하였다.

| 방식 | 설명 | 장점 | 한계 | MoMent 적용 판단 |
|---|---|---|---|---|
| Grafana Alert 단독 | Grafana Dashboard에서 알림 조건 설정 | UI 기반 설정이 쉬움 | GitOps 재현성 낮음, Alert Rule 코드 관리 어려움 | 단독 방식으로는 채택하지 않음 |
| PrometheusRule + Alertmanager | PrometheusRule로 조건 정의, Alertmanager로 라우팅 | Kubernetes Metric과 GitOps에 적합 | AWS Managed Resource 전체 감지는 CloudWatch보다 약함 | EKS / Application 알림에 채택 |
| CloudWatch Alarm 단독 | AWS Metric 기준 알림 | AWS Managed Resource 감지에 적합 | Slack 메시지 구조화가 제한적 | SNS / Lambda와 함께 채택 |
| SNS Email | SNS Topic에서 Email로 알림 | 구성 단순 | 실시간 협업과 메시지 구조화에 약함 | 채택하지 않음 |
| Slack Webhook 직접 호출 | 각 시스템이 Slack Webhook 호출 | 단순함 | 메시지 포맷 표준화와 Secret 관리가 어려움 | 직접 분산 호출은 채택하지 않음 |
| CloudWatch Alarm + SNS + Lambda + Slack | CloudWatch Alarm을 Lambda가 Slack 메시지로 변환 | AWS 알림 표준화 가능, Slack 메시지 구조화 가능 | Lambda 구현과 Secret 관리 필요 | AWS 알림 계층에 채택 |

---

## 🧱 4. 전체 구현 구조

MoMent의 Alert / Slack 알림 구현은 EKS / Application 알림과 AWS Managed Resource 알림으로 나뉜다.

### 🗺️ 4.1 EKS / Application 알림 흐름

| 순서 | 흐름 | 설명 |
|---|---|---|
| 1 | Pod / Service / Application Metric 발생 | EKS와 애플리케이션에서 Metric 생성 |
| 2 | Prometheus Metric Scrape | Prometheus가 Metric 수집 |
| 3 | PrometheusRule 조건 평가 | 장애 조건을 지속 시간과 임계치 기준으로 평가 |
| 4 | Alertmanager로 Alert 전달 | firing 또는 resolved 상태 전달 |
| 5 | Alertmanager Route 적용 | severity, service, environment 기준 라우팅 |
| 6 | Slack Webhook 호출 | Slack 운영 채널로 메시지 전송 |
| 7 | Grafana / Runbook 확인 | 알람명과 지표 기준으로 원인 확인 |

---

### 🗺️ 4.2 AWS Managed Resource 알림 흐름

| 순서 | 흐름 | 설명 |
|---|---|---|
| 1 | AWS Managed Resource Metric 발생 | ALB, RDS, Redis, OpenSearch, Lambda, SQS Metric 생성 |
| 2 | CloudWatch Alarm 조건 평가 | 임계치와 평가 기간 기준으로 Alarm 상태 변경 |
| 3 | SNS Topic으로 Event 전달 | Alarm Event를 SNS로 발행 |
| 4 | Lambda Slack Notifier 실행 | SNS Event를 Slack 메시지 형식으로 변환 |
| 5 | Slack Webhook 호출 | Slack 운영 채널로 알림 전송 |
| 6 | Grafana / AWS Console / Runbook 확인 | 알람명과 지표 기준으로 원인 확인 |

---

## 📊 5. 알림 등급 체계

MoMent는 장애 영향도와 대응 우선순위에 따라 알림 등급을 나누었다.

| 등급 | 의미 | 예시 |
|---|---|---|
| Critical | 즉시 서비스 장애 또는 고객 영향 가능성이 높은 상태 | Backend Down, ALB Target 0개, RDS Failover, OpenSearch Red, DLQ 메시지 발생 |
| High | 장애로 번질 가능성이 높은 상태 | 5xx 증가, Latency 증가, RDS Connection 고갈 위험, Redis Eviction |
| Medium | 성능 저하 또는 선제 대응이 필요한 상태 | Pod Restart 반복, HPA Max 도달, SQS Backlog 증가, Lambda Throttle |
| Info | 상태 변화 또는 복구 알림 | Alert Resolved, 배포 후 정상화 |

---

## 📋 6. 알람 목록

MoMent의 알람 목록은 EKS / Application 알림과 AWS Managed Resource 알림으로 구분한다.

이 표는 운영 기준 알림 카탈로그로 사용한다.

최종 제출 전에는 PrometheusRule, CloudWatch Alarm, EventBridge Rule 이름과 1:1 대조하여 현재 구현 알림과 확장 대상 알림을 구분한다.

---

### ☸️ 6.1 EKS / Application 알림

| 알람명 | 설명 | 심각도 | 사유 | 담당자 | 지표 |
|---|---|---|---|---|---|
| BackendTargetDown | backend-api metrics target down | Critical | Backend Pod 또는 Service 장애 가능 | App / Infra | up == 0 |
| BackendDeploymentUnavailable | backend-api available replica 부족 | Critical | 고객 API 장애 가능 | App / Infra | available replicas < desired |
| Backend5xxHigh | Backend 5xx 비율 증가 | High | API 오류 급증 | Backend | 5xx rate > 5 percent |
| BackendLatencyHigh | Backend p95 latency 증가 | High | 사용자 응답 지연 | Backend | p95 > 2s |
| BackendPodCrashLoop | Backend Pod CrashLoopBackOff | High | 앱 기동 실패 | Backend / Infra | waiting reason |
| BackendPodRestartSpike | Backend restart 반복 | Medium | 불안정 징후 | Backend / Infra | restart count 증가 |
| AITargetDown | ai-service metrics target down | High | AI 기능 장애 가능 | AI / Infra | up == 0 |
| AILatencyHigh | AI 응답 지연 | Medium | AI 리포트 또는 추천 지연 | AI | p95 latency |
| BatchWorkerUnavailable | batch worker available replica 0 | High | 데이터 처리 중단 | Data / Infra | deployment available |
| BatchPodRestartSpike | batch worker restart 반복 | Medium | SQS 처리 불안정 | Data / Infra | restart count |
| HpaMaxedOut | HPA가 max replica 도달 | Medium | capacity 부족 가능 | Infra | current replicas == max replicas |
| ArgoCDAppDegraded | ArgoCD Application Degraded | High | GitOps 배포 실패 | Infra | app health degraded |

---

### ☁️ 6.2 AWS Managed Resource 알림

| 알람명 | 설명 | 심각도 | 사유 | 담당자 | 지표 |
|---|---|---|---|---|---|
| ALBHealthyHostZero | ALB healthy target 0개 | Critical | 외부 API 진입 불가 | Infra | HealthyHostCount < 1 |
| ALB5xxHigh | ALB 5xx 증가 | High | Backend 또는 Target 오류 | Infra / Backend | HTTPCode_ELB_5XX / Target_5XX |
| ALBLatencyHigh | ALB TargetResponseTime 증가 | High | API 지연 | Infra / Backend | TargetResponseTime p95 |
| RDSCPUHigh | RDS CPU 85 percent 이상 | High | DB 부하 위험 | Data / Infra | CPUUtilization |
| RDSFreeStorageLow | RDS 남은 저장공간 부족 | High | DB 장애 위험 | Data / Infra | FreeStorageSpace |
| RDSConnectionHigh | DB connection 임계치 근접 | High | connection 고갈 위험 | Backend / Data | DatabaseConnections |
| RDSFailoverEvent | RDS failover 발생 | Critical | DB primary 전환 | Data / Infra | EventBridge / RDS event |
| RedisFailoverEvent | Redis failover 발생 | Critical | cache 또는 lock 영향 가능 | Backend / Infra | ElastiCache event |
| RedisMemoryHigh | Redis memory pressure 증가 | High | eviction 또는 성능 저하 가능 | Backend / Infra | DatabaseMemoryUsagePercentage |
| RedisEvictionsDetected | Redis eviction 발생 | High | 캐시 손실 또는 메모리 부족 | Backend / Infra | Evictions > 0 |
| OpenSearchRed | OpenSearch cluster red | Critical | 검색 장애 가능 | Search / Infra | ClusterStatus.red |
| OpenSearchYellow | OpenSearch cluster yellow | High | replica 또는 node 이상 | Search / Infra | ClusterStatus.yellow |
| LambdaErrorHigh | Collector Lambda error 발생 | High | 공공데이터 수집 실패 | Data / Infra | Errors > 0 |
| LambdaThrottleDetected | Lambda throttle 발생 | Medium | 수집 지연 가능 | Data / Infra | Throttles > 0 |
| SqsDlqMessagesVisible | DLQ 메시지 존재 | Critical | 처리 실패 데이터 발생 | Data / Infra | DLQ visible > 0 |
| SqsBacklogHigh | SQS backlog 증가 | Medium | batch 처리 지연 | Data / Infra | Visible messages |
| SqsOldMessageHigh | 오래된 메시지 증가 | High | consumer 정체 | Data / Infra | AgeOfOldestMessage |

---

## 📊 7. Grafana Dashboard 구성 기준

Grafana Dashboard는 단순히 예쁜 화면을 보여주는 용도가 아니라, Slack 알림이 발생했을 때 원인을 빠르게 찾기 위한 운영 화면으로 구성한다.

즉, Slack 알림은 장애 인지용이고, Grafana는 원인 확인용이다.

---

### 🧭 7.1 Dashboard 구성 원칙

| 원칙 | 설명 |
|---|---|
| 알림 기준과 대시보드 지표를 맞춤 | Slack 알림에서 본 알람명을 Grafana에서 바로 확인할 수 있게 구성 |
| 서비스별 패널 분리 | Backend, AI, Batch, AWS Resource를 구분 |
| 원인 추적 순서 반영 | Domain, ALB, Ingress, Service, Pod, DB 순서로 확인 가능하게 구성 |
| Dev / Prod 분리 | 개발 검증용 Dashboard와 운영 기준 Dashboard를 분리 |
| 발표 가독성 고려 | 장애 발생 전후 상태가 한눈에 보이도록 구성 |
| 운영 대응 고려 | 알람 발생 시 담당자가 바로 확인할 수 있는 핵심 지표 중심으로 구성 |

---

### 🧩 7.2 Dashboard 전체 섹션

| 섹션 | 목적 | 주요 지표 |
|---|---|---|
| Service Health Overview | 서비스 전체 상태 확인 | up, available replicas, pod ready |
| Backend API | 고객 API 상태 확인 | 5xx rate, latency p95, request rate, restart count |
| AI Service | AI 기능 상태 확인 | target up, request latency, error count |
| Batch Worker | 데이터 처리 상태 확인 | worker replica, restart count, SQS backlog |
| ALB / Ingress | 외부 진입 계층 확인 | healthy host count, 5xx, target response time |
| RDS | DB 상태 확인 | CPU, connection, free storage |
| Redis | cache / lock 계층 확인 | memory usage, evictions, connections |
| OpenSearch | 검색 계층 확인 | cluster red, cluster yellow, node status |
| Lambda / SQS | 공공데이터 수집 파이프라인 확인 | lambda errors, throttles, SQS visible, DLQ |
| HPA / Capacity | 확장 상태 확인 | current replicas, max replicas, CPU utilization |
| ArgoCD / GitOps | 배포 상태 확인 | app health, sync status, degraded app |

---

## 📌 8. 알람별 Grafana 확인 기준

Slack 알림이 발생하면, 담당자는 알람명 기준으로 Grafana에서 아래 지표를 확인한다.

---

### ☸️ 8.1 EKS / Application 알림 확인 기준

| 알람명 | Grafana에서 확인할 패널 | 확인 목적 |
|---|---|---|
| BackendTargetDown | Backend Target Up, ServiceMonitor Target | Prometheus가 backend-api metrics를 수집 가능한지 확인 |
| BackendDeploymentUnavailable | Backend Available Replicas, Desired Replicas | Deployment replica 부족 여부 확인 |
| Backend5xxHigh | Backend 5xx Rate, Request Rate | API 오류가 실제로 증가했는지 확인 |
| BackendLatencyHigh | Backend Latency p95 / p99 | 사용자 응답 지연 여부 확인 |
| BackendPodCrashLoop | Pod Waiting Reason, Pod Status | CrashLoopBackOff 발생 Pod 확인 |
| BackendPodRestartSpike | Backend Restart Count | 특정 Pod의 restart 반복 여부 확인 |
| AITargetDown | AI Target Up | ai-service metrics target 상태 확인 |
| AILatencyHigh | AI Latency p95 | AI 응답 지연 여부 확인 |
| BatchWorkerUnavailable | Batch Worker Available Replicas | batch worker 기동 여부 확인 |
| BatchPodRestartSpike | Batch Restart Count | batch worker 불안정 여부 확인 |
| HpaMaxedOut | HPA Current / Max Replicas | 확장 한계 도달 여부 확인 |
| ArgoCDAppDegraded | ArgoCD App Health / Sync | GitOps 배포 실패 여부 확인 |

---

### ☁️ 8.2 AWS Managed Resource 알림 확인 기준

| 알람명 | Grafana에서 확인할 패널 | 확인 목적 |
|---|---|---|
| ALBHealthyHostZero | ALB Healthy Host Count | TargetGroup 정상 대상 0개 여부 확인 |
| ALB5xxHigh | ALB 5xx, Target 5xx | ALB 자체 오류인지 Backend target 오류인지 구분 |
| ALBLatencyHigh | ALB TargetResponseTime p95 | 외부 요청 처리 지연 여부 확인 |
| RDSCPUHigh | RDS CPUUtilization | DB 부하 여부 확인 |
| RDSFreeStorageLow | RDS FreeStorageSpace | 저장공간 부족 여부 확인 |
| RDSConnectionHigh | RDS DatabaseConnections | connection 고갈 여부 확인 |
| RDSFailoverEvent | RDS Event / DB Availability | failover 발생과 복구 상태 확인 |
| RedisFailoverEvent | Redis Event / Primary Node 상태 | Redis primary 전환 여부 확인 |
| RedisMemoryHigh | Redis Memory Usage | memory pressure 상태 확인 |
| RedisEvictionsDetected | Redis Evictions | eviction 발생 여부 확인 |
| OpenSearchRed | OpenSearch Cluster Status Red | 검색 클러스터 장애 여부 확인 |
| OpenSearchYellow | OpenSearch Cluster Status Yellow | replica 또는 node 이상 여부 확인 |
| LambdaErrorHigh | Lambda Errors | Collector Lambda 실패 여부 확인 |
| LambdaThrottleDetected | Lambda Throttles | Lambda throttle 발생 여부 확인 |
| SqsDlqMessagesVisible | SQS DLQ Visible Messages | 처리 실패 메시지 존재 여부 확인 |
| SqsBacklogHigh | SQS Visible Messages | 처리 대기 메시지 증가 여부 확인 |
| SqsOldMessageHigh | SQS AgeOfOldestMessage | consumer 정체 또는 처리 지연 여부 확인 |

---

## 🧯 9. Slack 알림 발생 시 확인 흐름

Slack 알림이 오면 알람명, 심각도, 담당자, 지표를 먼저 확인하고 Grafana와 Runbook으로 이동한다.

---

### 🚨 9.1 Backend API 장애 알림

| 순서 | 확인 대상 | 목적 |
|---|---|---|
| 1 | Slack 알람명 / severity | 장애 등급 확인 |
| 2 | Grafana Backend Target Up | metrics target down 여부 확인 |
| 3 | Grafana Backend Replica | Pod가 정상 replica 수만큼 떠 있는지 확인 |
| 4 | Grafana Backend 5xx / Latency | 사용자 영향 여부 확인 |
| 5 | Kubernetes Pod Event | CrashLoop, ImagePull, Readiness 실패 확인 |
| 6 | ALB TargetGroup | 외부 트래픽이 정상 target으로 가는지 확인 |
| 7 | Runbook | backend-api 대응 문서 기준으로 조치 |

---

### 🌐 9.2 ALB / Domain 장애 알림

| 순서 | 확인 대상 | 목적 |
|---|---|---|
| 1 | Slack 알람명 / severity | ALB 계층 장애인지 확인 |
| 2 | Grafana ALB HealthyHostCount | target 0개 여부 확인 |
| 3 | Grafana ALB 5xx / Latency | 외부 요청 실패 또는 지연 확인 |
| 4 | Kubernetes Ingress Address | ALB DNS가 Ingress에 연결됐는지 확인 |
| 5 | Service Endpoint | Service가 Pod endpoint를 가지고 있는지 확인 |
| 6 | Backend Pod Ready | Pod readiness 상태 확인 |
| 7 | Route53 / CloudFront | Domain과 Edge 연결 상태 확인 |

---

### 🗄️ 9.3 RDS / Redis 장애 알림

| 순서 | 확인 대상 | 목적 |
|---|---|---|
| 1 | Slack 알람명 / severity | DB 또는 Cache 계층 장애인지 확인 |
| 2 | Grafana RDS / Redis Overview | CPU, Memory, Connection 확인 |
| 3 | Application Error Rate | Backend 장애로 전파됐는지 확인 |
| 4 | Backend Latency | DB 또는 Redis 지연이 API 지연으로 이어졌는지 확인 |
| 5 | AWS Event | Failover 또는 node event 확인 |
| 6 | Runbook | RDS / Redis 대응 문서 기준으로 조치 |

---

### 📥 9.4 Batch / SQS / Lambda 장애 알림

| 순서 | 확인 대상 | 목적 |
|---|---|---|
| 1 | Slack 알람명 / severity | 수집 또는 처리 계층 장애인지 확인 |
| 2 | Grafana Lambda Errors / Throttles | Collector Lambda 실패 여부 확인 |
| 3 | Grafana SQS Visible Messages | 처리 대기 메시지 증가 여부 확인 |
| 4 | Grafana SQS DLQ | 처리 실패 메시지 발생 여부 확인 |
| 5 | Grafana Batch Worker Replica | consumer가 실행 중인지 확인 |
| 6 | Batch Pod Restart Count | worker 불안정 여부 확인 |
| 7 | Runbook | Batch / SQS 대응 문서 기준으로 조치 |

---

### 🔎 9.5 Search / OpenSearch 장애 알림

| 순서 | 확인 대상 | 목적 |
|---|---|---|
| 1 | Slack 알람명 / severity | 검색 계층 장애인지 확인 |
| 2 | Grafana OpenSearch Cluster Status | red 또는 yellow 상태 확인 |
| 3 | Grafana OpenSearch Node Status | 노드 이상 여부 확인 |
| 4 | Backend Search Error Rate | 사용자 검색 실패로 이어졌는지 확인 |
| 5 | Backend Latency | 검색 지연이 API 지연으로 이어졌는지 확인 |
| 6 | Runbook | Search / OpenSearch 대응 문서 기준으로 조치 |

---

## 🧩 10. PrometheusRule 구현

PrometheusRule은 EKS와 Application Metric 기반 Alert 조건을 정의한다.

MoMent는 Dev / Prod 환경별로 PrometheusRule 파일을 분리하여 관리한다.

### 📁 10.1 구현 파일

| 환경 | 파일 |
|---|---|
| Dev | monitoring/alerting/dev/prometheus-rules.yaml |
| Prod | monitoring/alerting/prod/prometheus-rules.yaml |

---

### 📌 10.2 주요 감지 대상

| 구분 | 감지 대상 | 설명 |
|---|---|---|
| Backend API | Target Down, Deployment Unavailable, 5xx, Latency, CrashLoop, Restart | 사용자 API 장애 감지 |
| AI Service | Target Down, Latency | AI 리포트 / 추천 기능 장애 감지 |
| Batch Worker | Worker Unavailable, Restart | 공공데이터 처리 흐름 감지 |
| HPA | Max Replica 도달 | capacity 부족 징후 감지 |
| ArgoCD | Application Degraded | GitOps 배포 실패 감지 |
| Kubernetes | Pod 상태, Deployment 상태, Restart Count | EKS 워크로드 상태 감지 |

---

### 🧾 10.3 PrometheusRule 구성 기준

| 항목 | 설명 |
|---|---|
| alert | 알림 이름 |
| expr | PromQL 기반 장애 조건 |
| for | 조건이 지속되어야 Alert 발생 |
| labels.severity | critical, high, medium 등급 |
| labels.service | backend-api, ai-service, batch-job 등 대상 서비스 |
| labels.environment | dev 또는 prod |
| labels.owner | App, Infra, Backend, AI, Data 등 담당 영역 |
| annotations.summary | Slack 메시지 요약 |
| annotations.description | 장애 상세 설명 |
| annotations.runbook_url | 대응 문서 또는 Runbook 경로 |

---

## 📣 11. Alertmanager 구현

Alertmanager는 Prometheus에서 발생한 Alert를 받아 Slack으로 라우팅한다.

MoMent는 Dev / Prod 환경별 Alertmanager 설정을 분리하여 관리한다.

### 📁 11.1 구현 파일

| 환경 | 파일 |
|---|---|
| Dev | monitoring/alerting/dev/alertmanager-config.yaml |
| Prod | monitoring/alerting/prod/alertmanager-config.yaml |

---

### 🧭 11.2 Alertmanager 역할

| 역할 | 설명 |
|---|---|
| Alert 수신 | PrometheusRule에서 발생한 Alert 수신 |
| Grouping | 같은 서비스 또는 같은 장애 조건을 그룹화 |
| Routing | severity, environment, service 기준으로 알림 라우팅 |
| Slack Formatting | Slack 메시지 제목과 필드 구성 |
| Resolved 처리 | 장애 복구 시 resolved 메시지 전송 |
| Noise 감소 | 반복 알림을 줄이고 중요한 알림을 구분 |

---

### 🧾 11.3 Slack 메시지 표준 필드

Slack 알림은 단순 텍스트가 아니라 장애 대응에 필요한 정보를 포함하도록 구성한다.

| 필드 | 설명 |
|---|---|
| 알람명 | 어떤 알람이 발생했는지 표시 |
| 설명 | 알람의 의미를 요약 |
| 심각도 | Critical, High, Medium |
| 사유 | 왜 운영자가 확인해야 하는지 표시 |
| 담당자 | App, Infra, Backend, AI, Data, Search 등 |
| 지표 | 알람을 발생시킨 Metric |
| 환경 | dev 또는 prod |
| 상태 | firing 또는 resolved |
| Runbook | 대응 문서 경로 |

---

## ☁️ 12. CloudWatch Alarm 구현

CloudWatch Alarm은 Kubernetes 내부가 아닌 AWS Managed Resource 상태를 감지한다.

### 📌 12.1 주요 감지 영역

| 구분 | 감지 대상 | 설명 |
|---|---|---|
| ALB | HealthyHostCount, HTTPCode_ELB_5XX, TargetResponseTime | 외부 진입 계층 상태 감지 |
| RDS | CPUUtilization, DatabaseConnections, FreeStorageSpace, Failover Event | DB 성능과 가용성 감지 |
| Redis | DatabaseMemoryUsagePercentage, Evictions, Failover Event | Cache / Lock 계층 상태 감지 |
| OpenSearch | ClusterStatus.red, ClusterStatus.yellow | 검색 계층 상태 감지 |
| Lambda | Errors, Duration, Throttles | 공공데이터 수집 Lambda 상태 감지 |
| SQS | ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage, DLQ | 배치 처리 적체와 실패 감지 |

---

### 🧭 12.2 CloudWatch Alarm을 Prometheus와 분리한 이유

| 이유 | 설명 |
|---|---|
| AWS 리소스 직접 감지 | RDS, Redis, ALB, SQS, Lambda는 CloudWatch Metric이 기준 Metric |
| EKS 장애와 독립적 | EKS 내부 문제가 있어도 AWS Alarm은 별도 동작 |
| SNS 연계 | Alarm Event를 SNS로 전달하기 쉬움 |
| Lambda 가공 | Slack 메시지 포맷을 표준화하기 쉬움 |
| 장애 주입 검증 | AWS Managed Resource 장애 시나리오와 연결 가능 |

---

## 📬 13. SNS / Lambda Slack Notifier 구현

AWS Managed Resource Alert는 CloudWatch Alarm에서 바로 Slack으로 가는 것이 아니라 SNS와 Lambda를 거친다.

### 🗺️ 13.1 AWS 알림 전달 흐름

| 순서 | 구성 | 설명 |
|---|---|---|
| 1 | CloudWatch Alarm | AWS Metric 기준 Alarm 발생 |
| 2 | SNS Topic | Alarm Event 수신 |
| 3 | Lambda Slack Notifier | Event를 Slack 메시지로 변환 |
| 4 | Slack Webhook | 운영 채널로 메시지 전송 |

---

### 🧩 13.2 Lambda Slack Notifier 역할

| 역할 | 설명 |
|---|---|
| SNS Event 파싱 | CloudWatch Alarm 메시지를 읽음 |
| Alarm 상태 구분 | ALARM, OK 상태를 구분 |
| Slack 메시지 생성 | 알람명, 설명, 심각도, 사유, 담당자, 지표를 포함 |
| Webhook 호출 | Slack Incoming Webhook으로 메시지 전송 |
| 메시지 표준화 | CloudWatch Alarm 메시지를 운영자가 읽기 좋은 형태로 변환 |

---

### 📁 13.3 구현 파일

| 구성 | 파일 |
|---|---|
| Slack Notifier Lambda | terraform/modules/alerting-slack-notifier/lambda/slack_notifier.py |
| Slack Notifier Terraform Module | terraform/modules/alerting-slack-notifier |

---

## 🔐 14. Slack Webhook Secret 관리

Slack Webhook URL은 민감 정보이므로 Git에 원문을 저장하지 않는다.

MoMent는 Slack Webhook을 AWS Secrets Manager에 저장하고, 필요한 컴포넌트에서 Secret을 참조하도록 구성한다.

### 📦 14.1 Secret 경로

| 환경 | Secret 경로 | 설명 |
|---|---|---|
| Dev | moment/dev/monitoring/slack-alert-webhook | Dev Alert Slack Webhook |
| Prod | moment/prod/monitoring/slack-alert-webhook | Prod Alert Slack Webhook |

---

### ✅ 14.2 Secret 관리 기준

| 기준 | 설명 |
|---|---|
| Git 원문 저장 금지 | Slack Webhook URL을 Git에 직접 저장하지 않음 |
| 환경별 분리 | Dev와 Prod Webhook Secret을 분리 |
| External Secrets 연계 | Kubernetes Alertmanager에서 사용할 Secret 전달 가능 |
| Lambda 연계 | Slack Notifier Lambda가 Webhook Secret을 참조 가능 |
| 회전 가능성 | Webhook 교체 시 Secret 값만 갱신하고 코드 변경 최소화 |

---

## 🚀 15. GitOps 구현 구성

Kubernetes Alert 계층은 GitOps로 관리한다.

PrometheusRule과 Alertmanager 설정은 환경별 디렉터리로 분리되어 있으며, ArgoCD가 이를 EKS 클러스터에 동기화한다.

### 📦 15.1 주요 GitOps 구성

| 구성 | 역할 |
|---|---|
| monitoring-dev | Dev kube-prometheus-stack 및 Alertmanager 구성 |
| monitoring-prod | Prod kube-prometheus-stack 및 Alertmanager 구성 |
| monitoring-dashboards-dev | Dev Grafana Dashboard 구성 |
| monitoring-dashboards-prod | Prod Grafana Dashboard 구성 |
| secret-delivery-dev | Dev Slack Webhook Secret 전달 |
| secret-delivery-prod | Prod Slack Webhook Secret 전달 |

---

### 🧭 15.2 GitOps 흐름

| 순서 | 구성 | 설명 |
|---|---|---|
| 1 | Terraform Apply | AWS Alarm, SNS, Lambda, Secret, IAM 구성 |
| 2 | Secret Delivery Sync | Slack Webhook Secret을 Kubernetes로 전달 |
| 3 | Monitoring App Sync | Prometheus, Alertmanager, PrometheusRule 반영 |
| 4 | PrometheusRule Loaded | Alert Rule 평가 시작 |
| 5 | Alertmanager Config Loaded | Slack 라우팅 설정 반영 |
| 6 | Alert 발생 | Prometheus 또는 CloudWatch Alarm이 장애 감지 |
| 7 | Slack 알림 수신 | 운영 채널에서 알림 확인 |
| 8 | Grafana / Runbook 확인 | 알람명과 지표 기준으로 대응 |

---

## 🏗️ 16. Terraform 구현 구성

AWS Alert 계층은 Terraform으로 관리한다.

### 📁 16.1 주요 Terraform 구성

| 모듈 / 경로 | 역할 |
|---|---|
| terraform/modules/alerting-slack-notifier | CloudWatch Alarm을 Slack으로 전달하는 Lambda 구성 |
| terraform/modules/external-secrets-irsa | Slack Webhook Secret 전달을 위한 External Secrets 권한 구성 |
| terraform/environments/dev | Dev 알림 리소스 구성 |
| terraform/environments/prod | Prod 알림 리소스 구성 |

---

### ⚙️ 16.2 Terraform 담당 영역

| 영역 | Terraform 담당 |
|---|---|
| CloudWatch Alarm | AWS Managed Resource Metric 기반 Alarm 생성 |
| SNS Topic | Alarm Event 전달 대상 구성 |
| Lambda Function | Slack 메시지 변환 및 Webhook 호출 |
| IAM Role / Policy | Lambda 실행 권한 및 Secret 조회 권한 구성 |
| Secrets Manager | Slack Webhook Secret 경로 관리 |
| 환경별 변수 | Dev / Prod Alarm 활성화 여부와 임계치 관리 |

---

## 🧪 17. Dev / Prod 알림 분리

Dev와 Prod는 같은 구조를 공유하지만, 알림 목적과 대응 기준이 다르다.

### 📌 17.1 환경별 알림 목적

| 항목 | Dev | Prod |
|---|---|---|
| 목적 | 개발 / 검증 중 장애 탐지 | 운영 기준 장애 탐지 |
| 알림 민감도 | 테스트와 검증 중심 | 사용자 영향 중심 |
| Slack Secret | moment/dev/monitoring/slack-alert-webhook | moment/prod/monitoring/slack-alert-webhook |
| PrometheusRule | monitoring/alerting/dev/prometheus-rules.yaml | monitoring/alerting/prod/prometheus-rules.yaml |
| Alertmanager | monitoring/alerting/dev/alertmanager-config.yaml | monitoring/alerting/prod/alertmanager-config.yaml |
| 대응 기준 | 원인 확인과 설정 검증 | 즉시 장애 대응과 복구 검증 |

---

### 🚨 17.2 Prod 알림 기준

Prod 알림은 사용자 영향 가능성을 우선으로 판단한다.

| 구분 | Prod 기준 |
|---|---|
| Backend API Down | Critical |
| ALB Target Unhealthy | Critical |
| RDS Failover | Critical |
| Redis Failover | Critical |
| OpenSearch Red | Critical |
| SQS DLQ Message | Critical |
| Error Rate 급증 | High |
| Pod Restart 반복 | Medium |
| Queue 적체 | Medium |

---

## 🧾 18. Runbook 연계

MoMent는 Alert가 발생했을 때 단순 알림에서 끝나지 않고, 대응 문서와 연결될 수 있도록 Runbook을 함께 관리한다.

### 📁 18.1 주요 Runbook 예시

| Runbook | 설명 |
|---|---|
| docs/runbooks/backend-api-target-down.md | Backend API Target Down 대응 |
| docs/runbooks/ai-service-target-down.md | AI Service Target Down 대응 |
| docs/runbooks/search-failure-spike.md | Search Failure Spike 대응 |
| docs/runbooks/rds-alert.md | RDS 관련 Alarm 대응 |
| docs/runbooks/redis-alert.md | Redis 관련 Alarm 대응 |
| docs/runbooks/alb-alert.md | ALB 관련 Alarm 대응 |

---

### ✅ 18.2 Runbook을 함께 둔 이유

| 이유 | 설명 |
|---|---|
| 대응 속도 향상 | 알림 발생 후 바로 확인할 절차 제공 |
| 대응 품질 표준화 | 담당자마다 다른 방식으로 대응하는 문제 감소 |
| 장애 회고 가능 | 어떤 알림에서 어떤 대응을 했는지 추적 가능 |
| 팀 협업 개선 | Slack 알림과 문서 기준으로 상황 공유 가능 |
| 발표 / 검증 근거 확보 | 장애 주입과 복구 검증 결과를 문서화하기 쉬움 |

---

## 🔍 19. 구현 검증 기준

Alert / Slack 알림은 리소스가 생성된 것만으로 완료되지 않는다.

실제로 장애 조건이 발생했을 때 Slack으로 의미 있는 메시지가 도착해야 완료로 본다.

---

### ✅ 19.1 EKS / Application 알림 검증

| 검증 항목 | 확인 기준 |
|---|---|
| PrometheusRule 존재 | Dev / Prod PrometheusRule 리소스 확인 |
| Prometheus Rule Loaded | Prometheus UI 또는 API에서 Rule 로딩 확인 |
| Alertmanager Config 적용 | Alertmanager 설정 반영 확인 |
| Slack Webhook Secret 존재 | monitoring Namespace Secret 확인 |
| Test Alert 발생 | 의도한 조건에서 Alert firing 확인 |
| Slack 메시지 수신 | Slack 채널에서 알림 메시지 확인 |
| Resolved 메시지 확인 | 장애 복구 후 resolved 메시지 확인 |

---

### ✅ 19.2 AWS Managed Resource 알림 검증

| 검증 항목 | 확인 기준 |
|---|---|
| CloudWatch Alarm 존재 | 대상 리소스별 Alarm 확인 |
| SNS Topic 연결 | Alarm Action에 SNS Topic 연결 확인 |
| Lambda Subscription | SNS Topic에 Slack Notifier Lambda 연결 확인 |
| Lambda 실행 권한 | SNS가 Lambda를 호출할 수 있는 권한 확인 |
| Slack Webhook Secret | Lambda가 Webhook Secret을 참조 가능 |
| Test Alarm 발생 | Alarm 상태를 변경하거나 장애 주입으로 검증 |
| Slack 메시지 수신 | Alarm 내용이 Slack에 구조화되어 표시 |

---

### ✅ 19.3 운영 검증

| 검증 항목 | 확인 기준 |
|---|---|
| Dev / Prod 분리 | Dev Alert가 Prod Webhook으로 가지 않음 |
| Severity 표시 | Critical, High, Medium 등급 표시 |
| Service 표시 | 장애 대상 서비스명 표시 |
| Environment 표시 | dev 또는 prod 환경 표시 |
| Owner 표시 | 담당 영역 표시 |
| Metric 표시 | 알람 판단 기준 지표 표시 |
| Runbook 연결 | 대응 문서 확인 가능 |
| Secret 원문 미노출 | Slack Webhook URL이 Git이나 로그에 노출되지 않음 |
| 메시지 가독성 | 담당자가 장애 위치와 원인을 빠르게 이해 가능 |

---

## 🧯 20. 장애 상황별 확인 포인트

| 증상 | 우선 확인 대상 | 원인 후보 |
|---|---|---|
| Slack 알림이 오지 않음 | Alertmanager Config, Slack Webhook Secret | Webhook Secret 누락, 라우팅 설정 오류 |
| PrometheusRule이 동작하지 않음 | PrometheusRule 리소스, Prometheus Rule UI | Rule 문법 오류, Label 불일치 |
| Alert는 firing인데 Slack이 안 옴 | Alertmanager Route, Receiver | severity match 오류, receiver 설정 오류 |
| CloudWatch Alarm은 울리는데 Slack이 안 옴 | SNS, Lambda, Secret | Lambda Subscription 누락, Webhook Secret 오류 |
| Lambda 에러 발생 | Lambda CloudWatch Logs | SNS Message 파싱 오류, Slack 호출 실패 |
| Prod 알림이 Dev로 감 | Webhook Secret, Alertmanager receiver | 환경별 Secret 또는 receiver 혼동 |
| 너무 많은 알림 발생 | group_by, group_wait, repeat_interval | Grouping 또는 반복 알림 설정 미흡 |
| Resolved 알림이 안 옴 | Alertmanager 설정 | send_resolved 설정 누락 가능 |
| Slack 메시지 정보 부족 | annotations, Lambda message formatter | summary, description, owner, metric, runbook 필드 부족 |

---

## 🛡️ 21. 보안 구현 기준

Alert / Slack 알림 구조는 외부 Webhook을 사용하므로 Secret 관리와 권한 분리가 중요하다.

| 기준 | 구현 내용 |
|---|---|
| Webhook 원문 Git 저장 금지 | Slack Webhook URL을 Git에 직접 저장하지 않음 |
| Secrets Manager 사용 | Webhook URL을 AWS Secrets Manager에 저장 |
| External Secrets 사용 | Kubernetes Alertmanager는 Secret Delivery를 통해 Webhook 참조 |
| Lambda 권한 최소화 | Slack Notifier Lambda는 필요한 Secret 조회와 로그 권한만 사용 |
| 환경별 Secret 분리 | Dev / Prod Webhook Secret 경로 분리 |
| 알림 채널 분리 가능 | 환경별 또는 severity별 Slack Receiver 확장 가능 |
| 민감정보 메시지 제외 | Slack 메시지에는 Secret 원문이나 인증정보를 포함하지 않음 |


---

<div align="center">

[◀ 🌐 ALB Ingress / Domain 연동 구현](./ALB-Ingress-Domain-연동-구현) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🚨 Alert / Slack 알림 구현 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🧪 장애 주입 / 복구 검증 ▶

</div>