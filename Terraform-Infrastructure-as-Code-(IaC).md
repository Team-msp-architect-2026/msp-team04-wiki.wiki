# 🧱 Terraform IaC 구성

> 🏗️ MoMent AWS 인프라 이행 문서  
> ⚙️ 기반: Terraform Infrastructure as Code  
> 🧩 대상: Terraform 코드 구조, Environment 구성, Module 분리, 변수 및 State 관리  
> ✅ 목적: MoMent 인프라가 Terraform 코드에서 어떤 방식으로 구성되어 있는지 설명

---

## 🧭 1. 문서 목적

이 문서는 MoMent 인프라를 Terraform IaC로 어떻게 구성했는지 정리한 이행 문서이다.

인프라 설계 문서가 전체 AWS 아키텍처와 네트워크 흐름을 설명한다면,  
이 문서는 실제 인프라 코드가 어떤 구조로 작성되어 있는지에 초점을 둔다.

즉, 이 문서에서는 다음 내용을 중심으로 다룬다.

| 구분 | 설명 |
|---|---|
| Terraform 도입 배경 | MoMent에서 왜 IaC가 필요했는지 설명 |
| Terraform 선택 이유 | 수동 구축, CloudFormation, CDK가 아닌 Terraform을 선택한 이유 |
| 코드 디렉터리 구조 | environments와 modules가 어떤 기준으로 분리되어 있는지 설명 |
| Environment 구조 | dev, prod, network, shared Root Module의 역할 |
| Module 구조 | VPC, EKS, RDS, Redis, OpenSearch 등 재사용 모듈 구성 |
| 변수 관리 | variables.tf, terraform.tfvars, terraform.tfvars.example의 역할 |
| Output 관리 | 모듈 간 연결과 운영 검증에 필요한 output 구조 |
| State 관리 | S3 Backend와 DynamoDB Lock 기반 상태 관리 |
| 코드 운영 기준 | plan, apply, moved block, enable flag 사용 기준 |

---

## 🧩 2. Terraform IaC 도입 배경

MoMent 인프라는 단순히 EC2 서버 한 대를 생성하는 구조가 아니다.

서비스 운영을 위해 Network, Application, Data, Security, Observability, Data Pipeline 영역의 여러 AWS 리소스가 함께 구성된다.

| 영역 | 주요 구성 |
|---|---|
| Network | VPC, Subnet, Route Table, NAT Gateway, Transit Gateway, OpenVPN |
| Application | EKS, Managed NodeGroup, ALB Controller, IRSA |
| Data | RDS PostgreSQL, ElastiCache Redis, OpenSearch |
| Data Pipeline | EventBridge, Lambda Collector, S3, SQS |
| Security | IAM Role, IAM Policy, Security Group, Secrets Manager |
| Edge | Route53, ACM, CloudFront, WAF, ALB |
| Observability | CloudWatch Alarm, SNS, Slack Notifier Lambda |
| Shared | ECR, 공통 Secret, 공통 관리 리소스 |

이러한 리소스를 AWS Console에서 직접 생성하면 초기에는 빠르게 보일 수 있다.

하지만 Dev와 Prod를 분리하고, 리소스를 반복적으로 올리고 내리며, 장애 대응과 운영 검증까지 진행해야 하는 프로젝트에서는 수동 구축 방식만으로는 한계가 크다.

---

### ⚠️ 2.1 수동 구축의 한계

| 문제 | 설명 |
|---|---|
| 설정 누락 가능성 | Subnet, Route Table, Security Group, IAM Policy 등 세부 설정이 빠질 수 있음 |
| 환경 불일치 | Dev와 Prod가 같은 구조처럼 보여도 실제 설정이 달라질 수 있음 |
| 변경 추적 어려움 | 누가, 언제, 어떤 인프라 설정을 바꿨는지 Git 기준으로 확인하기 어려움 |
| 재현성 부족 | 리소스를 삭제 후 다시 만들 때 동일한 구조를 보장하기 어려움 |
| 장애 대응 어려움 | 장애 발생 시 현재 리소스 구성이 의도한 구성인지 비교하기 어려움 |
| 비용 관리 어려움 | Dev, Prod 리소스를 선택적으로 생성하거나 제거하기 어려움 |

