# 🧸 MoMent Wiki

> **메가존붙을캠프** · 저출산 시대 부모의 양육 부담 완화를 위한 Cloud Native AI 육아지원 플랫폼

---

높은 양육비, 돌봄 공백, 복잡한 정보 탐색으로 인해 커지는 부모의 육아 부담을 줄이기 위해,

교육·돌봄·공공 지원 정보를 AI로 통합 분석하고  
맞춤 추천, 양육비 절감 리포트, 선착순 예약까지 제공하는 **양육 부담 완화형 스마트 육아지원 플랫폼**입니다.

> 왜 이 서비스를 만들었는지 → [❗ 문제 정의](./Problem-Definition) 참고

---

## 🛠️ 기술 스택

**📱 Frontend**

![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![Kakao](https://img.shields.io/badge/Kakao_OAuth-FFCD00?style=for-the-badge&logo=kakao&logoColor=000000)

**⚙️ Backend**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Batch](https://img.shields.io/badge/Spring_Batch-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL-0078D4?style=for-the-badge&logo=databricks&logoColor=white)

**🤖 AI / LLM**

![LLM](https://img.shields.io/badge/LLM-412991?style=for-the-badge&logo=openai&logoColor=white)
![Embeddings](https://img.shields.io/badge/Embeddings-FF6F00?style=for-the-badge&logo=vectorworks&logoColor=white)
![Vector Search](https://img.shields.io/badge/OpenSearch_Vector-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Reranker](https://img.shields.io/badge/Reranker-00A67E?style=for-the-badge&logo=semanticweb&logoColor=white)
![Redis Cache](https://img.shields.io/badge/LLM_Cache_Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**☁️ Infrastructure**

![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![EKS](https://img.shields.io/badge/EKS-FF9900?style=for-the-badge&logo=amazoneks&logoColor=white)
![RDS](https://img.shields.io/badge/RDS_PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![ElastiCache](https://img.shields.io/badge/ElastiCache_Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![SQS](https://img.shields.io/badge/SQS+DLQ-FF9900?style=for-the-badge&logo=amazonsqs&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)
![CloudFront](https://img.shields.io/badge/CloudFront-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![WAF](https://img.shields.io/badge/WAF-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=for-the-badge&logo=googlebigquery&logoColor=white)

**🔧 IaC / CI·CD**

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)

**📊 Monitoring**

![CloudWatch](https://img.shields.io/badge/CloudWatch-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Slack](https://img.shields.io/badge/SNS→Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white)

---

## ⚡ 서비스 해결 전략 & 인프라 핵심 설계

> MoMent는 단순 추천앱이 아니라 부모의 양육 부담을 실질적으로 줄이는 서비스를 목표로 합니다.

> 따라서 모든 기술 선택은 "부모의 탐색 시간 절감", "양육비 절감", "동시 신청 안정성", "공공데이터 자동 연결"을 기준으로 설계했습니다.

> AWS Well-Architected 원칙을 기반으로 AI 처리 흐름까지 포함한 전체 시스템을 클라우드 네이티브 구조로 구현합니다.

| 해결해야 할 부모 문제 | 선택한 기술 | 선택 이유 | 기대 효과 |
|---|---|---|---|
| 🎟️ 선착순 모집 신청 놓침 | Redis 분산 락 + EKS HPA | 동시 접속에도 안정적 신청 처리 | 신청 실패 최소화 |
| 💸 지원혜택 정보 파편화 | LLM + 공공데이터 파이프라인 | 흩어진 혜택 자동 분석 | 양육비 절감 |
| 📍 주변 육아시설 탐색 어려움 | 카카오맵 + 추천엔진 | 지역 육아 인프라 시각화 | 탐색 시간 감소 |
| 🤖 정보 해석 피로 증가 | LLM 요약 + 키워드 추출 | 부모 의사결정 단순화 | 선택 부담 완화 |
| 🔧 시즌성 트래픽 급증 | EKS HPA | 자동 수평 확장 | 안정적 서비스 유지 |
| 🔒 안정적 운영 필요 | Terraform + VPC + RDS MultiAZ | 운영 자동화와 고가용성 확보 | 장애 최소화 |

---

## 📎 문서 바로가기

| 구분 | 주요 내용 | 바로가기 |
|---|---|---|
| ❗ 문제 정의 | 저출산 시대 부모의 양육 부담과 정보 파편화 문제 분석 | [바로가기](./Problem-Definition) |
| ☁️ 인프라 설계 | AWS Well-Architected 기반 전체 설계 | [바로가기](인프라-설계) |
| 🤖 AI/LLM 설계 | 프로그램 요약 · 후기 요약 · 키워드 추출 구조 | [바로가기](https://github.com/Team-msp-architect-2026/msp-team04-wiki/wiki/LLM-Architecture) |
| 💡 기술 스택 선정 근거 | 왜 이 기술인가 — 비교 분석 | [바로가기](https://github.com/Team-msp-architect-2026/msp-team04-wiki/wiki/Tech-Stack-Decisions) |
| 🖥️ EKS 클러스터 구축 | 노드 그룹 · HPA 설정 상세 | [바로가기](https://github.com/Team-msp-architect-2026/msp-team04-wiki/wiki/EKS-Implementation-Document) |
| 🔁 CI/CD 구축 | OIDC 기반 보안 파이프라인 | [바로가기](https://github.com/Team-msp-architect-2026/msp-team04-wiki/wiki/CICD-%EA%B5%AC%EC%B6%95) |
| 🔴 Redis 분산 락 | 동시성 처리 구현 & 검증 | [바로가기](https://github.com/Team-msp-architect-2026/msp-team04-wiki/wiki/Redis-%EB%B6%84%EC%82%B0%EB%9D%BD) |
| 🦗 부하 테스트 | Locust 시나리오 · 결과 분석 | [바로가기](부하-테스트) |
| 🔨 트러블슈팅 | 실제 트러블슈팅 | [바로가기](https://github.com/Team-msp-architect-2026/msp-team04-wiki/issues?q=is%3Aissue%20state%3Aclosed%20label%3A%22type%3Abug%22%20in%3Atitle%20%22Trouble%20Shooting%22) |

---

## 👥 팀원

| 역할 | 이름 | GitHub |
|---|---|---|
| 팀장 / PM | 정아름 | [@armddi](https://github.com/armddi) |
| 팀원 | 김민지 | [@cakefeelsgood](https://github.com/cakefeelsgood) |

📒 [팀 Notion 바로가기](https://www.notion.so/MoMent-349c952c854480b9bbc9d3a8f605d375)

---

<div align="center">

◀ 이전 없음 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [🏠 Home](./Home)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [📄 프로젝트 소개  ▶](./Project-Overview) 

</div>