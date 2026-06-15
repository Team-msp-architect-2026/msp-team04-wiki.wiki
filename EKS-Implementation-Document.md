# ☸️ EKS 클러스터 구축

> 🚀 MoMent 애플리케이션 워크로드 실행을 위한 EKS 클러스터 구축 이행 문서  
> 🧱 범위: Dev / Prod EKS, Managed NodeGroup, Add-on, IRSA, GitOps 연계  
> 📘 기준: Terraform 기반 AWS 인프라 구현  
> ✅ 목적: Backend API, AI Service, Batch Worker를 안정적으로 실행할 Kubernetes 기반 운영 환경 구성

---

## 🧭 0. 문서 개요

이 문서는 MoMent 인프라 구축 과정 중 EKS 클러스터를 실제로 구성한 이행 내용을 정리한 문서이다.

기존 인프라 설계 문서가 전체 AWS 아키텍처의 설계 방향과 구조적 판단을 설명하는 문서라면, 이 문서는 실제 Terraform 코드와 GitOps 운영 구조를 기준으로 EKS 클러스터를 어떤 목적과 순서로 구축했는지 정리한다.

MoMent 서비스는 Backend API, AI Service, Batch Worker처럼 성격이 다른 애플리케이션 워크로드를 운영해야 한다.

이를 단일 EC2 기반으로 직접 운영할 경우 다음 문제가 발생한다.

- 컨테이너 배포 자동화 어려움
- 무중단 배포 전략 구성 부담
- 서비스별 확장 정책 분리 어려움
- 장애 발생 시 Pod 단위 복구 불가
- 운영 환경과 개발 환경의 배포 정합성 유지 어려움
- GitOps 기반 선언형 배포 구조 적용 어려움

따라서 MoMent는 AWS 관리형 Kubernetes 서비스인 Amazon EKS를 도입하여 애플리케이션 실행 계층을 구성하였다.

---

## 🎯 1. EKS 도입 배경

### 왜 Kubernetes가 필요했는가

MoMent는 단순한 단일 서버 애플리케이션이 아니라 여러 컴포넌트가 함께 동작하는 구조이다.

| 서비스 | 역할 | 실행 특성 |
|---|---|---|
| Backend API | 사용자, 자녀, 프로그램, 예약, 결제, 커뮤니티, 알림 API 처리 | 외부 요청을 지속적으로 처리하는 API 서버 |
| AI Service | 의미 검색, 추천 설명, 후기 요약 기능 제공 | 독립적인 API 서비스 |
| Batch Worker | 공공데이터 정제 및 RDS/OpenSearch 적재 | 큐 기반 비동기 처리 |
| ArgoCD | GitOps 기반 배포 동기화 | 클러스터 내부 운영 컴포넌트 |
| Prometheus/Grafana | 메트릭 수집 및 시각화 | 운영 관측성 컴포넌트 |
| External Secrets Operator | AWS Secrets Manager 값을 Kubernetes Secret으로 동기화 | Secret Delivery 컴포넌트 |

이러한 서비스들은 각각 배포 주기, 리소스 사용량, 장애 영향 범위가 다르다.

따라서 단일 서버에 직접 프로세스를 올리는 방식보다, 컨테이너 단위로 격리하고 선언형 매니페스트로 배포하는 Kubernetes 구조가 더 적합하다고 판단하였다.


### 왜 Amazon EKS인가

MoMent는 AWS 기반 인프라를 사용하고 있기 때문에 컨테이너 실행 환경도 AWS 관리형 서비스를 우선 검토하였다.

초기 선택지는 크게 Amazon ECS와 Amazon EKS였다.

ECS는 AWS에서 제공하는 완전관리형 컨테이너 오케스트레이션 서비스로, Kubernetes를 직접 다루지 않아도 컨테이너를 비교적 단순하게 배포할 수 있다는 장점이 있다.

하지만 MoMent 프로젝트는 단순 컨테이너 실행보다 Kubernetes 기반 운영 경험, GitOps 배포, Namespace 분리, ServiceAccount 기반 권한 분리, HPA, Prometheus/Grafana 관측성, ArgoCD 운영 정합성이 중요했다.

따라서 최종적으로 Amazon EKS를 선택하였다.

