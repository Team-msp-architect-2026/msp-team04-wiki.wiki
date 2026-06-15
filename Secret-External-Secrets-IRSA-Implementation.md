# 🔐 Secret / External Secrets / IRSA 구현

> 🔐 MoMent Secret 관리 및 Pod 권한 분리 구현 문서  
> 🧩 기준: AWS Secrets Manager + External Secrets Operator + IRSA  
> ☸️ 대상: Dev / Prod EKS 클러스터  
> ✅ 목적: Secret 원문 Git 저장 방지, ServiceAccount별 AWS 권한 분리, Kubernetes Secret 자동 동기화

---

## 🧭 0. 구현 요약

MoMent는 애플리케이션 설정값과 민감 정보를 Git Repository에 직접 저장하지 않도록 Secret 관리 구조를 분리하였다.

최종 구현은 다음 흐름을 기준으로 구성된다.

| 단계 | 구성 요소 | 역할 |
|---|---|---|
| 1 | AWS Secrets Manager | 민감 정보 원본 저장 |
| 2 | Terraform | Secrets Manager Secret, IAM Role, IRSA 권한 구성 |
| 3 | EKS OIDC Provider | Kubernetes ServiceAccount와 AWS IAM Role 연결 기반 제공 |
| 4 | IRSA | Pod 또는 Controller가 필요한 AWS 권한만 사용하도록 분리 |
| 5 | External Secrets Operator | Secrets Manager 값을 Kubernetes Secret으로 동기화 |
| 6 | Secret Delivery GitOps | 환경별 ExternalSecret 리소스를 ArgoCD로 배포 |
| 7 | Application Pod | Kubernetes Secret을 환경변수 또는 Secret 참조로 사용 |

---

## 🎯 1. 구현 목적

Secret / External Secrets / IRSA 구현의 핵심 목적은 단순히 Secret을 저장하는 것이 아니라, Secret 원본 저장 위치, Kubernetes 전달 방식, Pod 권한 범위를 분리하는 것이다.

### ✅ 1.1 해결하려는 문제

| 문제 | 기존 방식의 위험 | 구현 방향 |
|---|---|---|
| Git에 Secret 원문 저장 | Repository 유출 시 즉시 보안 사고 | Git에는 ExternalSecret 매니페스트만 저장 |
| kubectl secret 수동 생성 | 환경 재생성 시 누락 가능, 운영 추적 어려움 | ArgoCD 기반 Secret Delivery로 동기화 |
| Pod에 AWS Access Key 주입 | 키 탈취 위험, 회전 어려움 | IRSA로 ServiceAccount별 권한 부여 |
| 모든 Pod가 같은 권한 사용 | 권한 과다, 장애 영향 범위 증가 | Backend, AI, Batch, External Secrets, ALB Controller 권한 분리 |
| Dev / Prod Secret 혼재 | 운영 정보 오염 가능 | Secret 경로와 ExternalSecret을 환경별로 분리 |

---

## 🧭 2. 구현 방식 선택 배경

MoMent의 Secret 관리는 단순히 값을 숨기는 목적이 아니라, EKS 기반 운영 환경에서 다음 조건을 함께 만족해야 했다.

- Secret 원문을 Git Repository에 저장하지 않을 것
- Dev와 Prod Secret을 명확히 분리할 것
- Kubernetes Secret을 수동으로 만들지 않을 것
- EKS Pod에 AWS Access Key를 직접 넣지 않을 것
- Terraform과 GitOps로 재현 가능한 구조일 것
- 서비스별로 필요한 AWS 권한만 분리해서 부여할 것
- 운영 중 Secret 교체와 장애 원인 추적이 가능할 것

이 기준을 만족하기 위해 여러 방식을 비교한 뒤, 최종적으로 AWS Secrets Manager + External Secrets Operator + IRSA 조합을 선택하였다.

---

### 🔐 2.1 Secret 관리 방식 비교

