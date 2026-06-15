# ☁️ 인프라 설계

> 🏗️ MoMent AWS 클라우드 인프라 설계 문서  
> 📘 기반: AWS Well-Architected Framework  
> 🗓️ 프로젝트 기간: 2026.04.19 – 2026.06.19  
> ✅ 최종 기준: V4 Architecture

---

## 🧭 0. 아키텍처 변경 이력 요약

MoMent 인프라는 프로젝트 진행 중 총 4번의 아키텍처 설계 변경을 거쳤다.

초기에는 Multi Account와 Ingress/App/Data VPC를 분리한 강한 격리 구조를 목표로 했다.  
하지만 실제 프로젝트 환경에서는 다음 제약을 함께 고려해야 했다.

- 교육용 단일 AWS 계정 제약
- 비용 부담
- 운영 복잡도
- Terraform 적용 가능성
- EKS / GitOps 운영 정합성
- 장애 대응 및 검증 가능성

그 결과 최종적으로는 **Network / Prod / Dev 3 VPC 기반 Hub-Spoke 구조**로 수렴하였다.

최종 V4 구조는 과도한 VPC 분리를 줄이되, 아래 계층 분리를 통해 네트워크 경계와 보안 경계를 유지한다.

- Public Subnet
- Private App Subnet
- Private Data Subnet
- TGW Subnet

<br>

### 🔁 0.1 버전별 변경 요약

| 버전 | 핵심 구조 | 주요 목적 | 변경 사유 |
|---|---|---|---|
| V1 | Multi Account + Ingress/App/Data VPC 3계층 분리 | 계정, 네트워크, 애플리케이션, 데이터 계층을 가장 강하게 격리 | 교육용 단일 계정 제약, VPC 수 과다, TGW/ALB/라우팅 복잡도 과다 |
| V2 | 단일 AWS Cloud 내 Network VPC + Env별 App/Data VPC 분리 | 단일 계정 제약을 반영하면서 App/Data 격리 유지 | App/Data VPC 간 운영 복잡도와 비용 증가, EKS/ALB 연동 경로 복잡 |
| V3 | Network VPC + Prod VPC + Dev VPC 구조 | 환경 단위로 VPC를 통합하여 운영성 개선 | 실제 Terraform/GitOps/EKS 운영 기준에 더 가까운 구조 필요 |
| V4 | Network / Prod / Dev 3 VPC + TGW + Central NAT + EKS GitOps | 실제 구현, 검증 가능한 최종 구조 | 비용, 운영성, 보안, 배포, 관측성, 장애 대응 기준을 균형 있게 반영 |

<br>

### 📌 0.2 V1 → V4 핵심 변화

<br>

<div align="center">

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>V1 Architecture</h3>
      <a href="https://github.com/user-attachments/assets/1dc2c9f9-c6ef-40a8-92ba-f85671942357">
        <img width="360" alt="v1" src="https://github.com/user-attachments/assets/1dc2c9f9-c6ef-40a8-92ba-f85671942357" />
      </a>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>V2 Architecture</h3>
      <a href="https://github.com/user-attachments/assets/87876bcc-3892-4519-b07d-08a77ac65cd2">
        <img width="360" alt="v2" src="https://github.com/user-attachments/assets/87876bcc-3892-4519-b07d-08a77ac65cd2" />
      </a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>V3 Architecture</h3>
      <a href="https://github.com/user-attachments/assets/6f6b49fe-6ae7-4051-bd10-350c7c2ca66d">
        <img width="360" alt="v3" src="https://github.com/user-attachments/assets/6f6b49fe-6ae7-4051-bd10-350c7c2ca66d" />
      </a>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>V4 Final Architecture</h3>
      <a href="https://github.com/user-attachments/assets/975b1a7c-4174-44de-b2c3-419f1367b2b6">
        <img width="360" alt="v4" src="https://github.com/user-attachments/assets/975b1a7c-4174-44de-b2c3-419f1367b2b6" />
      </a>
    </td>
  </tr>
</table>

</div>

<br>


| 변경 항목 | V1 | V2 | V3 | V4 Final |
|---|---|---|---|---|
| 계정 구조 | Multi Account 논리 설계 | 단일 AWS Cloud 내 논리 분리 | 단일 AWS Cloud 내 논리 분리 | 단일 AWS 계정 내 Network/Prod/Dev 논리 분리 |
| VPC 구조 | Ingress/App/Data 다계층 | Network + Env App/Data VPC | Network + Prod + Dev VPC | Network + Prod + Dev VPC 확정 |
| VPC 수 | 많음 | 중간 | 3개 | 3개 |
| 데이터 격리 | Data VPC 분리 | Data VPC 분리 | Private Data Subnet 분리 | Private Data Subnet 분리 |
| 외부 진입 | Ingress VPC 중심 | Env별 ALB 연계 | Env별 Public ALB | Route53/CloudFront/WAF/ACM + ALB + Ingress |
| 운영 접근 | 계정/역할 기반 | SSM 중심 | OpenVPN/NAT/TGW 구체화 | OpenVPN + IAM/MFA + TGW |
| 배포 구조 | GitOps 개념 포함 | GitOps 구체화 | GitOps 운영 구조 반영 | GitHub Actions + ECR + Helm + ArgoCD 확정 |
| Secret 관리 | Sealed Secret 중심 설계 | Secret 관리 구조 보강 | Secrets Manager 연계 구체화 | Secrets Manager + External Secrets Operator + IRSA |
| 관측성 | 개념 수준 | Prometheus/Grafana 포함 | Alert 구조 포함 | Prometheus/Grafana/Alertmanager/CloudWatch/Slack 정리 |
| 비용 최적화 | 낮음 | 중간 | 개선 | VPC 수 축소와 환경별 리소스 규모 차등 구성 |
| 구현 정합성 | 낮음 | 중간 | 높음 | 최종 구현 기준 |

---

<details>
<summary><h2>🏛️ 1. V1 Architecture - Multi Account + Ingress/App/Data VPC 3계층 분리</h2></summary>

<br>

## 🏛️ 1. V1 Architecture

> 🧪 초기 설계안  
> 🔐 Multi Account와 Ingress/App/Data VPC 분리를 기반으로 한 강한 격리 중심 구조


<div align="center">

<a href="https://github.com/user-attachments/assets/2f32513d-489a-4480-b287-d0c39849ac5d">
  <img width="840" alt="v1" src="https://github.com/user-attachments/assets/2f32513d-489a-4480-b287-d0c39849ac5d" />
</a>

</div>


---

### 🧩 1.1 설계 개요

