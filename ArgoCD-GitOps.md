# 🔄 ArgoCD GitOps 구성

> MoMent의 배포는 **Git 저장소를 기준으로 EKS 클러스터 상태를 동기화하는 GitOps 방식**으로 구성합니다.
>
> GitHub Actions는 빌드와 이미지 Push를 담당하고,  
> ArgoCD는 GitOps Repository의 Kubernetes 매니페스트를 기준으로 배포를 수행합니다.

---

## 📌 ArgoCD 전체 구성 개요

ArgoCD는 Git에 저장된 배포 설정과  
EKS 클러스터의 실제 상태를 비교하여 동기화합니다.

| 구성 요소 | 역할 |
|---|---|
| GitHub Actions | 테스트, Docker 이미지 빌드, ECR Push |
| ECR | 백엔드 컨테이너 이미지 저장 |
| GitOps Repository | Helm Chart, Kustomize overlay, ArgoCD Application 저장 |
| ArgoCD | Git 상태와 EKS 클러스터 상태 동기화 |
| EKS | 실제 백엔드 서비스 실행 환경 |

```text
GitHub Actions
  ↓
ECR 이미지 Push
  ↓
GitOps Repository 매니페스트 변경
  ↓
ArgoCD 변경 감지
  ↓
EKS 배포 동기화
```

---

## 🧩 App-of-Apps 패턴 설계

MoMent는 여러 ArgoCD Application을 개별로 관리하지 않고,  
**Root Application이 Child Application들을 관리하는 App-of-Apps 구조**를 사용합니다.

```text
root-application
  ├─ moment-backend-dev
  ├─ moment-backend-staging
  ├─ moment-backend-prod
  ├─ monitoring
  └─ logging
```

| 구분 | 설명 |
|---|---|
| Root Application | 전체 Application 목록을 관리 |
| Child Application | 실제 서비스 또는 운영 컴포넌트 배포 |
| 장점 | 여러 배포 대상을 Git 기준으로 한 번에 관리 가능 |

> App-of-Apps 패턴을 사용하면 백엔드, 모니터링, 로깅 등  
> 여러 Kubernetes 배포 대상을 하나의 GitOps 흐름으로 관리할 수 있습니다.

---

## 🌱 환경별 Application 구성

환경별로 ArgoCD Application을 분리하여  
dev, staging, prod 배포 흐름을 다르게 가져갑니다.

| Application | Sync 방식 | 목적 |
|---|---|---|
| `moment-backend-dev` | Auto-sync ON | 개발 브랜치 변경 즉시 검증 |
| `moment-backend-staging` | 수동 승인 | 운영 전 최종 테스트 |
| `moment-backend-prod` | 수동 승인 | 안정적인 운영 배포 |

```text
develop merge
  → moment-backend-dev 자동 동기화

main merge
  → moment-backend-staging 수동 승인
  → moment-backend-prod 수동 승인
```

> dev는 빠른 검증을 위해 자동 배포하고,  
> staging/prod는 실수 방지를 위해 수동 승인 방식으로 운영합니다.

---

## 🧱 Helm Chart + Kustomize Overlays 구조

MoMent는 공통 배포 구조는 Helm Chart로 관리하고,  
환경별 차이는 Kustomize overlay로 분리합니다.

```text
k8s/
  ├─ chart/
  │   └─ moment-backend/
  └─ overlays/
      ├─ dev/
      ├─ staging/
      └─ prod/
```

| 구분 | 역할 |
|---|---|
| Helm Chart | Deployment, Service, Ingress 등 공통 템플릿 관리 |
| Kustomize overlay | 환경별 replicas, resource, image tag, env 값 조정 |
| dev | 낮은 리소스, 빠른 배포 |
| staging | 운영 전 검증용 설정 |
| prod | 안정성 중심 설정 |

---

## 🏷️ 이미지 태그 업데이트 전략

GitHub Actions는 백엔드 이미지를 빌드한 뒤 ECR에 Push하고,  
GitOps Repository의 이미지 태그를 갱신합니다.

| 환경 | 이미지 태그 기준 |
|---|---|
| dev | Git short SHA |
| staging | Release Candidate 태그 |
| prod | SemVer 태그 |

```text
dev      → moment-backend:3f2a9c1
staging  → moment-backend:rc-1.0.0
prod     → moment-backend:v1.0.0
```