| 비교 항목 | ECS | EKS | MoMent 판단 |
|---|---|---|---|
| 운영 난이도 | Kubernetes보다 단순하고 빠르게 시작 가능 | Kubernetes 개념이 필요해 초기 난이도 높음 | 단순성은 ECS가 유리하지만, 프로젝트 목표는 Kubernetes 운영 경험 확보였음 |
| 오케스트레이션 표준성 | AWS ECS 생태계 중심 | CNCF/Kubernetes 표준 기반 | Kubernetes 기반 포트폴리오와 실무 정합성을 위해 EKS 채택 |
| GitOps 연계 | 가능하지만 Kubernetes GitOps 구조보다 제한적 | ArgoCD, Helm, Kustomize와 자연스럽게 연계 | ArgoCD 기반 GitOps 운영을 위해 EKS가 적합 |
| 배포 단위 관리 | Task Definition, Service 중심 | Deployment, Service, Ingress, HPA, ConfigMap, Secret 등 선언형 리소스 중심 | 선언형 Kubernetes 리소스로 배포 상태를 관리하기 위해 EKS 채택 |
| Namespace 분리 | Cluster 내부 Namespace 개념 없음 | Namespace 기반 리소스 논리 분리 가능 | backend, ai, batch, monitoring, argocd, external-secrets 분리에 적합 |
| 권한 분리 | Task Role 기반 권한 부여 | IRSA 기반 ServiceAccount별 IAM Role 분리 | Pod와 ServiceAccount 단위 권한 분리를 위해 EKS 채택 |
| Autoscaling | Service Auto Scaling 가능 | HPA, Cluster Autoscaler/Karpenter 등 Kubernetes 확장 구조 사용 가능 | HPA 검증과 Kubernetes 확장 구조 실습을 위해 EKS 채택 |
| Ingress 구조 | ALB와 ECS Service 연계 가능 | AWS Load Balancer Controller + Ingress 연계 | Kubernetes Ingress 기반 ALB 운영을 위해 EKS 채택 |
| Observability | CloudWatch 중심 구성이 일반적 | Prometheus, Grafana, ServiceMonitor, PrometheusRule 연계 용이 | M4 Monitoring 구조와 자연스럽게 연계되므로 EKS가 적합 |
| Secret 관리 | Secrets Manager 연동 가능 | External Secrets Operator + Secrets Manager 연동 가능 | GitOps 환경에서 Secret 원문 없이 선언형 Secret Delivery를 위해 EKS 채택 |
| 이식성 | AWS ECS 의존성 높음 | Kubernetes 표준 기반으로 이식성 높음 | Kubernetes 표준 리소스 학습과 확장성을 위해 EKS 채택 |
| 팀 프로젝트 적합성 | 빠른 구현에는 유리 | 구축 난이도는 높지만 인프라 역량 증명에 유리 | 단순 배포보다 실무형 인프라 구축을 보여주기 위해 EKS 채택 |


### ✅ ECS가 아닌 EKS를 선택한 핵심 이유

ECS는 빠르고 단순하게 컨테이너를 실행하기에는 좋은 선택이다.

하지만 MoMent 인프라의 목표는 단순히 컨테이너를 띄우는 것이 아니라, 운영 가능한 Kubernetes 기반 플랫폼을 구축하는 것이었다.

특히 아래 요구사항 때문에 EKS가 더 적합했다.

| 요구사항 | EKS가 적합한 이유 |
|---|---|
| GitOps 기반 배포 | ArgoCD가 Kubernetes 리소스를 직접 동기화할 수 있음 |
| Helm 기반 환경 분리 | Dev/Prod values를 나누어 동일 Chart를 환경별로 운영 가능 |
| Namespace 기반 책임 분리 | backend, ai, batch, monitoring, argocd 등 역할별 분리 가능 |
| IRSA 기반 최소 권한 | ServiceAccount별 IAM Role을 분리하여 Pod 권한을 세밀하게 통제 가능 |
| External Secrets Operator | Secrets Manager 값을 Kubernetes Secret으로 선언형 동기화 가능 |
| Prometheus/Grafana 관측성 | ServiceMonitor, PrometheusRule 기반 Kubernetes-native 관측성 구성이 가능 |
| HPA 검증 | Metrics Server와 HPA를 통해 Pod 단위 확장 검증 가능 |
| Ingress 운영 | AWS Load Balancer Controller를 통해 ALB와 Kubernetes Ingress를 연계 가능 |
| 장애 대응 학습 | Pod 재시작, RollingUpdate, Node 장애, HPA, ALB Target Health 등 다양한 장애 시나리오 검증 가능 |


---

## 🏗️ 2. EKS 최종 구축 범위