V1은 가장 이상적인 엔터프라이즈형 클라우드 분리 구조를 목표로 설계되었다.

이 버전에서는 다음 계층을 명확히 분리하였다.

- Network Account
- Dev Account
- Prod Account
- Ingress VPC
- App VPC
- Data VPC

각 환경마다 외부 진입, 애플리케이션 실행, 데이터 저장 계층을 별도로 나누는 구조였다.

보안 격리 관점에서는 가장 강한 구조지만, 교육용 단일 AWS 계정 환경과 제한된 비용 조건에서는 실제 구현과 운영 부담이 큰 구조였다.

---

### 🗺️ 1.2 전체 구성

| 영역 | 구성 요소 | 설명 |
|---|---|---|
| 사용자 영역 | Mobile App | 사용자는 모바일 앱을 통해 서비스에 접근 |
| Edge 영역 | Route53, CloudFront, WAF, ACM | DNS, CDN, 웹 방어, TLS 인증서 처리 |
| Network Account | Ingress VPC, Public ALB, NAT Gateway, TGW | 외부 요청 수신 및 환경별 VPC 연결 |
| App VPC | EKS, Backend API, AI Service, Batch Job | 애플리케이션 워크로드 실행 |
| Data VPC | RDS, Redis, OpenSearch | 데이터 저장소 격리 |
| CI/CD | GitHub Actions, ECR, Helm, ArgoCD | 이미지 빌드 및 GitOps 배포 |
| Observability | Prometheus, Grafana, Loki, CloudWatch | 메트릭 및 로그 수집 |
| Data Pipeline | EventBridge, Lambda, S3, SQS, Spring Batch | 공공데이터 수집 및 정제 |
| Shared Services | ECR, Secrets Manager | 공통 이미지 저장소 및 Secret 저장소 |

---

### 🏢 1.3 Account / Region 구성

V1에서는 계정 단위 분리를 전제로 설계하였다.

| 논리 Account | 환경 | 주요 용도 |
|---|---|---|
| Network Account | 공통 | Route53, WAF, ACM, Public ALB, TGW, NAT |
| DEV Account | DEV | 개발/검증 환경, Dev App/Data 계층 |
| PROD Account | PROD | 운영 환경, Prod App/Data 계층 |

교육용 단일 AWS 계정 제약으로 실제 구현 환경에서는 물리적인 Multi Account를 완전히 적용하지 않고, 논리 Account 개념을 설계 기준으로 사용하였다.

---

### 🌐 1.4 VPC CIDR 구성

| 논리 영역 | VPC 구분 | 예시 CIDR | 주요 용도 |
|---|---|---|---|
| Network Account | Dev Ingress VPC | 10.10.0.0/16 | Dev 외부 진입, ALB, NAT, TGW |
| Dev Account | Dev App VPC | 10.11.0.0/16 | Dev EKS, Backend, AI, Batch |
| Dev Account | Dev Data VPC | 10.12.0.0/16 | Dev RDS, Redis, OpenSearch |
| Network Account | Prod Ingress VPC | 10.20.0.0/16 | Prod 외부 진입, ALB, NAT, TGW |
| Prod Account | Prod App VPC | 10.21.0.0/16 | Prod EKS, Backend, AI, Batch |
| Prod Account | Prod Data VPC | 10.22.0.0/16 | Prod RDS, Redis, OpenSearch |

---

### 🧱 1.5 Subnet 구성

| VPC 구분 | Subnet 유형 | 배치 리소스 | 외부 접근 | 목적 |
|---|---|---|---|---|
| Ingress VPC | Public Subnet | ALB, NAT Gateway | 가능 | 외부 요청 수신 및 Private Outbound 통신 |
| Ingress VPC | TGW Attachment Subnet | TGW Attachment | 불가 | Ingress ↔ App/Data VPC 사설 라우팅 |
| APP VPC | Private App Subnet | EKS NodeGroup, Backend Pod, AI Service Pod, Batch Pod, ArgoCD, Prometheus/Grafana/Loki | 불가 | 애플리케이션 워크로드 실행 |
| Data VPC | Private Data Subnet | RDS PostgreSQL, ElastiCache Redis, OpenSearch | 불가 | 데이터 저장소 격리 및 외부 접근 차단 |

---

### ☸️ 1.6 EKS 구성

| Namespace | 배치 워크로드 | 설명 |
|---|---|---|
| moment-backend | Backend API Pod | 사용자 API 요청 처리 |
| moment-ai | AI Service Pod | 의미 검색, 추천 설명, 후기 요약 |
| moment-batch | Spring Batch Pod | 공공데이터 정제 및 DB 적재 |
| monitoring | Prometheus, Grafana, Loki | 메트릭 및 로그 수집 |
| argocd | ArgoCD | GitOps 기반 배포 관리 |
| kube-system | CoreDNS, kube-proxy, metrics-server | Kubernetes 기본 시스템 구성 |

---

### 🗄️ 1.7 데이터 계층

| 구성 요소 | 역할 | 배치 |
|---|---|---|
| RDS PostgreSQL | 사용자, 자녀, 프로그램, 예약, 결제, 후기, 알림 데이터 저장 | Data VPC Private Data Subnet |
| ElastiCache Redis | 선착순 예약 락, 캐시, 토큰 blacklist | Data VPC Private Data Subnet |
| OpenSearch | 프로그램/후기 검색, 의미 검색 인덱스 | Data VPC Private Data Subnet |
| S3 Raw Bucket | 공공데이터 원천 파일 저장 | AWS Managed Service |
| SQS | 배치 처리 이벤트 큐 | AWS Managed Service |

---

### ✅ 1.8 장점

| 항목 | 설명 |
|---|---|
| 강한 보안 격리 | Account, VPC, Subnet 단위로 네트워크와 권한 경계를 강하게 분리 |
| 계층 분리 명확 | Ingress, App, Data 계층의 책임이 명확함 |
| 운영 전환 확장성 | 실제 기업 환경에서 Multi Account 구조로 확장하기 좋음 |
| 데이터 계층 보호 | Data VPC가 외부와 직접 연결되지 않아 저장소 보호에 유리 |
| 장애 영향 범위 제한 | 계정과 VPC 단위로 장애 전파 범위를 줄일 수 있음 |

---

### ⚠️ 1.9 한계

