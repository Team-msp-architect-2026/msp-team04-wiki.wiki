# 🔁 CI/CD

## GitHub Actions CI/CD 구축

## 1. 구축 배경

MoMent는 Spring Boot Backend, AI Service, Batch 등 여러 애플리케이션을 AWS EKS 환경에 배포하는 프로젝트이다.

애플리케이션 코드가 변경될 때마다 개발자가 직접 Docker 이미지를 빌드하고, Amazon ECR에 업로드한 뒤 Kubernetes 배포 설정을 수정하는 방식은 다음과 같은 문제가 있다.

- 반복적인 수동 빌드 및 배포 작업 발생
- 개발자마다 배포 절차가 달라질 가능성
- 잘못된 이미지 태그 적용 가능성
- 배포 과정과 변경 이력 추적의 어려움
- AWS Access Key 관리에 따른 보안 위험
- 장애 발생 시 이전 버전으로 복구하기 어려움

이를 개선하기 위해 GitHub Actions와 ArgoCD를 활용하여 CI/CD 파이프라인을 구축하였다.

GitHub Actions는 애플리케이션의 빌드, 테스트, Docker 이미지 생성 및 ECR 업로드를 담당하고, ArgoCD는 Git에 저장된 Kubernetes 배포 설정을 기준으로 EKS 클러스터에 애플리케이션을 배포하도록 구성하였다.

---

## 2. 구축 목표

CI/CD 파이프라인을 통해 다음 사항을 달성하고자 하였다.

- 코드 변경 시 빌드 과정 자동화
- Docker 이미지 생성 및 ECR 업로드 자동화
- 배포 이미지 버전 추적
- GitOps 기반 Kubernetes 배포
- Dev와 Prod 환경 분리
- AWS 인증 정보의 안전한 관리
- 배포 이력 확인 및 롤백 가능
- 개발자별 수동 배포 절차 최소화

---

## 3. 전체 CI/CD 구성

MoMent의 CI/CD 파이프라인은 다음과 같이 구성하였다.

    개발자 코드 Push
            ↓
    GitHub Repository
            ↓
    GitHub Actions 실행
            ↓
    애플리케이션 빌드 및 테스트
            ↓
    Docker 이미지 생성
            ↓
    GitHub Actions OIDC 인증
            ↓
    Amazon ECR 이미지 Push
            ↓
    Kubernetes Manifest 이미지 태그 변경
            ↓
    ArgoCD가 Git 변경 사항 감지
            ↓
    AWS EKS에 신규 버전 배포
            ↓
    Pod 상태 및 애플리케이션 동작 확인

GitHub Actions와 ArgoCD의 역할을 분리하여 CI와 CD를 구성하였다.

| 구분 | 담당 도구 | 주요 역할 |
|---|---|---|
| CI | GitHub Actions | 빌드, 테스트, Docker 이미지 생성 |
| 이미지 저장소 | Amazon ECR | 애플리케이션 이미지 저장 및 버전 관리 |
| 배포 설정 관리 | Git Repository | Kubernetes Manifest 및 이미지 태그 관리 |
| CD | ArgoCD | Git 변경 감지 및 EKS 배포 |
| 실행 환경 | Amazon EKS | 컨테이너 기반 애플리케이션 실행 |

---

## 4. CI 과정

GitHub Repository에 코드가 Push되면 GitHub Actions Workflow가 실행된다.

CI 과정에서는 다음 작업을 수행한다.

1. GitHub Repository 코드 Checkout
2. 빌드 환경 구성
3. 애플리케이션 의존성 설치
4. 애플리케이션 빌드
5. 테스트 실행
6. Docker 이미지 생성
7. AWS 인증
8. Amazon ECR 로그인
9. Docker 이미지에 태그 적용
10. Amazon ECR에 이미지 Push

전체 흐름은 다음과 같다.

    Source Code
        ↓
    Build
        ↓
    Test
        ↓
    Docker Build
        ↓
    ECR Login
        ↓
    Docker Push

