# 📄 프로젝트 소개

> *Mom + Moment — 아이와 함께하는 모든 순간을 위해*

---

## 🧸 MoMent란?

MoMent는 **저출산 시대 부모의 양육 부담 완화**를 목표로 하는  
**AI 기반 스마트 육아지원 플랫폼**입니다.

부모가 겪는 **교육비 부담**, **돌봄 공백**, **복잡한 정보 탐색** 문제를 줄이기 위해  
교육·돌봄·공공 지원 정보를 한 곳에 통합했습니다.

✨ AI 맞춤 추천  
💰 양육비 절감 리포트  
🎟️ 선착순 예약 기능

이러한 기능을 통해 부모가 **더 적은 비용과 시간으로 육아 의사결정**을 할 수 있도록 돕습니다.

---

## 🔥 왜 만들었나

저출산 시대에 부모의 가장 큰 고민은  
단순히 정보가 없는 것이 아니라, **양육에 필요한 선택을 너무 많은 시간과 비용을 들여 직접 해야 한다는 점**입니다.

현재 부모는 다음과 같은 정보를 각각 따로 찾아야 합니다.

🏫 공공 교육 프로그램  
👶 아이돌봄 서비스  
💰 정부 지원금 및 복지 혜택  
📚 학원 및 사교육 정보

하지만 이 정보들은 모두 서로 다른 플랫폼에 분산되어 있어  
부모는 매번 여러 사이트를 방문하고 직접 비교하며 판단해야 합니다.

❗ 즉 문제의 본질은 **지원 부재가 아니라 파편화된 정보와 우리 아이에게 맞는 선택 기준의 부재**입니다.

MoMent는 흩어진 교육·돌봄·복지 정보를 통합하고,  
AI 기반 분석을 통해 부모가 **더 빠르고 효율적으로 육아 의사결정**을 할 수 있도록 돕습니다.

> 자세한 내용 → [Problem Definition](./Problem-Definition)

---

## ⭐ 핵심 기능 (Core)

| 기능 | 설명 |
|---|---|
| 🎯 AI 육아 종합 분석 | 자녀 프로필 기반 교육·돌봄·정부지원 통합 추천 |
| 💰 양육비 절감 리포트 | 받을 수 있는 지원금, 무료 프로그램, 예상 절감 비용 제공 |
| 🎟️ 선착순 예약·결제 | 모집중/마감임박 프로그램 즉시 신청 및 앱 내 결제 |
| 🗺️ 지역 육아 인프라 탐색 | 카카오맵 기반 주변 교육·돌봄 시설 탐색 |
| 🔔 AI 알림센터 + 커뮤니티 | 추천 알림, 지원금 알림, 부모 후기 정보 공유 |

---

## 👤 타겟 사용자

| 대상 | 상황 |
|---|---|
| 맞벌이 가정 | 돌봄 공백과 정보 탐색 시간 부족 |
| 교육비 부담 가정 | 무료 프로그램 및 정부 지원금 활용 필요 |
| 초보 부모 | 자녀 맞춤 선택 기준 부족 |
| 지역 정보 탐색이 어려운 부모 | 주변 교육·돌봄 시설 비교 필요 |
| 지원 혜택을 놓치고 있는 부모 | 복지·공공 서비스 자동 매칭 필요 |

---

## ⚙️ 기술적 핵심

### 🎯 AI 맞춤 추천 엔진
자녀 프로필과 필터 입력을 기반으로 거리, 비용, 연령 적합도, 관심 키워드, 신청 가능 여부를 종합 계산하여  
교육·돌봄·공공 지원 프로그램을 통합 추천합니다.
```
점수 = 지역/거리 적합도 20% + 예산/무료 여부 20% + 연령 적합도 15% + 고민 키워드 적합도 15% + 수업 환경 적합도 10% + 신청 가능 여부 10% + 후기 만족도 10%
```

<br/>

### 💰 AI 양육비 절감 분석
부모 및 자녀 프로필을 기반으로 정부 지원금, 무료 공공 프로그램, 지역 돌봄 서비스를 자동 매칭하고  
월 예상 절감 가능한 양육비를 리포트 형태로 제공합니다.

<br/>

### 🔴 선착순 예약 동시성 처리
ElastiCache Redis 분산 락으로 동시 접속 신청을 안정적으로 처리하고,  
EKS HPA로 모집 시즌 트래픽 급증 상황에서도 서비스 안정성을 유지합니다.

