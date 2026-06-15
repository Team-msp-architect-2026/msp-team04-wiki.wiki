# 🔄 ArgoCD GitOps 구현

> 🚀 MoMent Kubernetes 배포 이행 문서  
> ⚙️ 기반: ArgoCD GitOps  
> 🧩 대상: Dev / Prod EKS Kubernetes 리소스 배포 자동화  
> ✅ 목적: Git 저장소를 기준으로 EKS 클러스터 상태를 일관되게 동기화하고 배포 이력을 코드로 관리

---

## 🧭 1. 문서 목적

이 문서는 MoMent 프로젝트에서 ArgoCD GitOps를 실제로 어떻게 구현했는지 정리한 이행 문서이다.

Terraform IaC 문서가 AWS 기반 인프라 리소스의 코드 구조를 설명한다면,  
이 문서는 EKS 클러스터 위에 배포되는 Kubernetes 리소스를 GitOps 방식으로 어떻게 관리했는지 설명한다.

즉, 이 문서의 핵심은 다음과 같다.

| 구분 | 설명 |
|---|---|
| GitOps 도입 배경 | MoMent에서 왜 GitOps 기반 배포 구조가 필요했는지 |
| 배포 방식 비교 | kubectl, GitHub Actions 직접 배포, Helm 단독, Jenkins, FluxCD와 비교 |
| ArgoCD 선택 이유 | MoMent에서 왜 ArgoCD GitOps가 가장 적합했는지 |
| ArgoCD 역할 | Git 저장소와 EKS 클러스터 상태를 어떻게 동기화하는지 |
| 구현 디렉터리 | gitops, monitoring 디렉터리가 어떤 기준으로 나뉘는지 |
| Application 구현 | Backend, AI, Batch, Secret, Monitoring 리소스를 어떤 Application으로 분리했는지 |
| AppProject 구현 | Application 배포 권한과 namespace 범위를 어떻게 제한했는지 |
| Helm Values 구현 | Dev / Prod 환경별 배포 설정과 이미지 태그를 어떻게 분리했는지 |
| Secret Delivery 구현 | Secrets Manager와 External Secrets Operator를 GitOps와 어떻게 연결했는지 |
| Monitoring 구현 | Prometheus, Grafana, Alertmanager, Dashboard를 GitOps로 어떻게 관리했는지 |
| 검증 기준 | ArgoCD Synced / Healthy, Pod Ready, Ingress, Secret 동기화 상태를 어떻게 확인했는지 |

---

## 🧩 2. ArgoCD GitOps 도입 배경

MoMent는 Backend API, AI Service, Batch Job을 EKS 위에서 실행한다.

또한 애플리케이션만 배포하는 것이 아니라 다음과 같은 Kubernetes 운영 리소스도 함께 관리한다.

| 영역 | Kubernetes 리소스 |
|---|---|
| Application | Deployment, Service, Ingress, HPA |
| Secret Delivery | ExternalSecret, SecretStore 또는 ClusterSecretStore |
| Ingress | AWS Load Balancer Controller, Ingress, Service |
| Monitoring | Prometheus, Grafana, Alertmanager, ServiceMonitor, PrometheusRule |
| Dashboard | Grafana Dashboard ConfigMap |
| Scaling | Metrics Server, HPA |
| 운영 권한 | ServiceAccount, Role, ClusterRole, RoleBinding |

이 리소스들은 단순히 한 번 배포하고 끝나는 대상이 아니다.

이미지 태그 변경, replica 조정, ingress 설정 변경, Secret 동기화, Monitoring rule 변경, Dashboard 수정 등으로 계속 변경된다.

따라서 MoMent에는 다음 조건을 만족하는 Kubernetes 배포 방식이 필요했다.

| 필요 조건 | 설명 |
|---|---|
| Git 기준 배포 | 현재 배포 기준이 Git 저장소에 남아야 함 |
| 환경 분리 | Dev와 Prod 설정을 명확히 분리해야 함 |
| 변경 추적 | image tag, values, manifest 변경 이력을 확인할 수 있어야 함 |
| 상태 비교 | Git에 정의된 상태와 클러스터 실제 상태 차이를 확인할 수 있어야 함 |
| 롤백 가능성 | 문제가 발생했을 때 이전 Git 상태로 되돌릴 수 있어야 함 |
| 운영 가시성 | 배포 상태를 Synced, OutOfSync, Healthy, Degraded 기준으로 확인할 수 있어야 함 |
| 수동 작업 최소화 | kubectl apply 중심의 임시 배포를 줄여야 함 |
| 보안 정합성 | Secret 원문 없이 Secret 전달 구조를 관리할 수 있어야 함 |

