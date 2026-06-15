# 🌐 ALB Ingress / Domain 연동 구현

> 🌐 MoMent API 도메인 진입 경로 구현 문서  
> ☸️ 기준: EKS + AWS Load Balancer Controller + Kubernetes Ingress  
> 🛡️ Edge 구성: Route53 + CloudFront + WAF + ACM  
> ✅ 최종 API 도메인: https://api.moment-team04.click

---

## 🧭 0. 구현 요약

MoMent는 모바일 앱에서 Backend API로 접근할 때 AWS ALB DNS를 직접 사용하지 않고, 고정 API 도메인을 통해 진입하도록 구성하였다.

최종 사용자 요청 흐름은 다음 구조를 따른다.

| 단계 | 구성 요소 | 역할 |
|---|---|---|
| 1 | Mobile App | 사용자가 MoMent 앱에서 API 요청 |
| 2 | api.moment-team04.click | 프론트엔드에서 사용하는 고정 API 도메인 |
| 3 | Route53 | API 도메인 DNS 관리 |
| 4 | CloudFront | API Edge 진입점 |
| 5 | WAF | 비정상 요청 및 웹 공격 필터링 |
| 6 | ACM | HTTPS 인증서 기반 TLS 처리 |
| 7 | ALB | EKS Ingress로 들어오는 외부 요청 수신 |
| 8 | Kubernetes Ingress | Host / Path 기준으로 Service 라우팅 |
| 9 | backend-api Service | Backend Pod로 트래픽 전달 |
| 10 | backend-api Pod | 실제 API 요청 처리 |

---

## 🎯 1. 구현 목적

ALB Ingress / Domain 연동의 목적은 단순히 API를 외부에 노출하는 것이 아니라, 사용자 진입 경로를 안정적이고 운영 가능한 구조로 만드는 것이다.

### ✅ 1.1 해결하려는 문제

| 문제 | 직접 노출 방식의 한계 | 구현 방향 |
|---|---|---|
| ALB DNS 직접 사용 | ALB 재생성 시 DNS 변경 가능 | 고정 API 도메인 사용 |
| Ingress 단독 노출 | WAF, Edge, TLS 정책 분리 어려움 | CloudFront + WAF + ACM 앞단 구성 |
| 수동 ALB 생성 | Kubernetes 리소스와 불일치 가능 | AWS Load Balancer Controller로 자동 생성 |
| 수동 DNS 변경 | ALB 변경 시 운영 실수 가능 | Route53 / ExternalDNS 기반 자동화 |
| Dev / Prod 혼동 | 환경별 API 진입 경로 혼재 가능 | Dev / Prod 도메인과 Ingress values 분리 |
| 프론트 설정 변경 반복 | ALB 변경마다 앱 환경변수 수정 필요 | 프론트는 api.moment-team04.click만 사용 |

---

## 🧭 2. 구현 방식 선택 배경

MoMent는 EKS 기반으로 Backend API를 운영한다.

EKS 내부 서비스는 기본적으로 Cluster 내부에서만 접근 가능하기 때문에, 외부 사용자 요청을 Pod까지 전달하기 위한 진입 계층이 필요하다.

이때 단순히 Service Type LoadBalancer만 사용하는 방식이 아니라, AWS Load Balancer Controller와 Kubernetes Ingress를 사용하였다.

또한 최종 사용자 API 도메인은 ALB DNS가 아니라 api.moment-team04.click로 고정하였다.

---

### ⚖️ 2.1 외부 노출 방식 비교

| 방식 | 설명 | 장점 | 한계 | MoMent 적용 판단 |
|---|---|---|---|---|
| NodePort | Node의 고정 포트로 외부 노출 | 단순함 | 운영 보안에 부적합, ALB/WAF/TLS 연계 어려움 | 채택하지 않음 |
| Service Type LoadBalancer | Service마다 Load Balancer 생성 | 설정이 단순함 | 서비스 단위 ALB 관리로 확장성 낮음, Ingress 라우팅 제어 부족 | 채택하지 않음 |
| NGINX Ingress Controller | NGINX 기반 Ingress 진입 | Kubernetes 친화적 | AWS ALB, TargetGroup, WAF 연계가 직접적이지 않음 | 채택하지 않음 |
| AWS Load Balancer Controller + Ingress | Ingress 리소스를 기준으로 ALB 자동 생성 | AWS ALB와 EKS 연동 정합성 높음 | Controller와 IRSA 구성이 필요 | 최종 채택 |
| API Gateway | API 관리형 진입 계층 | 인증, throttling 등 API 관리 기능 강함 | EKS Ingress / ALB 구조와 중복, 비용과 구성 복잡도 증가 | 채택하지 않음 |