MoMent 프로젝트에서는 Dev 환경을 비용 절감을 위해 내렸다가 다시 올리는 상황이 있었고,  
Prod 환경도 최종 검증과 발표 시점에 맞춰 필요한 리소스를 활성화해야 했다.

따라서 인프라를 코드로 정의하고, Git으로 변경 이력을 관리하며, 동일한 구조를 재현할 수 있는 IaC 방식이 필요했다.

---

## ⚙️ 3. 왜 Terraform인가

MoMent에서는 IaC 도구로 Terraform을 선택하였다.

Terraform은 AWS 리소스를 선언형 코드로 작성하고, 현재 상태와 목표 상태를 비교한 뒤 변경 사항을 적용할 수 있다.

---

### ✅ 3.1 AWS Console 수동 구축이 아닌 이유

| 기준 | 수동 구축 | Terraform |
|---|---|---|
| 재현성 | 동일 구성 재생성 어려움 | 코드 기준으로 재생성 가능 |
| 변경 추적 | Console 변경 이력 추적 어려움 | Git commit, PR 기준 추적 가능 |
| 사전 검증 | 변경 전 영향 파악 어려움 | terraform plan으로 변경 사항 확인 가능 |
| 협업 | 개인 작업에 의존 | 팀 단위 리뷰 가능 |
| 환경 분리 | Dev, Prod 불일치 가능 | 환경별 코드와 변수로 분리 가능 |
| 장애 복구 | 수동 복구 필요 | 코드 기준으로 복구 가능 |

MoMent는 Dev, Prod, Network, Shared 영역을 나누어 관리해야 했기 때문에  
수동 구축보다 Terraform 기반 코드 관리가 더 적합했다.

---

### ✅ 3.2 CloudFormation이 아닌 이유

CloudFormation은 AWS 공식 IaC 서비스라는 장점이 있다.

하지만 MoMent 프로젝트에서는 다음 이유로 Terraform이 더 적합했다.

| 기준 | Terraform 선택 이유 |
|---|---|
| 가독성 | HCL 문법이 비교적 간결하고 읽기 쉬움 |
| 모듈화 | VPC, EKS, RDS, Redis 등 리소스를 module 단위로 분리하기 좋음 |
| 변경 검증 | terraform plan을 통해 생성, 수정, 삭제 대상을 사전에 확인 가능 |
| 환경 분리 | dev, prod, network, shared를 Root Module로 나누기 쉬움 |
| 실무 활용성 | 다양한 클라우드 인프라 실무에서 널리 사용됨 |
| 협업 구조 | Git 기반 PR 리뷰와 잘 맞음 |

CloudFormation은 AWS에 강하게 통합되어 있지만,  
MoMent처럼 여러 환경과 모듈을 분리하고 반복적으로 검증해야 하는 구조에서는 Terraform이 더 적합했다.

---

### ✅ 3.3 CDK가 아닌 이유

CDK는 TypeScript, Python 같은 프로그래밍 언어로 인프라를 작성할 수 있다.

하지만 MoMent에서는 인프라 구조 자체를 팀원이 쉽게 읽고 검토할 수 있는 형태가 중요했다.

| 기준 | Terraform 선택 이유 |
|---|---|
| 선언형 구조 | 인프라 리소스와 변수 구조가 명확하게 드러남 |
| 리뷰 용이성 | PR에서 어떤 리소스가 변경되는지 확인하기 쉬움 |
| 학습 부담 | 애플리케이션 코드보다 인프라 선언 구조로 이해하기 쉬움 |
| 상태 관리 | State와 Plan을 기준으로 현재 상태와 목표 상태 비교 가능 |
| 모듈 경계 | 환경별, 리소스별 모듈 분리가 명확함 |

CDK는 강력하지만, 프로젝트 기간과 팀 협업 기준에서는 Terraform의 선언형 구조가 더 적합했다.

---

## 🗂️ 4. Terraform 코드 전체 구조

MoMent Terraform 코드는 크게 두 영역으로 나뉜다.

| 구분 | 역할 |
|---|---|
| terraform/environments | 실제 apply 대상이 되는 환경별 Root Module |
| terraform/modules | 환경에서 호출하는 재사용 가능한 Child Module |