이 기준을 만족하기 위해 MoMent는 ArgoCD 기반 GitOps 구조를 도입하였다.

---

## ⚙️ 3. 왜 GitOps인가

GitOps는 Kubernetes 리소스의 원하는 상태를 Git 저장소에 선언하고,  
클러스터는 Git에 정의된 상태를 따라가도록 동기화하는 운영 방식이다.

MoMent에서 GitOps가 필요한 이유는 다음과 같다.

| 이유 | 설명 |
|---|---|
| 배포 기준 단일화 | 현재 클러스터에 적용되어야 하는 기준을 Git으로 고정 |
| 변경 이력 관리 | 모든 배포 변경이 commit, PR, merge 이력으로 남음 |
| 환경 정합성 확보 | Dev와 Prod values를 분리하여 설정 차이를 명확히 관리 |
| Drift 감지 | 클러스터 실제 상태가 Git과 달라지면 OutOfSync로 확인 가능 |
| 롤백 용이 | 문제가 생기면 Git revert 또는 이전 commit 기준으로 복구 가능 |
| 협업 적합성 | manifest 변경을 팀원이 리뷰하고 승인할 수 있음 |
| 운영 자동화 | 사람이 직접 kubectl apply 하지 않아도 Git 기준으로 동기화 가능 |

MoMent는 Dev와 Prod EKS를 모두 운영하고,  
Backend, AI, Batch, Secret, Monitoring, Ingress 리소스를 환경별로 관리해야 했다.

이 구조에서는 특정 작업자의 로컬 명령어보다  
Git 저장소를 기준으로 배포 상태를 관리하는 방식이 더 적합하다.

---

## 🔍 4. 배포 방식 비교

MoMent에서 Kubernetes 배포 방식을 결정할 때 다음 대안을 비교하였다.

| 방식 | 장점 | 한계 |
|---|---|---|
| kubectl 수동 배포 | 빠르게 적용 가능 | 이력 추적, 환경 정합성, 롤백, 상태 비교가 어려움 |
| GitHub Actions 직접 배포 | CI/CD 파이프라인에서 바로 배포 가능 | 클러스터 상태 지속 감시와 Drift 감지가 약함 |
| Helm 단독 배포 | 템플릿 재사용과 values 분리가 가능 | 배포 상태를 지속적으로 동기화하지는 않음 |
| Jenkins 중심 배포 | 자유로운 파이프라인 구성 가능 | Kubernetes 상태 관리와 Git 기준 동기화가 별도 구현 필요 |
| FluxCD GitOps | GitOps 자동화 가능 | ArgoCD 대비 UI 기반 가시성과 Application 단위 운영이 약하게 느껴질 수 있음 |
| ArgoCD GitOps | Git 기준 동기화, UI 가시성, Application 분리, 상태 비교 가능 | 초기 Application, Project 설계가 필요함 |

MoMent는 단순히 배포 명령을 자동화하는 것이 아니라,  
Git 상태와 EKS 클러스터 상태를 지속적으로 비교하고 운영자가 확인할 수 있는 구조가 필요했다.

따라서 ArgoCD GitOps 방식이 가장 적합하다고 판단하였다.

---

### ✅ 4.1 kubectl 수동 배포가 아닌 이유

kubectl apply 방식은 간단하고 빠르지만, 운영 기준 배포 방식으로는 한계가 있다.

| 기준 | kubectl 수동 배포 | ArgoCD GitOps |
|---|---|---|
| 배포 기준 | 작업자 로컬 파일과 명령어 | Git 저장소 |
| 이력 관리 | 명령어 기록 또는 개인 로그에 의존 | Git commit, PR 기준 관리 |
| 환경 정합성 | Dev와 Prod에 다른 파일을 적용할 수 있음 | 환경별 Application과 values로 분리 |
| 상태 비교 | 직접 kubectl로 확인해야 함 | Synced, OutOfSync로 확인 가능 |
| 롤백 | 이전 YAML을 찾아 수동 적용 | Git revert 또는 이전 commit 기준 복구 |
| 운영 가시성 | 리소스별 직접 조회 필요 | ArgoCD UI에서 Application 단위 확인 |