---

### ✅ 2.2 AWS Load Balancer Controller를 선택한 이유

AWS Load Balancer Controller는 Kubernetes Ingress 리소스를 AWS ALB로 변환해주는 Controller이다.

MoMent에서는 EKS의 Backend API를 외부에 노출할 때, Kubernetes 선언형 리소스와 AWS ALB를 일치시키기 위해 이 방식을 선택하였다.

| 선택 기준 | 적용 이유 |
|---|---|
| EKS 정합성 | Kubernetes Ingress를 기준으로 ALB가 생성되어 EKS 운영 흐름과 맞음 |
| GitOps 연계 | Ingress 설정을 Helm Values와 ArgoCD로 관리 가능 |
| AWS 연동성 | ALB, TargetGroup, Listener, Security Group 구성을 AWS 리소스와 직접 연동 |
| 운영 추적성 | Ingress, Service, TargetGroup, ALB 상태를 순서대로 추적 가능 |
| 권한 분리 | aws-load-balancer-controller ServiceAccount에 IRSA 적용 가능 |
| 환경 분리 | Dev / Prod Ingress와 ALB를 각각 분리 가능 |

---

### ✅ 2.3 Ingress를 선택한 이유

MoMent는 Backend API를 Kubernetes Deployment와 Service로 실행하고, 외부 요청은 Ingress를 통해 Service로 전달한다.

Ingress를 사용하면 Host, Path, Health Check, ALB Annotation을 Kubernetes Manifest 기준으로 관리할 수 있다.

| 항목 | Ingress 적용 이유 |
|---|---|
| 라우팅 관리 | Host와 Path 기준으로 Backend Service에 트래픽 전달 가능 |
| ALB Annotation | Scheme, Target Type, Health Check Path 등을 Manifest에서 관리 가능 |
| GitOps 관리 | Ingress 변경을 Git 기반으로 추적 가능 |
| 환경별 분리 | Dev / Prod values에서 Ingress 설정 분리 가능 |
| 장애 분석 | Ingress Address, Service Endpoint, Pod Ready 상태를 순서대로 검증 가능 |

---

### ✅ 2.4 CloudFront + WAF + ACM을 앞단에 둔 이유

ALB만으로도 외부 API 노출은 가능하다.

하지만 MoMent는 최종 API 도메인 앞단에 CloudFront, WAF, ACM을 배치하였다.

| 구성 요소 | 선택 이유 |
|---|---|
| Route53 | moment-team04.click 도메인과 api 서브도메인 관리 |
| CloudFront | API Edge 진입점으로 고정 도메인 연결 |
| WAF | 비정상 요청과 웹 공격 필터링 |
| ACM | api.moment-team04.click HTTPS 인증서 관리 |
| ALB | EKS Ingress로 트래픽 전달하는 Origin 역할 |

이 구조에서는 사용자가 직접 ALB DNS를 호출하지 않는다.

사용자는 항상 api.moment-team04.click로 접근하고, 내부적으로 CloudFront가 ALB Origin으로 요청을 전달한다.

---

### ✅ 2.5 고정 도메인을 선택한 이유

ALB는 Kubernetes Ingress 변경, 클러스터 재구성, 리소스 재생성 상황에서 DNS가 바뀔 수 있다.

따라서 프론트엔드가 ALB DNS를 직접 바라보면, ALB 변경 시 앱 설정까지 같이 바꿔야 한다.

MoMent에서는 프론트엔드 API Base URL을 api.moment-team04.click로 고정하여 이 문제를 줄였다.

| 비교 방식 | 한계 | 최종 판단 |
|---|---|---|
| ALB DNS 직접 사용 | ALB 재생성 시 주소 변경, 프론트 설정 변경 필요 | 채택하지 않음 |
| Route53에서 ALB 직접 Alias | 단순하지만 WAF / Edge / TLS 정책 분리가 약함 | 일부 환경 검증용으로만 적합 |
| CloudFront 앞단 고정 도메인 | 사용자 도메인 고정, WAF / ACM / Edge 구성 가능 | 최종 채택 |
| ExternalDNS 기반 Origin 안정화 | ALB 변경 시 Origin용 DNS를 자동 갱신 가능 | ALB 변경 대응 구조로 적용 |