<div align="center">

<a href="https://github.com/user-attachments/assets/6ef486c5-a6d0-4b49-abae-3c14a35abf57">
  <img width="840" alt="v4" src="https://github.com/user-attachments/assets/6ef486c5-a6d0-4b49-abae-3c14a35abf57" />
</a>

</div>

MoMent EKS는 Dev와 Prod 환경에 각각 구성하였다.

| 환경 | 클러스터명 | 주요 목적 |
|---|---|---|
| Dev | moment-dev-eks-cluster | 개발, 기능 검증, Smoke Test, HPA/Monitoring 검증 |
| Prod | moment-prod-eks-cluster | 운영 기준 검증, 고가용성, 장애 대응, 최종 시연 환경 |

Dev와 Prod는 동일한 기본 구조를 공유하지만, 운영 목적에 따라 노드 수와 운영 컴포넌트 구성이 다르게 적용된다.

---

## 🧱 3. EKS 배치 구조

EKS Worker Node는 각 환경 VPC의 Private App Subnet에 배치하였다.

외부 사용자는 Public ALB를 통해 접근하고, ALB에서 Kubernetes Ingress를 거쳐 Service와 Pod로 요청이 전달된다.

| 구성 요소 | 배치 위치 | 설명 |
|---|---|---|
| EKS Control Plane | AWS Managed | Kubernetes 제어 플레인은 AWS가 관리 |
| Worker Node | Dev/Prod VPC Private App Subnet | 애플리케이션 Pod 실행 |
| Backend API Pod | EKS 내부 moment-backend Namespace | 사용자 API 요청 처리 |
| AI Service Pod | EKS 내부 moment-ai Namespace | AI 검색 및 추천 관련 API 처리 |
| Batch Worker Pod | EKS 내부 moment-batch Namespace | SQS 기반 공공데이터 처리 |
| ArgoCD | EKS 내부 argocd Namespace | GitOps 배포 동기화 |
| Prometheus/Grafana | EKS 내부 monitoring Namespace | 메트릭 수집 및 대시보드 |
| External Secrets Operator | EKS 내부 external-secrets Namespace | Secrets Manager 연동 |
| AWS Load Balancer Controller | EKS 내부 kube-system Namespace | Kubernetes Ingress 기반 ALB 관리 |

---

## 🌐 4. 네트워크 구성

### EKS 네트워크 배치 기준

EKS는 외부에 직접 노출하지 않고, Worker Node를 Private App Subnet에 배치하였다.

| 항목 | 구성 |
|---|---|
| Node 배치 | Private App Subnet |
| 외부 진입 | Public ALB |
| 내부 라우팅 | ALB → Ingress → Service → Pod |
| 데이터 접근 | Pod → RDS/Redis/OpenSearch |
| 외부 Outbound | Private App Subnet → TGW → Network VPC NAT Gateway → Internet |
| 운영자 접근 | IAM/MFA + OpenVPN + TGW 경유 |



### 사용자 요청 흐름

사용자 요청은 아래 흐름으로 EKS 내부 Backend API까지 전달된다.

| 단계 | 흐름 | 설명 |
|---|---|---|
| 1 | User → Mobile App | 사용자가 모바일 앱에서 API 요청 |
| 2 | Mobile App → API Domain | API 도메인으로 요청 |
| 3 | Route53 → CloudFront/WAF/ACM | DNS, Edge, WAF, TLS 처리 |
| 4 | Edge → Public ALB | 환경별 ALB로 요청 전달 |
| 5 | ALB → Kubernetes Ingress | ALB Controller가 관리하는 Ingress로 라우팅 |
| 6 | Ingress → Service | Kubernetes Service로 트래픽 전달 |
| 7 | Service → Backend Pod | Backend API Pod가 요청 처리 |
| 8 | Backend Pod → Data Tier | RDS, Redis, OpenSearch 접근 |



### EKS Outbound 흐름

EKS Worker Node와 Pod는 Private App Subnet에 있으므로 직접 Internet Gateway로 나가지 않는다.

이미지 Pull, 외부 API 호출, 패키지 다운로드 등 외부 통신은 Network VPC의 NAT Gateway를 통해 처리한다.

| 흐름 | 경로 |
|---|---|
| ECR Image Pull | EKS Node → Private App Route Table → TGW → Network NAT → ECR |
| External API Call | Pod → Private App Route Table → TGW → Network NAT → Internet |
| Public Data API Call | Batch/Lambda 계층 → 외부 공공데이터 API |
| 운영 접근 | Operator → OpenVPN → Network VPC → TGW → Dev/Prod VPC |