MoMent에서는 임시 kubectl apply가 누적되면 Git에 있는 manifest와 실제 클러스터 상태가 달라질 수 있다.

이렇게 되면 장애가 발생했을 때 현재 클러스터 상태가 의도된 상태인지 판단하기 어렵다.

따라서 MoMent는 kubectl 수동 배포를 기본 방식으로 두지 않고,  
Git 저장소를 기준으로 ArgoCD가 동기화하는 구조를 선택하였다.

---

### ✅ 4.2 GitHub Actions 직접 배포가 아닌 이유

GitHub Actions에서 kubectl apply 또는 helm upgrade를 직접 실행하는 방식도 가능하다.

하지만 이 방식은 CI/CD 파이프라인이 배포 명령을 실행하는 구조이지,  
클러스터 상태를 지속적으로 감시하고 Git과 비교하는 구조는 아니다.

| 기준 | GitHub Actions 직접 배포 | ArgoCD GitOps |
|---|---|---|
| 주요 역할 | CI/CD Job 실행 | Git 상태와 클러스터 상태 동기화 |
| 배포 시점 | Workflow 실행 시점 | Git 변경 감지 후 지속 동기화 |
| Drift 감지 | 별도 구현 필요 | 기본적으로 OutOfSync 감지 가능 |
| 상태 가시성 | Workflow 로그 중심 | ArgoCD UI와 CLI 중심 |
| 재동기화 | Workflow 재실행 필요 | Application Sync로 처리 가능 |
| 책임 분리 | CI와 CD 책임이 섞일 수 있음 | CI는 이미지 빌드, CD는 ArgoCD로 분리 |

MoMent에서는 GitHub Actions가 Docker Image Build와 ECR Push, image tag 갱신을 담당한다.

그 이후 실제 EKS 배포는 ArgoCD가 GitOps 저장소를 기준으로 수행한다.

이렇게 분리하면 GitHub Actions는 빌드와 Git 변경에 집중하고,  
ArgoCD는 Kubernetes 배포 상태 관리에 집중할 수 있다.

---

### ✅ 4.3 Helm 단독 배포가 아닌 이유

Helm은 Kubernetes manifest를 템플릿화하고 values로 환경별 설정을 분리하는 데 적합하다.

MoMent에서도 Helm values 구조를 사용한다.

하지만 Helm 단독으로는 Git 저장소와 클러스터 상태를 지속적으로 비교하지 않는다.

| 기준 | Helm 단독 | ArgoCD GitOps |
|---|---|---|
| 템플릿 재사용 | 가능 | 가능 |
| values 분리 | 가능 | 가능 |
| 배포 상태 확인 | helm list, helm status 중심 | Application 단위 Synced, Healthy 확인 |
| Drift 감지 | 직접 비교 필요 | OutOfSync로 확인 가능 |
| Git 기준 운영 | 별도 프로세스 필요 | Git 저장소가 동기화 기준 |
| UI 가시성 | 제한적 | ArgoCD UI 제공 |

따라서 MoMent에서는 Helm을 배제한 것이 아니라,  
Helm values와 ArgoCD를 함께 사용하였다.

Helm은 manifest 템플릿과 환경별 values 관리를 담당하고,  
ArgoCD는 Git에 있는 Helm 구성과 클러스터 실제 상태를 동기화하는 역할을 담당한다.

---

### ✅ 4.4 Jenkins 중심 배포가 아닌 이유

Jenkins는 복잡한 파이프라인을 구성하기 좋은 도구이다.

하지만 MoMent 프로젝트에서는 Jenkins를 별도로 운영하는 것보다  
GitHub Actions와 ArgoCD를 조합하는 방식이 더 단순하고 적합했다.

| 기준 | Jenkins 중심 배포 | ArgoCD GitOps |
|---|---|---|
| 운영 부담 | Jenkins 서버 운영 필요 | ArgoCD를 EKS 내부에서 운영 |
| 배포 기준 | Jenkins Job과 스크립트 중심 | Git 저장소 중심 |
| 상태 동기화 | 별도 구현 필요 | ArgoCD 기본 기능 |
| UI 목적 | 파이프라인 실행 이력 중심 | Kubernetes Application 상태 중심 |
| 프로젝트 적합성 | 대규모 복잡 파이프라인에 적합 | Kubernetes GitOps 운영에 적합 |

MoMent는 복잡한 Jenkins 파이프라인보다  
GitHub Actions로 빌드하고 ArgoCD로 배포하는 단순한 책임 분리가 더 적합했다.

