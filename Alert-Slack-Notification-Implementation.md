# 🚨 Alert / Slack 알림 구현

> 🚨 MoMent 장애 감지 및 Slack 알림 구현 문서  
> 📊 기준: PrometheusRule + Alertmanager + CloudWatch Alarm + SNS + Lambda + Slack  
> ☸️ 대상: Dev / Prod EKS 및 AWS Managed Service  
> ✅ 목적: 서비스 장애, 성능 저하, AWS 리소스 이상 상태를 감지하고 Slack으로 운영 알림 전송

---

## 🧭 0. 구현 요약

MoMent는 EKS 애플리케이션 상태와 AWS Managed Service 상태를 함께 감지하기 위해 알림 구조를 두 계층으로 나누어 구현하였다.

| 알림 계층 | 주요 구성 | 감지 대상 |
|---|---|---|
| Kubernetes / Application Alert | PrometheusRule, Alertmanager, Slack Webhook | Pod, Deployment, Service, Application Metric |
| AWS Managed Service Alert | CloudWatch Alarm, SNS, Lambda Slack Notifier | RDS, Redis, ALB, AWS 리소스 상태 |

최종 알림 흐름은 다음과 같다.

| 단계 | Kubernetes Alert 흐름 |
|---|---|
| 1 | Prometheus가 EKS / Application Metric 수집 |
| 2 | PrometheusRule이 장애 조건 평가 |
| 3 | Alertmanager가 알림 수신 |
| 4 | Alertmanager가 severity, service, environment 기준으로 메시지 정리 |
| 5 | Slack Webhook을 통해 운영 채널로 알림 전송 |

| 단계 | AWS Managed Service Alert 흐름 |
|---|---|
| 1 | CloudWatch가 AWS 리소스 Metric 수집 |
| 2 | CloudWatch Alarm이 임계치 초과 감지 |
| 3 | SNS Topic으로 Alarm Event 전달 |
| 4 | Slack Notifier Lambda가 SNS Event를 Slack 메시지로 변환 |
| 5 | Slack Webhook을 통해 운영 채널로 알림 전송 |

---

## 🎯 1. 구현 목적

Alert / Slack 알림 구현의 목적은 단순히 Slack 메시지를 보내는 것이 아니다.

MoMent 운영 환경에서 장애가 발생했을 때, 어떤 서비스에서 어떤 심각도의 문제가 발생했는지 빠르게 파악하고, Runbook 기준으로 대응할 수 있는 구조를 만드는 것이 목적이다.

### ✅ 1.1 해결하려는 문제

| 문제 | 기존 방식의 한계 | 구현 방향 |
|---|---|---|
| 장애 인지 지연 | 콘솔이나 대시보드를 직접 봐야 장애 확인 가능 | Slack 알림으로 즉시 인지 |
| 알림 기준 불명확 | 어떤 장애가 중요한지 구분 어려움 | Critical / High / Medium 등급 분리 |
| Kubernetes와 AWS 알림 분리 부족 | Pod 장애와 RDS, ALB 장애를 한 흐름에서 보기 어려움 | Prometheus Alert와 CloudWatch Alarm 병행 |
| Slack 메시지 가독성 부족 | 단순 텍스트 알림은 원인 파악이 어려움 | 환경, 서비스, 심각도, 사유, Runbook 기준 포함 |
| Secret 관리 위험 | Slack Webhook 원문 노출 가능 | Secrets Manager + External Secrets 기반 관리 |
| Dev / Prod 혼동 | 운영 알림과 개발 알림이 섞일 수 있음 | Dev / Prod Alert Rule과 Webhook Secret 분리 |

---

## 🧭 2. 구현 방식 선택 배경

MoMent는 EKS 위에서 Backend API, AI Service, Batch Job을 실행하고, RDS, Redis, OpenSearch, ALB 같은 AWS Managed Service를 함께 사용한다.

따라서 알림 구조도 하나의 도구만으로 처리하기보다, 감지 대상에 맞게 계층을 나누는 방식이 필요했다.

최종적으로 다음 조합을 선택하였다.

| 영역 | 선택한 방식 |
|---|---|
| EKS / Pod / Application Metric | PrometheusRule |
| Kubernetes Alert Routing | Alertmanager |
| AWS Managed Service Metric | CloudWatch Alarm |
| AWS Alarm Fanout | SNS |
| Slack 메시지 변환 | Lambda Slack Notifier |
| Slack Webhook Secret | AWS Secrets Manager + External Secrets |