---

## ⚙️ 5. Terraform 구현 구성

EKS는 Terraform 코드로 선언하여 생성하였다.

| 구분 | 역할 |
|---|---|
| terraform/environments/dev | Dev EKS 클러스터 생성 및 연계 리소스 구성 |
| terraform/environments/prod | Prod EKS 클러스터 생성 및 연계 리소스 구성 |
| terraform/modules/eks | EKS Cluster, OIDC Provider, Add-on 등 클러스터 기본 구성 |
| terraform/modules/nodegroup | Managed NodeGroup 구성 |
| terraform/modules/workload-irsa | 애플리케이션 워크로드용 IRSA 구성 |
| terraform/modules/external-secrets-irsa | External Secrets Operator용 IRSA 구성 |
| terraform/modules/vpc | EKS가 배치될 VPC/Subnet/Route Table 구성 |
| terraform/modules/tgw | Network VPC와 Dev/Prod VPC 간 Transit Gateway 라우팅 구성 |

---

## 🧩 6. EKS 클러스터 구성

### 기본 구성

| 항목 | Dev | Prod |
|---|---|---|
| Cluster Name | moment-dev-eks-cluster | moment-prod-eks-cluster |
| Region | ap-northeast-3 | ap-northeast-3 |
| 배치 VPC | Dev VPC | Prod VPC |
| Node Subnet | Private App Subnet | Private App Subnet |
| Control Plane | AWS Managed | AWS Managed |
| 배포 방식 | Terraform + ArgoCD | Terraform + ArgoCD |
| 워크로드 | Backend, AI, Batch, Monitoring, ArgoCD | Backend, AI, Batch, Monitoring, ArgoCD |



### Managed NodeGroup 구성

EKS Worker Node는 Managed NodeGroup으로 구성하였다.

Managed NodeGroup을 사용한 이유는 다음과 같다.

| 항목 | 설명 |
|---|---|
| 운영 부담 감소 | 노드 등록, 교체, 업데이트를 AWS 관리형 방식으로 처리 가능 |
| Auto Scaling 연계 | 노드 수 조정과 장애 복구에 유리 |
| Kubernetes 연동성 | EKS Cluster와 안정적으로 연계 가능 |
| 환경별 규모 차등 | Dev와 Prod의 노드 수와 역할을 다르게 구성 가능 |

Dev는 비용을 고려하여 최소 운영 중심으로 구성하고, Prod는 운영 워크로드와 애플리케이션 워크로드를 안정적으로 수용할 수 있도록 노드 구성을 분리하였다.

| 환경 | NodeGroup | 목적 |
|---|---|---|
| Dev | core | 개발 워크로드, ArgoCD, Monitoring 기본 실행 |
| Prod | core | Backend, AI, Batch 등 주요 애플리케이션 실행 |
| Prod | ops | ArgoCD, Monitoring, 운영 컴포넌트 실행 여유 확보 |

---

## 🔌 7. EKS Add-on 구성

EKS 클러스터에는 Kubernetes 기본 동작에 필요한 Add-on을 구성하였다.

| Add-on | 역할 |
|---|---|
| VPC CNI | Pod 네트워크를 AWS VPC 네트워크와 연동 |
| CoreDNS | Kubernetes 내부 DNS 서비스 제공 |
| kube-proxy | Service 네트워크 라우팅 처리 |
| EBS CSI Driver | Kubernetes PersistentVolume과 EBS 연동 |

이 Add-on들은 EKS 클러스터의 기본 네트워크, DNS, Service 라우팅, 스토리지 연동에 필요하다.

---

## 🪪 8. OIDC Provider와 IRSA 구성

### IRSA 도입 이유

Kubernetes Pod가 AWS 리소스에 접근해야 하는 경우가 있다.

예를 들어 Batch Worker는 S3와 SQS에 접근해야 하고, External Secrets Operator는 Secrets Manager 값을 읽어야 하며, AWS Load Balancer Controller는 ALB와 Target Group을 생성해야 한다.

이때 Node IAM Role에 모든 권한을 몰아주면 권한 범위가 너무 커진다.

따라서 MoMent는 ServiceAccount별로 IAM Role을 분리하는 IRSA 구조를 적용하였다.



### IRSA 적용 대상