---

## 🧱 3. 전체 구현 구조

MoMent의 ALB Ingress / Domain 연동은 AWS 리소스와 Kubernetes 리소스가 함께 동작하는 구조이다.

Terraform은 Route53, CloudFront, WAF, ACM, IAM, IRSA 등 AWS 기반 리소스를 구성한다.

GitOps는 AWS Load Balancer Controller, Backend Ingress, Service, Deployment를 EKS에 배포한다.

### 🗺️ 3.1 최종 요청 흐름

| 순서 | 흐름 | 설명 |
|---|---|---|
| 1 | Mobile App → api.moment-team04.click | 앱에서 고정 API 도메인으로 요청 |
| 2 | api.moment-team04.click → Route53 | DNS 질의 |
| 3 | Route53 → CloudFront | API 도메인을 CloudFront로 연결 |
| 4 | CloudFront → WAF | 요청 필터링 |
| 5 | CloudFront → ACM | HTTPS 인증서 기반 TLS 처리 |
| 6 | CloudFront → ALB Origin | EKS Ingress용 ALB로 요청 전달 |
| 7 | ALB → Kubernetes Ingress | Host / Path 기준 라우팅 |
| 8 | Ingress → backend-api Service | Service로 트래픽 전달 |
| 9 | Service → backend-api Pod | 실제 Backend API Pod에서 요청 처리 |

---

## 🌐 4. Domain 구현

최종 API 도메인은 api.moment-team04.click이다.

이 도메인은 프론트엔드 모바일 앱에서 사용하는 고정 API Endpoint이다.

### 📌 4.1 도메인 구성

| 항목 | 값 |
|---|---|
| Root Domain | moment-team04.click |
| API Domain | api.moment-team04.click |
| 목적 | Mobile App에서 Backend API 호출 |
| 최종 사용자 접근 | https://api.moment-team04.click |
| DNS 관리 | Route53 |
| Edge 진입 | CloudFront |
| TLS 인증서 | ACM |
| API Origin | Prod ALB |

---

### 🧩 4.2 도메인을 ALB DNS 대신 사용하는 이유

| 항목 | ALB DNS 직접 사용 | API Domain 사용 |
|---|---|---|
| 주소 안정성 | ALB 재생성 시 변경 가능 | api.moment-team04.click 고정 |
| 프론트 설정 | ALB 변경 때마다 수정 필요 | 변경 불필요 |
| HTTPS 인증서 | ALB 인증서 직접 관리 필요 | CloudFront ACM 인증서 사용 |
| WAF 연계 | 별도 구성 필요 | CloudFront 앞단에서 적용 |
| 운영 가독성 | ALB DNS는 사람이 보기 어려움 | 서비스 도메인으로 명확 |
| 발표 / 문서화 | 구조 설명 어려움 | 사용자 요청 흐름 설명 쉬움 |

---

## 🛡️ 5. Edge 계층 구현

Edge 계층은 사용자 요청을 API Origin으로 전달하기 전, DNS, TLS, WAF, CloudFront 처리를 담당한다.

### 🧱 5.1 Edge 구성 요소

| 구성 요소 | 역할 |
|---|---|
| Route53 Hosted Zone | moment-team04.click DNS 관리 |
| Route53 Record | api.moment-team04.click을 CloudFront로 연결 |
| CloudFront Distribution | API 요청의 Edge 진입점 |
| WAF Web ACL | CloudFront에 연결되어 비정상 요청 필터링 |
| ACM Certificate | API 도메인 HTTPS 인증서 |
| ALB Origin | EKS Ingress로 연결되는 CloudFront Origin |

---

### 🔐 5.2 ACM 인증서 구성 기준

CloudFront에 연결되는 ACM 인증서는 us-east-1 리전에 있어야 한다.

MoMent의 API 도메인은 CloudFront를 통해 HTTPS를 처리하므로, CloudFront용 ACM 인증서를 기준으로 TLS를 구성한다.

| 구분 | 기준 |
|---|---|
| CloudFront용 ACM | us-east-1 |
| ALB용 ACM | ALB HTTPS를 직접 사용하는 경우 ALB 리전 |
| MoMent 최종 API | CloudFront 앞단 HTTPS |
| 사용자 URL | https://api.moment-team04.click |

---

### 🛡️ 5.3 WAF 적용 이유

