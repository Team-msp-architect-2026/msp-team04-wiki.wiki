# 📄 프로젝트 소개

> *Mom + Moment — 아이와 함께하는 모든 순간을 위해*

---

## 🧸 MoMent란?

MoMent는 **3세~13세 자녀를 둔 부모**를 위한 교육·돌봄 통합 의사결정 플랫폼입니다.

학교 방과후, 지자체 무료 프로그램, 아이돌봄 서비스, 조부모 돌봄 수당, 학원까지 —
수십 개의 사이트에 흩어진 정보를 **한 곳에서 검색·비교·예약**할 수 있도록 합니다.

단순히 정보를 나열하는 것이 아니라, 자녀의 나이·지역·예산·고민을 입력하면
**"지금 바로 해야 할 일"까지 제안하는 의사결정 앱**입니다.

---

## 🔥 왜 만들었나

한국 연간 사교육비 **27조 원**, 초등학생 사교육 참여율 **86%**.

문제는 정보 부재가 아닙니다.

> 공공 프로그램은 주민센터 홈페이지, 학원 정보는 NEIS,
> 아이돌봄은 복지로, 어린이집은 아이사랑…
> 부모는 매번 수십 개의 사이트를 돌아다니며 직접 판단해야 합니다.

**❌ 문제의 본질은 정보 부재가 아니라 파편화된 정보와 없는 선택 기준입니다.**

> 자세한 내용 → [Problem Definition](./Problem-Definition)

---

## 🎯 핵심 기능

| 기능 | 설명 |
|---|---|
| 🎯 맞춤 추천 엔진 | 자녀 프로필 기반 규칙 가중치 점수 계산, 공공·민간·온라인·정부지원금 통합 비교 |
| 🗺️ 카카오맵 지도 뷰 | 내 위치 기반 추천 기관 핀 표시, 기관 상세 정보 |
| 🎟️ 선착순 예약·결제 | 앱 내 직접 예약 및 카카오페이·토스페이먼츠 결제 |
| 💰 정부 지원금 안내 | 자격 자동 매칭 → 복지로 신청 연결 |
| 💬 커뮤니티 게시판 | 지역·연령별 정보 공유, 후기 → 추천 신뢰도 반영 |
| 🔔 모집 알림 | 무료 프로그램 오픈·마감 임박 푸시 알림 (AWS SNS) |

---

## 👤 타겟 사용자

| 대상 | 상황 |
|---|---|
| 영유아 (0~5세) 부모 | 어린이집·유치원 정보 탐색, 조부모 돌봄 수당 자격 확인 |
| 초등 저학년 (6~9세) 부모 | 방과후 돌봄·학습 프로그램 탐색 |
| 초등 고학년 (10~13세) 부모 | 자기주도·진로 관련 프로그램, 학원 비교 |
| 맞벌이 가정 | 빠른 예약·결제, 모집 알림 |
| 저소득·다자녀 가정 | 정부 지원금 자격 자동 매칭 |

---

## ⚙️ 기술적 핵심

### 🎯 추천 엔진 가중치

자녀 프로필과 필터 입력을 기반으로 아래 공식으로 점수를 계산합니다.

```
점수 = 거리×0.30 + 비용×0.25 + 공공우선×0.20 + 연령적합도×0.15 + 신청가능×0.10
```

### 🔴 선착순 예약 동시성 처리

입학 시즌처럼 수천 명이 동시에 신청하는 상황을 가정합니다.
DB 락은 병목이 되기 때문에 **ElastiCache Redis 분산 락**으로 캐시 레이어에서 원천 차단하고,
트래픽 폭증 시 **EKS HPA**가 Pod를 자동으로 수평 확장합니다.

### 📡 공공데이터 자동 수집

NEIS·어린이집·복지로 등 전국 공공데이터를 **Lambda + EventBridge**로 매일 자동 수집하고
**Spring Batch Chunk 처리**로 정제·적재합니다.

---

## 🏗️ 인프라 구성 요약

AWS 클라우드 인프라 위에서 동작합니다.

| 구성 요소 | 기술 | 역할 |
|---|---|---|
| 네트워크 | VPC 3계층 격리 | Public · Private App · Private Data 분리 |
| 컨테이너 | EKS + HPA | 트래픽 폭증 시 자동 수평 확장 |
| 데이터베이스 | RDS PostgreSQL Multi-AZ | 자동 페일오버, 고가용성 |
| 캐시 | ElastiCache Redis Cluster | 분산 락, 세션 관리 |
| CDN / 보안 | CloudFront + WAF | 정적 자산 배포, 외부 직접 접근 차단 |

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
| 예약·결제 플로우 | [Reservation & Payment Flow](./Reservation-Payment-Flow) |

---

<div align="center">

[◀ 🏠 Home](./Home) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 📄 프로젝트 소개 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [💡 기술 스택 선정 근거 ▶](./Tech-Stack-Decisions)

</div>