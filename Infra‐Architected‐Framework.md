# ☁️ 인프라 설계
 
> MoMent AWS 클라우드 인프라 설계 문서  
> 기반: AWS Well-Architected Framework  
> 프로젝트 기간: 2026.04.19 – 2026.06.19
 
---
 
## 1. 전체 AWS 아키텍처 개요

> 아래 다이어그램은 MoMent 인프라 전체 구성을 나타냅니다.
<img width="1080" height="1076" alt="image" src="https://github.com/user-attachments/assets/d93258f0-f23c-4df4-9802-6d741162fb70" />

 
MoMent 인프라는 **모바일 앱 → 진입 계층 → 애플리케이션 계층 → 데이터 계층** 흐름으로 구성된다.
 
| 구분 | 구성 요소 | 설명 |
|---|---|---|
| 사용자 영역 | React Native App | 로그인, 추천, 예약·결제, 커뮤니티, 알림 |
| 진입 계층 | Route53, WAF, ACM, Public ALB, Transit Gateway, Kubernetes Ingress | 공통 DNS, 웹 방어, TLS 종료, VPC 간 사설 라우팅 |
| 애플리케이션 계층 | EKS, Spring Boot Backend API | 인증, 추천, 예약, 결제, 알림 API 처리 |
| 데이터 계층 | RDS PostgreSQL | 사용자, 자녀, 프로그램, 예약, 결제, 후기, 알림 데이터 |
| 캐시·동시성 계층 | ElastiCache Redis | 선착순 예약 분산 락, 토큰 blacklist, 캐시 |
| 배치 계층 | EventBridge, Lambda, S3, Spring Batch | 공공데이터 수집, 원천 데이터 적재, 정제 후 DB 저장 |
| AI 연동 계층 | AI Service, OpenSearch | 의미 기반 검색, 추천 설명, 후기 요약 |
| 운영 계층 | CloudWatch, Prometheus, Grafana, Loki | 메트릭 수집, 로그 집계, 대시보드 |
| 배포 계층 | GitHub Actions, ECR, ArgoCD | 이미지 빌드, ECR Push, GitOps 기반 EKS 배포 |
| 보안 계층 | IAM, IRSA, Security Group, Sealed Secrets | 권한 제어, Secret 관리, 네트워크 접근 통제 |
 
### Account / Region 구성
 
| 논리 Account | 환경 | Region | 주요 용도 |
|---|---|---|---|
| Network Account | 공통 | 논리 영역 | Route53, WAF, ACM, Public ALB, TGW, NAT |
| DEV Account | DEV | us-east-1 (미국 북버지니아) | 개발/검증 환경, 최소 스펙 |
| PROD Account | PROD | ap-northeast-3 (일본 오사카) | 운영 환경, HPA, Multi-AZ, ArgoCD |
 
> 교육용 단일 AWS 계정 제약으로 실습 환경에서는 Region 단위 논리 분리를 적용하며, 운영 전환 시 AWS Organizations 기반 Multi Account 구조로 확장한다.
 
---
 
## 2. VPC 3계층 구조
 
MoMent 인프라는 **Ingress VPC / App VPC / Data VPC** 3계층으로 분리한다.
 
### VPC CIDR 구성
 
| 논리 Account | 환경 | VPC 구분 | VPC CIDR | 주요 용도 |
|---|---|---|---|---|
| Network Account | DEV | Dev Ingress VPC | 10.10.0.0/16 | Dev ALB, TGW Attachment, NAT |
| DEV Account | DEV | Dev App VPC | 10.11.0.0/16 | EKS Dev, Backend API, AI Service, Batch Job |
| DEV Account | DEV | Dev Data VPC | 10.12.0.0/16 | RDS Dev, Redis Dev, OpenSearch Dev |
| Network Account | PROD | Prod Ingress VPC | 10.20.0.0/16 | 운영 환경 외부 진입, Public ALB, TGW |
| PROD Account | PROD | Prod App VPC | 10.21.0.0/16 | EKS Prod, Backend API, AI Service, HPA |
| PROD Account | PROD | Prod Data VPC | 10.22.0.0/16 | RDS Multi-AZ, Redis Replica, OpenSearch |
 
### Subnet 구성
 
| VPC 구분 | Subnet 유형 | 배치 리소스 | 외부 접근 | 목적 |
|---|---|---|---|---|
| Ingress VPC | **Public Subnet** | ALB, NAT Gateway | 가능 | 외부 요청 수신 및 Private Outbound 통신 |
| Ingress VPC | TGW Attachment Subnet | TGW Attachment | 불가 | Ingress ↔ App/Data VPC 사설 라우팅 |
| APP VPC | **Private App Subnet** | EKS NodeGroup, Backend/Batch/AI Pod, ArgoCD, Prometheus/Grafana/Loki | 불가 | 애플리케이션 워크로드 실행 |
| Data VPC | **Private Data Subnet** | RDS PostgreSQL, ElastiCache Redis, OpenSearch | 불가 | 데이터 저장소 격리 및 외부 접근 차단 |
 