---

### ✅ 4.5 FluxCD가 아닌 ArgoCD를 선택한 이유

FluxCD도 GitOps 도구로 사용할 수 있다.

하지만 MoMent에서는 ArgoCD의 UI 기반 가시성과 Application 단위 관리 방식이 더 적합했다.

| 기준 | FluxCD | ArgoCD |
|---|---|---|
| GitOps 지원 | 가능 | 가능 |
| 자동 동기화 | 가능 | 가능 |
| UI 가시성 | 상대적으로 제한적 | ArgoCD UI로 Application 상태 확인 용이 |
| Application 관리 | 선언형 리소스 중심 | Application 단위로 서비스 상태 확인 가능 |
| 학습 편의성 | GitOps 개념 이해 필요 | UI로 Sync, Health, Diff 확인 가능 |
| 발표 및 검증 | CLI 중심 설명이 많아질 수 있음 | 화면 기반으로 상태 설명 가능 |

MoMent는 팀 프로젝트 특성상 구현 결과를 검증하고 설명해야 했다.

ArgoCD는 Application별 Synced, Healthy, OutOfSync, Degraded 상태를 UI에서 확인할 수 있어  
배포 정합성을 보여주기에 적합했다.

따라서 MoMent는 FluxCD보다 ArgoCD를 선택하였다.

---

## 🏁 5. MoMent에서 ArgoCD GitOps가 필요한 이유

MoMent 인프라에서는 Terraform과 ArgoCD가 서로 다른 책임을 가진다.

Terraform은 AWS 기반 인프라를 생성하고,  
ArgoCD는 EKS 내부 Kubernetes 리소스를 Git 기준으로 동기화한다.

| 영역 | Terraform | ArgoCD GitOps |
|---|---|---|
| VPC, Subnet, TGW, NAT | 관리 | 관리하지 않음 |
| EKS Cluster, NodeGroup | 관리 | 관리하지 않음 |
| IAM, IRSA | 관리 | ServiceAccount annotation과 연계 |
| RDS, Redis, OpenSearch | 관리 | 관리하지 않음 |
| S3, SQS, EventBridge, Lambda | 관리 | 관리하지 않음 |
| Deployment, Service | 관리하지 않음 | 관리 |
| Ingress, HPA | 관리하지 않음 | 관리 |
| ExternalSecret | 관리하지 않음 | 관리 |
| PrometheusRule, ServiceMonitor | 관리하지 않음 | 관리 |
| Grafana Dashboard | 관리하지 않음 | 관리 |

이 책임 분리를 통해 다음 효과를 얻을 수 있다.

| 효과 | 설명 |
|---|---|
| AWS 인프라와 앱 배포 분리 | 변경 주기가 다른 영역을 분리 관리 |
| Kubernetes 리소스 재현성 확보 | Git에 있는 manifest 기준으로 클러스터 복구 가능 |
| 배포 상태 가시화 | ArgoCD에서 Application별 상태 확인 가능 |
| 환경별 배포 통제 | Dev와 Prod values, Application을 분리 관리 |
| Secret 보안 유지 | Secret 원문 없이 ExternalSecret 구조만 GitOps로 관리 |
| 장애 분석 용이 | 어떤 Application이 Degraded인지 바로 확인 가능 |
| 롤백 단순화 | Git revert 기준으로 이전 정상 배포 상태 복구 가능 |

즉, MoMent에서 ArgoCD GitOps는 단순 배포 자동화 도구가 아니다.

EKS 위에서 실행되는 애플리케이션과 운영 리소스를  
Git 기준으로 추적, 동기화, 검증하기 위한 배포 운영 기반이다.

---

## ✅ 6. 최종 선택 기준

MoMent는 다음 기준으로 ArgoCD GitOps를 최종 배포 구조로 선택하였다.

| 선택 기준 | ArgoCD GitOps 적용 이유 |
|---|---|
| Git 기준 배포 | Kubernetes 리소스의 기준 상태를 Git에 저장 가능 |
| Dev / Prod 분리 | Application과 values를 환경별로 분리 가능 |
| 상태 가시성 | Synced, OutOfSync, Healthy, Degraded 상태 확인 가능 |
| 변경 추적 | 이미지 태그와 manifest 변경을 commit 기준으로 추적 가능 |
| 롤백 용이성 | Git revert 또는 이전 commit 기준으로 복구 가능 |
| Secret 운영 정합성 | ExternalSecret manifest만 Git에 저장하고 원문 Secret은 보호 가능 |
| 운영 컴포넌트 관리 | Monitoring, ALB Controller, Metrics Server도 Application으로 관리 가능 |
| 발표 및 검증 용이 | ArgoCD UI로 배포 상태와 동기화 결과를 설명 가능 |