구조를 단순화하면 다음과 같다.

| 경로 | 설명 |
|---|---|
| terraform/environments/dev | Dev 환경 인프라 정의 |
| terraform/environments/prod | Prod 환경 인프라 정의 |
| terraform/environments/network | 공통 네트워크 허브 인프라 정의 |
| terraform/environments/shared | ECR 등 공통 리소스 정의 |
| terraform/modules/vpc | VPC, Subnet, Route Table 등 네트워크 기본 모듈 |
| terraform/modules/tgw | Transit Gateway 구성 모듈 |
| terraform/modules/eks | EKS Cluster 구성 모듈 |
| terraform/modules/nodegroup | EKS Managed NodeGroup 구성 모듈 |
| terraform/modules/rds | RDS PostgreSQL 구성 모듈 |
| terraform/modules/redis | ElastiCache Redis 구성 모듈 |
| terraform/modules/opensearch | OpenSearch 구성 모듈 |
| terraform/modules/data-pipeline | 공공데이터 수집 파이프라인 구성 모듈 |
| terraform/modules/workload-irsa | Backend, AI, Batch 워크로드용 IRSA 모듈 |
| terraform/modules/external-secrets-irsa | External Secrets Operator용 IRSA 모듈 |
| terraform/modules/edge | Route53, ACM, CloudFront, WAF 등 Edge 구성 모듈 |
| terraform/modules/openvpn | 운영자 접근용 OpenVPN 구성 모듈 |
| terraform/modules/alerting-slack-notifier | CloudWatch Alarm Slack 알림 Lambda 모듈 |

---

## 🌎 5. Environment 구성

Environment는 실제 Terraform 명령을 실행하는 Root Module이다.

MoMent에서는 환경별 책임과 apply 범위를 분리하기 위해 dev, prod, network, shared를 별도로 구성하였다.

| Environment | 역할 |
|---|---|
| dev | 개발 및 검증용 AWS 리소스 구성 |
| prod | 운영 기준 검증 및 최종 시연용 AWS 리소스 구성 |
| network | Dev와 Prod가 공통으로 사용하는 네트워크 허브 구성 |
| shared | 특정 환경 하나에 종속되지 않는 공통 리소스 구성 |

이렇게 나눈 이유는 하나의 Terraform 코드에서 모든 리소스를 한 번에 관리하면  
Dev 변경이 Prod에 영향을 줄 수 있고, Network 변경과 Application 변경이 섞일 수 있기 때문이다.

Environment를 분리하면 변경 범위가 명확해지고, plan 결과를 환경 단위로 확인할 수 있다.

---

### 🧪 5.1 dev Environment

dev Environment는 개발, 기능 검증, Smoke Test, GitOps 검증을 위한 리소스를 관리한다.

| 구성 | 설명 |
|---|---|
| Dev VPC | 개발 환경 네트워크 구성 |
| Dev EKS | Backend, AI, Batch 워크로드 검증 |
| Dev NodeGroup | 개발 워크로드 실행 노드 구성 |
| Dev RDS | 개발용 PostgreSQL 구성 |
| Dev Redis | 캐시, 락, 토큰 처리 검증 |
| Dev OpenSearch | 검색 기능 검증 |
| Dev IRSA | Pod별 AWS 권한 분리 |
| Dev External Secrets | Secrets Manager 기반 Secret 전달 검증 |
| Dev Monitoring 연계 | 개발 환경 관측성 및 HPA 검증 기반 구성 |

Dev는 운영 수준의 고가용성보다 비용 최적화와 기능 검증에 초점을 둔다.

---

### 🏁 5.2 prod Environment

prod Environment는 운영 기준 검증과 최종 발표 시연을 위한 리소스를 관리한다.

| 구성 | 설명 |
|---|---|
| Prod VPC | 운영 환경 네트워크 구성 |
| Prod EKS | 운영 워크로드 실행 환경 |
| Prod NodeGroup | Core, Ops 등 역할 기반 노드 구성 |
| Prod RDS | Multi-AZ, Backup, Final Snapshot 기준 구성 |
| Prod Redis | Replication Group, Multi-AZ, Auto Failover 기준 구성 |
| Prod OpenSearch | 운영 검색 서비스 기준 구성 |
| Prod IRSA | 운영 Pod별 AWS 권한 분리 |
| Prod Edge | Route53, ACM, CloudFront, WAF 등 외부 진입 계층 구성 |
| Prod Alerting | CloudWatch Alarm, SNS, Slack 알림 연계 구성 |