<br/>

### 📡 공공데이터 자동 수집
NEIS, 어린이집, 복지로 등 서울 공공데이터를 Lambda + EventBridge로 자동 수집하고  
Spring Batch를 통해 정제·적재하여 최신 정보를 유지합니다.

---

## 🏗️ 인프라 구성 요약

AWS 클라우드 인프라 위에서 동작하며, **Network / Prod / Dev VPC를 분리**하고  
Transit Gateway를 통해 VPC 간 연결을 구성했습니다.

| 구성 요소 | 기술 | 역할 |
|---|---|---|
| Edge 진입 경로 | Route 53, CloudFront, WAF, ACM | 사용자 요청을 도메인, CDN, 보안 필터링, HTTPS 인증 계층을 거쳐 ALB로 전달 |
| 네트워크 | Network VPC, Prod VPC, Dev VPC, Transit Gateway | 운영 접근망과 서비스 환경을 분리하고 VPC 간 통신 경로 구성 |
| 운영자 접근 | OpenVPN, IAM Role, MFA | 운영자가 VPN과 IAM 권한을 통해 내부 리소스에 안전하게 접근 |
| 컨테이너 실행 | EKS, Managed NodeGroup, Auto Scaling Group | Backend API, AI Service, Batch Job Pod 실행 및 워크로드 확장 |
| 트래픽 처리 | Application Load Balancer, Ingress | 외부 요청을 EKS 내부 애플리케이션 Pod로 라우팅 |
| 데이터 계층 | RDS PostgreSQL, ElastiCache Redis, OpenSearch | 서비스 데이터 저장, 캐시/분산 락, 검색 및 AI 검색 기반 제공 |
| 공공데이터 파이프라인 | EventBridge Scheduler, Lambda Collector, Public Data API, S3 Raw, SQS, Spring Batch | 공공데이터 수집, 원천 저장, 메시지 전달, 정제 및 적재 |
| CI/CD & GitOps | GitHub Actions, Amazon ECR, Helm, ArgoCD | 이미지 빌드/푸시 후 GitOps 기반으로 EKS 배포 |
| 모니터링 / 알림 | Prometheus, Grafana, CloudWatch Alarm, SNS, Lambda, Slack | 메트릭 수집, 대시보드 시각화, 장애 알림 전송 |
| IaC | Terraform, GitHub Actions, S3 Remote State, DynamoDB State Lock | 인프라 코드 관리 및 Terraform State 충돌 방지 |


> 📖 인프라 상세 설계 → [Infrastructure Design](./Infrastructure-Design)

---

## 📅 프로젝트 정보

<table>
  <tr>
    <td>기간</td>
    <td>2026.04.19 – 2026.06.29</td>
  </tr>
  <tr>
    <td>소속</td>
    <td>MSP Architect Training 2026</td>
  </tr>
  <tr>
    <td>팀명</td>
    <td>메가존붙을캠프</td>
  </tr>
  <tr>
    <td rowspan="2">팀원</td>
    <td>팀장 정아름 · <a href="https://github.com/armddi">@armddi</a></td>
  </tr>
  <tr>
    <td>팀원 김민지 · <a href="https://github.com/cakefeelsgood">@cakefeelsgood</a></td>
  </tr>
  <tr>
    <td>Notion</td>
    <td><a href="https://www.notion.so/MoMent-349c952c854480b9bbc9d3a8f605d375">팀 Notion 바로가기</a></td>
  </tr>
</table>

---

## 🔗 관련 문서

| 문서 | 링크 |
|---|---|
| 문제 정의 | [Problem Definition](./Problem-Definition) |
| 기술 스택 선정 근거 | [Tech Stack Decisions](./Tech-Stack-Decisions) |
| 아키텍처 | [Architecture](./Architecture) |
| 추천 엔진 설계 | [Recommendation Engine Design](./Recommendation-Engine-Design) |
| AI / LLM 설계 | [AI-LLM-Design](./AI-LLM-Design) |
| 예약·결제 플로우 | [Reservation & Payment Flow](./Reservation-Payment-Flow) |

---

<div align="center">

[◀ 🏠 Home](./Home) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 📄 프로젝트 소개 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [💡 기술 스택 선정 근거 ▶](./Tech-Stack-Decisions)

</div>