| ServiceAccount | Namespace | 주요 권한 | 설명 |
|---|---|---|---|
| backend-api | moment-backend | 필요한 AWS API 접근 권한 | Backend API에서 필요한 AWS 리소스 접근 |
| ai-service | moment-ai | 검색/Secret 등 필요한 권한 | AI Service 실행에 필요한 권한 |
| batch-job | moment-batch | S3, SQS, 데이터 처리 권한 | 공공데이터 처리 Worker 권한 |
| external-secrets | external-secrets | Secrets Manager 조회 권한 | AWS Secret을 Kubernetes Secret으로 동기화 |
| aws-load-balancer-controller | kube-system | ALB, TargetGroup, Listener 관리 권한 | Ingress 기반 ALB 생성 및 관리 |



### IRSA 구성 원칙

| 원칙 | 설명 |
|---|---|
| ServiceAccount별 Role 분리 | 하나의 Node Role에 권한을 몰아주지 않음 |
| 최소 권한 | 서비스가 필요한 AWS API만 허용 |
| Git Secret 원문 금지 | Secret 값은 Git에 저장하지 않음 |
| External Secrets 연계 | Secrets Manager 값을 Kubernetes Secret으로 동기화 |
| 운영 감사 가능성 | IAM Role과 Kubernetes ServiceAccount 매핑을 명확히 유지 |

---

## 📦 9. Namespace 구성

EKS 내부 리소스는 역할에 따라 Namespace를 분리하였다.

| Namespace | 주요 리소스 | 목적 |
|---|---|---|
| moment-backend | Backend API Deployment, Service, Ingress, HPA | 사용자 API 서비스 |
| moment-ai | AI Service Deployment, Service, ServiceMonitor | AI 검색/추천 서비스 |
| moment-batch | Batch Worker Deployment | 공공데이터 처리 Worker |
| monitoring | Prometheus, Grafana, Alertmanager, ServiceMonitor, PrometheusRule | 관측성 |
| argocd | ArgoCD Application, AppProject | GitOps 배포 관리 |
| external-secrets | External Secrets Operator | Secret Delivery |
| kube-system | CoreDNS, kube-proxy, VPC CNI, AWS Load Balancer Controller, Metrics Server | Kubernetes 시스템 컴포넌트 |

Namespace를 분리한 이유는 다음과 같다.

| 목적 | 설명 |
|---|---|
| 운영 책임 분리 | 애플리케이션, 배포, 관측성, Secret 관리 역할을 구분 |
| 장애 범위 파악 | 특정 Namespace 장애 발생 시 영향 범위 확인 가능 |
| GitOps 관리 편의 | ArgoCD Application 단위로 리소스 동기화 가능 |
| 권한 분리 기반 | ServiceAccount와 IRSA를 Namespace 기준으로 관리 가능 |

---

## 🚀 10. GitOps 배포 연계

MoMent의 EKS 배포는 GitOps 방식으로 운영한다.

GitHub Actions는 이미지를 빌드하고 ECR에 Push하며, ArgoCD는 GitOps Repository의 Kubernetes 매니페스트와 Helm Values를 기준으로 클러스터 상태를 동기화한다.



### 배포 흐름

| 단계 | 구성 요소 | 설명 |
|---|---|---|
| 1 | Developer | 애플리케이션 코드 변경 |
| 2 | GitHub Actions | 테스트, Docker Image Build |
| 3 | Amazon ECR | Backend, AI, Batch 이미지 저장 |
| 4 | GitOps Repository | Helm Values 또는 Manifest 이미지 태그 변경 |
| 5 | ArgoCD | Git 기준 상태와 EKS 실제 상태 비교 |
| 6 | EKS | Deployment RollingUpdate 수행 |
| 7 | Prometheus/Grafana | 배포 후 Pod 상태와 메트릭 확인 |



### ArgoCD Application 구성

Dev와 Prod는 각각 GitOps Application을 분리하여 운영한다.