WAF는 CloudFront에 연결되어 API 진입 전 단계에서 비정상 요청을 필터링한다.

| 적용 이유 | 설명 |
|---|---|
| Edge 방어 | ALB와 EKS로 요청이 들어오기 전 1차 필터링 |
| API 보호 | 비정상 요청, 반복 요청, 알려진 공격 패턴 차단 기반 |
| 운영 분리 | 애플리케이션 코드가 아닌 인프라 계층에서 방어 |
| 확장 가능성 | 추후 Rate Limit, Managed Rule 적용 가능 |

---

## ☸️ 6. ALB Ingress 구현

ALB는 Kubernetes Ingress를 기준으로 생성된다.

MoMent에서는 AWS Load Balancer Controller가 Ingress 리소스를 감지하고, AWS ALB와 TargetGroup을 생성하는 방식으로 구성하였다.

### 📦 6.1 Kubernetes 구성 요소

| 구성 요소 | 역할 |
|---|---|
| aws-load-balancer-controller | Ingress를 감지하여 ALB 생성 및 관리 |
| IngressClass | ALB Controller가 처리할 Ingress 기준 |
| Backend Ingress | backend-api 외부 진입 라우팅 정의 |
| Backend Service | backend-api Pod로 트래픽 전달 |
| Backend Deployment | 실제 Backend API Pod 실행 |
| TargetGroup | ALB가 트래픽을 전달할 대상 그룹 |
| Health Check | ALB가 Backend 상태를 확인하는 기준 |

---

### 🧭 6.2 Ingress 라우팅 기준

Backend API는 Ingress를 통해 외부 요청을 Service로 전달한다.

| 항목 | 기준 |
|---|---|
| 대상 Namespace | moment-backend |
| 대상 Service | backend-api |
| Health Check Path | /health |
| API 요청 Path | / 또는 API Path |
| Service Port | Backend API Service Port |
| Pod 상태 기준 | readiness / liveness / health endpoint |

---

### 🩺 6.3 Health Check 기준

ALB TargetGroup은 Backend API의 Health Check Endpoint를 기준으로 대상 상태를 판단한다.

| 항목 | 값 |
|---|---|
| Health Check Path | /health |
| 정상 응답 | HTTP 200 |
| Backend Health 응답 | MoMent backend is running |
| 검증 대상 | ALB TargetGroup, Ingress, Service, Pod |

Health Check가 실패하면 ALB는 해당 Pod로 트래픽을 보내지 않는다.

따라서 Backend API 배포 시 /health Endpoint와 Ingress Health Check Path 정합성이 중요하다.

---

## 🪪 7. AWS Load Balancer Controller IRSA 구현

AWS Load Balancer Controller는 ALB, TargetGroup, Listener, Security Group 관련 AWS API를 호출해야 한다.

따라서 Pod에 Access Key를 넣지 않고 IRSA를 통해 필요한 권한만 부여하였다.

### 🔐 7.1 IRSA 구성

| 항목 | 구성 |
|---|---|
| ServiceAccount | aws-load-balancer-controller |
| Namespace | kube-system |
| 권한 방식 | IRSA |
| IAM Role | 환경별 ALB Controller Role |
| 주요 권한 | ALB, TargetGroup, Listener, Security Group, EC2 Describe |
| 목적 | Kubernetes Ingress 기반 ALB 생성 및 관리 |

---

### ✅ 7.2 IRSA를 적용한 이유

| 방식 | 한계 |
|---|---|
| Node IAM Role에 권한 추가 | 같은 Node 위의 다른 Pod까지 과도한 권한 영향 |
| Access Key를 Secret으로 주입 | 키 유출 위험, 회전 어려움 |
| 수동 AWS 권한 사용 | GitOps / Terraform 재현성 낮음 |
| IRSA 적용 | Controller ServiceAccount에 필요한 권한만 연결 가능 |

AWS Load Balancer Controller는 인프라 리소스를 직접 생성하는 Controller이므로, ServiceAccount 단위 권한 분리가 필요하다.

---

## 🚀 8. GitOps 구현 구성

Kubernetes 영역의 ALB Controller, Backend Ingress, Service, Deployment는 GitOps로 관리된다.

### 📦 8.1 ArgoCD Application 구성