| 방식 | 설명 | 장점 | 한계 | MoMent 적용 판단 |
|---|---|---|---|---|
| Kubernetes Secret 직접 생성 | kubectl secret 또는 YAML로 Secret 생성 | 가장 단순하고 빠름 | GitOps 재현성 낮음, 수동 작업 의존, Secret 원문 관리 위험 | 채택하지 않음 |
| ConfigMap / env 파일 사용 | 환경변수 파일 또는 ConfigMap에 설정 저장 | 구현이 쉬움 | 민감 정보 저장에 부적합, 보안 경계 약함 | 채택하지 않음 |
| Sealed Secrets | Secret을 암호화해 Git에 저장하고 Cluster에서 복호화 | GitOps 친화적 | 클러스터 키 관리 필요, AWS Secrets Manager와의 운영 연계 약함 | 채택하지 않음 |
| SOPS 기반 암호화 | YAML 또는 values 파일을 암호화해 Git에 저장 | Git 기반 관리 가능 | 팀원별 복호화 키 관리 부담, 운영 실수 가능성 있음 | 채택하지 않음 |
| AWS Secrets Manager 직접 SDK 호출 | 애플리케이션 코드가 AWS SDK로 Secret 조회 | AWS 관리형 Secret 사용 가능 | 애플리케이션 코드가 Secret 조회 책임을 가짐, 서비스별 구현 부담 증가 | 채택하지 않음 |
| Secret Store CSI Driver | Pod에 Secret을 Volume 형태로 Mount | AWS Secret 원본과 직접 연계 가능 | env 기반 애플리케이션 설정과 맞추기 번거로움, Kubernetes Secret 생성 흐름과 다름 | 채택하지 않음 |
| External Secrets Operator | AWS Secrets Manager 값을 Kubernetes Secret으로 동기화 | GitOps 친화적, Pod는 기존 Secret 참조 방식 유지, 운영 추적 쉬움 | Operator 설치와 IRSA 구성이 필요 | 최종 채택 |

---

### ✅ 2.2 AWS Secrets Manager를 선택한 이유

MoMent는 Secret 원본 저장소로 AWS Secrets Manager를 사용한다.

이유는 Secret 값을 Git이나 Kubernetes Manifest에 두지 않고, AWS 관리형 서비스에 분리해 저장하기 위해서이다.

| 선택 기준 | Secrets Manager 적용 이유 |
|---|---|
| Secret 원본 분리 | Git Repository와 Kubernetes Manifest에서 Secret 원문 제거 가능 |
| 환경 분리 | moment/dev, moment/prod, moment/network 경로로 Secret 구분 가능 |
| AWS IAM 연계 | IAM Policy로 Secret 경로별 접근 제어 가능 |
| 운영 추적성 | Secret 목록과 변경 대상을 AWS 콘솔과 CLI에서 확인 가능 |
| External Secrets 연계 | External Secrets Operator가 remoteRef로 Secret 값을 동기화 가능 |
| 재구성 가능성 | Terraform으로 Secret 저장소와 권한 구조를 관리 가능 |

MoMent에서는 Dev와 Prod Secret을 같은 이름으로 섞지 않고, 다음처럼 환경별 경로를 분리하였다.

| 환경 | Secret Prefix | 예시 |
|---|---|---|
| Dev | moment/dev | moment/dev/backend-api |
| Prod | moment/prod | moment/prod/backend-api |
| Network | moment/network | moment/network/openvpn-client-profile |

이 구조를 통해 Dev 워크로드가 Prod Secret을 참조하지 않도록 경계를 분리하였다.

---

### ✅ 2.3 External Secrets Operator를 선택한 이유

External Secrets Operator는 AWS Secrets Manager의 Secret을 Kubernetes Secret으로 동기화하는 역할을 한다.

MoMent에서는 애플리케이션이 AWS Secrets Manager를 직접 호출하지 않고, External Secrets Operator가 Secret을 가져와 Namespace 내부 Kubernetes Secret으로 생성하도록 구현하였다.