| 환경 | Application | 역할 |
|---|---|---|
| Dev | backend-api-dev | Dev Backend API 배포 |
| Dev | ai-service-dev | Dev AI Service 배포 |
| Dev | batch-job-dev | Dev Batch Worker 배포 |
| Dev | external-secrets-dev | Dev External Secrets Operator 배포 |
| Dev | secret-delivery-dev | Dev ExternalSecret 리소스 배포 |
| Dev | monitoring-dev | Dev Prometheus/Grafana/Alertmanager 배포 |
| Dev | monitoring-dashboards-dev | Dev Grafana Dashboard 배포 |
| Dev | metrics-server-dev | Dev Metrics Server 배포 |
| Prod | backend-api-prod | Prod Backend API 배포 |
| Prod | ai-service-prod | Prod AI Service 배포 |
| Prod | batch-job-prod | Prod Batch Worker 배포 |
| Prod | external-secrets-prod | Prod External Secrets Operator 배포 |
| Prod | secret-delivery-prod | Prod ExternalSecret 리소스 배포 |
| Prod | aws-load-balancer-controller-prod | Prod ALB Controller 배포 |
| Prod | monitoring-prod | Prod Prometheus/Grafana/Alertmanager 배포 |
| Prod | monitoring-dashboards-prod | Prod Grafana Dashboard 배포 |

---

## 🌉 11. Ingress와 ALB 연계

EKS 외부 진입은 Kubernetes Ingress와 AWS Load Balancer Controller를 통해 구성하였다.

Backend API는 Public ALB를 통해 외부 요청을 받고, ALB는 Target Group을 통해 EKS Service로 트래픽을 전달한다.

| 구성 요소 | 역할 |
|---|---|
| AWS Load Balancer Controller | Kubernetes Ingress를 감지하여 ALB 리소스 생성 |
| Ingress | 외부 HTTP/HTTPS 요청 라우팅 규칙 정의 |
| Service | Pod 앞단의 안정적인 내부 엔드포인트 제공 |
| Target Group | ALB가 전달할 Kubernetes 대상 관리 |
| Backend Pod | 실제 API 요청 처리 |



### Ingress Health Check

ALB Health Check는 Backend API의 Health Endpoint를 기준으로 구성하였다.

| 항목 | 기준 |
|---|---|
| Health Check Path | /health |
| 정상 응답 | 200 |
| 목적 | ALB Target 상태 확인 |
| 장애 판단 | Backend Pod 비정상 또는 Service 연결 문제 확인 |

Health Check를 별도 엔드포인트로 분리하여 애플리케이션의 기본 생존 상태를 ALB에서 확인할 수 있도록 하였다.

---

## 🔐 12. Secret Delivery 연계

애플리케이션 Secret은 Git에 원문을 저장하지 않는다.

MoMent는 AWS Secrets Manager와 External Secrets Operator를 사용하여 Secret을 Kubernetes Secret으로 전달한다.

| 단계 | 흐름 | 설명 |
|---|---|---|
| 1 | AWS Secrets Manager | DB 접속 정보, API Key 등 Secret 저장 |
| 2 | External Secrets Operator | Secrets Manager에서 Secret 조회 |
| 3 | ExternalSecret | 어떤 Secret을 어떤 Kubernetes Secret으로 만들지 선언 |
| 4 | Kubernetes Secret | Pod가 사용할 Secret 생성 |
| 5 | Deployment | env 또는 volume 방식으로 Secret 사용 |

이 구조를 통해 GitOps Repository에는 Secret 원문이 저장되지 않고, Secret 참조 정보만 선언된다.

---

## 📊 13. Monitoring 연계

EKS 내부 운영 상태는 Prometheus와 Grafana를 통해 관측한다.

| 구성 요소 | 역할 |
|---|---|
| Prometheus | Kubernetes Pod, Node, Service, Application Metric 수집 |
| Grafana | Cluster, Application, Business Dashboard 제공 |
| Alertmanager | Prometheus Alert Rule 기반 알림 라우팅 |
| Metrics Server | HPA와 kubectl top에 필요한 리소스 메트릭 제공 |
| ServiceMonitor | Backend API, AI Service 메트릭 수집 대상 정의 |
| PrometheusRule | 장애 감지 조건 정의 |



### 수집 대상

| 대상 | 수집 방식 | 설명 |
|---|---|---|
| Backend API | /actuator/prometheus | Spring Boot Actuator 기반 애플리케이션 메트릭 |
| AI Service | /metrics | FastAPI Prometheus 메트릭 |
| Kubernetes Pod | kube-state-metrics | Pod Ready, Restart, Replica 상태 |
| Kubernetes Node | node-exporter | Node CPU, Memory, Disk 상태 |
| HPA | metrics-server | CPU 기반 Auto Scaling 판단 |
| ALB/RDS/Redis | CloudWatch | AWS Managed Service 상태 감시 |

---

## 📈 14. HPA와 배포 안정성

Backend API는 HPA를 통해 CPU 사용률 기반 확장이 가능하도록 구성하였다.