결과적으로 MoMent는 GitHub Actions, ECR, Helm Values, ArgoCD를 조합하여 배포 구조를 구현하였다.

GitHub Actions는 이미지를 빌드하고 ECR에 Push하며,  
GitOps values의 이미지 태그를 변경한다.

ArgoCD는 GitOps 저장소의 변경을 감지하고,  
EKS 클러스터의 실제 상태를 Git에 정의된 상태와 일치하도록 동기화한다.

이 구조를 통해 MoMent는 수동 kubectl 배포나 단순 CI/CD 배포보다  
더 추적 가능하고, 재현 가능하며, 운영 가시성이 높은 Kubernetes 배포 구조를 구성하였다.

---

## ⚙️ 7. ArgoCD와 GitHub Actions 역할 분리 구현

MoMent 배포 구조에서는 GitHub Actions와 ArgoCD의 역할을 분리하였다.

| 구성 요소 | 역할 |
|---|---|
| GitHub Actions | 테스트, Docker Image Build, ECR Push, GitOps values 이미지 태그 갱신 |
| Amazon ECR | Backend, AI, Batch 컨테이너 이미지 저장 |
| GitOps Repository | Kubernetes manifest, Helm values, ArgoCD Application 저장 |
| ArgoCD | Git 상태와 EKS 클러스터 실제 상태 동기화 |
| EKS | 실제 애플리케이션과 운영 리소스 실행 |

GitHub Actions가 직접 kubectl apply를 수행하지 않고,  
GitOps Repository의 values 또는 manifest를 변경하면 ArgoCD가 이를 기준으로 배포한다.

이 구조를 통해 현재 배포 기준이 Git에 남고,  
ArgoCD에서 Synced / OutOfSync / Healthy / Degraded 상태를 확인할 수 있게 하였다.

---

## 🗂️ 8. GitOps 구현 디렉터리 구조

MoMent GitOps 구현은 크게 gitops 디렉터리와 monitoring 디렉터리로 나뉜다.

| 경로 | 역할 |
|---|---|
| gitops/argocd | ArgoCD Application, AppProject 정의 |
| gitops/apps | 실제 Kubernetes Application manifest 또는 Helm chart 구성 |
| gitops/values | Dev / Prod 환경별 Helm values 관리 |
| monitoring/alerting | PrometheusRule, Alertmanager 설정 |
| monitoring/dashboards | Grafana Dashboard 구성 |

구현 구조는 다음 기준으로 나누었다.

| 구분 | 설명 |
|---|---|
| argocd | ArgoCD가 어떤 앱을 어느 경로에서 동기화할지 정의 |
| apps | 실제 EKS에 배포될 Kubernetes 리소스 정의 |
| values | 환경별 이미지 태그, replica, ingress, resource 설정 관리 |
| monitoring | 관측성과 알림 리소스를 애플리케이션 리소스와 분리 관리 |

---

## 🌎 9. Dev / Prod 환경 분리 구현

MoMent는 Dev EKS와 Prod EKS를 별도로 운영한다.

따라서 GitOps 리소스도 Dev와 Prod를 분리하여 관리하였다.

| 환경 | 목적 |
|---|---|
| Dev | 개발, 기능 검증, Smoke Test, HPA, Metrics 검증 |
| Prod | 운영 기준 검증, 최종 시연, 장애 대응, 알림 검증 |

환경별로 분리한 이유는 다음과 같다.

| 이유 | 설명 |
|---|---|
| 배포 영향 범위 분리 | Dev 변경이 Prod에 직접 영향을 주지 않도록 분리 |
| 이미지 태그 분리 | dev 태그와 prod 태그를 독립적으로 관리 |
| values 분리 | replica, ingress host, resource, secret path를 환경별로 관리 |
| 운영 기준 차등 적용 | Dev는 비용과 검증 중심, Prod는 안정성과 운영 기준 중심 |
| 장애 분석 용이성 | 문제가 발생한 환경의 ArgoCD Application만 추적 가능 |

---

## 🚀 10. ArgoCD Application 구현

