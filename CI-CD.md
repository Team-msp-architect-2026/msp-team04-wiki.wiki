# 🔁 GitHub Actions CI/CD 구축
 
> MoMent CI/CD 파이프라인 설계 문서  
> GitHub Actions + ArgoCD GitOps 기반  
> 프로젝트 기간: 2026.04.19 – 2026.06.19
 
---
 
## 1. 전체 CI/CD 파이프라인 흐름도
 
```
[CI Pipeline]
GitHub Actions 실행
    → Docker Build (애플리케이션 이미지 빌드)
    → ECR Push (컨테이너 이미지 저장)
    → tag update
 
[GitOps CD]
GitOps Repo Update (Manifest image tag 변경)
    → ArgoCD Sync (Desired State 동기화)
    → EKS 배포 (Kubernetes 워크로드 반영)
 
[지속 감시]
ArgoCD 지속 감시 → Git 상태와 클러스터 상태 비교 → 차이 발생 시 자동 Sync
```
 
**역할 분리 원칙**
 
| 도구 | 담당 역할 |
|---|---|
| GitHub Actions | Build, Test, ECR Push, Manifest 이미지 태그 변경 |
| ECR | 서비스별 Docker Image 저장 |
| GitOps Repo | Kubernetes Manifest 원본 저장 |
| ArgoCD | Manifest 감지, Sync, 배포 상태 확인 |
| EKS | 실제 서비스 Pod 실행 |
 
---
 
## 2. PR 파이프라인
 
PR 생성 또는 새 커밋 Push 시 자동 실행.
 
### 실행 항목
 
1. **코드 Checkout + JDK 17 설정**
2. **Gradle 빌드 + 단위 테스트** (커버리지 최소 70%)
3. **Checkstyle + SpotBugs** 정적 분석
4. **Terraform fmt + validate**
5. **Docker Build 가능 여부 검증**
### 최적화
 
- 병렬 실행 가능한 Job 분리
- GitHub Actions Cache로 Gradle 의존성 + Docker Layer 캐싱 적용
---
 
## 3. main 머지 파이프라인
 
main 브랜치 push 이벤트 발생 시 자동 실행.
 
### 실행 순서
 
```
① 변경된 서비스 컴포넌트 감지
② Docker 이미지 Multi-stage 빌드
③ ECR 이미지 Push (태그: Git SHA)
④ Kubernetes Manifest 업데이트 (이미지 태그 변경)
⑤ GitOps Repo 커밋·Push
⑥ ArgoCD 자동 Sync
⑦ EKS 배포
```
 
> GitHub Actions는 빌드 + ECR Push까지만 담당. 실제 EKS 배포는 ArgoCD가 처리한다.
 
---
 
## 4. Terraform Apply 자동화
 
Terraform 관련 파일이 변경된 PR이 main에 머지될 때 자동 실행.
 
1. `terraform plan` 결과를 PR 코멘트로 게시
2. 팀원 검토 후 수동 승인 (GitHub Environments: `required_reviewers`)
3. 승인 완료 후 `terraform apply` 실행
| 환경 | Apply 방식 |
|---|---|
| dev | 자동 Apply 허용 |
| staging | 수동 승인 필수 |
| prod | 수동 승인 필수 |
 
---
 
## 5. ECR 이미지 관리
 
| 항목 | 설정 내용 |
|---|---|
| Repository 구성 | 서비스별 독립 Repository: Backend API / AI Service / Batch Job |
| 이미지 태그 | Git SHA (commit hash) → 배포 이미지와 소스 코드 1:1 추적, `image_tag_mutability: IMMUTABLE` |
| 보안 스캔 | 이미지 Push 시 자동 취약점 스캔. CRITICAL/HIGH 발견 시 CloudWatch Events → Slack 알림 |
| 수명 주기 정책 | 태그 없는 이미지 + 오래된 이미지 자동 삭제 (스토리지 비용 관리) |
| 접근 제어 | GitHub Actions: OIDC Provider로 ECR Push / EKS 노드: 노드 IAM Role로 ECR Pull / 장기 자격증명 GitHub Secrets 저장 금지 |
 
---
 
## 6. ArgoCD GitOps 배포
 
### Kubernetes Manifest 구조
 
Kustomize를 사용하여 공통 Base + 환경별 Overlay로 분리 관리.
 
```
k8s/
├── base/           # 공통 Base Manifest
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/        # dev 환경 Overlay
    │   ├── values-dev.yaml
    │   └── kustomization.yaml
    ├── staging/
    └── prod/       # prod 환경 Overlay (replicas, image tag, resources, ingress host, secret)
```
 
### 환경별 Sync 전략
 
| 환경 | Sync 방식 | Prune | Self Heal |
|---|---|---|---|
| dev | Auto Sync | 활성화 | 활성화 |
| staging | Manual Sync | 활성화 | 활성화 |
| prod | Manual Sync | 수동 확인 | 활성화 |
 
---
 
## 7. dev / staging / prod 환경별 분기 전략
 
### Terraform 변수 분리
 
| 변수명 | dev | staging | prod | 설명 |
|---|---|---|---|---|
| instance_type | t3.medium | t3.large | t3.xlarge | EKS 노드 |
| rds_instance_class | db.t3.micro | db.t3.medium | db.r6g.large | RDS |
| desired_capacity | 2 | 3 | 4 | 기본 노드 수 |
| rds_multi_az | false | false | true | Multi-AZ |
| redis_num_nodes | 1 | 2 | 3 | Redis 노드 수 |
 
- 각 모듈은 재사용 가능하도록 독립 구성
- 환경별 설정 차이는 `terraform.tfvars`로만 주입
- 모듈 코드 변경 없이 환경별 차이 관리
---
 
## 8. Rollback 전략
 
배포 실패 시 ArgoCD Rollback과 Kubernetes Rolling Update 전략을 함께 사용.
 
| 항목 | 설정 |
|---|---|
| 배포 방식 | Rolling Update (maxSurge: 1, maxUnavailable: 0) |
| Rollback 기준 | 이전 정상 Git Commit / ArgoCD Rollback |
| 이미지 태그 | Git SHA (버전 명확성 보장) |
| 장애 감지 | Readiness Probe, Liveness Probe |
| 복구 방식 | Git Revert 또는 ArgoCD Rollback UI |
| 배포 이력 | revisionHistoryLimit: 5~10 |
 
> **배포 실패 복구 목표: 5분 이내**
 
---
 
## 9. Terraform IaC 구성
 
### Remote State (S3 Backend + DynamoDB Lock)
 
| 항목 | 설정값 |
|---|---|
| 버킷명 | moment-terraform-state |
| 버전 관리 | 활성화 (이력 보존) |
| 암호화 | SSE-S3 (AES-256) |
| 퍼블릭 접근 | 완전 차단 |
| State 경로 | moment/{env}/terraform.tfstate |
| DynamoDB Lock 테이블명 | terraform-state-lock (기본 키: LockID) |
 
### 모듈 구조
 
```
terraform/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── backend.tf
│   ├── staging/
│   └── prod/
└── modules/
    ├── vpc/
    ├── eks/
    ├── rds/
    ├── redis/
    ├── ecr/
    ├── iam/
    └── security-groups/
```
 
---
<div align="center">

[◀ ☁️ 인프라 설계](https://github.com/Team-msp-architect-2026/msp-team04-wiki/wiki/Infra%E2%80%90Architected%E2%80%90Framework) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🔁 GitHub Actions CI/CD 구축 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [🧾 API 명세서 ▶](https://github.com/Team-msp-architect-2026/msp-team04-wiki/wiki/API-Specification) 

</div>