| 항목 | 설명 |
|---|---|
| 교육용 단일 계정 제약 | 실제 실습 계정은 AWS Organizations 기반 Multi Account 구성이 어려움 |
| VPC 수 과다 | Dev/Prod 각각 Ingress/App/Data VPC를 구성하면 TGW, Route Table, SG 관리가 복잡해짐 |
| 비용 증가 | NAT Gateway, TGW Attachment, ALB, 관리형 서비스 수가 증가 |
| 운영 난이도 증가 | 장애 발생 시 라우팅, 보안 그룹, TGW 연결 추적 난이도가 높음 |
| 실제 구현 정합성 부족 | 팀 프로젝트 기간 내 구현, 검증, 장애 주입까지 수행하기에는 범위가 과도함 |

---

### 🔄 1.10 V1에서 V2로 변경한 이유

V1은 설계적으로는 강한 구조였지만, 실제 구현과 검증 관점에서 너무 무거웠다.

특히 아래 항목이 부담으로 작용하였다.

- Multi Account 구현 부담
- VPC 수 증가
- TGW Attachment 증가
- Route Table 관리 복잡도 증가
- ALB / EKS / Data VPC 경로 추적 난이도 증가

따라서 V2에서는 Multi Account 개념을 줄이고, 단일 AWS Cloud 내에서 Network VPC와 환경별 App/Data VPC를 분리하는 구조로 변경하였다.

</details>

---

<details>
<summary><h2>🧱 2. V2 Architecture - Network VPC + Env별 App/Data VPC 분리</h2></summary>

<br>


> 🧪 2차 설계안  
> 🌐 단일 AWS Cloud 내 Network VPC와 환경별 App/Data VPC 분리 구조

<div align="center">

<a href="https://github.com/user-attachments/assets/97873c53-dfa6-4ca1-8464-ffa011f0750f">
  <img width="840" alt="v2" src="https://github.com/user-attachments/assets/97873c53-dfa6-4ca1-8464-ffa011f0750f" />
</a>

</div>


---

### 🧩 2.1 설계 개요

V2는 V1의 Multi Account 구조를 단일 AWS Cloud 구조로 단순화한 버전이다.

Network VPC를 Hub로 두고, 아래 VPC들을 Transit Gateway로 연결하는 Hub-Spoke 구조를 적용하였다.

- Prod App VPC
- Prod Data VPC
- Dev App VPC
- Dev Data VPC

이 버전에서는 App VPC와 Data VPC를 계속 분리하여 보안 격리를 유지하였다.  
다만 Account 단위 분리는 제거하여 실제 실습 계정에서도 구현 가능한 방향으로 조정하였다.

---

### 🗺️ 2.2 전체 구성

| 영역 | 구성 요소 | 설명 |
|---|---|---|
| Network VPC | NAT Gateway, TGW Attachment, 운영자 접근 경로 | 공통 네트워크 허브 |
| Prod App VPC | EKS, ALB, Backend API, AI Service, Batch Job | 운영 애플리케이션 실행 |
| Prod Data VPC | RDS Primary/Standby, Redis Primary/Replica, OpenSearch | 운영 데이터 저장소 |
| Dev App VPC | EKS, ALB, Backend API, AI Service, Batch Job | 개발 애플리케이션 실행 |
| Dev Data VPC | RDS, Redis, OpenSearch | 개발 데이터 저장소 |
| Edge | Route53, CloudFront, WAF, ACM | 사용자 진입 계층 |
| Shared Services | ECR, Secrets Manager | 이미지 저장소와 Secret 저장소 |
| CI/CD | GitHub Actions, Helm, ArgoCD | 이미지 빌드 및 배포 자동화 |
| Monitoring | Prometheus, Grafana, Alertmanager, CloudWatch, Slack | 메트릭 수집과 장애 알림 |

---

### 🌐 2.3 VPC CIDR 구성

| VPC | CIDR | 주요 용도 |
|---|---|---|
| Network VPC | 10.0.0.0/16 | NAT, TGW, 운영 접근 |
| Prod App VPC | 10.10.0.0/16 | Prod EKS, ALB, Application Pod |
| Prod Data VPC | 10.20.0.0/16 | Prod RDS, Redis, OpenSearch |
| Dev App VPC | 10.30.0.0/16 | Dev EKS, ALB, Application Pod |
| Dev Data VPC | 10.40.0.0/16 | Dev RDS, Redis, OpenSearch |

---

### 🧱 2.4 Subnet 구성

| VPC | Subnet 유형 | 배치 리소스 | 목적 |
|---|---|---|---|
| Network VPC | Public Subnet | NAT Gateway, 운영 접근 리소스 | 중앙 Outbound 및 운영 접근 |
| Network VPC | TGW Attachment Subnet | TGW Attachment ENI | 각 환경 VPC와 연결 |
| App VPC | Public Subnet | ALB | 외부 API 진입 |
| App VPC | Private App Subnet | EKS Worker Node, Backend, AI, Batch | 애플리케이션 실행 |
| Data VPC | Private Data Subnet | RDS, Redis, OpenSearch | 데이터 저장소 격리 |
| Data VPC | TGW Attachment Subnet | TGW Attachment ENI | App VPC와 연결 |

---

### 🚦 2.5 네트워크 흐름

| 흐름 | 경로 |
|---|---|
| 사용자 요청 | User → Route53 → CloudFront → WAF → ACM → Public ALB → EKS Ingress → Backend API |
| App to Data | EKS Pod → App VPC Route Table → TGW → Data VPC → RDS/Redis/OpenSearch |
| Outbound | App VPC → TGW → Network VPC NAT Gateway → Internet |
| 운영자 접근 | Developer → IAM/MFA → SSM 또는 운영 접근 경로 → 내부 리소스 |
| 배포 | GitHub Actions → ECR → Helm Values Update → ArgoCD Sync → EKS |

---

### 🚀 2.6 배포 흐름

| 단계 | 구성 요소 | 설명 |
|---|---|---|
| 1 | GitHub Repository | 애플리케이션 또는 인프라 코드 변경 |
| 2 | GitHub Actions | Docker Image Build 및 테스트 수행 |
| 3 | Amazon ECR | Backend, AI, Batch 이미지 저장 |
| 4 | Helm Update | 배포 대상 이미지 태그 갱신 |
| 5 | ArgoCD Sync | GitOps 기준으로 EKS 리소스 동기화 |
| 6 | EKS | RollingUpdate 기반 Pod 배포 |

---

### ✅ 2.7 장점

| 항목 | 설명 |
|---|---|
| 단일 계정 적용 가능 | Multi Account 없이도 논리적 분리 구조 구현 가능 |
| App/Data 격리 유지 | 애플리케이션과 데이터 계층이 VPC 단위로 분리됨 |
| Hub-Spoke 명확성 | Network VPC와 TGW를 중심으로 네트워크 흐름을 통제 가능 |
| Prod/Dev 분리 | 운영과 개발 환경을 별도 VPC로 분리 가능 |
| 데이터 보호 강화 | Data VPC는 외부 진입 없이 App VPC를 통해서만 접근하도록 설계 가능 |