| 선택 기준 | External Secrets Operator 적용 이유 |
|---|---|
| GitOps 정합성 | Git에는 ExternalSecret 리소스만 저장하고 Secret 원문은 저장하지 않음 |
| 수동 작업 제거 | kubectl secret create 없이 ArgoCD Sync로 Secret 전달 가능 |
| 애플리케이션 변경 최소화 | Pod는 일반 Kubernetes Secret을 참조하므로 기존 envFrom, secretRef 방식 사용 가능 |
| 환경별 분리 | Dev와 Prod ExternalSecret 매니페스트를 분리해 관리 가능 |
| 운영 확인 용이 | ExternalSecret 상태, Kubernetes Secret 생성 여부로 장애 원인 추적 가능 |
| 권한 집중 | Secrets Manager 조회 권한을 External Secrets Operator ServiceAccount에 집중 가능 |

이 방식은 GitOps 운영과 잘 맞는다.

Terraform은 AWS 영역의 Secret 저장소와 IAM 권한을 만들고, ArgoCD는 Kubernetes 영역의 ExternalSecret 리소스를 배포한다.

즉, AWS 리소스와 Kubernetes 리소스의 책임이 분리된다.

---

### ✅ 2.4 IRSA를 선택한 이유

IRSA는 IAM Roles for Service Accounts의 약자이며, EKS Pod가 AWS 권한을 사용할 때 Access Key를 직접 주입하지 않고 Kubernetes ServiceAccount와 AWS IAM Role을 연결하는 방식이다.

MoMent에서는 External Secrets Operator, Backend API, AI Service, Batch Job, AWS Load Balancer Controller에 각각 필요한 권한을 분리하기 위해 IRSA를 사용하였다.

| 비교 방식 | 설명 | 한계 |
|---|---|---|
| Pod에 AWS Access Key 주입 | Access Key와 Secret Key를 환경변수로 전달 | 키 유출 위험, 회전 어려움, 권한 추적 어려움 |
| Node IAM Role 공유 | EKS NodeGroup Role에 모든 권한 부여 | 같은 Node 위 Pod들이 과도한 권한을 공유할 수 있음 |
| 단일 IAM Role 사용 | 여러 워크로드가 하나의 Role 사용 | 서비스별 최소 권한 분리 어려움 |
| IRSA 사용 | ServiceAccount별 IAM Role 연결 | 초기 구성은 복잡하지만 최소 권한과 추적성이 좋음 |

MoMent는 Secret 관리와 AWS 리소스 접근을 서비스별로 분리해야 하므로 IRSA를 선택하였다.

| ServiceAccount | 권한 분리 이유 |
|---|---|
| external-secrets | Secrets Manager 조회 권한만 필요 |
| backend-api | Backend API 실행에 필요한 AWS 리소스 접근만 필요 |
| ai-service | AI Service 실행에 필요한 권한만 필요 |
| batch-job | S3 Raw, SQS, 공공데이터 처리 권한이 필요 |
| aws-load-balancer-controller | ALB, TargetGroup, Listener 관리 권한이 필요 |

이 구조를 통해 특정 서비스 권한 문제가 발생해도 전체 Pod나 Node 권한으로 번지지 않도록 하였다.

---

## ⚖️ 3. 최종 방식 선택 비교

MoMent의 최종 Secret 관리 방식은 다음 기준으로 결정하였다.

| 평가 기준 | Kubernetes Secret 직접 생성 | Sealed Secrets | SOPS | Secret Store CSI Driver | Secrets Manager + ESO + IRSA |
|---|---|---|---|---|---|
| Secret 원문 Git 미저장 | 낮음 | 중간 | 중간 | 높음 | 높음 |
| GitOps 재현성 | 낮음 | 높음 | 높음 | 중간 | 높음 |
| AWS IAM 연계 | 낮음 | 낮음 | 중간 | 높음 | 높음 |
| Pod Access Key 제거 | 별도 구성 필요 | 별도 구성 필요 | 별도 구성 필요 | 가능 | 가능 |
| ServiceAccount별 권한 분리 | 낮음 | 낮음 | 낮음 | 가능 | 높음 |
| Dev / Prod Secret 분리 | 수동 관리 필요 | 가능 | 가능 | 가능 | 높음 |
| 운영 추적성 | 낮음 | 중간 | 중간 | 중간 | 높음 |
| 구현 정합성 | 낮음 | 중간 | 중간 | 중간 | 높음 |