### Route Table
 
| Route Table | 연결 Subnet | 기본 경로 | 역할 |
|---|---|---|---|
| Ingress Public Route Table | Ingress VPC Public Subnet | 0.0.0.0/0 → Internet Gateway | 외부 요청 수신, ALB/NAT Gateway 인터넷 연결 |
| Ingress TGW Route Table | TGW Attachment Subnet | App/Data VPC CIDR → Transit Gateway | Ingress ↔ App/Data VPC 사설 라우팅 |
| Private App Route Table | App VPC Private App Subnet | 0.0.0.0/0 → NAT Gateway | EKS 워크로드 Outbound 및 데이터 계층 접근 |
| Private Data Route Table | Data VPC Private Data Subnet | App VPC CIDR → TGW / 인터넷 기본 경로 없음 | RDS, Redis, OpenSearch 외부 접근 차단 |
 
---
 
## 3. EKS 클러스터 구성
 
### 클러스터 사양
 
| 항목 | 사양 |
|---|---|
| Kubernetes 버전 | 1.29 / API Endpoint Private 모드 |
| 노드 인스턴스 | t3.large, Managed Node Group, 최소 2 ~ 최대 10 |
| 설치 애드온 | VPC CNI, CoreDNS, kube-proxy, AWS Load Balancer Controller, EBS CSI Driver |
 
### NodeGroup 구성
 
| NodeGroup | 배치 대상 | 인스턴스 | 노드 수 | 목적 |
|---|---|---|---|---|
| backend-nodegroup | Spring Boot Backend API | t3.large | 2~6 | 사용자 API 요청 안정 처리 |
| batch-nodegroup | Spring Batch Job | t3.large | 0~3 | 배치 실행 시 확장, API와 분리 |
| ai-nodegroup | AI Service Pod | t3.xlarge / g4dn.xlarge | 0~2 | AI 연산 부하 분리, GPU 확장 가능 |
| ops-nodegroup | ArgoCD, Prometheus, Grafana, Loki | t3.medium | 1~2 | 배포·모니터링 도구 안정 운영 |
 
- Namespace 분리: `moment-backend` / `moment-ai` / `moment-batch` / `monitoring` / `argocd`
- Pod 배치: `nodeSelector`, `nodeAffinity`, `taints/tolerations` 활용
### HPA 오토스케일 구성
 
| 대상 | 기준 메트릭 | 최소 Pod | 최대 Pod | 목적 |
|---|---|---|---|---|
| Backend API | CPU 70% | 2 | 10 | 사용자 API 요청 증가 대응 |
| AI Service | CPU 75% | 1 | 4 | AI 검색·요약 요청 증가 대응 |
| Batch Worker | CPU 70% | 0 | 3 | 배치 처리량 증가 대응 |
 
### Ingress 및 ALB 연동
 
| 항목 | 설정 내용 |
|---|---|
| Controller | AWS Load Balancer Controller |
| Public ALB 배치 | Network Account Ingress VPC Public Subnet |
| Listener | HTTPS 443 / HTTP 80 → HTTPS Redirect |
| EKS 내부 라우팅 | Kubernetes Ingress / Service |
| 연결 방식 | TGW 기반 Private Routing |
 
---
 
## 4. RDS PostgreSQL 설정
 
| 항목 | 설정값 |
|---|---|
| DB Engine | PostgreSQL 15.x |
| 인스턴스 (prod) | db.r6g.large (Graviton) |
| 스토리지 | gp3 100GB, Auto Scaling 활성화 |
| 암호화 | KMS CMK |
| 자동 백업 / PITR | 7일 보존, 5분 단위 복구 가능 |
| **Multi-AZ** | prod 환경 활성화 (dev 비활성화) |
| 접근 제어 | Private Data Subnet 배치, sg-rds: sg-eks-node 5432만 허용 |
 
### Multi-AZ 장애 조치 흐름
 
```
① Primary RDS 장애 발생
    ↓ 자동 감지
② RDS 장애 감지 → ③ Standby DB 승격 (Standby → Primary)
    ↓ DNS 전환 / Endpoint 유지
④ Endpoint DNS 갱신 → ⑤ Backend API 재연결 (DB 커넥션 재시도/복구)
    ↓ 재연결
⑥ 서비스 정상 처리 재개
```
 
> 핵심: 애플리케이션은 RDS Endpoint DNS를 사용하므로, 장애 후 커넥션 풀을 통해 재연결 기능을 구성한다. Java 기반 애플리케이션에서는 DNS 캐싱 설정을 주의해야 한다.
 
---
 
## 5. ElastiCache Redis 구성
 
| 항목 | 설정값 |
|---|---|
| 엔진 | Redis OSS 7.x |
| 구성 | Replication Group, Multi-AZ + Auto Failover (prod) |
| DEV 구성 | Single Node |
 
### Redis 활용 영역
 
