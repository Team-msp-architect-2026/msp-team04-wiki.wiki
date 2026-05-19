# 메가존 멘토링 회고록

## 1. 회의 개요

- 회의 주제: MoMent 인프라 아키텍처 방향성 피드백
- 주요 논의 내용:
  - Multi VPC / Transit Gateway 구조의 적절성
  - Dev 환경 구성의 과도함 여부
  - Data VPC 분리 이유
  - OpenSearch 사용 목적
  - 비용과 실무 관점에서의 아키텍처 현실성
  - 포트폴리오 관점에서 남겨야 할 기술적 강점

---

## 2. 기존 아키텍처 방향

기존에는 MoMent 서비스를 단순 배포형 프로젝트가 아니라, MSP 인프라 설계 역량을 보여주는 프로젝트로 가져가기 위해 다음과 같은 구조를 고려했다.

- 단일 AWS 계정 기반 Multi VPC 구조
- Network VPC 중심의 Hub-Spoke 구조
- Prod App VPC / Prod Data VPC 분리
- Dev App VPC / Dev Data VPC 분리
- Transit Gateway를 통한 중앙 라우팅
- EKS 기반 애플리케이션 워크로드 배치
- RDS, Redis, OpenSearch 등 데이터 계층 분리
- Route 53, CloudFront, WAF, ACM, ALB를 통한 사용자 요청 처리
- SSM 기반 운영자 접근 경로 분리

이 구조는 네트워크 분리, 보안 경계, 운영/개발 환경 분리, 중앙 라우팅 등을 표현하기 위한 목적이었다.

---

## 3. 멘토링 주요 피드백

### 3.1 고객 시나리오가 먼저 정의되어야 한다

멘토님께서 가장 먼저 지적한 부분은 인프라 구조보다 고객 시나리오가 먼저 명확해야 한다는 점이었다.

현재 아키텍처는 여러 AWS 서비스를 적극적으로 활용하고 있지만, MoMent 서비스의 실제 고객 시나리오와 비교했을 때 구조가 과하게 커 보인다는 피드백을 받았다.

중요한 기준은 다음과 같다.

- 고객이 누구인지
- 고객의 업종과 서비스 형태가 무엇인지
- 서비스가 24시간 상시 운영이 필요한지
- 어느 정도의 트래픽과 가용성이 필요한지
- 어떤 기능 때문에 특정 AWS 서비스를 선택했는지

즉, AWS 서비스를 많이 사용하는 것보다 MoMent 서비스 시나리오에 맞는 아키텍처인지가 더 중요하다는 것을 확인했다.

---

### 3.2 Dev 환경은 Prod와 동일하게 구성할 필요가 없다

기존 아키텍처에서는 Dev 환경도 Prod 환경과 유사하게 구성되어 있었다.

하지만 Dev 환경은 수익이 발생하는 운영 환경이 아니라 개발과 테스트를 위한 환경이기 때문에, Prod와 동일한 수준의 VPC 분리와 고가용성 구성을 가져가는 것은 비용과 복잡도 측면에서 과하다는 피드백을 받았다.

특히 다음 구성이 오버스펙으로 보일 수 있다고 판단했다.

- Dev Data VPC 별도 구성
- Dev DB의 Primary / Secondary 구성
- Dev Redis Replica 구성
- Dev OpenSearch 다중 노드 구성
- Dev 환경까지 Transit Gateway로 연결하는 구조

따라서 Dev 환경은 기능 검증과 배포 검증이 가능한 최소 구조로 축소하는 것이 적절하다고 판단했다.

---

### 3.3 Data VPC 분리는 보안 목적은 이해되지만 현재 규모에서는 재검토가 필요하다

App VPC와 Data VPC를 분리한 이유는 애플리케이션 실행 영역과 데이터 저장 영역의 보안 수준이 다르다고 판단했기 때문이다.

하지만 멘토링에서는 Data VPC를 분리하면 결국 Transit Gateway를 통해 통신해야 하고, 이로 인해 비용 증가와 응답성 저하가 발생할 수 있다는 피드백을 받았다.

따라서 현재 MoMent MVP 단계에서는 별도의 Data VPC를 두기보다, 하나의 Prod VPC 안에서 Subnet과 Security Group을 통해 보안 경계를 나누는 방향이 더 현실적일 수 있다고 판단했다.

수정 방향은 다음과 같다.

- Public Subnet: ALB
- Private App Subnet: EKS Worker Node / Backend / AI Service / Batch Job
- Private Data Subnet: RDS / Redis / 필요 시 OpenSearch
- Security Group을 통해 App에서 Data로의 접근만 허용

---

### 3.4 Transit Gateway 사용은 현재 시나리오 대비 과할 수 있다

Transit Gateway는 여러 VPC를 중앙에서 연결하고 라우팅을 통제하기 위한 목적으로 사용하려고 했다.

