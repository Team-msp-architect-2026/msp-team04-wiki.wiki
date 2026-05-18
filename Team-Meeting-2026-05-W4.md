# 📝 2026년 5월 4주차 팀 내부 회의록

---

## 1. 주간 회의 운영 방식

MoMent 팀은 주 2회 강사 피드백 미팅 및 팀 내부 회의를 기준으로 프로젝트 진행 상황을 관리합니다.

| 요일 | 미팅 목적 |
| --- | --- |
| 월요일 | 주간 계획 수립, 진행 상황 공유, 우선순위 정리, 리스크 점검 |
| 금요일 | 한 주간 진행 결과 공유, 이슈 회고, 완료 기능 데모 및 다음 액션 정리 |

월요일 미팅에서는 이번 주에 무엇을 할지 정리하고,  
금요일 미팅에서는 실제로 무엇을 완료했는지 확인하는 방식으로 운영합니다.

---

## 2. 5월 4주차 회의 배경

5월 3주차까지는 앱 기능 구현과 로컬 API 연동을 중심으로 작업을 진행했으나,  
강사 피드백을 반영하여 이번 주부터는 **클라우드 인프라 구성과 배포 흐름을 먼저 잡는 방향**으로 우선순위를 조정했습니다.

기존에는 로컬에서 프론트엔드와 백엔드 API 연동을 완료한 뒤 클라우드 환경으로 이전하는 흐름을 고려했지만,  
이 방식은 서버 배포 후 환경변수, API URL, 인증, DB 연결 등을 다시 수정해야 할 가능성이 높다고 판단했습니다.

따라서 이번 주부터는 다음 방향으로 진행합니다.

| 기존 방향 | 변경 방향 |
| --- | --- |
| 로컬 개발 후 클라우드 이전 | 클라우드 배포 환경을 먼저 구성 |
| 기능 개발 우선 | CI/CD 및 인프라 기반 우선 |
| 단순 개발 서버 중심 | Docker 이미지 기반 배포 |
| 추후 AWS 이전 | AWS 환경 기준으로 API 연동 |
| 기존 Multi Account 표현 | Single Account 기반 Multi-VPC Hub-and-Spoke 구조로 현실화 |

---

## 3. 인프라 아키텍처 수정 방향

### 1) 최종 구조 방향

MoMent 인프라는 **Single Account 기반 Multi-VPC Hub-and-Spoke 구조**로 수정합니다.

현재 부트캠프 실습 환경에서는 실제 AWS Organizations 기반 Multi Account를 구성하기 어렵기 때문에,  
단일 AWS 계정 안에서 VPC를 분리하여 운영 환경과 유사한 보안 경계와 네트워크 구조를 표현합니다.

```text
Single AWS Account
│
├─ Network VPC
│  ├─ Transit Gateway
│  ├─ NAT Gateway
│  └─ optional Network Firewall
│
├─ Prod App VPC
│  ├─ ALB
│  ├─ EKS
│  └─ Backend / AI / Batch Pods
│
├─ Prod Data VPC
│  ├─ RDS
│  ├─ Redis
│  └─ OpenSearch
│
├─ Dev App VPC
│  ├─ Dev ALB
│  └─ Dev EKS
│
└─ Dev Data VPC
   ├─ Dev RDS
   ├─ Dev Redis
   └─ Dev OpenSearch
```

---

### 2) TGW 사용 이유

이번 구조에서는 VPC가 총 5개로 분리되므로,  
VPC 간 통신을 개별 Peering으로 연결하기보다 **Transit Gateway를 중심으로 중앙 라우팅**하는 구조를 선택했습니다.

TGW의 역할은 다음과 같습니다.

