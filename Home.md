# 🧸 MoMent Wiki

> **메가존붙을캠프** · Scalable Reservation System & AI-Powered Decision Engine

---

흩어진 자녀 교육·돌봄 정보를 통합 분석하고, 

LLM 기반 요약·비교·의미 검색을 통해 
 
프로그램 선택을 더 빠르고 정확하게 돕는 **AI 기반 의사결정 지원 앱**입니다.

> 왜 이 서비스를 만들었는지 → [❗ 문제 정의](문제-정의) 참고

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

## ⚡ 인프라 핵심 설계

> 모든 기술 선택은 **"왜 이 상황에서 이 기술인가"** 를 기준으로 결정했습니다.
> AWS Well-Architected 5대 원칙 — 보안 · 안정성 · 성능 · 비용 · 운영 우수성 — 을 기반으로,  
**AI 처리 흐름까지 포함한 전체 시스템을 설계했습니다.**

| 문제 상황 | 선택한 기술 | 선택 이유 | 결과 |
|---|---|---|---|
| 🏫 3월 입학 시즌 트래픽 폭증 | EKS HPA | 트래픽 예측 불가 → 수평 확장이 유일한 답 | Pod 자동 증설 검증 |
| 🎟️ 선착순 신청 동시 클릭 | Redis 분산 락 | DB 락은 병목 → 캐시 레이어에서 원천 차단 | 중복 신청 0건 |
| 📡 전국 공공데이터 수집 | Lambda + EventBridge | 상시 서버 불필요 → 서버리스로 비용 절감 | 매일 자동 갱신 |
| 🤖 정보 해석 비용 증가 | LLM + Redis Cache | 사용자가 직접 읽고 판단하는 비용 제거 | **AI 요약 + 키워드 자동 제공** |
| 🔧 인프라 전체 코드화 | Terraform IaC | 환경 재현성 + 협업 일관성 | 명령어 하나로 전체 재현 |
| 🔒 네트워크 보안 | VPC 3계층 격리 + WAF | Well-Architected 보안 원칙 | 외부 직접 접근 차단 |
| 💾 DB 고가용성 | RDS PostgreSQL Multi-AZ | Well-Architected 안정성 원칙 | 자동 페일오버 |

---

## 📎 문서 바로가기

| 구분 | 주요 내용 | 바로가기 |
|---|---|---|
| ❗ 문제 정의 | 27조 사교육 시장, 정보 파편화 분석 | [바로가기](문제-정의) |
| ☁️ 인프라 설계 | AWS Well-Architected 기반 전체 설계 | [바로가기](인프라-설계) |
| 🤖 AI/LLM 설계 | 프로그램 요약 · 후기 요약 · 키워드 추출 구조 | 바로가기 |
| 💡 기술 스택 선정 근거 | 왜 이 기술인가 — 비교 분석 | [바로가기](기술-스택-선정-근거) |
| 🖥️ EKS 클러스터 구축 | 노드 그룹 · HPA 설정 상세 | [바로가기](EKS-클러스터-구축) |
| 🌿 Terraform IaC 구성 | 모듈 구조 · State Lock · GitHub Actions 연동 | [바로가기](Terraform-IaC-구성) |
| 🔁 CI/CD 구축 | OIDC 기반 보안 파이프라인 | [바로가기](GitHub-Actions-CICD-구축) |
| 🔴 Redis 분산 락 | 동시성 처리 구현 & 검증 | [바로가기](Redis-분산-락-구현) |
| 🦗 부하 테스트 | Locust 시나리오 · 결과 분석 | [바로가기](부하-테스트) |
| 🔨 트러블슈팅 | 실제 에러 5건 — 증상/원인/해결/교훈 | [바로가기](트러블슈팅) |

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