| Application | 환경 | 역할 |
|---|---|---|
| aws-load-balancer-controller-prod | Prod | Prod EKS에서 ALB Controller 배포 |
| backend-api-prod | Prod | Backend API Deployment, Service, Ingress 배포 |
| external-dns-prod | Prod | ALB Origin 또는 도메인 레코드 자동 갱신 |
| backend-api-dev | Dev | Dev Backend API 배포 |
| aws-load-balancer-controller-dev | Dev | Dev EKS에서 ALB Controller 배포 |
| external-dns-dev | Dev | Dev 도메인 또는 ALB 레코드 자동 갱신 |

---

### 🧭 8.2 GitOps 흐름

| 순서 | 구성 | 설명 |
|---|---|---|
| 1 | Terraform Apply | EKS, IAM, IRSA, Edge 리소스 구성 |
| 2 | ArgoCD Sync | AWS Load Balancer Controller 배포 |
| 3 | Controller Ready | Controller가 IngressClass와 Ingress 감지 가능 상태 |
| 4 | Backend API Sync | Deployment, Service, Ingress 배포 |
| 5 | Ingress 생성 | ALB Controller가 ALB와 TargetGroup 생성 |
| 6 | ExternalDNS Sync | ALB DNS와 Route53 레코드 연동 |
| 7 | CloudFront Origin 연결 | CloudFront가 ALB Origin으로 요청 전달 |
| 8 | Domain Smoke Test | api.moment-team04.click /health 검증 |

---

## 🏗️ 9. Terraform 구현 구성

Terraform은 AWS 기반 리소스와 Controller 권한 구조를 구성한다.

### 📁 9.1 주요 Terraform 구성

| 구성 | 역할 |
|---|---|
| terraform/modules/edge | Route53, CloudFront, WAF, ACM, API Domain 구성 |
| terraform/modules/eks | EKS Cluster, OIDC Provider 구성 |
| terraform/modules/workload-irsa | AWS Load Balancer Controller 등 워크로드용 IRSA 구성 |
| terraform/modules/iam | IAM Policy, IAM Role 구성 |
| terraform/environments/prod | Prod ALB, Edge, Domain, IRSA 연계 구성 |
| terraform/environments/dev | Dev ALB, Ingress, Domain 연계 구성 |
| terraform/environments/shared | 공통 리소스 또는 공유 설정 구성 |

---

### ⚙️ 9.2 Terraform 담당 영역

| 영역 | Terraform 담당 |
|---|---|
| Route53 Hosted Zone | moment-team04.click DNS 관리 기반 |
| API Domain Record | api.moment-team04.click 연결 |
| CloudFront Distribution | API Edge 진입점 생성 |
| WAF Web ACL | CloudFront에 연결되는 방어 계층 |
| ACM Certificate | API 도메인 HTTPS 인증서 |
| EKS OIDC Provider | IRSA 신뢰 관계 기반 |
| ALB Controller IAM Role | aws-load-balancer-controller 권한 구성 |
| ExternalDNS IAM Role | Route53 레코드 변경 권한 구성 |
| Outputs | 도메인, CloudFront, ALB 연동 검증에 필요한 값 출력 |

---

## 🔁 10. ExternalDNS 기반 ALB 변경 대응

ALB는 Kubernetes Ingress에 의해 생성되는 리소스이다.

Ingress가 삭제되거나 클러스터를 재구성하면 ALB DNS가 바뀔 수 있다.

이 문제를 줄이기 위해 MoMent는 프론트엔드가 ALB DNS를 직접 바라보지 않게 하고, 도메인 계층을 분리하였다.

### 🧩 10.1 도메인 안정화 기준

| 구분 | 역할 |
|---|---|
| api.moment-team04.click | 사용자와 프론트엔드가 사용하는 최종 API 도메인 |
| CloudFront | 최종 API 도메인을 받는 Edge 계층 |
| Origin용 도메인 | CloudFront가 바라보는 ALB Origin 안정화 용도 |
| ExternalDNS | Ingress 또는 Service 정보를 기준으로 Route53 레코드 자동 갱신 |
| ALB DNS | AWS Load Balancer Controller가 생성하는 실제 ALB 주소 |

---

### ✅ 10.2 이 구조가 필요한 이유

| 문제 | 대응 방식 |
|---|---|
| ALB 재생성 시 DNS 변경 | ExternalDNS가 Origin용 Route53 레코드 갱신 |
| 프론트 환경변수 변경 위험 | 프론트는 api.moment-team04.click만 사용 |
| CloudFront Origin 오래된 ALB 참조 위험 | Origin용 도메인을 통해 ALB 변경 영향 완화 |
| 수동 DNS 변경 실수 | ExternalDNS와 GitOps 기반으로 관리 |
| Prod 장애 분석 어려움 | Domain, CloudFront, Origin, ALB, Ingress 순서로 검증 가능 |