---

### ⚠️ 2.8 한계

| 항목 | 설명 |
|---|---|
| VPC 수 여전히 많음 | Network, Prod App, Prod Data, Dev App, Dev Data 총 5개 VPC 관리 필요 |
| 라우팅 복잡도 증가 | App VPC와 Data VPC 간 TGW 라우팅, Security Group, NACL 관리가 복잡함 |
| ALB/EKS 연동 복잡 | ALB, Ingress, EKS, TGW 경로가 복잡하여 장애 분석 난이도 증가 |
| 비용 부담 | NAT Gateway, TGW Attachment, 관리형 데이터 서비스 비용이 증가 |
| 팀 프로젝트 범위 초과 | 구현뿐 아니라 검증, 문서화, 장애 주입까지 수행하기에는 운영 부담이 큼 |

---

### 🔄 2.9 V2에서 V3로 변경한 이유

V2는 V1보다 현실적이었지만, App VPC와 Data VPC를 환경마다 분리하면서 운영 복잡도가 여전히 컸다.

특히 EKS 워크로드와 RDS, Redis, OpenSearch 간 통신은 같은 환경 안에서 자주 발생한다.

따라서 App/Data를 VPC 단위로 분리하기보다, 하나의 환경 VPC 내부에서 다음 방식으로 분리하는 편이 운영하기 적합하다고 판단하였다.

- Private App Subnet
- Private Data Subnet
- Security Group
- Route Table

그래서 V3에서는 Prod VPC와 Dev VPC 안에 Public, Private App, Private Data, TGW Subnet을 함께 배치하는 환경 단위 VPC 구조로 변경하였다.

</details>

---

<details>
<summary><h2>🌉 3. V3 Architecture - Network VPC + Prod VPC + Dev VPC</h2></summary>

<br>

## 🌉 3. V3 Architecture

> 🧪 3차 설계안  
> 🌐 Network VPC + Prod VPC + Dev VPC 기반 환경 단위 통합 구조

<div align="center">

<a href="https://github.com/user-attachments/assets/41860b09-5746-4a70-9c9f-0eaca3222c72">
  <img width="840" alt="v3" src="https://github.com/user-attachments/assets/41860b09-5746-4a70-9c9f-0eaca3222c72" />
</a>

</div>


---

### 🧩 3.1 설계 개요

V3는 App VPC와 Data VPC를 분리하던 V2 구조를 단순화한 버전이다.

환경별로 하나의 VPC 안에 애플리케이션 계층과 데이터 계층을 함께 배치하였다.  
다만 계층 간 경계는 유지하기 위해 VPC 내부 Subnet을 아래처럼 분리하였다.

- Public Subnet
- Private App Subnet
- Private Data Subnet
- TGW Subnet

이 구조부터 실제 Terraform 구현과 EKS GitOps 운영에 더 적합한 형태로 수렴하였다.

---

### 🗺️ 3.2 전체 구성

| 영역 | 구성 요소 | 설명 |
|---|---|---|
| Network VPC | OpenVPN, NAT Gateway, TGW Attachment | 운영자 접근, 중앙 Outbound, VPC 간 라우팅 허브 |
| Prod VPC | Public ALB, EKS, RDS, Redis, OpenSearch | 운영 서비스 실행 환경 |
| Dev VPC | Public ALB, EKS, RDS, Redis, OpenSearch | 개발 및 검증 환경 |
| Shared Services | ECR Dev Registry, ECR Prod Registry, Secrets Manager | 환경 공통 관리형 서비스 |
| Edge | Route53, CloudFront, WAF, ACM | 사용자 요청 진입 계층 |
| CI/CD | GitHub Actions, ECR, Helm, ArgoCD | GitOps 배포 |
| Monitoring | Prometheus, Grafana, Alertmanager, CloudWatch, SNS, Lambda, Slack | 관측성 및 알림 |
| Data Pipeline | EventBridge, Lambda Collector, S3 Raw, SQS, Spring Batch | 공공데이터 수집 및 적재 |

---

### 🌐 3.3 VPC CIDR 구성

| VPC | CIDR | 주요 용도 |
|---|---|---|
| Network VPC | 10.0.0.0/16 | OpenVPN, NAT Gateway, TGW Hub |
| Prod VPC | 10.10.0.0/16 | Prod ALB, EKS, RDS, Redis, OpenSearch |
| Dev VPC | 10.20.0.0/16 | Dev ALB, EKS, RDS, Redis, OpenSearch |

---

### 🧱 3.4 Subnet 구조

| VPC | Subnet 유형 | 배치 리소스 | 목적 |
|---|---|---|---|
| Network VPC | Public Subnet | OpenVPN, NAT Gateway | 운영자 접근 및 중앙 Outbound |
| Network VPC | TGW Subnet | TGW Attachment ENI | Network VPC와 Dev/Prod VPC 연결 |
| Prod VPC | Public Subnet | Application Load Balancer | 운영 서비스 외부 진입 |
| Prod VPC | Private App Subnet | EKS Worker Node, Backend, AI, Batch Pod | 애플리케이션 실행 |
| Prod VPC | Private Data Subnet | RDS, Redis, OpenSearch | 운영 데이터 저장소 |
| Prod VPC | TGW Subnet | TGW Attachment ENI | Network VPC와 연결 |
| Dev VPC | Public Subnet | Application Load Balancer | 개발 서비스 외부 진입 |
| Dev VPC | Private App Subnet | EKS Worker Node, Backend, AI, Batch Pod | 개발 워크로드 실행 |
| Dev VPC | Private Data Subnet | RDS, Redis, OpenSearch | 개발 데이터 저장소 |
| Dev VPC | TGW Subnet | TGW Attachment ENI | Network VPC와 연결 |

---

### 🚦 3.5 네트워크 흐름

| 흐름 | 경로 | 설명 |
|---|---|---|
| 사용자 요청 | User → Route53 → CloudFront/WAF/ACM → ALB → Ingress → Service → Pod | 외부 API 요청 처리 |
| EKS Outbound | Private App Subnet → TGW → Network VPC NAT Gateway → Internet | 이미지 Pull, 외부 API 호출 등 |
| 운영자 접근 | Developer → MFA/IAM Role → OpenVPN → Network VPC → TGW → Dev/Prod VPC | 내부 운영 접근 |
| App to Data | EKS Pod → 같은 VPC 내부 Private Data Subnet → RDS/Redis/OpenSearch | 애플리케이션 데이터 접근 |
| 배포 | GitHub Actions → ECR → ArgoCD → EKS | GitOps 기반 배포 |