| 항목 | 기준 |
|---|---|
| 대상 | Backend API Deployment |
| 기준 메트릭 | CPU 사용률 |
| 확장 방식 | Horizontal Pod Autoscaler |
| 목적 | 요청 증가 시 Pod 수 확장 |
| 축소 방식 | 안정화 시간을 두고 점진적 축소 |

HPA는 단순히 Pod 수를 늘리는 기능이 아니라, 실제 운영 상황에서 트래픽 증가에 대응하기 위한 기본 확장 장치이다.

RollingUpdate와 함께 사용하여 배포 중에도 서비스 가용성을 유지할 수 있도록 구성하였다.

---

## 🧪 15. Dev / Prod 차등 이행 기준

Dev와 Prod는 동일한 구조를 공유하지만, 목적에 따라 운영 기준을 다르게 적용하였다.

| 항목 | Dev | Prod |
|---|---|---|
| 목적 | 기능 개발, 배포 검증, Smoke Test | 운영 기준 검증, 고가용성, 장애 대응 |
| NodeGroup | 최소 비용 중심 | core/ops 역할 분리 |
| Monitoring | 개발 환경 상태 확인 | 운영 장애 감지 및 알림 기준 |
| HPA | 기능 검증 중심 | 운영 확장 기준 검증 |
| ALB | 개발 API 진입 | 운영 API 진입 |
| External Secrets | Dev Secret 동기화 | Prod Secret 동기화 |
| ArgoCD | Dev Application 동기화 | Prod Application 동기화 |
| 장애 주입 | Dev 중심 수행 | Prod는 제한적이고 안전한 검증 중심 |

---

## ✅ 16. 구축 후 검증 항목

EKS 구축 후 다음 항목을 기준으로 검증하였다.

| 검증 항목 | 확인 내용 |
|---|---|
| Cluster 생성 확인 | Dev/Prod EKS Cluster 존재 여부 확인 |
| Node Ready 확인 | Managed NodeGroup Node가 Ready 상태인지 확인 |
| Add-on 상태 확인 | VPC CNI, CoreDNS, kube-proxy, EBS CSI Driver 정상 여부 확인 |
| Namespace 확인 | moment-backend, moment-ai, moment-batch, monitoring, argocd 등 생성 여부 확인 |
| ArgoCD Application 확인 | GitOps Application Sync/Health 상태 확인 |
| Backend 배포 확인 | Backend API Pod Ready 및 /health 응답 확인 |
| AI Service 확인 | AI Service Pod Ready 및 /health 응답 확인 |
| Batch Worker 확인 | Batch Worker Pod Running 및 Queue 처리 가능 여부 확인 |
| Ingress 확인 | ALB 생성 및 Target Health 정상 여부 확인 |
| Secret 동기화 확인 | ExternalSecret이 Kubernetes Secret으로 정상 반영되는지 확인 |
| Metrics 확인 | Prometheus Target, Grafana Dashboard, kubectl top 확인 |
| HPA 확인 | Backend API HPA가 Metrics Server와 연동되는지 확인 |

---

## 🧯 17. 구축 중 주요 이슈와 조치

EKS 구축 과정에서는 단순히 클러스터를 생성하는 것뿐 아니라, 네트워크, GitOps, Secret, ALB, Monitoring 연계를 함께 맞춰야 했다.

| 이슈 | 원인 | 조치 |
|---|---|---|
| EKS Private Node Outbound 실패 | Private App Subnet에서 외부 이미지 Registry로 나가는 경로 부족 | TGW와 Network NAT 경로 보완 |
| ArgoCD Image Pull 실패 | quay.io 등 외부 Registry 접근 실패 | Private Outbound 경로 확인 및 NAT 라우팅 보완 |
| ALB Controller Pending | NodeGroup Toleration 또는 배치 조건 미흡 | ALB Controller 배포 설정 보완 |
| Ingress ALB 생성 실패 | Subnet Tag 또는 IngressClass 관련 설정 부족 | Public Subnet Tag, ALB Controller 설정, AppProject 권한 보완 |
| ExternalSecret Degraded | Secrets Manager ARN 또는 Secret 참조 불일치 | 환경별 Secret ARN과 ExternalSecret Manifest 정합성 보완 |
| Metrics/HPA 미동작 | Metrics Server 미설치 또는 메트릭 수집 미완료 | metrics-server GitOps Application 구성 |
| Grafana Dashboard 문제 | Dashboard UID 또는 App 분리 문제 | Dev/Prod Dashboard Application 분리 및 UID 정리 |
| Terraform fmt 미통과 | 일부 Terraform 파일 포맷 불일치 | terraform fmt 기준으로 정리 필요 |