최종적으로 MoMent는 다음 이유로 AWS Secrets Manager + External Secrets Operator + IRSA 방식을 선택하였다.

| 선택 이유 | 설명 |
|---|---|
| AWS 관리형 Secret 저장소 사용 | Secret 원본을 AWS Secrets Manager에 저장하여 Git과 분리 |
| GitOps 운영과 정합성 | ExternalSecret 매니페스트만 Git에 저장하고 ArgoCD로 배포 |
| 수동 Secret 생성 제거 | kubectl secret 방식 없이 재현 가능한 Secret Delivery 구성 |
| Pod 권한 최소화 | IRSA로 ServiceAccount별 IAM Role 분리 |
| 환경 분리 명확 | moment/dev, moment/prod 경로로 Secret 책임 분리 |
| 장애 추적 가능 | ExternalSecret 상태, Kubernetes Secret 생성 여부, Pod Event를 순서대로 확인 가능 |
| 실무 운영 방식과 유사 | EKS 환경에서 Secret 원본, 전달, 권한을 분리하는 구조로 운영 가능 |

---

## 🧩 4. MoMent에 적합했던 이유

MoMent는 EKS, ArgoCD, Terraform을 함께 사용하는 구조이다.

따라서 Secret 관리도 단순 수동 생성 방식이 아니라, 인프라 코드와 GitOps 흐름에 맞아야 했다.

### 📌 4.1 Terraform과 잘 맞는 이유

| 항목 | 설명 |
|---|---|
| Secrets Manager 생성 | Terraform으로 Secret 저장소를 생성하고 환경별 이름을 관리 가능 |
| IAM Role 생성 | ServiceAccount별 IAM Role을 코드로 관리 가능 |
| IAM Policy 관리 | Secret 경로, S3, SQS, ALB 권한을 명시적으로 관리 가능 |
| OIDC Trust Policy | EKS OIDC Provider와 ServiceAccount 연결 조건을 코드로 관리 가능 |
| 출력값 연계 | IRSA Role ARN을 GitOps values에 반영 가능 |

---

### 📌 4.2 ArgoCD와 잘 맞는 이유

| 항목 | 설명 |
|---|---|
| ExternalSecret 배포 | Secret 원문 없이 ExternalSecret 리소스만 GitOps로 배포 가능 |
| 환경별 App 분리 | external-secrets-dev, secret-delivery-dev, external-secrets-prod, secret-delivery-prod로 분리 가능 |
| 상태 확인 | ArgoCD에서 Sync, Health 상태를 확인 가능 |
| 재현성 | 클러스터 재구성 후에도 같은 매니페스트로 Secret 전달 구조 복구 가능 |

---

### 📌 4.3 EKS 운영과 잘 맞는 이유

| 항목 | 설명 |
|---|---|
| ServiceAccount 중심 권한 | Pod 단위 권한을 Kubernetes ServiceAccount와 연결 가능 |
| Node 권한 과다 방지 | Node IAM Role에 애플리케이션 권한을 몰아주지 않음 |
| Namespace 분리와 연계 | moment-backend, moment-ai, moment-batch, monitoring Namespace별 Secret 전달 가능 |
| Pod 기동 방식 유지 | 애플리케이션은 Kubernetes Secret을 참조하므로 코드 변경 부담이 적음 |

---

## 🧱 5. 전체 구현 구조

Secret은 AWS Secrets Manager에 저장하고, EKS 내부에서는 External Secrets Operator가 해당 값을 읽어 Kubernetes Secret으로 변환한다.

Pod가 AWS Secrets Manager에 직접 접근하는 구조가 아니라, External Secrets Operator가 IRSA 권한으로 Secrets Manager를 조회하고 Kubernetes Secret을 생성하는 구조이다.

### 🗺️ 5.1 Secret 전달 흐름