---

## ⚖️ 3. 알림 방식 비교

MoMent는 여러 알림 방식을 비교한 뒤, Kubernetes 영역은 PrometheusRule + Alertmanager, AWS 영역은 CloudWatch Alarm + SNS + Lambda 방식으로 분리하였다.

### 🔍 3.1 후보 방식 비교

| 방식 | 설명 | 장점 | 한계 | MoMent 적용 판단 |
|---|---|---|---|---|
| Grafana Alert 단독 | Grafana Dashboard에서 알림 조건 설정 | UI 기반 설정이 쉬움 | GitOps 재현성 낮음, Alert Rule 코드 관리 어려움 | 단독 방식으로는 채택하지 않음 |
| PrometheusRule + Alertmanager | PrometheusRule로 조건 정의, Alertmanager로 라우팅 | Kubernetes Metric과 GitOps에 적합 | AWS Managed Service 전체 감지는 CloudWatch보다 약함 | Kubernetes / Application Alert에 채택 |
| CloudWatch Alarm 단독 | AWS Metric 기준 알림 | AWS Managed Service 감지에 적합 | Kubernetes Pod / Application 상세 Metric 감지는 제한적 | AWS 리소스 Alert에 채택 |
| SNS Email | SNS Topic에서 Email로 알림 | 구성 단순 | 실시간 협업과 메시지 구조화에 약함 | 채택하지 않음 |
| Slack Webhook 직접 호출 | 각 시스템이 Slack Webhook 호출 | 단순함 | 메시지 포맷 표준화와 Secret 관리가 어려움 | 직접 분산 호출은 채택하지 않음 |
| CloudWatch Alarm + SNS + Lambda + Slack | CloudWatch Alarm을 Lambda가 Slack 메시지로 변환 | AWS 알림 표준화 가능, Slack 메시지 구조화 가능 | Lambda 구현과 Webhook Secret 관리 필요 | AWS 알림 계층에 채택 |

---

### ✅ 3.2 PrometheusRule + Alertmanager를 선택한 이유

PrometheusRule은 Kubernetes와 Application Metric 기반 장애 감지에 적합하다.

MoMent는 kube-prometheus-stack을 기반으로 EKS 상태와 애플리케이션 메트릭을 수집하고, PrometheusRule을 통해 알림 조건을 코드로 관리한다.

| 선택 기준 | 적용 이유 |
|---|---|
| Kubernetes Metric 감지 | Pod Ready, Deployment Replica, Restart Count 등 감지 가능 |
| Application Metric 감지 | Backend, AI Service의 Prometheus Metric 기반 알림 가능 |
| GitOps 관리 | prometheus-rules.yaml을 Git으로 관리 가능 |
| 환경 분리 | Dev / Prod alert rule 파일을 분리 가능 |
| Runbook 연계 | alert annotation에 원인, 영향, 대응 문서 연결 가능 |
| Alertmanager 연동 | severity, service, environment 기준으로 Slack 메시지 라우팅 가능 |

---

### ✅ 3.3 CloudWatch Alarm을 함께 사용한 이유

Prometheus는 Kubernetes 내부 상태 감지에 강하지만, AWS Managed Service 장애 감지는 CloudWatch가 더 직접적이다.

MoMent는 RDS, Redis, ALB 등 AWS 리소스의 상태를 CloudWatch Alarm으로 감지하도록 구성하였다.

| 선택 기준 | 적용 이유 |
|---|---|
| AWS Managed Service 감지 | RDS, Redis, ALB 등 AWS Metric을 직접 감시 |
| AWS 네이티브 통합 | Alarm 상태 변화, SNS, Lambda와 자연스럽게 연계 |
| EKS 외부 장애 감지 | Kubernetes 내부 Metric만으로 보기 어려운 AWS 계층 감지 |
| 운영 분리 | Application 장애와 AWS 인프라 장애를 함께 확인 가능 |
| 장애 주입 검증 | RDS, Redis, ALB 장애 시나리오 검증에 사용 가능 |

---

### ✅ 3.4 Slack 알림을 선택한 이유

