# 🔐 보안 정책 설계

> MoMent의 보안 정책은 **외부 노출 최소화, 권한 최소화, 민감 정보 보호, 네트워크 격리**를 기준으로 설계합니다.
>
> 사용자는 앱을 통해 서비스에 접근하고,  
> 백엔드와 데이터 계층은 Private 영역에서만 통신하도록 구성합니다.

---

## 📌 보안 정책 개요

MoMent는 사용자 정보, 자녀 프로필, 신청·결제 정보를 다루기 때문에  
인프라와 애플리케이션 전반에 보안 기준을 적용합니다.

| 영역 | 보안 방향 |
|---|---|
| 인증 | 카카오 OAuth + JWT 기반 인증 |
| 권한 | IAM / IRSA 최소 권한 원칙 적용 |
| 네트워크 | Public / Private App / Private Data 계층 분리 |
| 민감 정보 | Sealed Secrets로 GitOps 환경에서 암호화 관리 |
| 통신 | HTTPS 기반 외부 통신 |
| 이미지 | ECR 이미지 취약점 스캔 적용 |

---

## 🧱 네트워크 보안 구조

외부에서 직접 접근 가능한 리소스는 ALB로 제한하고,  
EKS, RDS, Redis는 Private Subnet에 배치합니다.


<p align="center">
  <img width="380" alt="Image 2026년 5월 4일 오후 12_37_44" src="https://github.com/user-attachments/assets/2bd8a936-9dd8-469c-bd84-647b998c40b8" />
</p>


| 계층 | 주요 리소스 | 보안 기준 |
|---|---|---|
| Public Subnet | ALB | 외부 요청 진입점 |
| Private App Subnet | EKS NodeGroup, Backend Pod | 외부 직접 접근 차단 |
| Private Data Subnet | RDS, Redis | App 계층에서만 접근 허용 |

---

## 🔑 IAM / IRSA 최소 권한

EKS Pod가 AWS 리소스에 접근할 때는  
노드 전체 권한이 아니라 **ServiceAccount 단위 권한**을 사용합니다.

| 대상 | 권한 범위 |
|---|---|
| Backend Pod | S3 Presigned URL, SNS/SQS 알림 처리 |
| Batch Job | 공공데이터 S3 접근 및 배치 실행 |
| ArgoCD | ECR 이미지 Pull 및 배포 리소스 조회 |
| Lambda | S3 적재, 배치 트리거, 알림 처리 |

> 모든 IAM Role은 필요한 작업만 수행할 수 있도록  
> 최소 권한 원칙을 기준으로 설계합니다.

---

## 🧾 Sealed Secrets 관리

DB 비밀번호, JWT Secret, Toss Secret Key 같은 민감 정보는  
평문 Kubernetes Secret으로 Git에 저장하지 않습니다.

```text
Secret 값
  ↓
kubeseal로 암호화
  ↓
SealedSecret YAML 저장
  ↓
GitOps 배포
  ↓
클러스터 내부에서 Secret으로 복호화
```

| 구분 | 처리 방식 |
|---|---|
| 저장 위치 | Git Repository |
| 저장 형태 | 암호화된 SealedSecret |
| 복호화 위치 | EKS 클러스터 내부 |
| 관리 대상 | DB 비밀번호, JWT Secret, Toss Key, Slack Webhook 등 |

> Git에는 암호화된 SealedSecret만 저장하고,  
> 실제 Secret 값은 클러스터 내부에서만 복호화됩니다.

---

## 🌐 NetworkPolicy 적용

Kubernetes 내부 통신은 기본적으로 필요한 Pod 간 통신만 허용합니다.

| 통신 구간 | 허용 여부 |
|---|---|
| ALB → Backend Pod | 허용 |
| Backend Pod → RDS | 허용 |
| Backend Pod → Redis | 허용 |
| Backend Pod → SNS/SQS | 허용 |
| 임의 Pod → RDS | 차단 |
| 임의 Pod → Redis | 차단 |

```text
기본 정책
  ↓
default-deny
  ↓
필요한 통신만 allow
```

> NetworkPolicy를 통해 Pod 간 통신을 제한하여  
> 장애나 침해 상황에서 영향 범위를 줄입니다.

---

## 🔒 HTTPS / TLS 적용

외부 사용자는 HTTPS를 통해서만 서비스에 접근합니다.

| 항목 | 처리 방식 |
|---|---|
| HTTP 요청 | HTTPS로 리다이렉트 |
| 인증서 | ACM 인증서 사용 |
| 진입점 | ALB |
| API 통신 | HTTPS 기반 |
| 정적 리소스 | CloudFront HTTPS 적용 |

> 사용자 요청은 암호화된 통신으로 처리하고,  
> 백엔드 내부 리소스는 외부에 직접 노출하지 않습니다.

---

## 🐳 ECR 이미지 보안

백엔드 컨테이너 이미지는 ECR에 저장하고,  
이미지 Push 이후 취약점 스캔을 수행합니다.

| 단계 | 처리 |
|---|---|
| 이미지 빌드 | GitHub Actions |
| 이미지 저장 | Amazon ECR |
| 취약점 스캔 | ECR Image Scan |
| 배포 차단 기준 | Critical 취약점 발견 시 배포 중단 |
| 조치 방식 | 베이스 이미지 업데이트 또는 패키지 수정 |

```text
Docker Build
  ↓
ECR Push
  ↓
Image Scan
  ↓
Critical 취약점 확인
  ↓
배포 진행 또는 차단
```

---

## 🛡️ 애플리케이션 인증 정책

MoMent API는 카카오 OAuth 로그인 이후 발급된 JWT를 사용합니다.

| 항목 | 처리 방식 |
|---|---|
| 로그인 | 카카오 OAuth |
| 인증 토큰 | JWT Access Token |
| 재발급 | Refresh Token |
| 로그아웃 | Refresh Token 삭제 + Redis Blacklist |
| API 요청 | Authorization Bearer Token 사용 |

> 인증이 필요한 API는 JWT 검증 후 접근 가능하며,  
> 로그아웃된 Access Token은 Redis Blacklist로 차단합니다.

---

## 🔍 민감 정보 노출 방지

로그와 Git 저장소에 민감 정보가 남지 않도록 관리합니다.

| 점검 대상 | 처리 방식 |
|---|---|
| `.env` 파일 | Git 커밋 금지 |
| Authorization Header | 로그 마스킹 |
| Toss Secret Key | SealedSecret으로 관리 |
| DB Password | SealedSecret으로 관리 |
| Git History | Secret 노출 여부 점검 |

---

## 🔗 Related Documents

- [💡 기술 선정 근거](./기술-스택-선정-근거)
- [🏗️ 아키텍처](./Architecture)
- [🔄 ArgoCD GitOps 구성](./ArgoCD-GitOps)
- [📊 모니터링 설계](./Monitoring-Design)

---

<div align="center">

[◀ 🔄 ArgoCD GitOps 구성](./ArgoCD-GitOps) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🔐 보안 정책 설계 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [📊 모니터링 설계 ▶](./Monitoring-Design)

</div>