빌드 또는 테스트 과정에서 오류가 발생하면 이후 단계가 실행되지 않도록 하여 정상적으로 검증된 이미지가 ECR에 등록되도록 구성하였다.

---

## 5. Docker 이미지 생성

애플리케이션을 동일한 환경에서 실행할 수 있도록 Docker 이미지로 패키징하였다.

서비스별 Dockerfile을 기준으로 이미지를 생성하고 Amazon ECR에 업로드하였다.

이미지 저장 구조 예시는 다음과 같다.

    Amazon ECR
    ├── backend-api
    ├── ai-service
    └── batch-service

Docker 이미지에는 배포 버전을 구분할 수 있도록 이미지 태그를 적용하였다.

이미지 태그 예시는 다음과 같다.

    backend-api:latest
    backend-api:dev
    backend-api:{commit-sha}

`latest` 태그만 사용하는 경우 현재 실행 중인 이미지의 정확한 버전을 확인하기 어렵기 때문에, Git Commit SHA 등 변경 이력을 확인할 수 있는 값을 이미지 태그로 활용하도록 구성하였다.

이를 통해 어떤 코드가 어떤 Docker 이미지로 배포되었는지 추적할 수 있다.

---

## 6. Amazon ECR 연동

GitHub Actions에서 생성한 Docker 이미지는 Amazon ECR에 저장하였다.

Amazon ECR을 사용함으로써 다음과 같은 효과를 얻을 수 있다.

- AWS 내부의 안전한 컨테이너 이미지 저장
- EKS와의 원활한 연동
- 서비스별 이미지 Repository 분리
- 이미지 태그를 통한 버전 관리
- 이전 이미지 보관 및 롤백 활용
- IAM 기반 접근 제어

GitHub Actions는 AWS 인증 후 Amazon ECR에 로그인하고, 생성된 Docker 이미지를 지정된 Repository에 Push하도록 구성하였다.

---

## 7. GitHub Actions OIDC 인증

GitHub Actions에서 AWS 리소스에 접근하기 위해 장기간 사용하는 Access Key를 GitHub Secrets에 저장하지 않고 OIDC 기반 인증 방식을 사용하였다.

기존 Access Key 방식은 다음과 같은 문제가 있다.

- Access Key가 외부에 노출될 위험
- 키의 주기적인 교체 필요
- 사용하지 않는 키가 계속 유지될 가능성
- Repository Secret 관리 부담

OIDC 방식에서는 GitHub Actions가 실행될 때 AWS IAM Role을 임시로 위임받아 AWS 리소스에 접근한다.

전체 인증 흐름은 다음과 같다.

    GitHub Actions 실행
            ↓
    GitHub OIDC Token 발급
            ↓
    AWS IAM Role Assume
            ↓
    임시 자격 증명 발급
            ↓
    Amazon ECR 접근
            ↓
    작업 종료 후 자격 증명 만료

이 방식은 고정된 AWS Access Key를 저장하지 않으므로 장기 인증 정보 노출 위험을 줄일 수 있다.

---

## 8. IAM Role 및 권한 설정

GitHub Actions가 AWS 리소스에 접근할 수 있도록 전용 IAM Role을 구성하였다.

IAM Role의 Trust Policy에서는 GitHub OIDC Provider를 신뢰하도록 설정하고, 지정된 GitHub Organization과 Repository에서 실행되는 Workflow만 Role을 사용할 수 있도록 제한하였다.

GitHub Actions IAM Role에는 파이프라인 수행에 필요한 최소한의 권한을 부여하였다.

주요 권한은 다음과 같다.

- Amazon ECR 로그인
- Docker 이미지 Push
- ECR Repository 정보 조회
- 필요한 배포 리소스 접근

보안 강화를 위해 모든 AWS 리소스에 접근할 수 있는 관리자 권한 대신, 실제 파이프라인에 필요한 권한만 부여하는 최소 권한 원칙을 적용하였다.

---

## 9. CD 및 GitOps 배포