---

### ⚙️ 3.6 애플리케이션 계층

| 서비스 | 역할 | 배치 |
|---|---|---|
| Backend API | 인증, 프로그램, 예약, 결제, 커뮤니티, 알림 API 처리 | Private App Subnet |
| AI Service | 의미 기반 검색, 추천 설명, 후기 요약 | Private App Subnet |
| Batch Job | 공공데이터 정제 및 RDS/OpenSearch 적재 | Private App Subnet |
| ArgoCD | GitOps 기반 배포 동기화 | EKS 내부 |
| Prometheus/Grafana | 메트릭 수집 및 시각화 | EKS 내부 |

---

### 🗄️ 3.7 데이터 계층

| 구성 요소 | 역할 | 배치 |
|---|---|---|
| RDS PostgreSQL | 서비스 관계형 데이터 저장 | Private Data Subnet |
| ElastiCache Redis | 캐시, 분산 락, 토큰 blacklist | Private Data Subnet |
| OpenSearch | 검색 인덱스 및 의미 검색 데이터 저장 | Private Data Subnet |
| S3 Raw | 공공데이터 원천 파일 저장 | AWS Managed Service |
| SQS | 배치 이벤트 전달 | AWS Managed Service |

---

### ✅ 3.8 장점

| 항목 | 설명 |
|---|---|
| VPC 수 감소 | V2의 5개 VPC 구조에서 Network, Prod, Dev 3개 VPC 구조로 단순화 |
| 운영성 개선 | App/Data 간 라우팅을 VPC 내부 통신과 Security Group 중심으로 관리 가능 |
| 환경 분리 유지 | Dev와 Prod는 VPC 단위로 분리되어 장애 및 실험 영향 범위를 제한 |
| 중앙 Outbound 가능 | Network VPC NAT Gateway를 통해 Private Subnet Outbound를 공통 관리 가능 |
| GitOps 운영 적합 | EKS, ArgoCD, Monitoring, External Secrets 구성을 환경별로 관리하기 쉬움 |

---

### ⚠️ 3.9 한계

| 항목 | 설명 |
|---|---|
| 최종 사용자 흐름 보강 필요 | 모바일 앱, Google Play, API 도메인, CloudFront/WAF/ACM 흐름 표현이 부족 |
| 운영자 접근 경로 정리 필요 | OpenVPN, MFA, IAM Role, 내부 접근 기준을 더 명확히 문서화해야 함 |
| Shared Services 위치 정리 필요 | ECR, Secrets Manager 같은 공통 서비스의 책임 범위 정리가 필요 |
| 관측성 구조 보강 필요 | Prometheus, Grafana, Alertmanager, CloudWatch, Slack 알림 흐름을 더 명확히 표현해야 함 |
| 장애 대응 문서화 필요 | RDS/Redis/EKS/ALB 장애 시나리오와 복구 검증 흐름이 추가로 필요 |

---

### 🔄 3.10 V3에서 V4로 변경한 이유

V3는 실제 구현 가능한 구조에 가까웠다.

하지만 최종 발표 및 운영 문서 기준으로는 아래 흐름이 한 다이어그램 안에서 더 명확히 표현될 필요가 있었다.

- 사용자 요청 흐름
- CI/CD 흐름
- 관측성 구조
- 데이터 파이프라인
- Shared Services
- 보안 접근 경로

따라서 V4에서는 V3의 3 VPC 구조를 유지하면서, 모바일 앱 진입 경로, Edge 계층, GitOps 배포, Monitoring/Alert, Data Pipeline, Shared Services를 최종 문서 기준으로 재정리하였다.

</details>

---

<details>
<summary><h2>✅ 4. V4 Architecture Final - 최종 구현 기준 구조</h2></summary>

<br>

## ✅ 4. V4 Architecture Final

> 🏁 최종 설계안  
> 🌐 단일 AWS 계정 내 Network / Prod / Dev 3 VPC 기반 Hub-Spoke 구조  
> 🧩 Terraform, EKS, GitOps, Monitoring, External Secrets, Data Pipeline 구현 기준 최종 구조

<div align="center">

<a href="https://github.com/user-attachments/assets/6ef486c5-a6d0-4b49-abae-3c14a35abf57">
  <img width="840" alt="v4" src="https://github.com/user-attachments/assets/6ef486c5-a6d0-4b49-abae-3c14a35abf57" />
</a>

</div>

---

### 🧩 4.1 최종 설계 개요

V4는 MoMent 프로젝트의 최종 인프라 구조이다.

Network VPC를 중심 Hub로 두고, Prod VPC와 Dev VPC를 Transit Gateway로 연결한다.

사용자 트래픽은 다음 흐름으로 진입한다.

- Route53
- CloudFront
- WAF
- ACM
- Public ALB
- Kubernetes Ingress
- Backend API

Dev와 Prod는 VPC 단위로 분리하여 환경 간 영향을 차단한다.

RDS, Redis, OpenSearch는 각 환경 VPC 내부의 Private Data Subnet에 배치한다.  
EKS 워크로드는 Private App Subnet에 배치되며, 외부 Outbound는 Network VPC의 NAT Gateway를 통해 중앙 관리한다.

---

### 🗺️ 4.2 최종 전체 AWS 아키텍처 구성

| 구분 | 구성 요소 | 설명 |
|---|---|---|
| 사용자 영역 | Mobile App, Google Play | 사용자는 모바일 앱을 통해 MoMent 서비스에 접근 |
| Edge 계층 | Route53, CloudFront, WAF, ACM | DNS, CDN, 웹 방어, TLS 인증서 관리 |
| 진입 계층 | Public ALB, Kubernetes Ingress | 외부 요청을 EKS Service로 라우팅 |
| Network 계층 | Network VPC, OpenVPN, NAT Gateway, TGW | 운영자 접근, 중앙 Outbound, VPC 간 라우팅 |
| 애플리케이션 계층 | EKS, Backend API, AI Service, Batch Job | 서비스 API, AI 검색, 배치 워커 실행 |
| 데이터 계층 | RDS PostgreSQL, ElastiCache Redis, OpenSearch | 관계형 데이터, 캐시/락, 검색 데이터 저장 |
| 배치 계층 | EventBridge, Lambda Collector, S3 Raw, SQS, Spring Batch | 공공데이터 수집, 원천 저장, 정제 및 적재 |
| 배포 계층 | GitHub Actions, ECR, Helm Values, ArgoCD | 이미지 빌드, 레지스트리 저장, GitOps 배포 |
| 운영 계층 | Prometheus, Grafana, Alertmanager, CloudWatch, SNS, Lambda, Slack | 메트릭, 로그, 알림, 장애 대응 |
| 보안 계층 | IAM, MFA, IRSA, Secrets Manager, External Secrets, Security Group | 접근 제어, 권한 분리, Secret 전달, 네트워크 통제 |
| Shared Services | ECR Dev Registry, ECR Prod Registry, Secrets Manager | 환경 공통 관리형 서비스 |