---

## 🧪 11. Dev / Prod 환경 분리

Dev와 Prod는 동일한 기본 흐름을 사용하되, 사용 목적과 안정성 기준이 다르다.

### 📌 11.1 환경별 역할

| 항목 | Dev | Prod |
|---|---|---|
| 목적 | 개발, 기능 검증, Smoke Test | 운영 API 진입, 최종 사용자 경로 |
| 도메인 | dev-api.moment-team04.click 또는 ALB DNS 검증 | api.moment-team04.click |
| ALB | Dev Ingress 기반 생성 | Prod Ingress 기반 생성 |
| CloudFront | 필요 시 검증용 | 최종 API Edge |
| WAF | 필요 시 검증용 | 운영 API 보호 |
| ACM | Dev HTTPS 구성 시 사용 | Prod API HTTPS |
| ExternalDNS | Dev 도메인 자동화 | Prod Origin / 도메인 안정화 |
| 프론트 연결 | Dev 테스트용 API Base URL | 최종 API Base URL |

---

### ✅ 11.2 Prod 기준 최종 사용자 흐름

| 단계 | 흐름 |
|---|---|
| 1 | Mobile App |
| 2 | https://api.moment-team04.click |
| 3 | Route53 |
| 4 | CloudFront |
| 5 | WAF |
| 6 | ACM |
| 7 | Prod ALB |
| 8 | Prod EKS Ingress |
| 9 | backend-api-prod Service |
| 10 | backend-api-prod Pod |
| 11 | Backend API Response |

---

## 🔍 12. 구현 검증 기준

ALB Ingress / Domain 연동은 단순히 리소스가 존재하는 것으로 완료되지 않는다.

도메인부터 Pod 응답까지 전체 경로가 이어져야 한다.

### ✅ 12.1 AWS 영역 검증

| 검증 항목 | 확인 기준 |
|---|---|
| Route53 Hosted Zone | moment-team04.click Hosted Zone 존재 |
| API Record | api.moment-team04.click 레코드 존재 |
| CloudFront Distribution | API 도메인과 Origin 연결 확인 |
| WAF 연결 | CloudFront에 Web ACL 연결 확인 |
| ACM 인증서 | API 도메인 인증서 유효 |
| ALB 생성 | Ingress 기반 ALB 생성 확인 |
| TargetGroup 상태 | Healthy Target 존재 |
| ExternalDNS | Origin 또는 도메인 레코드 자동 갱신 확인 |

---

### ✅ 12.2 Kubernetes 영역 검증

| 검증 항목 | 확인 기준 |
|---|---|
| ALB Controller Pod | kube-system Namespace에서 Ready |
| ALB Controller ServiceAccount | IRSA Annotation 존재 |
| IngressClass | ALB Controller가 처리할 IngressClass 존재 |
| Backend Ingress | moment-backend Namespace에 Ingress 존재 |
| Ingress Address | ALB DNS가 Ingress Address에 반영 |
| Backend Service | backend-api Service 존재 |
| Backend Endpoint | Service Endpoint가 Pod로 연결 |
| Backend Pod | Running, Ready 상태 |
| Health Check | /health 200 응답 |

---

### ✅ 12.3 최종 Smoke Test

| 검증 | 기대 결과 |
|---|---|
| ALB 직접 Health Check | /health HTTP 200 |
| CloudFront Health Check | https://api.moment-team04.click/health HTTP 200 |
| API Domain DNS 확인 | api.moment-team04.click이 CloudFront로 연결 |
| Backend API 확인 | /programs 등 주요 API 정상 응답 |
| Ingress 상태 확인 | Address 존재, Event 오류 없음 |
| TargetGroup 상태 확인 | Healthy Target 존재 |

---

## 🧯 13. 장애 상황별 확인 포인트