Prod는 Dev와 기본 구조를 공유하되,  
안정성, 장애 대응, 데이터 보호 기준을 더 강하게 반영한다.

---

### 🌐 5.3 network Environment

network Environment는 Dev와 Prod가 공통으로 사용하는 네트워크 허브를 관리한다.

| 구성 | 설명 |
|---|---|
| Network VPC | 공통 네트워크 허브 |
| Public Subnet | NAT Gateway, OpenVPN 배치 |
| TGW Subnet | Transit Gateway Attachment 배치 |
| NAT Gateway | Dev, Prod Private Subnet의 Outbound 경로 |
| Transit Gateway | Network, Dev, Prod VPC 연결 |
| OpenVPN | 운영자 내부 접근 경로 |

Network는 Dev와 Prod를 직접 연결하지 않고,  
Transit Gateway Route Table을 통해 필요한 경로만 통제하는 역할을 한다.

---

### 📦 5.4 shared Environment

shared Environment는 특정 환경 하나에만 속하지 않는 공통 리소스를 관리한다.

| 구성 | 설명 |
|---|---|
| ECR | Backend, AI, Batch 이미지 저장소 |
| 공통 Secret | 환경 공통 Secret 기준 |
| 공통 IAM | 환경 공통 권한 리소스 |
| 공통 관리 리소스 | 여러 환경에서 참조 가능한 리소스 |

Shared는 Dev와 Prod에서 함께 참조할 수 있는 리소스를 별도로 분리하기 위한 구조이다.

---

## 📦 6. Module 구성

Module은 반복되는 AWS 리소스 구성을 재사용하기 위해 만든 Child Module이다.

MoMent에서는 Environment에 모든 리소스를 직접 작성하지 않고,  
역할별 module을 호출하여 인프라를 조립하는 구조로 구성하였다.

| Module | 역할 |
|---|---|
| vpc | VPC, Subnet, Route Table, Internet Gateway 등 네트워크 기본 구성 |
| tgw | Transit Gateway, VPC Attachment, TGW Route Table 구성 |
| eks | EKS Cluster, OIDC Provider, Cluster 기반 리소스 구성 |
| nodegroup | EKS Managed NodeGroup 구성 |
| rds | PostgreSQL RDS 구성 |
| redis | ElastiCache Redis 구성 |
| opensearch | OpenSearch Domain 구성 |
| s3 | Raw 데이터 저장용 S3 Bucket 구성 |
| sqs | Batch 이벤트 전달용 SQS Queue 구성 |
| data-pipeline | EventBridge, Lambda Collector, S3, SQS 기반 수집 인프라 구성 |
| iam | IAM Role, IAM Policy 구성 |
| workload-irsa | Backend, AI, Batch 등 워크로드용 IRSA 구성 |
| external-secrets-irsa | External Secrets Operator용 IRSA 구성 |
| edge | Route53, ACM, CloudFront, WAF 등 Edge 리소스 구성 |
| openvpn | 운영자 내부 접근용 OpenVPN 구성 |
| profile-image-bucket | 프로필 이미지 저장용 S3 Bucket 구성 |
| alerting-slack-notifier | CloudWatch Alarm을 Slack으로 전달하는 Lambda 구성 |

---

## 🔁 7. Environment와 Module의 관계

MoMent Terraform 구조에서 Environment는 전체 조립을 담당하고,  
Module은 실제 AWS 리소스 생성을 담당한다.

| 구분 | 역할 |
|---|---|
| Environment | 어떤 환경에 어떤 리소스를 만들지 결정 |
| Module | 특정 AWS 리소스 묶음을 생성 |
| Variable | Environment에서 Module로 전달하는 입력값 |
| Output | Module이 생성한 리소스 정보를 Environment로 반환 |

예를 들어 dev Environment는 vpc module을 호출하면서 Dev CIDR, Subnet CIDR, Environment Name 등을 전달한다.

