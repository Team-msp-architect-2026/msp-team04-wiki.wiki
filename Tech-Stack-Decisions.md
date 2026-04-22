# 💡 기술 선정 근거

> 본 프로젝트의 모든 기술 선택은 **"왜 이 상황에서 이 기술이 필요한가"** 를 기준으로 결정했습니다.
> 단순 구현이 아닌 고가용성 인프라 운영 및 트래픽 대응에 가장 적합한 스택을 비교·검토하여 선정했습니다.

---

## 📱 Frontend

### React Native + Expo

MoMent의 핵심 사용자는 **3세 ~ 13세 자녀를 둔 30 ~ 40대 부모**입니다.

이 사용자들이 서비스를 사용하는 시나리오를 생각해보면 — 출퇴근길에 근처 프로그램을 찾고, 카카오맵에서 핀을 누르고, 바로 예약까지 완료하는 흐름입니다. 이런 **"이동 중 즉각적인 의사결정"** 시나리오는 웹보다 모바일 앱이 압도적으로 자연스럽습니다.

| 비교 항목 | 웹 (Next.js) | ✅ React Native + Expo |
|---|---|---|
| 사용 시나리오 | PC에서 즐겨찾기 후 검색 | 이동 중 지도 보며 즉시 예약 |
| 카카오맵 연동 | 웹 SDK (기능 제한) | 네이티브 SDK (핀·위치 최적화) |
| 푸시 알림 | 브라우저 알림 (수신율 낮음) | 네이티브 푸시 (SNS 연동) |
| 결제 연동 | 리다이렉트 방식 | SDK 직접 연동 |

> Expo를 선택한 이유는 React Native 환경에서 빌드·배포 복잡도를 낮추고 개발 속도를 높이기 위함입니다.

---

## ⚙️ Backend

### Spring Boot (Java)

| 비교 항목 | FastAPI (Python) | ✅ Spring Boot (Java) |
|---|---|---|
| 안정성 | 경량·빠르지만 대규모 서비스에서 검증 필요 | 엔터프라이즈 환경에서 검증된 안정성 |
| 생태계 | 데이터 분석·AI에 강점 | JPA·QueryDSL·Spring Batch 등 풍부한 생태계 |
| 배치 처리 | 별도 구성 필요 | Spring Batch 기본 제공 |
| 동시성 처리 | 비동기 기반 | 멀티스레드 + Redis 분산 락 조합 최적 |

> 공공데이터 배치 수집, 복잡한 추천 쿼리, 선착순 예약 동시성 처리까지 — 이 세 가지를 동시에 안정적으로 처리하려면 Spring 생태계가 가장 적합합니다.

### JPA + QueryDSL

JPA로 객체 중심 개발을 하되, 추천 엔진의 **복잡한 동적 쿼리** (연령·지역·예산·거리 조건 조합)는 QueryDSL로 타입 안전하게 처리합니다.

### Spring Batch

전국 공공데이터(NEIS·어린이집·복지로 등)를 매일 자동 수집·정제·적재하는 파이프라인을 **Chunk 기반 처리**로 구현합니다. 대용량 데이터를 안정적으로 처리하고, 실패 시 해당 Chunk부터 재시작할 수 있어 데이터 유실 위험이 없습니다.

---

## 🗄️ Database

### PostgreSQL (RDS Multi-AZ)

| 비교 항목 | MySQL | ✅ PostgreSQL |
|---|---|---|
| 복잡한 쿼리 | 기본 수준 | JSON·배열·윈도우 함수 등 고급 쿼리 지원 |
| 지리 데이터 | 제한적 | PostGIS 확장 — 위경도 기반 거리 계산 최적화 |
| 트랜잭션 안정성 | MVCC 지원 | 더 엄격한 MVCC — 선착순 예약 동시성에 유리 |
| JSON 지원 | 기본 | JSONB 타입 — 공공데이터 유연한 스키마 처리 |

> 추천 엔진의 복잡한 가중치 쿼리, 카카오맵 연동을 위한 위경도 거리 계산, 공공데이터의 유연한 스키마까지 — MySQL보다 PostgreSQL이 이 프로젝트에 훨씬 적합합니다.

### ElastiCache Redis Cluster

선착순 예약에서 수천 명이 동시에 클릭하는 상황을 가정합니다. DB 레벨에서 락을 걸면 병목이 발생하기 때문에 **캐시 레이어에서 분산 락으로 원천 차단**합니다.