| 순서 | 흐름 | 설명 |
|---|---|---|
| 1 | Terraform → AWS Secrets Manager | 환경별 Secret 저장소 생성 |
| 2 | Terraform → IAM Role | External Secrets Operator용 IAM Role 생성 |
| 3 | IAM Role → EKS OIDC Provider | ServiceAccount와 IAM Role을 신뢰 관계로 연결 |
| 4 | ArgoCD → External Secrets Operator | ESO Controller 배포 |
| 5 | ArgoCD → Secret Delivery | ExternalSecret 리소스 배포 |
| 6 | ExternalSecret → Secrets Manager | remoteRef 기준으로 원본 Secret 조회 |
| 7 | External Secrets Operator → Kubernetes Secret | Namespace 내부 Secret 자동 생성 |
| 8 | Application Pod → Kubernetes Secret | 애플리케이션 컨테이너에서 Secret 사용 |

---

## 📦 6. 구현 대상 Secret

MoMent는 Secret을 환경과 목적에 따라 나누어 관리한다.

### 🔐 6.1 애플리케이션 Secret

| 환경 | Secret 경로 | 사용 대상 | 설명 |
|---|---|---|---|
| Dev | moment/dev/backend-api | backend-api | Dev Backend API 실행 설정 |
| Dev | moment/dev/ai-service | ai-service | Dev AI Service 실행 설정 |
| Dev | moment/dev/batch-job | batch-job | Dev Batch Worker 실행 설정 |
| Prod | moment/prod/backend-api | backend-api | Prod Backend API 실행 설정 |
| Prod | moment/prod/ai-service | ai-service | Prod AI Service 실행 설정 |
| Prod | moment/prod/batch-job | batch-job | Prod Batch Worker 실행 설정 |

### 📥 6.2 공공데이터 수집 Secret

| 환경 | Secret 경로 | 사용 대상 | 설명 |
|---|---|---|---|
| Dev | moment/dev/public-data/seoul-openapi | Lambda Collector 또는 Batch | 서울시 공공데이터 API 연동 정보 |
| Dev | moment/dev/public-data/data-go-kr | Lambda Collector 또는 Batch | 공공데이터 포털 API 연동 정보 |
| Dev | moment/dev/public-data/source-config | Data Pipeline | 공공데이터 수집 소스 설정 |
| Prod | moment/prod/public-data/seoul-openapi | Lambda Collector 또는 Batch | 운영 서울시 공공데이터 API 연동 정보 |
| Prod | moment/prod/public-data/data-go-kr | Lambda Collector 또는 Batch | 운영 공공데이터 포털 API 연동 정보 |
| Prod | moment/prod/public-data/source-config | Data Pipeline | 운영 공공데이터 수집 소스 설정 |

### 📊 6.3 모니터링 알림 Secret

| 환경 | Secret 경로 | 사용 대상 | 설명 |
|---|---|---|---|
| Dev | moment/dev/monitoring/slack-alert-webhook | Alertmanager 또는 Slack 알림 Lambda | Dev 알림 채널 Webhook |
| Prod | moment/prod/monitoring/slack-alert-webhook | Alertmanager 또는 Slack 알림 Lambda | Prod 알림 채널 Webhook |

### 🌐 6.4 Network Secret

| 구분 | Secret 경로 | 사용 대상 | 설명 |
|---|---|---|---|
| Network | moment/network/openvpn-client-profile | 운영자 VPN 접근 | OpenVPN Client Profile 보존용 Secret |

---

## ☸️ 7. Kubernetes Namespace 기준

Secret은 애플리케이션이 실행되는 Namespace에 맞춰 전달된다.

| Namespace | 주요 워크로드 | Secret 사용 방식 |
|---|---|---|
| moment-backend | Backend API | backend-api Secret 참조 |
| moment-ai | AI Service | ai-service Secret 참조 |
| moment-batch | Batch Worker | batch-job 및 public-data Secret 참조 |
| monitoring | Prometheus, Grafana, Alertmanager | Slack 알림 Secret 참조 |
| external-secrets | External Secrets Operator | Secrets Manager 조회 권한 사용 |
| kube-system | AWS Load Balancer Controller | ALB 관리용 IRSA 사용 |

---

## 🧩 8. External Secrets Operator 구현

External Secrets Operator는 AWS Secrets Manager의 값을 Kubernetes Secret으로 동기화하는 Controller이다.