ArgoCD Application은 Git 저장소의 특정 경로를 클러스터의 특정 namespace에 동기화하는 단위이다.

MoMent에서는 모든 리소스를 하나의 Application으로 묶지 않고,  
서비스와 운영 컴포넌트별로 Application을 분리하였다.

Application을 분리한 이유는 다음과 같다.

| 이유 | 설명 |
|---|---|
| 장애 범위 분리 | 특정 앱 오류가 전체 GitOps 동기화를 막지 않도록 분리 |
| 상태 확인 용이 | Backend, AI, Batch, Monitoring 상태를 개별 확인 가능 |
| Sync 제어 용이 | 필요한 Application만 선택적으로 동기화 가능 |
| 책임 분리 | 애플리케이션, Secret, Ingress, Monitoring 리소스를 구분 |
| 권한 통제 | AppProject 기준으로 Application별 허용 리소스를 제한 가능 |

---

## 🧪 10.1 Dev ArgoCD Application 구현

Dev 환경에는 개발과 검증에 필요한 Application을 구성하였다.

| Application | 구현 대상 |
|---|---|
| backend-api-dev | Dev Backend API Deployment, Service, Ingress, HPA |
| ai-service-dev | Dev AI Service Deployment, Service, Metrics endpoint |
| batch-job-dev | Dev Batch Worker Deployment |
| external-secrets-dev | Dev External Secrets Operator 구성 |
| secret-delivery-dev | Dev ExternalSecret 리소스 배포 |
| monitoring-dev | Dev Prometheus, Grafana, Alertmanager 구성 |
| monitoring-dashboards-dev | Dev Grafana Dashboard 구성 |
| metrics-server-dev | Dev HPA 검증을 위한 Metrics Server 구성 |

Dev는 기능 검증과 비용 최적화가 목적이므로  
최소 리소스 기준으로 Application을 구성하였다.

---

## 🏁 10.2 Prod ArgoCD Application 구현

Prod 환경에는 운영 기준 검증과 최종 시연을 위한 Application을 구성하였다.

| Application | 구현 대상 |
|---|---|
| backend-api-prod | Prod Backend API Deployment, Service, Ingress |
| ai-service-prod | Prod AI Service Deployment, Service, Metrics endpoint |
| batch-job-prod | Prod Batch Worker Deployment |
| external-secrets-prod | Prod External Secrets Operator 구성 |
| secret-delivery-prod | Prod ExternalSecret 리소스 배포 |
| aws-load-balancer-controller-prod | Prod ALB Controller 구성 |
| monitoring-prod | Prod Prometheus, Grafana, Alertmanager 구성 |
| monitoring-dashboards-prod | Prod Grafana Dashboard 구성 |

Prod는 외부 진입, 운영 관측성, 장애 알림, Secret 동기화가 중요하므로  
운영 컴포넌트를 Application 단위로 분리하였다.

---

## 🧱 11. AppProject 구현

ArgoCD AppProject는 Application이 접근할 수 있는 Git 경로, namespace, cluster resource, namespaced resource 범위를 제한한다.

MoMent에서는 AppProject를 통해 GitOps 배포 권한을 통제하였다.

| 구현 항목 | 설명 |
|---|---|
| 환경별 Project 분리 | Dev와 Prod Application의 권한 범위 분리 |
| namespace 제한 | 각 Application이 배포 가능한 namespace 제한 |
| cluster resource 제한 | 필요한 ClusterRole, CRD, IngressClass 등만 허용 |
| source repository 제한 | 허용된 Git 저장소와 경로 기준으로만 동기화 |
| 운영 리소스 허용 | Monitoring, External Secrets, ALB Controller에 필요한 리소스 허용 |

AppProject를 적용한 이유는 모든 Application에 무제한 권한을 주지 않기 위해서이다.

Backend API는 moment-backend namespace 중심의 권한이면 충분하고,  
Monitoring은 monitoring namespace와 Prometheus 관련 CRD 권한이 필요하다.

이처럼 Application별 책임이 다르기 때문에  
AppProject에서 허용 범위를 명시적으로 분리하였다.

---

## 📦 12. Helm Values 구현

MoMent는 환경별 설정 차이를 Helm values로 관리하였다.

같은 애플리케이션이라도 Dev와 Prod는 이미지 태그, replica, ingress, resource, secret 경로가 다르다.

| 경로 | 역할 |
|---|---|
| gitops/values/dev | Dev 환경 values 관리 |
| gitops/values/prod | Prod 환경 values 관리 |