하지만 멘토링에서는 현재 MoMent 서비스가 단일 국내 서비스에 가깝고, VPC 수가 많아야 하는 명확한 이유가 부족하기 때문에 Transit Gateway까지 사용하는 것은 과한 구조로 보일 수 있다는 피드백을 받았다.

또한 Transit Gateway는 비용이 발생하고, 통신 경로가 길어져 응답성이 떨어질 수 있다.

따라서 MVP 구현 범위에서는 Transit Gateway를 제외하고, 확장형 To-Be 아키텍처에서만 선택적으로 문서화하는 방향이 적절하다고 판단했다.

---

### 3.5 Network VPC와 중앙 NAT Gateway 구조도 축소가 필요하다

기존에는 Network VPC에 NAT Gateway를 두고, App VPC들이 중앙 NAT를 통해 외부 인터넷으로 나가는 구조를 고려했다.

하지만 현재 규모에서는 Network VPC와 중앙 NAT Gateway 구조도 과하게 보일 수 있다는 피드백을 받았다.

특히 SSM을 사용하기 위해 NAT Gateway가 반드시 필요한 것은 아니며, VPC Endpoint를 구성하면 NAT Gateway 없이도 SSM 접근이 가능하다는 피드백을 받았다.

따라서 MVP에서는 별도 Network VPC를 제거하거나 최소화하고, 운영자 접근 방식도 더 단순한 구조로 재검토할 필요가 있다.

---

### 3.6 OpenSearch는 사용 목적을 명확히 해야 한다

OpenSearch는 AI 기반 검색, 벡터 검색, 후기 및 프로그램 검색 고도화를 위해 고려한 서비스였다.

하지만 멘토링에서는 OpenSearch를 사용하려면 왜 필요한지, 어떤 데이터를 검색할 것인지, RDS 검색과 어떤 차이가 있는지를 명확히 설명해야 한다는 피드백을 받았다.

MoMent에서 OpenSearch를 사용할 경우 목적은 다음과 같이 정리할 수 있다.

- 프로그램 설명 검색
- 후기 데이터 검색
- 태그, 지역, 연령 조건 기반 검색
- AI 추천을 위한 후보군 검색
- Embedding 기반 의미 검색
- 검색 결과 Reranking 및 비교 설명 고도화

다만 MVP 단계에서는 RDS 기반 검색과 규칙 기반 추천을 우선 구현하고, OpenSearch는 확장 단계에서 도입하는 것이 더 현실적이라고 판단했다.

---

## 4. 비용 관점 피드백

기존에는 비용 문제를 줄이기 위해 리소스를 상시 운영하지 않고, 필요한 시점에만 Terraform apply 후 검증하고 destroy하는 방식으로 운영하려고 했다.

하지만 멘토링에서는 apply/destroy를 하더라도 리소스가 떠 있는 동안 비용은 발생하며, EKS, RDS, OpenSearch, NAT Gateway, Transit Gateway 같은 리소스는 짧은 시간만 사용해도 비용이 누적될 수 있다는 피드백을 받았다.

특히 다음 리소스는 비용 측면에서 신중하게 사용해야 한다.

- EKS
- RDS
- OpenSearch
- NAT Gateway
- Transit Gateway
- Redis

따라서 단순히 사용 시간을 줄이는 것만으로는 부족하고, 아키텍처 자체를 MVP에 맞게 축소해야 한다고 판단했다.

---

## 5. 포트폴리오 관점에서의 피드백

이번 멘토링에서 가장 인상 깊었던 부분은 포트폴리오에서 중요한 것은 AWS 서비스를 많이 사용한 경험이 아니라는 점이었다.

멘토님께서는 프로젝트에서 중요한 것은 다음과 같다고 피드백해주셨다.

- 시나리오에 맞는 아키텍처인지
- 각 AWS 서비스를 선택한 이유가 명확한지
- 해당 서비스를 통해 어떤 효과를 얻으려는지
- 다른 선택지와 비교했을 때 왜 이 구성이 적절한지
- 사용한 기술을 본인이 완벽하게 이해하고 설명할 수 있는지

즉, 많은 서비스를 사용하는 것보다 하나의 서비스를 사용하더라도 왜 사용했는지 명확히 설명할 수 있어야 한다.

따라서 앞으로는 AWS 서비스를 많이 넣는 방향이 아니라, MoMent 서비스 시나리오에 맞는 핵심 기술을 선택하고 깊게 이해하는 방향으로 프로젝트를 수정해야 한다.

---

## 6. Keep / Problem / Try 회고

## Keep

- MSP 인프라 설계 역량을 보여주기 위해 네트워크, 보안, 배포, 운영 관점을 함께 고민한 점
- 단순 애플리케이션 배포가 아니라 운영 가능한 인프라 구조를 설계하려고 한 점
- EKS, CI/CD, 모니터링, 운영자 접근 경로 등 실무 요소를 고려한 점
- 멘토링 피드백을 바탕으로 구조를 다시 검토하려는 점