Slack은 팀 단위 운영 알림을 빠르게 공유하기 적합하다.

MoMent는 장애 발생 시 담당자가 콘솔에 직접 들어가기 전에 Slack에서 환경, 서비스, 심각도, 장애 사유를 먼저 확인할 수 있도록 구성하였다.

| 선택 기준 | 적용 이유 |
|---|---|
| 실시간 공유 | 팀원이 같은 채널에서 장애를 즉시 확인 가능 |
| 장애 이력 확인 | 알림 메시지가 채널에 남아 추후 회고 가능 |
| Runbook 연결 | 대응 문서 링크 또는 대응 기준을 함께 전달 가능 |
| 메시지 표준화 | severity, service, environment 기준으로 구조화 가능 |
| 운영 가시성 | Dev / Prod 알림을 구분해서 확인 가능 |

---

## 🧱 4. 전체 구현 구조

MoMent의 Alert / Slack 알림 구현은 Kubernetes Alert 계층과 AWS Alert 계층으로 나뉜다.

### 🗺️ 4.1 Kubernetes Alert 흐름

| 순서 | 흐름 | 설명 |
|---|---|---|
| 1 | Pod / Service / Application Metric 발생 | EKS와 애플리케이션에서 Metric 생성 |
| 2 | Prometheus Metric Scrape | Prometheus가 Metric 수집 |
| 3 | PrometheusRule 조건 평가 | 장애 조건을 지속 시간과 임계치 기준으로 평가 |
| 4 | Alertmanager로 Alert 전달 | firing 또는 resolved 상태 전달 |
| 5 | Alertmanager Route 적용 | severity, service, environment 기준 라우팅 |
| 6 | Slack Webhook 호출 | Slack 운영 채널로 메시지 전송 |
| 7 | Runbook 기반 대응 | 알림에 포함된 서비스와 증상 기준으로 대응 |

---

### 🗺️ 4.2 AWS Alert 흐름

| 순서 | 흐름 | 설명 |
|---|---|---|
| 1 | AWS Managed Service Metric 발생 | RDS, Redis, ALB 등에서 CloudWatch Metric 생성 |
| 2 | CloudWatch Alarm 조건 평가 | 임계치와 평가 기간 기준으로 Alarm 상태 변경 |
| 3 | SNS Topic으로 Event 전달 | Alarm Event를 SNS로 발행 |
| 4 | Lambda Slack Notifier 실행 | SNS Event를 Slack 메시지 형식으로 변환 |
| 5 | Slack Webhook 호출 | Slack 운영 채널로 알림 전송 |
| 6 | AWS Console / Runbook 확인 | 알림 기준으로 리소스 상태와 대응 절차 확인 |

---

## 📊 5. 알림 등급 체계

MoMent는 알림을 severity 기준으로 분리하였다.

알림 등급은 장애 영향도와 대응 우선순위를 기준으로 나눈다.

| 등급 | 의미 | 예시 |
|---|---|---|
| Critical | 즉시 서비스 장애 또는 고객 영향 가능성이 높은 상태 | Backend Down, ALB Target 0개, RDS 장애 |
| High | 장애로 번질 가능성이 높은 상태 | Error Rate 급증, Pod Restart 반복, RDS Connection 고갈 |
| Medium | 성능 저하 또는 선제 대응이 필요한 상태 | CPU 80% 지속, Memory 사용량 증가, Queue 적체 |
| Info | 상태 변화나 복구 알림 | Alert Resolved, 배포 후 정상화 |

---

### 🚨 5.1 Critical 기준

Critical은 실제 사용자 요청 실패 또는 핵심 서비스 중단 가능성이 높은 알림이다.

| 항목 | 설명 |
|---|---|
| 대응 우선순위 | 최우선 |
| 대응 방식 | 즉시 확인 및 장애 대응 |
| 주요 대상 | Backend API, ALB, RDS, Redis, 주요 Pod Down |
| Slack 메시지 목적 | 장애 위치와 Runbook을 즉시 확인할 수 있게 함 |

---

### ⚠️ 5.2 High 기준

High는 아직 전체 장애는 아니지만, 장애로 확대될 가능성이 높은 상태이다.