> `latest` 태그는 배포 이력 추적이 어렵기 때문에 사용하지 않습니다.

---

## 🔁 GitHub Actions → ArgoCD 배포 흐름

```text
1. 코드 변경 Push
2. GitHub Actions 실행
3. 테스트 및 Docker 이미지 빌드
4. ECR 이미지 Push
5. GitOps Repository image tag 변경
6. ArgoCD가 변경 감지
7. EKS에 변경사항 동기화
```

<p align="center">
  <img width="920" alt="결제과정단계" src="https://github.com/user-attachments/assets/9ca2b719-d5aa-451f-b85f-db6da9f39ab5" />
</p>

<br>

| 단계 | 담당 |
|---|---|
| 빌드 / 테스트 | GitHub Actions |
| 이미지 저장 | ECR |
| 배포 상태 관리 | GitOps Repository |
| 클러스터 동기화 | ArgoCD |
| 서비스 실행 | EKS |

---

## 📡 GitHub Webhook 연동

ArgoCD는 기본적으로 Git 저장소를 주기적으로 확인하지만,  
GitHub Webhook을 연동하면 변경 사항을 더 빠르게 감지할 수 있습니다.

```text
GitHub Push Event
  ↓
Webhook Event 전달
  ↓
ArgoCD Application Refresh
  ↓
변경 사항 Sync
```

| 항목 | 설명 |
|---|---|
| 목적 | Git 변경 감지 지연 최소화 |
| 대상 | GitOps Repository |
| 이벤트 | Push, Pull Request merge |
| 효과 | ArgoCD가 변경 사항을 빠르게 반영 |

---

## 🧭 Sync / Health 상태 관리

ArgoCD는 배포 상태를 **Sync 상태**와 **Health 상태**로 구분해 보여줍니다.

| 상태 | 의미 |
|---|---|
| `Synced` | Git 상태와 클러스터 상태가 일치 |
| `OutOfSync` | Git 상태와 클러스터 상태가 다름 |
| `Healthy` | 리소스가 정상 동작 중 |
| `Progressing` | 배포 또는 업데이트 진행 중 |
| `Degraded` | 리소스가 비정상 상태 |

> 운영자는 ArgoCD UI에서 Sync / Health 상태를 보고  
> 배포 성공 여부와 장애 여부를 빠르게 판단할 수 있습니다.

---

## 🚀 무중단 롤링 배포 전략

백엔드 애플리케이션은 Kubernetes Rolling Update 방식으로 배포합니다.

```text
새 버전 Pod 생성
  ↓
Readiness Probe 통과
  ↓
트래픽 전환
  ↓
기존 Pod 종료
```

| 설정 | 목적 |
|---|---|
| `readinessProbe` | 준비되지 않은 Pod로 트래픽 유입 방지 |
| `livenessProbe` | 비정상 Pod 자동 재시작 |
| `maxUnavailable` | 배포 중 최소 가용 Pod 유지 |
| `maxSurge` | 새 Pod를 먼저 띄워 무중단 전환 |

> 새 Pod가 정상 상태가 된 뒤 기존 Pod를 종료하여  
> 배포 중 서비스 중단을 최소화합니다.

---

## 🔄 롤백 전략

배포 실패 시 ArgoCD History 또는 Git Commit 기준으로 이전 상태로 되돌립니다.

```text
문제 발생
  ↓
이전 정상 Revision 확인
  ↓
ArgoCD History 또는 Git Revert
  ↓
Sync 실행
  ↓
EKS 이전 버전 복구
```

| 방식 | 설명 |
|---|---|
| ArgoCD History | 이전 Sync 이력 기준으로 복구 |
| Git Revert | GitOps Repository를 이전 정상 상태로 되돌림 |
| Image Tag Rollback | 이전 정상 이미지 태그로 재배포 |

> 롤백 기준도 Git에 남기기 때문에  
> 어떤 버전으로 되돌렸는지 추적할 수 있습니다.

---

## 🔗 Related Documents

- [💡 기술 선정 근거](./기술-스택-선정-근거)
- [🏗️ 아키텍처](./Architecture)
- [📄 API Specification](./API-Specification)
- [🗄️ ERD Document](./ERD-Document)

---

<div align="center">

[◀ 💳 신청 · 결제 플로우 설계](./Application-Payment-Flow) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🔄 ArgoCD GitOps 구성 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [📊 모니터링 설계 ▶](./Monitoring-Design)

</div>