---

## 🛡️ 18. 보안 기준

EKS 구축 시 다음 보안 기준을 적용하였다.

| 항목 | 적용 내용 |
|---|---|
| Worker Node | Private App Subnet 배치 |
| 외부 진입 | Public ALB를 통한 진입으로 제한 |
| Pod AWS 권한 | IRSA 기반 ServiceAccount별 Role 분리 |
| Secret 관리 | AWS Secrets Manager + External Secrets Operator |
| Git Secret | Secret 원문 Git 저장 금지 |
| 운영자 접근 | IAM/MFA 및 OpenVPN 기반 내부 접근 |
| 데이터 접근 | Security Group 기반으로 EKS에서 Data Tier 접근 제한 |
| 환경 분리 | Dev/Prod VPC 분리 |
| Node 권한 | Node Role에 과도한 서비스 권한 집중 방지 |

---

## 🏁 19. 최종 구축 결과

MoMent EKS 클러스터 구축을 통해 애플리케이션 실행 계층은 다음 구조로 정리되었다.

| 항목 | 결과 |
|---|---|
| 실행 환경 | Dev/Prod EKS 클러스터 구성 |
| 배포 방식 | GitHub Actions + ECR + ArgoCD 기반 GitOps |
| 네트워크 | Private App Subnet Node + Public ALB Ingress |
| 보안 | IRSA, Secrets Manager, External Secrets Operator 적용 |
| 관측성 | Prometheus, Grafana, Alertmanager, Metrics Server 구성 |
| 확장성 | HPA와 Managed NodeGroup 기반 확장 구조 마련 |
| 장애 대응 | Pod 재시작, RollingUpdate, ALB Health Check, Monitoring Alert 기반 대응 가능 |
| 운영성 | Namespace, Application, ServiceAccount 단위로 책임 분리 |

---

## 📌 20. EKS 구축 의의

EKS는 MoMent 인프라에서 단순한 컨테이너 실행 환경이 아니라, 배포, 확장, 장애 복구, 관측성, Secret 관리가 만나는 핵심 운영 계층이다.

이번 EKS 구축을 통해 MoMent는 다음 운영 기반을 확보하였다.

| 의의 | 설명 |
|---|---|
| 배포 자동화 기반 확보 | GitHub Actions와 ArgoCD를 통한 GitOps 배포 가능 |
| 서비스 격리 | Backend, AI, Batch를 독립적인 Deployment로 관리 |
| 안정적인 운영 구조 | RollingUpdate, readinessProbe, livenessProbe, HPA 기반 운영 가능 |
| 보안 강화 | IRSA와 External Secrets 기반으로 권한과 Secret 관리 분리 |
| 관측성 확보 | Prometheus/Grafana 기반으로 Pod, Node, Application 상태 확인 가능 |
| 장애 대응 기반 마련 | ALB Health Check, Pod Self-Healing, Alert Rule 기반 장애 탐지 가능 |
| 환경 분리 | Dev와 Prod 클러스터를 분리하여 개발 영향이 운영으로 전파되지 않도록 구성 |

---

## ✅ 21. 최종 결론

MoMent의 EKS 클러스터는 단순히 애플리케이션을 실행하기 위한 Kubernetes 환경이 아니라, 운영 가능한 서비스 배포 플랫폼으로 구축되었다.

EKS를 통해 Backend API, AI Service, Batch Worker는 각각 독립적으로 배포되고 확장될 수 있으며, ArgoCD를 통해 Git 기준 상태와 실제 클러스터 상태를 지속적으로 동기화할 수 있다.

또한 IRSA, External Secrets Operator, Prometheus/Grafana, AWS Load Balancer Controller를 함께 구성하여 보안, 배포, 관측성, 외부 진입을 하나의 운영 흐름으로 연결하였다.

최종적으로 EKS 구축은 MoMent 인프라의 애플리케이션 실행 계층을 완성하고, 이후 장애 대응, HPA 검증, 모니터링, GitOps 운영을 수행할 수 있는 기반이 되었다.

---

<div align="center">

[◀ ☁️ 인프라 설계](./인프라-설계) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ☸️ EKS 클러스터 구축 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🔄 ArgoCD GitOps 구성 ▶

</div>