| 항목 | 설명 |
|---|---|
| 대응 우선순위 | 높음 |
| 대응 방식 | 원인 확인 및 선제 조치 |
| 주요 대상 | Error Rate Spike, Pod Restart 반복, Connection 증가 |
| Slack 메시지 목적 | 장애 전조를 빠르게 확인하고 대응하게 함 |

---

### 🟡 5.3 Medium 기준

Medium은 성능 저하 또는 리소스 사용량 증가처럼 선제 대응이 필요한 상태이다.

| 항목 | 설명 |
|---|---|
| 대응 우선순위 | 중간 |
| 대응 방식 | 추이 확인 및 필요 시 조치 |
| 주요 대상 | CPU, Memory, Queue, Latency 증가 |
| Slack 메시지 목적 | 운영자가 리소스 추이를 확인하게 함 |

---

## 🧩 6. PrometheusRule 구현

PrometheusRule은 Kubernetes와 Application Metric 기반 Alert 조건을 정의한다.

MoMent는 Dev / Prod 환경별로 PrometheusRule 파일을 분리하여 관리한다.

### 📁 6.1 구현 파일

| 환경 | 파일 |
|---|---|
| Dev | monitoring/alerting/dev/prometheus-rules.yaml |
| Prod | monitoring/alerting/prod/prometheus-rules.yaml |

---

### 📌 6.2 주요 감지 대상

| 구분 | 감지 대상 | 설명 |
|---|---|---|
| Backend API | Pod Down, Target Down, Error Rate 증가 | 사용자 API 장애 감지 |
| AI Service | Target Down, 응답 실패 증가 | AI 검색 / 추천 계층 장애 감지 |
| Batch Job | Worker 상태, Queue 처리 지연 | 공공데이터 처리 흐름 감지 |
| Kubernetes | Pod Restart, Deployment Replica 부족 | EKS 워크로드 상태 감지 |
| Search | 검색 실패율 증가 | 검색 기능 장애 또는 품질 저하 감지 |
| Application Metric | 서비스별 비즈니스 / 요청 Metric | Backend, AI에서 노출하는 Prometheus Metric 기반 감지 |

---

### 🧾 6.3 PrometheusRule 구성 기준

| 항목 | 설명 |
|---|---|
| alert | 알림 이름 |
| expr | PromQL 기반 장애 조건 |
| for | 조건이 지속되어야 Alert 발생 |
| labels.severity | critical, high, medium 등급 |
| labels.service | backend-api, ai-service, batch-job 등 대상 서비스 |
| labels.environment | dev 또는 prod |
| annotations.summary | Slack 메시지 요약 |
| annotations.description | 장애 상세 설명 |
| annotations.runbook_url | 대응 문서 또는 Runbook 경로 |

---

## 📣 7. Alertmanager 구현

Alertmanager는 Prometheus에서 발생한 Alert를 받아 Slack으로 라우팅한다.

MoMent는 Dev / Prod 환경별 Alertmanager 설정을 분리하여 관리한다.

### 📁 7.1 구현 파일

| 환경 | 파일 |
|---|---|
| Dev | monitoring/alerting/dev/alertmanager-config.yaml |
| Prod | monitoring/alerting/prod/alertmanager-config.yaml |

---

### 🧭 7.2 Alertmanager 역할

| 역할 | 설명 |
|---|---|
| Alert 수신 | PrometheusRule에서 발생한 Alert 수신 |
| Grouping | 같은 서비스 또는 같은 장애 조건을 그룹화 |
| Routing | severity, environment, service 기준으로 알림 라우팅 |
| Slack Formatting | Slack 메시지 제목과 필드 구성 |
| Resolved 처리 | 장애 복구 시 resolved 메시지 전송 |
| Noise 감소 | 반복 알림을 줄이고 중요한 알림을 구분 |

---

### 🧾 7.3 Slack 메시지 표준 필드

Slack 알림은 단순 텍스트가 아니라 장애 대응에 필요한 정보를 포함하도록 구성하였다.

| 필드 | 설명 |
|---|---|
| Alert | 알림 이름 |
| Severity | critical, high, medium |
| Environment | dev 또는 prod |
| Service | backend-api, ai-service, batch-job, infrastructure 등 |
| Summary | 장애 요약 |
| Description | 장애 상세 설명 |
| Runbook | 대응 문서 경로 |
| StartsAt | 알림 발생 시각 |
| Status | firing 또는 resolved |