prod Environment도 같은 vpc module을 사용할 수 있지만,  
Prod CIDR과 운영 기준 값을 다르게 전달한다.

이 구조를 통해 Dev와 Prod는 같은 모듈 구조를 공유하면서도  
환경별로 다른 설정을 적용할 수 있다.

---

## 🧩 8. Module 분리 기준

MoMent에서는 AWS 리소스의 책임과 변경 단위를 기준으로 Module을 분리하였다.

| 분리 기준 | 설명 |
|---|---|
| 책임 단위 | VPC, EKS, RDS처럼 역할이 명확한 리소스끼리 묶음 |
| 변경 영향도 | 변경 위험도가 큰 리소스를 별도 모듈로 분리 |
| 재사용성 | Dev와 Prod에서 같은 구조를 재사용할 수 있도록 구성 |
| 의존성 | VPC 위에 EKS와 Data Tier가 올라가는 구조 반영 |
| 검증 용이성 | 특정 리소스 변경 시 plan 결과를 좁은 범위에서 확인 가능 |

예를 들어 EKS Cluster와 NodeGroup은 서로 관련되어 있지만 변경 주기가 다르다.

Cluster 자체는 자주 바뀌지 않지만, NodeGroup의 인스턴스 타입, 노드 수, taint, label은 비용과 워크로드에 따라 조정될 수 있다.

따라서 EKS Cluster와 NodeGroup을 분리하여 관리하였다.

---

## 📝 9. Terraform 파일 역할

각 Environment와 Module은 공통적으로 main.tf, variables.tf, outputs.tf 같은 파일 구조를 가진다.

| 파일 | 역할 |
|---|---|
| main.tf | 실제 리소스 정의 또는 module 호출 |
| variables.tf | 입력 변수 정의 |
| outputs.tf | 생성된 리소스 정보 출력 |
| provider.tf | AWS Provider 및 Backend 설정 |
| terraform.tfvars | 실제 환경에 적용되는 변수 값 |
| terraform.tfvars.example | 필요한 변수 예시와 입력값 문서화 |
| moved-*.tf | Terraform State 주소 변경 이력 관리 |
| .terraform.lock.hcl | Provider 버전 잠금 |

---

### 🔧 9.1 main.tf

main.tf는 해당 Environment 또는 Module의 핵심 구성을 정의한다.

Environment의 main.tf는 주로 module 호출을 담당한다.

Module의 main.tf는 실제 AWS 리소스 생성을 담당한다.

| 위치 | 역할 |
|---|---|
| environments/dev/main.tf | Dev 환경에 필요한 module 호출 |
| environments/prod/main.tf | Prod 환경에 필요한 module 호출 |
| environments/network/main.tf | Network VPC, TGW, NAT, OpenVPN 관련 module 호출 |
| modules/vpc/main.tf | VPC, Subnet, Route Table 등 실제 AWS 리소스 정의 |
| modules/eks/main.tf | EKS Cluster 관련 AWS 리소스 정의 |

즉, Environment의 main.tf는 조립 역할이고,  
Module의 main.tf는 실제 리소스 생성 역할이다.

---

### 🔣 9.2 variables.tf

variables.tf는 해당 Environment 또는 Module이 입력받는 값을 정의한다.

MoMent에서는 환경별 차이를 코드에 직접 고정하지 않고 변수로 분리하였다.

| 변수 유형 | 목적 |
|---|---|
| project_name | 리소스 이름 prefix 구성 |
| environment | dev, prod, network 등 환경 구분 |
| vpc_cidr | VPC CIDR 정의 |
| subnet_cidrs | Subnet CIDR 정의 |
| enable_* | 특정 리소스 생성 여부 제어 |
| instance_type | EC2 또는 NodeGroup 인스턴스 타입 |
| min_size, max_size, desired_size | NodeGroup 크기 설정 |
| deletion_protection | RDS 등 주요 리소스 삭제 보호 |
| skip_final_snapshot | RDS 삭제 시 final snapshot 기준 |
| tags | 공통 태그 적용 |

이 방식은 Dev와 Prod가 같은 코드를 사용하되,  
값만 다르게 주입할 수 있게 한다.

---

### 📄 9.3 terraform.tfvars