MoMent에서는 Secret 원문을 GitOps Repository에 저장하지 않고, ExternalSecret 리소스만 Git에 저장한다.

### 🔄 8.1 동기화 구조

| 구성 요소 | 역할 |
|---|---|
| External Secrets Operator | Secrets Manager 값을 읽어 Kubernetes Secret 생성 |
| SecretStore 계층 | AWS Secrets Manager 접근 방식 정의 |
| ExternalSecret | 어떤 Secrets Manager 값을 어떤 Kubernetes Secret으로 만들지 정의 |
| Kubernetes Secret | 실제 Pod가 참조하는 Secret |
| ArgoCD Secret Delivery App | ExternalSecret 리소스를 GitOps 방식으로 배포 |

### ✅ 8.2 구현 원칙

| 원칙 | 설명 |
|---|---|
| Secret 원문 Git 저장 금지 | Git에는 Secret 값이 아니라 참조 정보만 저장 |
| 수동 kubectl secret 금지 | 재현 가능한 GitOps 방식으로 Secret 전달 |
| 환경별 Secret 분리 | Dev와 Prod Secret 경로를 분리 |
| Namespace별 Secret 생성 | 워크로드가 필요한 Namespace에만 Secret 생성 |
| Controller 권한 집중 | Secrets Manager 조회 권한은 External Secrets Operator에 부여 |
| Pod 권한 최소화 | 애플리케이션 Pod는 AWS Secret 원본에 직접 접근하지 않음 |

---

## 🪪 9. IRSA 구현

IRSA는 IAM Roles for Service Accounts의 약자이며, EKS Pod가 AWS 권한을 사용할 때 Access Key를 직접 주입하지 않고 ServiceAccount와 IAM Role을 연결하는 방식이다.

MoMent에서는 EKS OIDC Provider를 기반으로 ServiceAccount별 IAM Role을 분리하였다.

### 🔐 9.1 IRSA 적용 대상

| ServiceAccount | Namespace | 주요 역할 | 권한 목적 |
|---|---|---|---|
| external-secrets | external-secrets | External Secrets Operator | AWS Secrets Manager 조회 |
| backend-api | moment-backend | Backend API | Backend에서 필요한 AWS 리소스 접근 |
| ai-service | moment-ai | AI Service | AI Service에서 필요한 AWS 리소스 접근 |
| batch-job | moment-batch | Batch Worker | S3 Raw, SQS, Data Pipeline 관련 접근 |
| aws-load-balancer-controller | kube-system | ALB Controller | ALB, TargetGroup, Listener, Ingress 관리 |

---

## 🏗️ 10. Terraform 구현 구성

Secret과 IRSA는 Terraform 코드에서 환경별로 구성된다.

### 📁 10.1 주요 Terraform 모듈

| 모듈 | 역할 |
|---|---|
| terraform/modules/external-secrets-irsa | External Secrets Operator용 IRSA Role 구성 |
| terraform/modules/workload-irsa | Backend, AI, Batch 등 워크로드용 IRSA Role 구성 |
| terraform/modules/iam | IAM Policy, IAM Role 공통 구성 |
| terraform/modules/data-pipeline | 공공데이터 수집 Lambda, S3, SQS와 관련된 권한 구성 |
| terraform/modules/openvpn | OpenVPN 운영 접근 구성 및 Client Profile Secret 연계 |
| terraform/environments/dev | Dev 환경 Secret, IRSA, EKS 연계 구성 |
| terraform/environments/prod | Prod 환경 Secret, IRSA, EKS 연계 구성 |
| terraform/environments/network | Network VPC 및 OpenVPN 관련 Secret 보존 구성 |

### ⚙️ 10.2 Terraform에서 담당하는 영역

| 영역 | Terraform 담당 |
|---|---|
| Secrets Manager | Secret 저장소 생성 및 환경별 경로 관리 |
| IAM Role | ServiceAccount별 IAM Role 생성 |
| IAM Policy | 필요한 AWS 리소스 접근 권한 정의 |
| OIDC Trust Policy | EKS OIDC Provider와 ServiceAccount 연결 |
| IRSA Annotation 값 | GitOps values에서 사용할 Role ARN 출력 또는 전달 |
| Data Pipeline 권한 | Lambda, S3, SQS 접근 권한 구성 |
| OpenVPN Secret | VPN Client Profile Secret 보존 |