| 사용 영역 | 처리 내용 | Redis 활용 방식 |
|---|---|---|
| 선착순 예약 | 동일 프로그램 동시 신청 제어 | SETNX 기반 분산 락 |
| 추천 결과 캐싱 | 동일 조건 추천 요청 반복 처리 | TTL 기반 Cache |
| 토큰 제어 | 로그아웃/탈퇴 토큰 차단 | Token Blacklist |
| AI 결과 캐싱 | 동일 조건 반복 AI 호출 최소화 | 캐시 키: 자녀 프로필 해시 + 검색 파라미터 |
 
### Redis 장애 조치 흐름
 
```
① Primary Redis 장애 발생
    ↓ 자동 감지 (ElastiCache 장애 감지)
② → ③ Replica Node 승격 (Replica → Primary)
    ↓ DNS 전환 / Endpoint 유지
④ Endpoint DNS 갱신 → ⑤ Backend API 재연결 (Redis 커넥션 재시도/복구)
    ↓ 재연결
⑥ Redis 기능 정상 처리 (캐시 / 락 / 세션 처리 정상화)
```
 
---
 
## 6. S3 버킷 구성
 
| 버킷명 | 용도 |
|---|---|
| moment-static-{env} | 정적 리소스 |
| moment-raw-data-{env} | 공공데이터 원시 데이터 |
| moment-terraform-state | Terraform State 저장 |
 
---
 
## 7. 보안 그룹 설계
 
화이트리스트 정책 적용: **모든 Inbound 기본 차단, 명시적 허용만 통과**
 
| 보안 그룹 | Inbound 허용 | 설명 |
|---|---|---|
| sg-alb | 0.0.0.0/0 → 443 | Public ALB 인터넷 HTTPS 허용 |
| sg-app-ingress | sg-alb 또는 Ingress VPC CIDR → Backend target port | ALB/TGW 경유 요청을 EKS Ingress로 전달 |
| sg-eks-node | sg-alb → NodePort, sg-eks-node → All | ALB → 노드 트래픽, 노드 간 내부 통신 |
| sg-rds | sg-eks-node → 5432 | DB 접근: Backend API만 허용 |
| sg-redis | sg-eks-node → 6379 | Cache 접근: Backend API만 허용 |
| sg-opensearch | sg-eks-node 또는 App VPC CIDR → 443/9200 | AI Service만 Vector Search 접근 허용 |
| sg-lambda | None | Lambda Outbound 전용 |
 
---
 
## 8. IAM Role / IRSA 설계
 
IRSA(IAM Roles for Service Accounts): EKS OIDC Provider를 통해 Pod별 IAM Role 부여. Pod 침해 시 해당 Service Account 권한 범위 내에서만 피해가 격리된다.
 
| Service Account | IAM 역할 | 허용 권한 |
|---|---|---|
| backend-api-sa | moment-backend-role | SQS:SendMessage, S3:GetObject |
| batch-job-sa | moment-batch-role | S3:Read, RDS Connect |
| argocd-sa | moment-argocd-role | ECR:GetAuthToken |
| prometheus-sa | moment-prometheus-role | CloudWatch:GetMetrics |
| lambda-execution | moment-lambda-role | S3:PutObject, SQS:Send |
 
### HTTPS / TLS 보안
 
- AWS Certificate Manager(ACM)으로 SSL/TLS 인증서 발급, 자동 갱신
- ALB에 TLS 1.2/1.3만 허용 (`ELBSecurityPolicy-TLS13-1-2-2021-06`)
- HTTP(80)는 HTTPS로 301 Redirect
### Secret 관리
 
- DB 비밀번호, JWT Secret, OAuth Client Secret, API Key, Slack Webhook URL 등 민감정보는 코드 및 Git에 저장 금지
- AWS Secrets Manager로 저장 → 애플리케이션이 API로 동적 조회
- Kubernetes Secret은 **Sealed Secret**으로 암호화 후 GitOps Repository 관리
### NetworkPolicy
 
| 정책 | 내용 |
|---|---|
| Default Deny | 모든 Pod Inbound/Outbound 기본 차단 |
| Allow ALB to Backend | ALB Ingress에서 Backend API로만 접근 허용 |
| Allow Backend to DB | Backend에서 RDS 5432 접근 허용 |
| Allow Backend to Redis | Backend에서 Redis 6379 접근 허용 |
| Allow Backend to AI | Backend에서 AI Service 접근 허용 |
| Allow Prometheus Scrape | Prometheus가 메트릭 endpoint 접근 허용 |
 
---
 
## 9. Amazon OpenSearch Service
 
| 항목 | 설정 |
|---|---|
| 용도 | 프로그램/후기 임베딩 기반 의미 검색 (Vector Index) |
| PROD 구성 | Multi-AZ Node 구성 |
| DEV 구성 | Single Node 또는 Optional 구성 |
 
---
 
<div align="center">

[◀ 🚀 설치 가이드](./설치-가이드) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ☁️ 인프라 설계&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 👨‍👩‍👧 [페르소나 & 유저 스토리 ▶](./Persona-&-User-Story) 

</div>