| 역할 | 설명 |
| --- | --- |
| VPC 간 중앙 라우팅 | Network, Prod App, Prod Data, Dev App, Dev Data VPC를 중앙에서 연결 |
| Prod/Dev 분리 | Dev App이 Prod Data에 접근하지 못하도록 분리 |
| App/Data 연결 | App VPC에서 필요한 Data VPC로만 접근 허용 |
| 중앙 Egress 제어 | App VPC의 외부 인터넷 통신을 Network VPC의 NAT Gateway로 통제 |
| 보안 경계 강화 | 단일 VPC subnet 분리가 아니라 VPC 단위로 보안 경계 설정 |

---

### 3) 3-tier와의 차이

일반적인 3-tier 구조는 하나의 VPC 안에서 Public / Private App / Private Data Subnet을 나누는 방식입니다.

하지만 MoMent는 단일 VPC 내부 계층 분리가 아니라,  
**VPC 자체를 App, Data, Dev, Prod 영역으로 분리**합니다.

| 구분 | 일반 3-tier | MoMent 수정 구조 |
| --- | --- | --- |
| 분리 단위 | Subnet | VPC |
| 네트워크 연결 | 같은 VPC 내부 라우팅 | TGW 기반 VPC 간 라우팅 |
| 보안 경계 | Subnet / Security Group 중심 | VPC / TGW Route Table / Security Group 중심 |
| Dev/Prod 분리 | 논리적 분리 수준 | VPC 단위 분리 |
| App/Data 분리 | Subnet 단위 | VPC 단위 |

---

## 4. 이번 주 Top 3 우선순위

| 우선순위 | 항목 | 사유 |
| --- | --- | --- |
| P1 | M2 인프라 아키텍처 재정의 및 이슈 재등록 | 이번 주 인프라 작업의 기준이 되는 구조이므로, 아키텍처와 이슈 범위가 먼저 확정되어야 Terraform과 CI/CD 작업의 재작업을 줄일 수 있다. |
| P1 | 백엔드 Docker 이미지 빌드 및 ECR Push CI 파이프라인 구성 | 로컬 개발 후 서버 이전 방식이 아니라, 클라우드 배포 환경을 먼저 만들고 API 연동을 진행하기 위한 선행 작업이다. |
| P2 | Terraform 기반 인프라 개발 환경 준비 및 초기 네트워크 모듈 착수 | Network VPC, App VPC, Data VPC, TGW, NAT Gateway 등 핵심 인프라를 코드로 관리하기 위한 기반 작업이다. |

### Stretch 목표

| 항목 | 설명 |
| --- | --- |
| EKS 최소 배포 준비 | ECR Push가 완료되면 백엔드 이미지를 EKS에 배포할 수 있도록 Kubernetes manifest 또는 Helm 구조 검토 |
| ArgoCD 구조 초안 | GitOps 적용을 위한 Application / repository 구조 초안 작성 |
| 비용 산정 정리 | TGW, NAT Gateway, EKS, RDS, Redis, OpenSearch 비용 리스크 정리 |

---

## 5. 개인별 주간 Commitment

### 정아름 (@armddi)

| Commitment | DoD |
| --- | --- |
| M2 인프라 아키텍처 재정의 | Single Account 기반 Multi-VPC Hub-and-Spoke 구조 문서 수정 완료 |
| 아키텍처 오류 수정 | WAF/ACM/ALB 흐름, AWS Load Balancer Controller 역할, EKS Control Plane/Data Plane 표현 수정 |
| M2 이슈 재등록 | 기존 M2 이슈 중 유지/삭제/수정 대상 정리 후 신규 이슈 등록, milestone/label/assignee 지정 |
| 백엔드 CI/CD 1단계 구축 | Dockerfile 작성, 로컬 Docker build 성공, GitHub Actions에서 Gradle bootJar 및 Docker build 실행 확인 |
| ECR Push 구성 | GitHub Actions를 통해 백엔드 Docker 이미지가 ECR에 Push되는 것 확인 |
| CI/CD 문서화 | 필요한 GitHub Secrets 또는 OIDC 설정, ECR Repository 이름, AWS Region, 실행 조건 정리 |