---

## ☁️ 8. CloudWatch Alarm 구현

CloudWatch Alarm은 Kubernetes 내부가 아닌 AWS Managed Service 상태를 감지한다.

### 📌 8.1 주요 감지 영역

| 구분 | 감지 대상 | 설명 |
|---|---|---|
| ALB | HealthyHostCount, HTTPCode_ELB_5XX, TargetResponseTime | 외부 진입 계층 상태 감지 |
| RDS | CPUUtilization, DatabaseConnections, FreeStorageSpace | DB 성능과 연결 상태 감지 |
| Redis | CPUUtilization, CurrConnections, Evictions | 캐시 계층 상태 감지 |
| SQS | ApproximateNumberOfMessagesVisible, AgeOfOldestMessage | 배치 처리 적체 감지 |
| Lambda | Errors, Duration, Throttles | 공공데이터 수집 Lambda 상태 감지 |

---

### 🧭 8.2 CloudWatch Alarm을 Prometheus와 분리한 이유

| 이유 | 설명 |
|---|---|
| AWS 리소스 직접 감지 | RDS, Redis, ALB는 CloudWatch Metric이 기준 Metric |
| EKS 장애와 독립적 | EKS 내부 문제가 있어도 AWS Alarm은 별도 동작 |
| SNS 연계 | Alarm Event를 SNS로 전달하기 쉬움 |
| Lambda 가공 | Slack 메시지 포맷을 표준화하기 쉬움 |
| 장애 주입 검증 | AWS Managed Service 장애 시나리오와 연결 가능 |

---

## 📬 9. SNS / Lambda Slack Notifier 구현

AWS Managed Service Alert는 CloudWatch Alarm에서 바로 Slack으로 가는 것이 아니라 SNS와 Lambda를 거친다.

### 🗺️ 9.1 AWS 알림 전달 흐름

| 순서 | 구성 | 설명 |
|---|---|---|
| 1 | CloudWatch Alarm | AWS Metric 기준 Alarm 발생 |
| 2 | SNS Topic | Alarm Event 수신 |
| 3 | Lambda Slack Notifier | Event를 Slack 메시지로 변환 |
| 4 | Slack Webhook | 운영 채널로 메시지 전송 |

---

### 🧩 9.2 Lambda Slack Notifier 역할

| 역할 | 설명 |
|---|---|
| SNS Event 파싱 | CloudWatch Alarm 메시지를 읽음 |
| Alarm 상태 구분 | ALARM, OK 상태를 구분 |
| Slack 메시지 생성 | Alarm Name, State, Reason, Time 등 포함 |
| Webhook 호출 | Slack Incoming Webhook으로 메시지 전송 |
| 메시지 표준화 | CloudWatch Alarm 메시지를 운영자가 읽기 좋은 형태로 변환 |

---

### 📁 9.3 구현 파일

| 구성 | 파일 |
|---|---|
| Slack Notifier Lambda | terraform/modules/alerting-slack-notifier/lambda/slack_notifier.py |
| Slack Notifier Terraform Module | terraform/modules/alerting-slack-notifier |

---

## 🔐 10. Slack Webhook Secret 관리

Slack Webhook URL은 민감 정보이므로 Git에 원문을 저장하지 않는다.

MoMent는 Slack Webhook을 AWS Secrets Manager에 저장하고, 필요한 컴포넌트에서 Secret을 참조하도록 구성하였다.

### 📦 10.1 Secret 경로

| 환경 | Secret 경로 | 설명 |
|---|---|---|
| Dev | moment/dev/monitoring/slack-alert-webhook | Dev Alert Slack Webhook |
| Prod | moment/prod/monitoring/slack-alert-webhook | Prod Alert Slack Webhook |

---

### ✅ 10.2 Secret 관리 기준

| 기준 | 설명 |
|---|---|
| Git 원문 저장 금지 | Slack Webhook URL을 Git에 직접 저장하지 않음 |
| 환경별 분리 | Dev와 Prod Webhook Secret을 분리 |
| External Secrets 연계 | Kubernetes Alertmanager에서 사용할 Secret 전달 가능 |
| Lambda 연계 | Slack Notifier Lambda가 Webhook Secret을 참조 가능 |
| 회전 가능성 | Webhook 교체 시 Secret 값만 갱신하고 코드 변경 최소화 |