terraform.tfvars는 실제 환경에 적용되는 변수 값을 담는다.

같은 module을 사용하더라도 dev와 prod는 tfvars 값이 다르다.

| 항목 | Dev | Prod |
|---|---|---|
| environment | dev | prod |
| VPC CIDR | Dev CIDR | Prod CIDR |
| EKS Node 수 | 최소 구성 중심 | 운영 기준 구성 |
| RDS 설정 | 개발 기준 | Multi-AZ, Backup 기준 |
| Redis 설정 | 단일 또는 최소 구성 | Replication, Failover 기준 |
| enable flag | 비용 최적화 중심 | 운영 검증 기준 |

tfvars는 환경별 실제 인프라 차이를 관리하는 핵심 파일이다.

---

### 📘 9.4 terraform.tfvars.example

terraform.tfvars.example은 실제 운영 값을 담는 파일이 아니라,  
어떤 변수가 필요한지 보여주는 예시 파일이다.

| 목적 | 설명 |
|---|---|
| 입력값 문서화 | 어떤 변수를 설정해야 하는지 확인 가능 |
| 신규 환경 구성 참고 | 새 환경을 만들 때 기본 템플릿으로 활용 |
| 민감 정보 보호 | 실제 Secret 값은 넣지 않고 형식만 제공 |
| 협업 편의성 | 팀원이 필요한 변수 목록을 빠르게 파악 가능 |

실제 Secret 값은 Git에 저장하지 않고 AWS Secrets Manager와 External Secrets 구조로 분리한다.

---

### 📤 9.5 outputs.tf

outputs.tf는 Terraform이 생성한 리소스 정보를 외부로 전달하기 위해 사용한다.

MoMent에서는 다음과 같은 값들이 output으로 관리된다.

| Output 유형 | 설명 |
|---|---|
| VPC ID | 다른 모듈에서 VPC 참조 |
| Subnet ID | EKS, RDS, Redis 등 배치 대상 참조 |
| Security Group ID | 서비스 간 접근 제어 참조 |
| EKS Cluster Name | kubectl, IRSA, GitOps 연계에 사용 |
| OIDC Provider ARN | IRSA 구성에 사용 |
| RDS Endpoint | 애플리케이션 DB 연결 정보 구성에 사용 |
| Redis Endpoint | 캐시 연결 정보 구성에 사용 |
| OpenSearch Endpoint | 검색 서비스 연결 정보 구성에 사용 |
| S3 Bucket Name | 데이터 파이프라인에서 참조 |
| SQS Queue URL | Batch Worker 이벤트 수신에 사용 |

outputs.tf는 모듈 간 연결과 운영 검증에 필요한 값을 확인하는 기준이 된다.

---

## 🧠 10. enable flag 구조

MoMent Terraform 코드에서는 일부 리소스를 항상 생성하지 않고,  
enable flag를 통해 생성 여부를 제어한다.

이 구조는 비용 최적화와 환경별 리소스 제어를 위해 사용된다.

| Flag 유형 | 목적 |
|---|---|
| enable_dev_* | Dev 리소스 생성 여부 제어 |
| enable_prod_* | Prod 리소스 생성 여부 제어 |
| enable_*_vpc | 환경별 VPC 생성 여부 제어 |
| enable_*_eks | 환경별 EKS 생성 여부 제어 |
| enable_*_rds | 환경별 RDS 생성 여부 제어 |
| enable_*_redis | 환경별 Redis 생성 여부 제어 |
| enable_*_opensearch | 환경별 OpenSearch 생성 여부 제어 |
| enable_*_edge | Edge 계층 생성 여부 제어 |

MoMent는 비용 절감과 검증 일정에 따라 Dev와 Prod 리소스를 올리고 내리는 상황이 있었다.

따라서 enable flag를 통해 필요한 리소스만 선택적으로 생성할 수 있게 구성하였다.

다만 enable flag를 잘못 변경하면 대규모 destroy plan이 발생할 수 있으므로  
항상 terraform plan 결과를 먼저 확인해야 한다.

---

## 🔐 11. IAM / IRSA 코드 구조

IAM과 IRSA는 Terraform 코드에서 중요한 보안 영역이다.