---

### 🌐 4.3 최종 VPC CIDR 구성

| VPC | CIDR | 주요 역할 |
|---|---|---|
| Network VPC | 10.0.0.0/16 | OpenVPN, NAT Gateway, Transit Gateway Hub |
| Prod VPC | 10.10.0.0/16 | 운영 ALB, EKS, RDS, Redis, OpenSearch |
| Dev VPC | 10.20.0.0/16 | 개발 ALB, EKS, RDS, Redis, OpenSearch |

---

### 🧱 4.4 최종 Subnet 구성

| VPC | Subnet 유형 | 배치 리소스 | 외부 접근 | 목적 |
|---|---|---|---|---|
| Network VPC | Public Subnet | OpenVPN, NAT Gateway | 가능 | 운영자 VPN 접근 및 중앙 Outbound |
| Network VPC | TGW Attachment Subnet | TGW Attachment ENI | 불가 | Network, Dev, Prod VPC 연결 |
| Prod VPC | Public Subnet | Public ALB | 가능 | 운영 API 외부 진입 |
| Prod VPC | Private App Subnet | EKS Worker Node, Backend API, AI Service, Batch Job | 불가 | 운영 애플리케이션 실행 |
| Prod VPC | Private Data Subnet | RDS, Redis, OpenSearch | 불가 | 운영 데이터 저장소 격리 |
| Prod VPC | TGW Subnet | TGW Attachment ENI | 불가 | Network VPC와 사설 연결 |
| Dev VPC | Public Subnet | Public ALB | 가능 | 개발 API 외부 진입 |
| Dev VPC | Private App Subnet | EKS Worker Node, Backend API, AI Service, Batch Job | 불가 | 개발 워크로드 실행 |
| Dev VPC | Private Data Subnet | RDS, Redis, OpenSearch | 불가 | 개발 데이터 저장소 격리 |
| Dev VPC | TGW Subnet | TGW Attachment ENI | 불가 | Network VPC와 사설 연결 |

---

### 🛣️ 4.5 최종 Route Table 설계

| Route Table | 연결 Subnet | 주요 경로 | 역할 |
|---|---|---|---|
| Network Public Route Table | Network Public Subnet | 0.0.0.0/0 → Internet Gateway | OpenVPN, NAT Gateway 인터넷 연결 |
| Network TGW Route Table | Network TGW Subnet | Dev/Prod CIDR → TGW | Network에서 환경 VPC로 사설 라우팅 |
| Prod Public Route Table | Prod Public Subnet | 0.0.0.0/0 → Internet Gateway | Prod ALB 외부 진입 |
| Prod Private App Route Table | Prod Private App Subnet | 0.0.0.0/0 → Network NAT 경로, Data Subnet 내부 경로 | EKS Outbound 및 데이터 계층 접근 |
| Prod Private Data Route Table | Prod Private Data Subnet | VPC 내부 통신 중심 | RDS, Redis, OpenSearch 외부 직접 접근 차단 |
| Dev Public Route Table | Dev Public Subnet | 0.0.0.0/0 → Internet Gateway | Dev ALB 외부 진입 |
| Dev Private App Route Table | Dev Private App Subnet | 0.0.0.0/0 → Network NAT 경로, Data Subnet 내부 경로 | EKS Outbound 및 데이터 계층 접근 |
| Dev Private Data Route Table | Dev Private Data Subnet | VPC 내부 통신 중심 | RDS, Redis, OpenSearch 외부 직접 접근 차단 |

---

### 📲 4.6 사용자 요청 흐름

사용자 요청은 모바일 앱에서 시작해 Edge 계층을 거쳐 EKS 내부 Backend API로 전달된다.

| 단계 | 흐름 | 설명 |
|---|---|---|
| 1 | User → Mobile App | 사용자가 모바일 앱에서 API 요청 |
| 2 | Mobile App → Route53 | API 도메인으로 요청 |
| 3 | Route53 → CloudFront | 도메인 기반 Edge 진입 |
| 4 | CloudFront → WAF | 웹 공격 및 비정상 요청 필터링 |
| 5 | WAF → ACM | HTTPS 인증서 기반 TLS 처리 |
| 6 | CloudFront 또는 Edge → Public ALB | 운영 또는 개발 환경 ALB로 요청 전달 |
| 7 | ALB → Kubernetes Ingress | ALB Controller가 관리하는 Ingress로 라우팅 |
| 8 | Ingress → Service → Backend Pod | Backend API Pod가 실제 요청 처리 |
| 9 | Backend Pod → RDS/Redis/OpenSearch | 필요한 데이터 조회, 캐시, 검색 수행 |

---

### 🧑‍💻 4.7 운영자 접근 흐름

운영자 접근은 IAM/MFA 인증 후 Network VPC를 통해 내부망으로 진입하는 구조이다.

| 단계 | 흐름 | 설명 |
|---|---|---|
| 1 | Developer / Infra Operator → MFA | 운영자는 MFA 인증 후 접근 |
| 2 | IAM Role | 필요한 권한 범위의 IAM Role을 사용 |
| 3 | OpenVPN | Network VPC의 OpenVPN을 통해 내부망 접근 |
| 4 | TGW | Transit Gateway를 통해 Dev/Prod VPC로 라우팅 |
| 5 | EKS / RDS / Redis / OpenSearch | 허용된 Security Group과 IAM 권한 범위 내에서 운영 접근 |

---

### ☸️ 4.8 EKS 구성

| 항목 | 최종 구성 |
|---|---|
| 배치 위치 | Dev/Prod VPC Private App Subnet |
| 배포 방식 | GitHub Actions + ECR + Helm Values + ArgoCD |
| 주요 워크로드 | Backend API, AI Service, Batch Job |
| 운영 워크로드 | ArgoCD, Prometheus, Grafana, Alertmanager, Metrics Server |
| 진입 방식 | Public ALB + AWS Load Balancer Controller + Kubernetes Ingress |
| 권한 방식 | ServiceAccount별 IRSA 적용 |
| Secret 전달 | AWS Secrets Manager + External Secrets Operator |
| 확장 방식 | HPA, RollingUpdate, Managed NodeGroup |