## Problem

- 고객 시나리오보다 아키텍처 구성이 먼저 커졌다.
- MoMent 서비스 규모에 비해 Multi VPC, Transit Gateway, Network VPC 구조가 과하게 설계되었다.
- Dev 환경이 Prod 환경과 거의 동일하게 표현되어 비용과 복잡도 측면에서 오버스펙으로 보였다.
- Data VPC 분리, OpenSearch, Redis, RDS HA 구성의 필요성을 충분히 설명하지 못했다.
- 비용 절감 방안을 리소스 사용 시간 단축 중심으로 생각했지만, 구조 자체의 축소가 더 중요하다는 점을 놓쳤다.

## Try

- MoMent 고객 시나리오를 먼저 명확히 정의한다.
- MVP 아키텍처와 To-Be 확장 아키텍처를 분리해서 표현한다.
- MVP는 단일 Prod VPC 기반 3-Tier 구조로 축소한다.
- Dev 환경은 최소 기능 검증용 구조로 단순화한다.
- Transit Gateway와 Multi VPC 구조는 MVP에서 제외하고 확장 아키텍처로 문서화한다.
- OpenSearch는 MVP에서 제외하거나 단일 구성으로 축소하고, AI 검색 고도화 단계에서 도입한다.
- 각 AWS 서비스를 선택한 이유와 대안 비교를 문서화한다.
- 단순히 많은 서비스를 쓰는 것이 아니라, 선택한 서비스를 깊게 이해하고 설명할 수 있도록 준비한다.

---

## 7. 수정할 아키텍처 방향

### 7.1 MVP 아키텍처 방향

MVP에서는 다음과 같이 구조를 단순화한다.

- Route 53
- CloudFront
- WAF / ACM
- ALB
- EKS
- RDS
- Redis
- 필요 시 OpenSearch 단일 구성

VPC 구조는 다음과 같이 정리한다.

- Prod VPC
  - Public Subnet
    - ALB
  - Private App Subnet
    - EKS Worker Node
    - Backend API Pod
    - AI Service Pod
    - Batch Job Pod
  - Private Data Subnet
    - RDS
    - Redis
    - 필요 시 OpenSearch

---

### 7.2 Dev 환경 방향

Dev 환경은 운영 환경과 동일한 고가용성 구조를 가져가지 않고, 기능 검증과 배포 검증 중심으로 축소한다.

- Dev 전용 VPC 또는 단순 Subnet 구조
- RDS Single-AZ
- Redis 단일 노드 또는 생략
- OpenSearch 생략 또는 단일 구성
- Transit Gateway 제외
- 비용이 큰 리소스는 필요 시점에만 생성

---

### 7.3 To-Be 확장 아키텍처 방향

다음 항목들은 MVP 구현 범위가 아니라 확장 아키텍처로 문서화한다.

- Multi VPC 구조
- Transit Gateway 기반 중앙 라우팅
- Network VPC
- Centralized NAT Gateway
- Prod App VPC / Prod Data VPC 분리
- RDS Multi-AZ
- Redis Cluster
- OpenSearch 고가용성 구성
- 멀티 계정 구조
- 고도화된 관측성 구성
- ArgoCD 기반 GitOps 고도화

---

## 8. 액션 아이템

| 구분 | 해야 할 일 | 우선순위 |
|---|---|---|
| 시나리오 | MoMent 고객 시나리오 재정의 | 높음 |
| 아키텍처 | MVP 아키텍처 축소안 작성 | 높음 |
| Dev 환경 | Dev 환경 최소 구성으로 수정 | 높음 |
| 네트워크 | Transit Gateway 제거 또는 To-Be 분리 | 높음 |
| 데이터 | Data VPC 분리 여부 재검토 | 높음 |
| 비용 | 비용 산정 기준 재작성 | 중간 |
| OpenSearch | 사용 목적과 도입 단계 재정리 | 중간 |
| 문서화 | AWS 서비스별 선택 이유와 대안 비교 작성 | 높음 |
| 발표 | 메가존 피드백 반영 내용 정리 | 높음 |

---

## 9. 최종 정리

이번 멘토링을 통해 현재 아키텍처는 배운 내용을 적극적으로 반영하려는 의도는 좋았지만, MoMent 서비스 시나리오에 비해 과하게 설계되어 있다는 점을 확인했다.

앞으로는 AWS 서비스를 많이 사용하는 방향이 아니라, 고객 시나리오에 맞는 현실적인 아키텍처를 구성하고, 선택한 기술을 왜 사용했는지 명확히 설명할 수 있도록 방향을 수정해야 한다.

최종적으로 MVP는 단순하고 검증 가능한 구조로 가져가고, Multi VPC, Transit Gateway, OpenSearch 고가용성 등은 확장형 To-Be 아키텍처로 분리하여 문서화하는 방향으로 진행한다.