MoMent는 Pod가 AWS 리소스에 접근할 때 장기 Access Key를 사용하지 않고,  
Kubernetes ServiceAccount와 IAM Role을 연결하는 IRSA 구조를 사용한다.

| 구성 | 설명 |
|---|---|
| IAM Role | AWS 권한을 부여받는 주체 |
| IAM Policy | 허용할 AWS API와 Resource 범위 |
| OIDC Provider | EKS와 IAM을 연결하는 신뢰 기반 |
| ServiceAccount | Kubernetes Pod가 사용하는 계정 |
| IRSA Annotation | ServiceAccount와 IAM Role 연결 |

IRSA 대상은 다음과 같이 나뉜다.

| 대상 | Terraform 관리 목적 |
|---|---|
| backend-api | Backend Pod에 필요한 AWS 권한 부여 |
| ai-service | AI Service Pod에 필요한 AWS 권한 부여 |
| batch-job | S3, SQS 등 데이터 처리 권한 부여 |
| external-secrets | Secrets Manager 조회 권한 부여 |
| aws-load-balancer-controller | ALB, TargetGroup, Listener 관리 권한 부여 |

이 구조는 Pod별 최소 권한을 적용하기 위해 분리하였다.

---

## 🗄️ 12. Data Tier Module 구조

Data Tier는 RDS, Redis, OpenSearch로 나뉜다.

각 리소스는 장애 영향도와 변경 위험도가 크기 때문에 별도 module로 분리되어 있다.

| Module | 관리 리소스 | 분리 이유 |
|---|---|---|
| rds | PostgreSQL DB Instance, Subnet Group, Parameter 관련 구성 | 데이터 저장소로 삭제 및 변경 영향이 큼 |
| redis | ElastiCache Redis, Subnet Group, Replication Group | 캐시, 락, 세션성 데이터 처리 |
| opensearch | OpenSearch Domain, Security Group, Access Policy | 검색 인덱스와 의미 검색 데이터 관리 |

Data Tier는 App Subnet이 아니라 Private Data Subnet에 배치된다.

Terraform 코드에서는 VPC module의 output으로 나온 Private Data Subnet ID를  
RDS, Redis, OpenSearch module에 전달하는 방식으로 연결한다.

---

## ☸️ 13. EKS Module 구조

EKS 관련 코드는 Cluster와 NodeGroup을 분리하여 관리한다.

| Module | 역할 |
|---|---|
| eks | EKS Cluster, OIDC Provider, Cluster 기반 설정 |
| nodegroup | Managed NodeGroup, 인스턴스 타입, 노드 수, Label, Taint 구성 |

이렇게 분리한 이유는 Cluster와 NodeGroup의 변경 주기가 다르기 때문이다.

| 구분 | 변경 특성 |
|---|---|
| EKS Cluster | 변경 위험도가 높고 자주 바뀌지 않음 |
| NodeGroup | 워크로드 규모, 비용, 역할에 따라 조정 가능 |
| Addon | CoreDNS, kube-proxy, VPC CNI 등 클러스터 구성 요소 관리 |
| IRSA | Cluster OIDC 기반으로 ServiceAccount별 권한 연결 |

MoMent에서는 Dev와 Prod EKS를 각각 별도 환경에서 구성하며,  
NodeGroup 규모와 역할은 환경별로 다르게 설정한다.

---

## 🌉 14. Network Module 구조

네트워크 관련 코드는 VPC와 TGW 중심으로 구성된다.

| Module | 역할 |
|---|---|
| vpc | VPC, Subnet, Route Table, Internet Gateway 등 기본 네트워크 구성 |
| tgw | Transit Gateway, Attachment, Route Table, Route 구성 |
| openvpn | 운영자 내부 접근용 OpenVPN EC2와 user_data 구성 |

Network 구성은 다른 모든 리소스의 기반이 된다.

EKS, RDS, Redis, OpenSearch는 모두 VPC와 Subnet 위에 배치되므로,  
Terraform 코드에서도 Network 계층의 output을 다른 module에서 참조한다.

---

## 📥 15. Data Pipeline Module 구조

Data Pipeline은 공공데이터 수집과 Batch 처리를 위한 인프라 코드이다.