---

### 김민지 (@cakefeelsgood)

| Commitment | DoD |
| --- | --- |
| Terraform 기반 인프라 개발 환경 준비 | Terraform 디렉토리 구조 생성, provider/backend/variables/outputs 기본 파일 작성 |
| 네트워크 초기 구조 정리 | Network VPC, Prod App VPC, Prod Data VPC, Dev App VPC, Dev Data VPC 모듈 분리 기준 정리 |
| TGW 구조 초안 작성 | TGW Attachment, TGW Route Table, prod/dev/egress 라우팅 방향 초안 작성 |
| Terraform 검증 | terraform fmt 실행, terraform validate 통과 또는 실패 원인 문서화 |
| PR 생성 | Terraform 초기 구조 작업 후 PR 생성 및 리뷰 요청 |

---

### 공동

| Commitment | DoD |
| --- | --- |
| 인프라 방향 최종 합의 | Single Account 기반 Multi-VPC Hub-and-Spoke 구조를 팀 기준 아키텍처로 확정 |
| 메가존 멘토링 대응 | GitHub에 질문 사항 업로드 후 멘토링 피드백 정리 |
| 기능 개발 범위 재조정 | 개발 기능은 MVP 중심으로 축소하고, 인프라/배포 작업 우선순위 반영 |
| 이번 주 산출물 정리 | 아키텍처 문서, 이슈 재등록 내역, CI/CD 진행 결과를 GitHub Wiki 또는 Issue에 기록 |

---

## 6. 블로커 & 의존성 사전 식별

| 블로커 | 관련 담당 | 영향 | 대응 |
| --- | --- | --- | --- |
| Multi-VPC 네트워크 구조 확정 필요 | 정아름, 김민지 | Terraform 모듈 작성과 EKS 배포 준비가 지연될 수 있음 | Network/App/Data VPC 구조와 TGW Route Table 방향을 먼저 문서화 |
| ECR 및 GitHub Actions 인증 방식 결정 필요 | 정아름 | ECR Push CI 파이프라인 구성이 지연될 수 있음 | ECR Repository 이름, AWS Region, GitHub Secrets 또는 OIDC Role 목록 정리 |
| TGW Route Table 설계 복잡도 | 김민지 | Prod/Dev 분리와 App/Data 연결 정책이 섞일 수 있음 | prod/dev/egress Route Table을 분리해 설계 |
| 비용 부담 | 공동 | EKS, TGW, NAT Gateway, RDS, Redis, OpenSearch 상시 운영 시 비용 증가 가능 | 데모 시간 중심 운영, NAT 최소화, Network Firewall/전체 모니터링은 후순위 |
| 기존 이슈와 신규 방향 불일치 | 정아름 | M2 작업 진행 중 중복 또는 누락 발생 가능 | 기존 이슈 유지/삭제/수정 대상을 먼저 정리 후 재등록 |

---

## 7. 리스크 프리뷰

| 카테고리 | 리스크 | 가능성 | 영향도 | 대응 |
| --- | --- | --- | --- | --- |
| 인프라 | 5개 VPC와 TGW 기반 구조로 인해 라우팅 설정이 복잡해질 수 있음 | Medium | High | TGW Route Table을 문서로 먼저 정리 후 Terraform에 반영 |
| 일정 | 아키텍처 수정과 이슈 재등록이 늦어지면 CI/CD와 Terraform 착수가 밀릴 수 있음 | Medium | High | 월요일~화요일 안에 아키텍처와 이슈를 먼저 확정 |
| 비용 | EKS, TGW, NAT Gateway, RDS, Redis, OpenSearch를 상시 운영하면 비용이 커질 수 있음 | Medium | High | 필요한 시간에만 리소스를 생성하고, Network Firewall과 고급 모니터링은 optional 처리 |
| 배포 | Dockerfile, 환경변수, GitHub Actions, ECR 인증 설정이 동시에 필요하여 CI/CD 오류 가능성 있음 | Medium | Medium | 이번 주 목표를 EKS 전체 배포가 아닌 ECR Push CI 성공으로 제한 |
| 보안 | GitHub Actions 설정 중 AWS Key, DB 비밀번호, JWT Secret 노출 위험 | Medium | High | 민감 정보는 GitHub Secrets 또는 OIDC 기반 Role로 처리하고 코드에 직접 작성하지 않음 |
| 기능 | 인프라 작업 비중이 커지면서 앱 기능 개발 속도가 느려질 수 있음 | Medium | Medium | 핵심 기능은 카카오 로그인, 자녀 조회, 프로그램 조회, 추천 API, AI 연동 중심으로 축소 |