---

### 📦 4.9 EKS Namespace 구성

| Namespace | 주요 구성 |
|---|---|
| moment-backend | Backend API Deployment, Service, Ingress, HPA |
| moment-ai | AI Service Deployment, Service, ServiceMonitor |
| moment-batch | Batch Worker Deployment 또는 Job |
| monitoring | Prometheus, Grafana, Alertmanager, ServiceMonitor, PrometheusRule |
| argocd | ArgoCD Application, AppProject |
| external-secrets | External Secrets Operator |
| kube-system | CoreDNS, kube-proxy, VPC CNI, metrics-server |

---

### ⚙️ 4.10 애플리케이션 계층

| 서비스 | 역할 | 배치 |
|---|---|---|
| Backend API | 인증, 사용자, 자녀, 프로그램, 예약, 결제, 커뮤니티, 알림 API 처리 | EKS Private App Subnet |
| AI Service | 의미 기반 검색, 추천 설명, 후기 요약 | EKS Private App Subnet |
| Batch Job | 공공데이터 정제 및 RDS/OpenSearch 적재 | EKS Private App Subnet |
| ArgoCD | GitOps 기반 배포 동기화 | EKS 내부 |
| Prometheus/Grafana | 메트릭 수집 및 대시보드 | EKS 내부 Monitoring Namespace |

---

### 🗄️ 4.11 데이터 계층

| 구성 요소 | 역할 | 배치 |
|---|---|---|
| RDS PostgreSQL | 사용자, 자녀, 프로그램, 예약, 결제, 후기, 알림 데이터 저장 | Private Data Subnet |
| ElastiCache Redis | 선착순 예약 락, 캐시, 토큰 blacklist | Private Data Subnet |
| OpenSearch | 프로그램/후기 검색, 의미 검색 인덱스 | Private Data Subnet |
| S3 Raw Bucket | 공공데이터 원천 파일 저장 | AWS Managed Service |
| SQS | 수집 데이터 처리 이벤트 큐 | AWS Managed Service |

---

### 🧪 4.12 Prod / Dev 차등 설계

Dev와 Prod는 동일한 기본 구조를 공유하되, 목적에 따라 리소스 규모와 고가용성 기준을 다르게 적용한다.

| 항목 | Dev | Prod |
|---|---|---|
| 목적 | 개발, 기능 검증, Smoke Test | 운영 기준 검증, 고가용성, 장애 대응 |
| EKS | 최소 노드 구성 중심 | 안정성, HPA, RollingUpdate 기준 구성 |
| RDS | 단일 구성 또는 비용 최적화 구성 | Multi-AZ, 백업, final snapshot 기준 적용 |
| Redis | 단일 노드 또는 최소 구성 | Replication Group, Multi-AZ, Auto Failover 기준 |
| OpenSearch | Optional 또는 최소 구성 | 검색 서비스 운영 기준 구성 |
| ALB | 개발 API 진입 | 운영 API 진입 |
| Monitoring | 개발 환경 관측성 확인 | 운영 장애 알림 및 대시보드 기준 |
| Secret 관리 | Secrets Manager + External Secrets Operator | Secrets Manager + External Secrets Operator |
| IAM/IRSA | ServiceAccount별 IAM Role 분리 | ServiceAccount별 IAM Role 분리 |

---

### 🚀 4.13 CI/CD 및 GitOps 흐름

애플리케이션 배포는 GitHub Actions와 ArgoCD를 중심으로 구성된다.

| 단계 | 흐름 | 설명 |
|---|---|---|
| 1 | Developer → GitHub Repository | 애플리케이션 또는 인프라 코드 변경 |
| 2 | GitHub Actions | Docker Image Build 및 테스트 수행 |
| 3 | GitHub Actions → Amazon ECR | Backend, AI, Batch 이미지 Push |
| 4 | Helm Values Update | 배포 대상 이미지 태그 갱신 |
| 5 | ArgoCD Sync | GitOps 기준으로 EKS 리소스 동기화 |
| 6 | EKS Deployment RollingUpdate | 무중단 배포 전략으로 Pod 교체 |
| 7 | Prometheus/Grafana 확인 | 배포 후 메트릭 및 상태 검증 |

---

### 📥 4.14 Data Collection / Batch Pipeline

공공데이터 수집은 EventBridge와 Lambda를 통해 시작되고, S3와 SQS를 거쳐 Spring Batch에서 정제된다.

| 단계 | 구성 요소 | 설명 |
|---|---|---|
| 1 | EventBridge Scheduler | 정해진 주기에 공공데이터 수집 트리거 |
| 2 | Lambda Collector | 공공데이터 API 호출 및 원천 데이터 수집 |
| 3 | Public Data API | 서울시/공공데이터 포털 API |
| 4 | S3 Raw | 원천 데이터를 그대로 저장 |
| 5 | SQS | 배치 처리 이벤트 전달 |
| 6 | Spring Batch | 원천 데이터를 정제하여 서비스 데이터로 변환 |
| 7 | RDS / OpenSearch | 정제 데이터 저장 및 검색 인덱스 반영 |

---

### 📊 4.15 Monitoring / Alert 구조

운영 관측성은 Kubernetes 메트릭과 AWS Managed Service 메트릭을 함께 수집하는 구조이다.

| 구분 | 구성 요소 | 설명 |
|---|---|---|
| Kubernetes Metrics | Prometheus | EKS Pod, Node, Service 상태 수집 |
| Dashboard | Grafana | Application, Business, Cluster Dashboard 제공 |
| Alert Rule | PrometheusRule, Alertmanager | 장애 조건 감지 및 알림 라우팅 |
| AWS Metrics | CloudWatch Alarm | RDS, Redis, ALB, 기타 AWS Managed Service 감시 |
| Alert Fanout | SNS, Lambda | CloudWatch Alarm을 Slack 메시지 형식으로 변환 |
| Notification | Slack | 운영 채널로 장애 알림 전송 |
| Logs | CloudWatch Logs, Fluent Bit, Loki | 애플리케이션 및 클러스터 로그 수집 구조 |

---

### 🔐 4.16 Secret / IAM / IRSA 설계

Secret과 IAM 권한은 Git에 원문을 저장하지 않고, AWS 관리형 서비스와 IRSA를 통해 분리한다.

| 항목 | 최종 설계 |
|---|---|
| 사용자 접근 | IAM User + MFA |
| 운영자 내부 접근 | OpenVPN 또는 제한된 운영 접근 경로 |
| Pod 권한 | IRSA 기반 ServiceAccount별 IAM Role 분리 |
| Secret 저장 | AWS Secrets Manager |
| Kubernetes Secret 전달 | External Secrets Operator |
| Git Secret 원칙 | Secret 원문 Git 저장 금지 |
| 권한 원칙 | 최소 권한, 서비스별 Role 분리 |
| 접근 통제 | Security Group 기반 명시적 허용 |