```
1. 예약 요청 → Redis SETNX로 락 획득 시도
2. 락 획득 성공 → 재고 확인 → DB 예약 처리 → 락 해제
3. 락 획득 실패 → 즉시 "마감" 응답 반환
```

> 결과: 중복 신청 0건, DB 부하 최소화

---

## ☁️ Infrastructure

### AWS EKS (HPA 오토스케일링)

| 비교 항목 | ECS | ✅ EKS |
|---|---|---|
| 오케스트레이션 | AWS 독자 방식 | K8s 표준 — 실무 이식성 높음 |
| 오토스케일링 | 서비스 단위 | HPA — Pod 단위 정교한 수평 확장 |
| 생태계 | AWS 한정 | ArgoCD·Grafana 등 K8s 생태계 연동 |
| 학습 가치 | AWS 한정 기술 | 업계 표준 기술 |

> 3월 입학 시즌처럼 트래픽이 예측 불가능하게 폭증하는 상황에서 HPA가 CPU·메모리 지표 기반으로 Pod를 자동 증설합니다.

### Lambda + EventBridge

전국 공공데이터를 **매일 정해진 시간에 자동 수집**하는 파이프라인입니다. 상시 서버를 띄울 필요 없이 서버리스로 처리해 비용을 절감합니다.

### Terraform (IaC)

인프라 전체를 코드로 관리합니다. 팀원 누구나 `terraform apply` 명령어 하나로 동일한 환경을 재현할 수 있고, GitHub Actions와 연동해 PR 시 `terraform plan`으로 변경사항을 사전 검토합니다.

### VPC 3계층 격리 + WAF

```
Public Subnet     → ALB (외부 트래픽 수신)
Private App Subnet → EKS (애플리케이션 서버)
Private Data Subnet → RDS · Redis (데이터 레이어)
```

> DB와 캐시는 외부에서 직접 접근이 불가능합니다. WAF로 비정상 트래픽을 추가 차단합니다.

### RDS PostgreSQL Multi-AZ

Primary DB 장애 시 Standby로 **자동 페일오버**합니다. 수동 개입 없이 서비스 중단을 최소화합니다.

### GCP BigQuery

교육비 통계 분석을 위한 데이터 웨어하우스입니다. AWS 인프라와 병행해 **멀티 클라우드 데이터 분석 파이프라인**을 구성합니다.

---

## 🔧 CI/CD

### GitHub Actions + ArgoCD GitOps

```
PR 생성
  └─ terraform plan + docker build + 테스트

main 머지
  └─ terraform apply + ECR push
        └─ ArgoCD: EKS 무중단 롤링 배포
                   dev → staging → prod
```

> GitHub Actions는 빌드·테스트·인프라 변경을 담당하고, ArgoCD는 Git 저장소 상태를 기준으로 EKS 배포를 자동 동기화합니다. 이 둘을 분리함으로써 **배포 이력 추적과 롤백이 명확**해집니다.

### OIDC 기반 인증

GitHub Actions에서 AWS에 접근할 때 **Access Key를 저장하지 않고** OIDC 토큰으로 임시 자격증명을 발급합니다. 키 노출 위험이 없습니다.

---

## 📊 Monitoring

### CloudWatch + Grafana

CloudWatch로 AWS 리소스 메트릭을 수집하고, Grafana 통합 대시보드로 시각화합니다.

### SNS → Slack

장애·비용 초과·마감 임박 알림을 SNS에서 Slack으로 실시간 전달합니다. 운영 중 이상 징후를 즉시 감지할 수 있습니다.

### Locust 부하 테스트

3월 입학 시즌 트래픽을 시뮬레이션합니다. HPA 오토스케일링 동작을 라이브 데모로 검증합니다.

---

## 🔗 관련 문서

| 문서 | 링크 |
|---|---|
| 인프라 설계 | [Infrastructure Design](./Infrastructure-Design) |
| EKS 클러스터 구축 | [EKS Setup](./EKS-Setup) |
| Terraform IaC 구성 | [Terraform Setup](./Terraform-Setup) |
| Redis 분산 락 구현 | [Redis Distributed Lock](./Redis-Distributed-Lock) |
| 부하 테스트 | [Load Testing](./Load-Testing) |

---

<div align="center">

[◀ 📄 프로젝트 소개](./Project-Overview) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 💡 기술 선정 근거 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [🏗️ 아키텍처 ▶](./Architecture)

</div>