---

## 8. 메가존 멘토링 준비 질문사항

| 번호 | 질문 | 비고 |
| --- | --- | --- |
| Q1 | Single Account 기반 Multi-VPC Hub-and-Spoke 구조에서 TGW를 사용하는 것이 부트캠프 프로젝트 범위에서 적절한지, 또는 단일 VPC 3-tier로 축소하는 것이 더 나은지 궁금합니다. | TGW 사용 근거와 비용/복잡도 피드백 필요 |
| Q2 | EKS 사용에 대해 오버엔지니어링 우려가 있었는데, Backend API / AI Service / Batch Job을 분리해 운영하는 구조라면 EKS 선택 근거가 충분한지 궁금합니다. | EKS vs ECS/EC2 선택 근거 검토 |
| Q3 | CI/CD를 먼저 구축하고 클라우드 환경에서 API 연동을 진행하는 방향이 적절한지 궁금합니다. | 로컬 개발 후 배포 방식과 비교 피드백 필요 |
| Q4 | TGW 기반 Network VPC 중앙 NAT Egress 구조를 데모 환경에서 어디까지 구현하고, 어디부터 문서화로 남기는 것이 적절한지 궁금합니다. | 비용과 구현 범위 조정 필요 |
| Q5 | MSP 클라우드 아키텍트 프로젝트 발표에서 Multi-VPC, EKS, Terraform, CI/CD 중 어떤 포인트를 가장 강조하면 좋을지 궁금합니다. | 발표 전략 피드백 필요 |

---

## 9. 결정 사항

| 구분 | 결정 내용 |
| --- | --- |
| 아키텍처 방향 | Single Account 기반 Multi-VPC Hub-and-Spoke 구조로 확정 |
| VPC 구성 | Network VPC, Prod App VPC, Prod Data VPC, Dev App VPC, Dev Data VPC 총 5개 VPC |
| TGW 역할 | VPC 간 중앙 라우팅, Prod/Dev 분리, App/Data 연결, 중앙 Egress 제어 |
| Primary Region | ap-northeast-3 Osaka를 Primary Region으로 사용 |
| Secondary Region | us-east-1은 CloudFront용 ACM 인증서 발급 및 향후 DR/백업 후보 리전으로 정리 |
| ECR 위치 | Primary Region인 ap-northeast-3에 구성 |
| WAF/ACM 표현 | WAF는 CloudFront Web ACL, ACM은 HTTPS 인증서로 표현하고 네트워크 홉처럼 그리지 않음 |
| ALB Controller 표현 | AWS Load Balancer Controller는 사용자 트래픽 경로가 아닌 ALB 생성/관리 제어 컴포넌트로 표현 |
| EKS 표현 | EKS Control Plane은 AWS Managed, Worker Node와 Pod는 사용자 VPC Private Subnet에 배치되는 구조로 표현 |
| 개발 범위 | 앱 기능은 MVP 중심으로 축소 |
| 인프라 우선순위 | Docker, ECR, GitHub Actions, EKS, Terraform, TGW를 우선 추진 |
| 모니터링/로깅 | 초기 메인 아키텍처에서는 축소하거나 optional/후순위로 분리 |