| 증상 | 우선 확인 대상 | 원인 후보 |
|---|---|---|
| api.moment-team04.click 접속 불가 | Route53 Record, CloudFront Distribution | DNS 누락, CloudFront Alias 누락 |
| HTTPS 인증서 오류 | ACM Certificate, CloudFront Alternate Domain | 인증서 리전 오류, SAN 누락 |
| CloudFront 502 | CloudFront Origin, ALB DNS, ALB Health | Origin이 오래된 ALB를 바라봄, ALB Target Unhealthy |
| ALB DNS는 되는데 도메인은 실패 | Route53, CloudFront, WAF | Edge 계층 문제 |
| Ingress Address 없음 | AWS Load Balancer Controller | Controller 권한 오류, IngressClass 오류 |
| TargetGroup Unhealthy | /health, Service, Pod Readiness | Health Check Path 불일치, Pod 미기동 |
| ALB Controller AccessDenied | IRSA Role, IAM Policy | ServiceAccount annotation 누락, 권한 부족 |
| Prod만 실패 | Prod values, Prod Ingress, Prod Domain | Dev / Prod 설정 혼동 |
| 프론트 API 실패 | EXPO_PUBLIC_API_BASE_URL | 프론트가 최종 API 도메인을 바라보지 않음 |

---

## 🛡️ 14. 보안 구현 기준

ALB Ingress / Domain 구조는 외부 요청을 받는 계층이므로 보안 기준을 함께 적용하였다.

| 기준 | 구현 내용 |
|---|---|
| HTTPS 진입 | api.moment-team04.click 기준 HTTPS 사용 |
| WAF 적용 | CloudFront 앞단에서 비정상 요청 필터링 |
| ALB 직접 노출 최소화 | 사용자는 ALB DNS가 아니라 API 도메인 사용 |
| Private App Subnet | EKS Worker Node와 Pod는 Private App Subnet에서 실행 |
| IRSA 권한 분리 | ALB Controller에 필요한 AWS 권한만 부여 |
| GitOps 관리 | Ingress, Controller, Domain 연동 설정을 Git 기준으로 관리 |
| 환경 분리 | Dev / Prod ALB와 도메인 설정 분리 |

---

## 📌 15. 구현 결과 요약

MoMent의 ALB Ingress / Domain 연동 구현은 다음과 같이 정리된다.

| 항목 | 구현 결과 |
|---|---|
| 최종 API 도메인 | https://api.moment-team04.click |
| DNS 관리 | Route53 |
| Edge 계층 | CloudFront |
| 보안 필터링 | WAF |
| TLS 인증서 | ACM |
| Origin | Prod ALB |
| ALB 생성 방식 | AWS Load Balancer Controller |
| Kubernetes 진입 | Ingress |
| Backend 연결 | Ingress → Service → Pod |
| 권한 방식 | ALB Controller IRSA |
| ALB 변경 대응 | ExternalDNS 기반 도메인 갱신 구조 |
| 프론트 기준 | ALB DNS가 아니라 api.moment-team04.click 사용 |

---

## 🏁 16. 최종 결론

MoMent는 EKS Backend API를 외부에 노출하기 위해 AWS Load Balancer Controller와 Kubernetes Ingress를 사용하였다.

또한 사용자가 ALB DNS에 직접 접근하지 않도록 api.moment-team04.click 도메인을 최종 API 진입점으로 구성하였다.

최종 구조는 다음 기준을 만족한다.

| 기준 | 설명 |
|---|---|
| 운영 안정성 | ALB DNS 변경과 프론트 설정 변경을 분리 |
| GitOps 정합성 | Ingress와 Controller 설정을 Git 기반으로 관리 |
| AWS 연동성 | ALB, TargetGroup, Listener, Route53, CloudFront와 자연스럽게 연계 |
| 보안성 | CloudFront, WAF, ACM을 통해 API Edge 보호 |
| 검증 가능성 | Domain → CloudFront → ALB → Ingress → Service → Pod 순서로 장애 추적 가능 |
| 환경 분리 | Dev / Prod 도메인과 Ingress 설정을 분리 |
| 실무 정합성 | EKS에서 일반적으로 사용하는 ALB Controller + Ingress + Domain 구조를 적용 |

따라서 MoMent의 ALB Ingress / Domain 연동은 단순 외부 노출이 아니라, API 도메인 안정성, Edge 보안, Kubernetes 선언형 운영, ALB 변경 대응을 함께 고려한 구현 구조이다.

---

<div align="center">

[◀ 🔐 Secret / External Secrets / IRSA 구현](./Secret-External-Secrets-IRSA-구현) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🌐 ALB Ingress / Domain 연동 구현 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 📊 Monitoring / Alert 구현 ▶

</div>