---

## 🚀 11. GitOps 구현 구성

Kubernetes Alert 계층은 GitOps로 관리한다.

PrometheusRule과 Alertmanager 설정은 환경별 디렉터리로 분리되어 있으며, ArgoCD가 이를 EKS 클러스터에 동기화한다.

### 📦 11.1 주요 GitOps 구성

| 구성 | 역할 |
|---|---|
| monitoring-dev | Dev kube-prometheus-stack 및 Alertmanager 구성 |
| monitoring-prod | Prod kube-prometheus-stack 및 Alertmanager 구성 |
| monitoring-dashboards-dev | Dev Grafana Dashboard 구성 |
| monitoring-dashboards-prod | Prod Grafana Dashboard 구성 |
| secret-delivery-dev | Dev Slack Webhook Secret 전달 |
| secret-delivery-prod | Prod Slack Webhook Secret 전달 |

---

### 🧭 11.2 GitOps 흐름

| 순서 | 구성 | 설명 |
|---|---|---|
| 1 | Terraform Apply | AWS Alarm, SNS, Lambda, Secret, IAM 구성 |
| 2 | Secret Delivery Sync | Slack Webhook Secret을 Kubernetes로 전달 |
| 3 | Monitoring App Sync | Prometheus, Alertmanager, PrometheusRule 반영 |
| 4 | PrometheusRule Loaded | Alert Rule 평가 시작 |
| 5 | Alertmanager Config Loaded | Slack 라우팅 설정 반영 |
| 6 | Alert 발생 | Prometheus 또는 CloudWatch Alarm이 장애 감지 |
| 7 | Slack 알림 수신 | 운영 채널에서 알림 확인 |
| 8 | Runbook 기반 대응 | 알림 필드 기준으로 장애 대응 |

---

## 🏗️ 12. Terraform 구현 구성

AWS Alert 계층은 Terraform으로 관리한다.

### 📁 12.1 주요 Terraform 구성

| 모듈 / 경로 | 역할 |
|---|---|
| terraform/modules/alerting-slack-notifier | CloudWatch Alarm을 Slack으로 전달하는 Lambda 구성 |
| terraform/modules/monitoring | CloudWatch Alarm 또는 모니터링 관련 AWS 리소스 구성 |
| terraform/modules/external-secrets-irsa | Slack Webhook Secret 전달을 위한 External Secrets 권한 구성 |
| terraform/environments/dev | Dev 알림 리소스 구성 |
| terraform/environments/prod | Prod 알림 리소스 구성 |

---

### ⚙️ 12.2 Terraform 담당 영역

| 영역 | Terraform 담당 |
|---|---|
| CloudWatch Alarm | AWS Managed Service Metric 기반 Alarm 생성 |
| SNS Topic | Alarm Event 전달 대상 구성 |
| Lambda Function | Slack 메시지 변환 및 Webhook 호출 |
| IAM Role / Policy | Lambda 실행 권한 및 Secret 조회 권한 구성 |
| Secrets Manager | Slack Webhook Secret 경로 관리 |
| 환경별 변수 | Dev / Prod Alarm 활성화 여부와 임계치 관리 |

---

## 🧪 13. Dev / Prod 알림 분리

Dev와 Prod는 같은 구조를 공유하지만, 알림 목적과 대응 기준이 다르다.

### 📌 13.1 환경별 알림 목적

| 항목 | Dev | Prod |
|---|---|---|
| 목적 | 개발 / 검증 중 장애 탐지 | 운영 기준 장애 탐지 |
| 알림 민감도 | 테스트와 검증 중심 | 사용자 영향 중심 |
| Slack Secret | moment/dev/monitoring/slack-alert-webhook | moment/prod/monitoring/slack-alert-webhook |
| PrometheusRule | monitoring/alerting/dev/prometheus-rules.yaml | monitoring/alerting/prod/prometheus-rules.yaml |
| Alertmanager | monitoring/alerting/dev/alertmanager-config.yaml | monitoring/alerting/prod/alertmanager-config.yaml |
| 대응 기준 | 원인 확인과 설정 검증 | 즉시 장애 대응과 복구 검증 |

---

### 🚨 13.2 Prod 알림 기준

Prod 알림은 사용자 영향 가능성을 우선으로 판단한다.