---

### 🪪 4.17 IRSA 적용 대상

| ServiceAccount | 주요 권한 | 설명 |
|---|---|---|
| backend-api | 필요한 AWS API 접근 권한 | Backend API에서 필요한 S3, SQS 등 접근 |
| ai-service | 필요한 검색/Secret 접근 권한 | AI Service 실행에 필요한 권한 |
| batch-job | S3, SQS, 데이터 처리 관련 권한 | Batch Worker가 원천 데이터 처리 |
| external-secrets | Secrets Manager 조회 권한 | ExternalSecret을 Kubernetes Secret으로 동기화 |
| aws-load-balancer-controller | ALB, TargetGroup, Listener 관리 권한 | Kubernetes Ingress 기반 ALB 생성 및 관리 |

---

### 🛡️ 4.18 Security Group 설계

보안 그룹은 모든 Inbound를 기본 차단하고, 필요한 통신만 명시적으로 허용하는 방식으로 설계한다.

| 보안 그룹 | Inbound 허용 | 목적 |
|---|---|---|
| ALB Security Group | 80, 443 from Internet 또는 CloudFront | 외부 HTTPS 요청 수신 |
| EKS Node Security Group | ALB에서 NodePort 또는 TargetGroup 대상 포트 | ALB에서 EKS 워크로드로 전달 |
| RDS Security Group | EKS Node 또는 Backend Pod 대역에서 5432 | Backend API만 DB 접근 허용 |
| Redis Security Group | EKS Node 또는 Backend Pod 대역에서 6379 | Backend API만 Redis 접근 허용 |
| OpenSearch Security Group | EKS Node 또는 AI Service 대역에서 443/9200 | AI Service 검색 접근 허용 |
| OpenVPN Security Group | 운영자 허용 IP에서 VPN 포트 | 운영자 내부 접근 제어 |

---

### ✅ 4.19 최종 V4 장점

| 항목 | 설명 |
|---|---|
| 실제 구현 가능성 | Terraform, EKS, GitOps, Monitoring까지 실제 구현 가능한 수준으로 단순화 |
| 환경 격리 | Dev와 Prod를 VPC 단위로 분리하여 장애 전파를 제한 |
| 운영 복잡도 감소 | V2 대비 VPC 수와 TGW 라우팅 복잡도를 줄임 |
| 비용 최적화 | 과도한 App/Data VPC 분리를 줄이고 환경별 리소스 규모를 차등 구성 |
| 보안 유지 | Public, Private App, Private Data Subnet 분리와 Security Group 통제 유지 |
| GitOps 정합성 | GitHub Actions, ECR, Helm, ArgoCD 기반 배포 흐름 명확 |
| 관측성 확보 | Prometheus, Grafana, Alertmanager, CloudWatch, Slack 알림 구조 포함 |
| 장애 대응 기반 | RDS, Redis, ALB, EKS, Pod 장애 시나리오를 검증할 수 있는 구조 |
| Secret 운영 정합성 | Secrets Manager와 External Secrets Operator 기반으로 Git 내 Secret 원문 저장을 방지 |

---

### 🏗️ 4.20 V4 Well-Architected 관점 정리

| Pillar | 반영 내용 |
|---|---|
| Operational Excellence | GitHub Actions, ArgoCD, Runbook, Monitoring, Alert 기반 운영 자동화 |
| Security | Private Subnet 배치, Security Group 통제, IAM/IRSA 최소 권한, Secrets Manager 적용 |
| Reliability | Dev/Prod VPC 분리, RDS Multi-AZ 기준, Redis Failover 기준, HPA, RollingUpdate |
| Performance Efficiency | EKS 워크로드 분리, Redis Cache, OpenSearch 검색, HPA 기반 확장 |
| Cost Optimization | VPC 수 축소, 환경별 리소스 규모 차등 구성, 불필요한 App/Data VPC 분리 제거 |
| Sustainability | 관리형 서비스 활용, 필요 리소스 중심 구성, 운영 복잡도 감소 |

</details>

---

## 🏁 5. 최종 결론

MoMent 인프라는 초기에는 Multi Account와 Ingress/App/Data VPC를 분리한 이상적인 엔터프라이즈 구조로 설계되었다.

하지만 실제 프로젝트 환경에서는 아래 조건을 함께 고려해야 했다.

- 단일 AWS 계정
- 제한된 비용
- 제한된 기간
- Terraform 적용 가능성
- EKS / GitOps 운영 난이도
- 장애 대응 검증 가능성

이에 따라 아키텍처는 다음 방향으로 개선되었다.

---

### ✅ 5.1 최종 개선 방향

| 개선 방향 | 설명 |
|---|---|
| 과도한 VPC 분리 제거 | App/Data VPC 분리를 Subnet/Security Group 분리로 대체 |
| 환경 단위 격리 유지 | Dev와 Prod는 VPC 단위로 분리하여 안정성 유지 |
| Network Hub 유지 | Network VPC와 TGW를 통해 공통 NAT, VPN, 라우팅 허브 구성 |
| 운영 자동화 강화 | GitHub Actions, ECR, ArgoCD 기반 GitOps 배포 |
| Secret 관리 개선 | Secrets Manager와 External Secrets Operator 기반 Secret 전달 |
| 관측성 강화 | Prometheus, Grafana, Alertmanager, CloudWatch, Slack 알림 구성 |
| 장애 대응 가능성 확보 | RDS, Redis, EKS, ALB, Pod 장애 시나리오 검증 가능한 구조 확보 |
| 구현 가능성 확보 | 설계 중심 구조에서 Terraform과 Kubernetes로 구현 가능한 구조로 수렴 |
| 운영 복잡도 완화 | VPC 수와 TGW 라우팅 복잡도를 줄이고 환경 단위 관리 구조로 정리 |

---

### 📌 5.2 최종 설계 의의

최종 V4 구조는 다음 기준을 균형 있게 반영한 MoMent 프로젝트의 최종 AWS 클라우드 인프라 설계이다.

- 보안
- 비용
- 운영성
- 구현 가능성
- 장애 대응 가능성

---

<div align="center">

[◀ 🚀 설치 가이드](./설치-가이드) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ☁️ 인프라 설계 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 👨‍👩‍👧 [페르소나 & 유저 스토리 ▶](./Persona-&-User-Story)

</div>