| 구성 | 설명 |
|---|---|
| EventBridge | 정해진 주기에 Lambda Collector 실행 |
| Lambda Collector | 공공데이터 API 호출 및 원천 데이터 수집 |
| S3 Raw Bucket | 수집한 원천 데이터 저장 |
| SQS Queue | Batch Worker에 처리 이벤트 전달 |
| IAM Role / Policy | Lambda, S3, SQS 접근 권한 구성 |

Terraform 코드에서는 Lambda 소스 파일을 archive_file로 패키징하고,  
생성된 zip 파일을 Lambda Function에 연결한다.

Data Pipeline은 단순 애플리케이션 코드가 아니라  
AWS 이벤트, 저장소, 큐, 권한이 함께 연결된 인프라 구성이다.

---

## 📊 16. Alerting Module 구조

MoMent에서는 AWS Managed Service 레벨 알림을 Terraform으로 관리한다.

| 구성 | 설명 |
|---|---|
| CloudWatch Alarm | RDS, Redis, ALB 등 AWS 리소스 상태 감시 |
| SNS Topic | Alarm 이벤트 전달 |
| Slack Notifier Lambda | SNS 이벤트를 Slack 메시지로 변환 |
| Lambda Permission | SNS가 Lambda를 호출할 수 있도록 권한 부여 |

PrometheusRule, Alertmanager, Grafana Dashboard 같은 Kubernetes 내부 알림은 GitOps 영역에서 관리하고,  
CloudWatch 기반 AWS 알림은 Terraform 영역에서 관리한다.

이렇게 나누면 AWS 리소스 알림과 Kubernetes 리소스 알림의 책임이 명확해진다.

---

## 🧾 17. moved 파일 구조

Terraform 코드에는 moved-*.tf 파일이 포함될 수 있다.

moved 파일은 Terraform 리소스 주소가 변경되었을 때  
기존 리소스를 삭제 후 재생성하지 않고 state 주소만 이동시키기 위해 사용한다.

| 목적 | 설명 |
|---|---|
| 리소스 주소 변경 | module 경로나 resource 이름이 바뀐 경우 |
| 재생성 방지 | 실제 AWS 리소스를 삭제하지 않고 state 기준 주소만 변경 |
| 리팩토링 안정성 | 코드 구조를 바꾸면서 기존 리소스를 유지 |
| 운영 안정성 | RDS, Secret, IAM 등 민감 리소스 재생성 방지 |

MoMent에서는 Secret, Alerting 등 일부 리소스 구조를 정리하면서  
moved 파일을 사용해 state 정합성을 유지하였다.

---

## 🧱 18. Backend / Provider 구조

Terraform은 현재 상태를 관리하기 위해 state가 필요하다.

MoMent에서는 로컬 state가 아니라 원격 backend를 사용하여 상태를 관리한다.

| 구성 | 역할 |
|---|---|
| S3 Backend | Terraform state 파일 저장 |
| DynamoDB Lock | 동시에 apply되는 것을 방지하기 위한 Lock 관리 |
| AWS Provider | AWS 리소스 생성 및 변경 |
| Provider Lock File | 사용하는 Provider 버전 고정 |

원격 backend를 사용하면 개인 로컬 환경에 state가 흩어지지 않고,  
팀 기준으로 동일한 Terraform 상태를 참조할 수 있다.

---

## 🏷️ 19. Naming / Tag 구조

Terraform 코드에서는 리소스 이름과 태그를 일관되게 관리한다.

일반적으로 project_name과 environment 값을 조합하여 리소스 이름을 만든다.

| 항목 | 목적 |
|---|---|
| project_name | MoMent 리소스 식별 |
| environment | dev, prod, network, shared 구분 |
| name prefix | 리소스 이름 충돌 방지 |
| common tags | 비용, 소유자, 환경, 프로젝트 식별 |
| module tags | 모듈별 리소스 태그 일관성 유지 |

이 구조를 통해 AWS Console에서도 리소스가 어떤 환경과 목적에 속하는지 구분할 수 있다.



---

<div align="center">

[◀ ☁️ 인프라 설계](./인프라-설계) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🧱 Terraform IaC 구성 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [☸️ EKS 클러스터 구축 ▶](./EKS-클러스터-구축)

</div>