| 구분 | Prod 기준 |
|---|---|
| Backend API Down | Critical |
| ALB Target Unhealthy | Critical |
| RDS 장애 | Critical |
| Error Rate 급증 | High |
| Pod Restart 반복 | High |
| Resource 사용량 지속 증가 | Medium |
| Queue 적체 | Medium |

---

## 🧾 14. Runbook 연계

MoMent는 Alert가 발생했을 때 단순 알림에서 끝나지 않고, 대응 문서와 연결될 수 있도록 Runbook을 함께 관리한다.

### 📁 14.1 주요 Runbook 예시

| Runbook | 설명 |
|---|---|
| docs/runbooks/backend-api-target-down.md | Backend API Target Down 대응 |
| docs/runbooks/ai-service-target-down.md | AI Service Target Down 대응 |
| docs/runbooks/search-failure-spike.md | Search Failure Spike 대응 |
| docs/runbooks/rds-alert.md | RDS 관련 Alarm 대응 |
| docs/runbooks/redis-alert.md | Redis 관련 Alarm 대응 |
| docs/runbooks/alb-alert.md | ALB 관련 Alarm 대응 |

---

### ✅ 14.2 Runbook을 함께 둔 이유

| 이유 | 설명 |
|---|---|
| 대응 속도 향상 | 알림 발생 후 바로 확인할 절차 제공 |
| 대응 품질 표준화 | 담당자마다 다른 방식으로 대응하는 문제 감소 |
| 장애 회고 가능 | 어떤 알림에서 어떤 대응을 했는지 추적 가능 |
| 팀 협업 개선 | Slack 알림과 문서 기준으로 상황 공유 가능 |
| 발표 / 검증 근거 확보 | 장애 주입과 복구 검증 결과를 문서화하기 쉬움 |

---

## 🔍 15. 구현 검증 기준

Alert / Slack 알림은 리소스가 생성된 것만으로 완료되지 않는다.

실제로 장애 조건이 발생했을 때 Slack으로 의미 있는 메시지가 도착해야 완료로 본다.

### ✅ 15.1 Kubernetes Alert 검증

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

### ✅ 15.2 AWS Alert 검증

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

### ✅ 15.3 운영 검증

| 검증 항목 | 확인 기준 |
|---|---|
| Dev / Prod 분리 | Dev Alert가 Prod Webhook으로 가지 않음 |
| Severity 표시 | critical, high, medium 등급 표시 |
| Service 표시 | 장애 대상 서비스명 표시 |
| Environment 표시 | dev 또는 prod 환경 표시 |
| Runbook 연결 | 대응 문서 확인 가능 |
| Secret 원문 미노출 | Slack Webhook URL이 Git이나 로그에 노출되지 않음 |
| 메시지 가독성 | 담당자가 장애 위치와 원인을 빠르게 이해 가능 |

---

## 🧯 16. 장애 상황별 확인 포인트

| 증상 | 우선 확인 대상 | 원인 후보 |
|---|---|---|
| Slack 알림이 오지 않음 | Alertmanager Config, Slack Webhook Secret | Webhook Secret 누락, 라우팅 설정 오류 |
| PrometheusRule이 동작하지 않음 | PrometheusRule 리소스, Prometheus Rule UI | Rule 문법 오류, Label 불일치 |
| Alert는 firing인데 Slack이 안 옴 | Alertmanager Route, Receiver | severity match 오류, receiver 설정 오류 |
| CloudWatch Alarm은 울리는데 Slack이 안 옴 | SNS, Lambda, Secret | Lambda Subscription 누락, Webhook Secret 오류 |
| Lambda 에러 발생 | Lambda CloudWatch Logs | SNS Message 파싱 오류, Slack 호출 실패 |
| Prod 알림이 Dev로 감 | Webhook Secret, Alertmanager receiver | 환경별 Secret 또는 receiver 혼동 |
| 너무 많은 알림 발생 | group_by, group_wait, repeat_interval | Grouping / 반복 알림 설정 미흡 |
| Resolved 알림이 안 옴 | Alertmanager 설정 | send_resolved 설정 누락 가능 |
| Slack 메시지 정보 부족 | annotations, Lambda message formatter | summary, description, runbook 필드 부족 |

---

## 🛡️ 17. 보안 구현 기준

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