주요 values 파일은 다음과 같은 역할을 가진다.

| Values 파일 | 역할 |
|---|---|
| backend-api-values.yaml | Backend API 이미지, replica, ingress, env, resource 설정 |
| ai-service-values.yaml | AI Service 이미지, service, metrics, resource 설정 |
| batch-job-values.yaml | Batch Worker 이미지, env, resource 설정 |
| monitoring-values.yaml | Prometheus, Grafana, Alertmanager 설정 |
| external-secrets-values.yaml | External Secrets Operator 설정 |
| aws-load-balancer-controller-values.yaml | ALB Controller 설정 |

values를 분리한 이유는 다음과 같다.

| 기준 | Dev | Prod |
|---|---|---|
| 이미지 태그 | dev 태그 | prod 태그 |
| replica | 최소 구성 | 운영 기준 구성 |
| ingress | 개발 API 진입 | 운영 API 진입 |
| resource | 비용 최적화 중심 | 안정성 중심 |
| secret path | moment/dev 기준 | moment/prod 기준 |
| monitoring | 기능 검증 중심 | 운영 알림 기준 |

---

## 🖼️ 13. 이미지 태그 배포 구현

MoMent 애플리케이션 이미지는 GitHub Actions에서 빌드되어 ECR에 Push된다.

이후 GitOps values 파일의 image tag가 변경되고,  
ArgoCD가 변경된 Git 상태를 기준으로 EKS 배포를 동기화한다.

| 단계 | 구현 내용 |
|---|---|
| 1 | GitHub Actions에서 Backend, AI, Batch 이미지 빌드 |
| 2 | Amazon ECR에 이미지 Push |
| 3 | GitOps values 파일의 image tag 갱신 |
| 4 | ArgoCD가 Git 변경 감지 |
| 5 | ArgoCD Application이 OutOfSync 상태로 변경 |
| 6 | Sync 후 Deployment에 새 이미지 반영 |
| 7 | Kubernetes RollingUpdate로 Pod 교체 |
| 8 | rollout, Pod Ready, image tag 확인 |

이 구조를 통해 현재 EKS에 배포된 버전을 GitOps values 파일 기준으로 추적할 수 있다.

---

## 🔐 14. Secret Delivery 구현

MoMent는 Secret 원문을 Git에 저장하지 않는다.

Secret 원문은 AWS Secrets Manager에 저장하고,  
Kubernetes에는 External Secrets Operator를 통해 동기화한다.

GitOps에서는 Secret 값이 아니라 ExternalSecret manifest만 관리한다.

| 구성 | 역할 |
|---|---|
| AWS Secrets Manager | 실제 Secret 원문 저장 |
| External Secrets Operator | Secrets Manager 값을 Kubernetes Secret으로 동기화 |
| SecretStore 또는 ClusterSecretStore | Secret 조회 대상과 인증 방식 정의 |
| ExternalSecret | 어떤 AWS Secret을 어떤 Kubernetes Secret으로 만들지 정의 |
| IRSA | External Secrets Operator가 Secrets Manager를 조회할 수 있도록 권한 부여 |

구현 기준은 다음과 같다.

| 항목 | 구현 방식 |
|---|---|
| Secret 원문 | Git 저장 금지 |
| Secret 저장 위치 | AWS Secrets Manager |
| Kubernetes 전달 | ExternalSecret |
| AWS 권한 | external-secrets ServiceAccount IRSA |
| 환경 분리 | moment/dev, moment/prod Secret 경로 분리 |
| 배포 방식 | secret-delivery Application으로 GitOps 동기화 |

이 구조를 통해 Secret 값은 Git에 노출하지 않으면서도  
Secret 전달 구조 자체는 GitOps로 관리할 수 있게 하였다.

---

## 🚦 15. Ingress / ALB Controller 구현

MoMent의 외부 API 진입은 AWS Load Balancer Controller와 Kubernetes Ingress를 통해 구현하였다.

| 구성 | 역할 |
|---|---|
| AWS Load Balancer Controller | Kubernetes Ingress를 기반으로 AWS ALB 생성 및 관리 |
| Ingress | Host, Path, Service 라우팅 정의 |
| Service | Backend Pod로 트래픽 전달 |
| TargetGroup | ALB가 연결할 Kubernetes 대상 관리 |
| Security Group | ALB와 EKS 워크로드 간 접근 제어 |