---

## 🚀 11. GitOps 구현 구성

Terraform이 AWS 리소스와 IAM 권한을 만든 뒤, Kubernetes 리소스는 GitOps Repository를 통해 배포된다.

### 📦 11.1 ArgoCD Application 구성

| Application | 환경 | 역할 |
|---|---|---|
| external-secrets-dev | Dev | Dev EKS에 External Secrets Operator 배포 |
| secret-delivery-dev | Dev | Dev ExternalSecret 리소스 배포 |
| external-secrets-prod | Prod | Prod EKS에 External Secrets Operator 배포 |
| secret-delivery-prod | Prod | Prod ExternalSecret 리소스 배포 |

### 🧭 11.2 GitOps 흐름

| 순서 | 구성 | 설명 |
|---|---|---|
| 1 | Terraform Apply | Secrets Manager, IAM Role, IRSA 구성 |
| 2 | GitOps Values 반영 | ServiceAccount annotation 또는 Secret 참조 정보 반영 |
| 3 | ArgoCD Sync | external-secrets App 동기화 |
| 4 | ESO Controller Ready | External Secrets Operator 실행 |
| 5 | ArgoCD Sync | secret-delivery App 동기화 |
| 6 | ExternalSecret 생성 | 환경별 Secret 참조 리소스 생성 |
| 7 | Kubernetes Secret 생성 | ESO가 Secrets Manager 값을 읽어 Secret 생성 |
| 8 | Application Rollout | Pod가 Secret을 참조하여 기동 |

---

## 🔄 12. Secret Delivery 구현 흐름

Secret Delivery는 ExternalSecret 리소스를 환경별로 배포하는 계층이다.

### 🧩 12.1 Dev Secret Delivery

| 대상 | 설명 |
|---|---|
| backend-api | moment/dev/backend-api 기반 Secret 전달 |
| ai-service | moment/dev/ai-service 기반 Secret 전달 |
| batch-job | moment/dev/batch-job 기반 Secret 전달 |
| public-data | moment/dev/public-data 경로 기반 Secret 전달 |
| monitoring | moment/dev/monitoring/slack-alert-webhook 기반 알림 Secret 전달 |

### 🧩 12.2 Prod Secret Delivery

| 대상 | 설명 |
|---|---|
| backend-api | moment/prod/backend-api 기반 Secret 전달 |
| ai-service | moment/prod/ai-service 기반 Secret 전달 |
| batch-job | moment/prod/batch-job 기반 Secret 전달 |
| public-data | moment/prod/public-data 경로 기반 Secret 전달 |
| monitoring | moment/prod/monitoring/slack-alert-webhook 기반 알림 Secret 전달 |

---

## 🛡️ 13. 보안 구현 기준

Secret / External Secrets / IRSA 구현은 다음 보안 기준을 따른다.

| 기준 | 구현 내용 |
|---|---|
| Secret 원문 분리 | Secret 값은 AWS Secrets Manager에 저장 |
| Git 저장 최소화 | Git에는 Secret 값 대신 ExternalSecret 참조만 저장 |
| 수동 Secret 생성 배제 | kubectl secret create 방식 대신 ArgoCD 기반 동기화 |
| 환경 분리 | Dev와 Prod Secret 경로 분리 |
| 권한 분리 | ServiceAccount별 IAM Role 분리 |
| 최소 권한 | 필요한 AWS 서비스와 Secret 경로 중심으로 권한 제한 |
| 키 주입 방지 | Pod에 AWS Access Key, Secret Access Key 직접 주입하지 않음 |
| 재현 가능성 | Terraform과 GitOps로 동일 구조 재생성 가능 |

---

## 🔍 14. 구현 검증 기준

Secret / External Secrets / IRSA는 단순히 리소스가 생성되는 것만으로 완료되지 않는다.

아래 흐름이 모두 정상이어야 구현 완료로 본다.