Docker 이미지가 Amazon ECR에 업로드된 이후 Kubernetes Manifest에서 사용할 이미지 태그를 변경한다.

배포 설정은 Git Repository에서 관리하며, ArgoCD는 해당 Repository의 변경 사항을 지속적으로 확인한다.

전체 CD 흐름은 다음과 같다.

    ECR 신규 이미지 등록
            ↓
    Kubernetes Manifest 이미지 태그 변경
            ↓
    Git Repository 변경 사항 반영
            ↓
    ArgoCD 변경 감지
            ↓
    ArgoCD Sync
            ↓
    EKS Deployment 업데이트
            ↓
    신규 Pod 생성
            ↓
    기존 Pod 종료

애플리케이션을 직접 EKS에 배포하는 대신 Git에 저장된 Manifest를 기준으로 배포하는 GitOps 방식을 사용하였다.

이를 통해 실제 클러스터의 상태와 Git Repository의 배포 설정을 일치시킬 수 있다.

---

## 10. ArgoCD 적용

ArgoCD는 Git Repository에 저장된 Kubernetes Manifest를 기준으로 EKS 클러스터의 리소스를 관리한다.

ArgoCD는 Git의 원하는 상태와 실제 EKS 클러스터의 상태를 비교한다.

두 상태가 다르면 `OutOfSync` 상태로 표시되며, 동기화가 수행되면 Git에 정의된 상태가 클러스터에 반영된다.

ArgoCD를 통해 다음 항목을 확인할 수 있다.

- 애플리케이션 동기화 상태
- Kubernetes 리소스 상태
- Deployment 및 Pod 배포 상태
- 배포에 사용된 Git Commit
- 배포 실패 여부
- 이전 배포 이력

Git을 배포 상태의 기준으로 사용하기 때문에 클러스터를 직접 수정하는 방식보다 변경 이력과 배포 과정을 확인하기 쉽다.

---

## 11. Dev 및 Prod 환경 분리

MoMent는 개발 환경과 운영 환경을 분리하여 배포하도록 구성하였다.

| 구분 | Dev 환경 | Prod 환경 |
|---|---|---|
| 용도 | 개발 및 기능 검증 | 실제 운영 환경 |
| Kubernetes Namespace | moment-dev | moment-prod |
| 배포 목적 | 기능 테스트 및 통합 검증 | 안정적인 서비스 제공 |
| 이미지 태그 | 개발 버전 | 검증 완료 버전 |
| 배포 정책 | 비교적 빠른 반영 | 검증 후 반영 |

환경별로 Kubernetes Manifest와 설정값을 분리하여 Dev 환경의 변경 사항이 Prod 환경에 바로 영향을 주지 않도록 구성하였다.

또한 환경별 Secret, ConfigMap, Domain 및 외부 리소스 설정을 구분하여 관리하였다.

---

## 12. 배포 시 Kubernetes 동작

ArgoCD를 통해 새로운 이미지가 배포되면 Kubernetes Deployment가 신규 ReplicaSet을 생성한다.

신규 Pod가 정상적으로 실행되고 Readiness Probe를 통과하면 기존 Pod를 순차적으로 종료한다.

전체 과정은 다음과 같다.

    새로운 이미지 배포
            ↓
    신규 ReplicaSet 생성
            ↓
    신규 Pod 실행
            ↓
    Readiness Probe 확인
            ↓
    신규 Pod 트래픽 수신
            ↓
    기존 Pod 순차 종료

이를 통해 배포 과정에서 모든 Pod가 동시에 종료되어 서비스가 중단되는 위험을 줄일 수 있다.

단, 애플리케이션의 Readiness Probe와 Rolling Update 설정이 정상적으로 구성되어 있어야 한다.

---

## 13. 배포 실패 처리

CI 또는 CD 과정에서 오류가 발생할 경우 다음과 같이 구분하여 확인할 수 있다.