---

## 10. 다음 액션 아이템

| 담당자 | 작업 내용 | 상태 |
| --- | --- | --- |
| 공동 | 아키텍처 문서 수정 및 최종 구조 반영 | 진행 중 |
| 공동 | M2 기존 이슈 유지/삭제/수정 대상 정리 | 예정 |
| 공동 | M2 신규 이슈 재등록 및 milestone/label/assignee 지정 | 예정 |
| 공동 | 백엔드 Dockerfile 작성 | 예정 |
| 공동 | GitHub Actions 기반 Gradle bootJar / Docker build / ECR Push 구성 | 예정 |
| 공동 | CI/CD 설정 문서화 | 예정 |
| 공동 | Terraform 디렉토리 구조 생성 | 예정 |
| 공동 | provider/backend/variables/outputs 기본 파일 작성 | 예정 |
| 공동 | Network VPC / App VPC / Data VPC / TGW 모듈 초안 작성 | 예정 |
| 공동 | terraform fmt 및 validate 확인 | 예정 |
| 공동 | 메가존 멘토링 질문 GitHub 업로드 | 예정 |
| 공동 | 멘토링 후 인프라 범위 및 구현 우선순위 재조정 | 예정 |
| 공동 | AWS 비용 및 리소스 운영 방식 검토 | 예정 |

---

## 11. 5월 4주차 최종 정리

### 1) 이번 주 핵심 결정 사항

| 구분 | 결정 내용 |
| --- | --- |
| 인프라 구조 | Single Account 기반 Multi-VPC Hub-and-Spoke 구조로 확정 |
| VPC 수 | Network / Prod App / Prod Data / Dev App / Dev Data 총 5개 |
| 네트워크 연결 | Transit Gateway 기반 중앙 라우팅 |
| Egress | Network VPC 중앙 NAT Gateway 기반으로 통제 |
| Dev/Prod 분리 | Dev App/Data와 Prod App/Data를 VPC 및 TGW Route Table로 분리 |
| App/Data 분리 | App VPC와 Data VPC를 별도 VPC로 분리 |
| CI/CD | 백엔드 Docker 이미지 빌드 및 ECR Push를 이번 주 선행 작업으로 진행 |
| Terraform | 인프라 개발 환경 및 네트워크 초기 모듈 착수 |
| 개발 범위 | 핵심 기능 중심 MVP로 축소 |
| 모니터링/로깅 | 초기에는 optional 또는 후순위로 분리 |

---

### 2) 이번 주 주요 산출물 목표

| 산출물 | 상태 |
| --- | --- |
| 5월 4주차 팀 내부 회의록 | 작성 완료 |
| 수정된 인프라 아키텍처 문서 | 진행 중 |
| M2 인프라 이슈 재등록 | 예정 |
| 백엔드 Dockerfile | 예정 |
| GitHub Actions backend-ci.yml | 예정 |
| ECR Repository 및 이미지 Push 확인 | 예정 |
| Terraform 디렉토리 구조 | 예정 |
| Network/TGW 모듈 초안 | 예정 |
| 메가존 멘토링 질문 목록 | 예정 |

---

### 3) 다음 주 준비 사항

| 구분 | 준비 내용 |
| --- | --- |
| 인프라 | Terraform 기반 Network VPC, TGW, App/Data VPC 구성 진행 |
| 배포 | ECR Push 이후 EKS 배포 준비 |
| CI/CD | GitHub Actions CI 결과 확인 및 개선 |
| 앱 연동 | 클라우드 백엔드 API 주소 기준으로 프론트 연동 준비 |
| 문서화 | 아키텍처, CI/CD, Terraform, 비용 전략 문서 최신화 |
| 멘토링 | 메가존 피드백 반영 여부 정리 |
| 비용 | EKS, TGW, NAT, RDS, Redis, OpenSearch 운영 비용 검토 |