### ✅ 14.1 AWS 영역 검증

| 검증 항목 | 확인 기준 |
|---|---|
| Secrets Manager Secret 존재 | Dev, Prod, Network Secret 경로 확인 |
| IAM Role 생성 | external-secrets, backend-api, ai-service, batch-job, alb-controller Role 확인 |
| Trust Policy 확인 | EKS OIDC Provider와 ServiceAccount 조건 확인 |
| IAM Policy 확인 | 필요한 Secrets Manager, S3, SQS, ALB 관련 권한 범위 확인 |
| RDS Secret 연계 | RDS 접속 정보가 ExternalSecret 대상 Secret과 연결되는지 확인 |

### ✅ 14.2 Kubernetes 영역 검증

| 검증 항목 | 확인 기준 |
|---|---|
| external-secrets App 상태 | ArgoCD Synced, Healthy |
| secret-delivery App 상태 | ArgoCD Synced, Healthy |
| ESO Controller Ready | external-secrets Namespace의 Pod Ready |
| ExternalSecret 상태 | Ready 또는 SecretSynced 상태 |
| Kubernetes Secret 생성 | 대상 Namespace에 Secret 자동 생성 |
| Application Pod 기동 | Secret 참조 오류 없이 Backend, AI, Batch Pod Ready |

### ✅ 14.3 운영 검증

| 검증 항목 | 확인 기준 |
|---|---|
| Secret 원문 Git 미포함 | Repository에 민감값이 직접 저장되지 않음 |
| 수동 Secret 의존 제거 | kubectl secret으로 만든 임시 Secret 없이 재기동 가능 |
| Pod 재시작 검증 | Secret 참조 기반으로 Pod 재기동 성공 |
| 환경 분리 검증 | Dev Pod가 Prod Secret 경로를 참조하지 않음 |
| 알림 Secret 검증 | Slack Webhook Secret 기반 알림 경로 유지 |

---

## ⚠️ 15. 운영 시 주의사항

| 주의사항 | 설명 |
|---|---|
| Secret 값 변경 시 | Secrets Manager 값을 수정한 뒤 ExternalSecret 동기화 상태 확인 필요 |
| Secret 이름 변경 시 | ExternalSecret, Helm values, Deployment Secret 참조를 함께 수정해야 함 |
| IRSA Role 변경 시 | ServiceAccount annotation과 Trust Policy 조건을 같이 확인해야 함 |
| Namespace 변경 시 | ServiceAccount subject 조건이 달라지므로 IRSA 재검증 필요 |
| Prod Secret 교체 시 | Pod 재기동, ExternalSecret Ready, Application Health까지 함께 확인 |
| 수동 Secret 생성 금지 | 임시 조치로 kubectl secret을 만들면 GitOps 재현성이 깨짐 |

---

## 🧯 16. 장애 상황별 확인 포인트

| 증상 | 우선 확인 대상 | 원인 후보 |
|---|---|---|
| Pod가 Secret을 못 읽음 | Kubernetes Secret 존재 여부 | ExternalSecret 미동기화, Secret 이름 불일치 |
| ExternalSecret Not Ready | ExternalSecret 상태 메시지 | remoteRef 경로 오류, IAM 권한 부족 |
| ESO Controller 권한 오류 | external-secrets ServiceAccount, IAM Role | IRSA annotation 누락, Trust Policy 불일치 |
| AWS AccessDenied | IAM Policy, Secret ARN | Secrets Manager 접근 범위 부족 |
| Prod만 Secret 오류 | Prod Secret 경로, Prod values | Dev와 Prod 경로 혼동 |
| Pod 재기동 후 실패 | Deployment envFrom 또는 secretRef | Kubernetes Secret 이름 변경 또는 key 불일치 |
| ALB Controller 권한 오류 | aws-load-balancer-controller IRSA | ALB 관련 IAM Policy 누락 또는 annotation 문제 |


---

<div align="center">

[◀ ☁️ 인프라 설계](./인프라-설계) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🔐 Secret / External Secrets / IRSA 구현 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🚨 장애 주입 / 복구 검증 ▶

</div>