| 발생 구간 | 확인 항목 |
|---|---|
| 애플리케이션 빌드 실패 | GitHub Actions 빌드 로그 |
| 테스트 실패 | 테스트 결과 및 오류 로그 |
| Docker Build 실패 | Dockerfile 및 Build Context |
| AWS 인증 실패 | OIDC, IAM Role, Trust Policy |
| ECR Push 실패 | IAM 권한 및 Repository 설정 |
| ArgoCD Sync 실패 | Manifest 형식 및 리소스 설정 |
| Pod 실행 실패 | Kubernetes Events 및 Pod Logs |
| Readiness 실패 | Health Check 경로 및 애플리케이션 상태 |

GitHub Actions와 ArgoCD에서 각 단계의 상태와 로그를 확인할 수 있기 때문에 수동 배포보다 실패 지점을 빠르게 파악할 수 있다.

---

## 14. 롤백 방식

신규 버전 배포 후 문제가 발생하면 이전에 정상 동작했던 이미지 태그로 Kubernetes Manifest를 되돌릴 수 있다.

롤백 흐름은 다음과 같다.

    배포 장애 확인
            ↓
    이전 정상 이미지 태그 확인
            ↓
    Manifest 이미지 태그 복원
            ↓
    Git Commit 및 Push
            ↓
    ArgoCD 변경 감지
            ↓
    이전 버전 재배포

Git의 변경 이력과 ECR에 저장된 이전 이미지 버전을 이용하여 어느 버전으로 복구했는지 추적할 수 있다.

---

## 15. 구축 결과

GitHub Actions, Amazon ECR, ArgoCD 및 Amazon EKS를 연동하여 애플리케이션의 빌드와 배포 과정을 자동화하였다.

구축한 CI/CD 파이프라인은 다음 흐름으로 동작한다.

    GitHub Push
    → GitHub Actions 실행
    → 애플리케이션 빌드 및 테스트
    → Docker 이미지 생성
    → OIDC 기반 AWS 인증
    → Amazon ECR 이미지 Push
    → Kubernetes Manifest 변경
    → ArgoCD Sync
    → Amazon EKS 배포

이를 통해 다음과 같은 효과를 얻었다.

- 반복적인 수동 빌드 및 배포 과정 감소
- 배포 절차 표준화
- Docker 이미지 버전 추적
- Git 기반 배포 이력 관리
- Dev 및 Prod 환경 분리
- AWS Access Key 장기 보관 제거
- 애플리케이션 변경 사항의 빠른 반영
- 장애 발생 시 이전 버전 복구 가능

---

## 16. 최종 판단

GitHub Actions를 이용하여 애플리케이션의 빌드, 테스트, Docker 이미지 생성 및 Amazon ECR 업로드 과정을 자동화하였다.

AWS 인증에는 GitHub Actions OIDC와 IAM Role을 사용하여 고정된 Access Key를 장기간 저장하지 않도록 구성하였다.

배포 과정에는 ArgoCD 기반 GitOps 방식을 적용하여 Git Repository의 Kubernetes Manifest를 기준으로 EKS 클러스터의 애플리케이션 상태를 관리하였다.

최종적으로 다음과 같이 판단하였다.

> GitHub Actions 기반 CI 파이프라인 구축 완료  
> Amazon ECR 이미지 저장 및 버전 관리 구성 완료  
> GitHub OIDC 기반 AWS 인증 구성 완료  
> ArgoCD 기반 EKS 배포 자동화 구성 완료

---

## 17. 향후 개선 계획

- Pull Request 단계의 자동 테스트 강화
- 코드 정적 분석 및 품질 검사 추가
- Docker 이미지 취약점 스캔 적용
- 배포 전 승인 절차 구성
- Prod 배포 전 Dev 환경 자동 검증
- 배포 성공 및 실패 알림 연동
- GitHub Actions Workflow 재사용 구조 적용
- Build Cache를 활용한 이미지 빌드 시간 단축
- Canary 또는 Blue/Green 배포 방식 검토
- 배포 후 자동 Smoke Test 추가
- 실패 시 자동 롤백 정책 검토