Terraform은 ALB Controller에 필요한 IAM Role과 IRSA 기반 권한을 준비하고,  
GitOps는 ALB Controller와 Ingress 리소스를 클러스터에 배포한다.

| 영역 | 관리 주체 |
|---|---|
| EKS Cluster | Terraform |
| ALB Controller IAM Role | Terraform |
| ALB Controller ServiceAccount / Helm Values | GitOps |
| Ingress Manifest | GitOps |
| Backend Service | GitOps |
| Backend Deployment | GitOps |

Prod에서는 ALB Controller가 Ingress를 기준으로 ALB, TargetGroup, Listener를 구성하도록 구현하였다.

---

## 📊 16. Monitoring GitOps 구현

MoMent는 Kubernetes 내부 관측성 리소스도 GitOps로 구현하였다.

| 구성 | 역할 |
|---|---|
| Prometheus | EKS Pod, Node, Service 메트릭 수집 |
| Grafana | 대시보드 시각화 |
| Alertmanager | Prometheus Alert 라우팅 |
| ServiceMonitor | Backend API, AI Service metric endpoint 수집 |
| PrometheusRule | 장애 조건과 알림 규칙 정의 |
| Grafana Dashboard | Application, Business, Cluster Dashboard 구성 |

Monitoring을 별도 Application으로 분리한 이유는 다음과 같다.

| 이유 | 설명 |
|---|---|
| 운영 리소스 독립 관리 | 애플리케이션 배포와 관측성 배포를 분리 |
| 환경별 대시보드 분리 | Dev와 Prod Dashboard를 별도로 구성 |
| Alert Rule 변경 추적 | 알림 조건 변경 이력을 Git으로 관리 |
| 장애 대응 정합성 | 알림 기준과 Runbook을 함께 관리하기 쉬움 |
| 재현성 확보 | 클러스터 재구성 시 Monitoring 리소스도 동일하게 복구 가능 |

구현 과정에서 Grafana Dashboard는 별도 Application으로 분리하여  
Monitoring Stack과 Dashboard 변경을 독립적으로 관리할 수 있게 하였다.

---

## 🧪 17. Metrics Server / HPA GitOps 구현

Dev 환경에서는 HPA 검증을 위해 metrics-server를 GitOps로 구성하였다.

| 구성 | 설명 |
|---|---|
| metrics-server-dev | Dev EKS에 Metrics Server 배포 |
| HPA | Backend API CPU 사용률 기준 확장 검증 |
| kubectl top | Pod / Node 메트릭 수집 상태 확인 |

Metrics Server를 GitOps로 관리한 이유는 HPA가 Kubernetes metrics API를 필요로 하기 때문이다.

Dev 환경에서 먼저 metrics-server와 HPA 정합성을 검증한 뒤,  
운영 확장 기준을 판단할 수 있도록 구성하였다.

---

## 🧾 18. GitOps와 Terraform 책임 분리 구현

MoMent는 Terraform과 ArgoCD GitOps의 책임을 명확히 나누었다.

| 리소스 | Terraform | ArgoCD GitOps |
|---|---|---|
| VPC, Subnet, Route Table | 관리 | 관리하지 않음 |
| EKS Cluster | 관리 | 관리하지 않음 |
| Managed NodeGroup | 관리 | 관리하지 않음 |
| IAM Role, IAM Policy, IRSA | 관리 | 일부 ServiceAccount annotation 연계 |
| RDS, Redis, OpenSearch | 관리 | 관리하지 않음 |
| S3, SQS, EventBridge, Lambda | 관리 | 관리하지 않음 |
| Deployment, Service | 관리하지 않음 | 관리 |
| Ingress | 관리하지 않음 | 관리 |
| HPA | 관리하지 않음 | 관리 |
| ExternalSecret | 관리하지 않음 | 관리 |
| PrometheusRule | 관리하지 않음 | 관리 |
| Grafana Dashboard | 관리하지 않음 | 관리 |

Terraform은 AWS 기반 인프라를 만들고,  
ArgoCD는 EKS 내부 Kubernetes 리소스를 배포한다.

이 책임 분리를 통해 AWS 리소스 변경과 애플리케이션 배포 변경을 분리하여 관리할 수 있게 하였다.

---





<div align="center">

[◀ 🧱 Terraform IaC 구성](./Terraform-IaC-구성) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🔄 ArgoCD GitOps 구현 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [📊 Monitoring 구현 ▶](./Monitoring-구현)

</div>