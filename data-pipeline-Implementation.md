# 📥 공공데이터 배치 파이프라인 구축

> 🚀 MoMent 공공데이터 수집, 원천 저장, 비동기 정제, 서비스 데이터 적재를 위한 배치 파이프라인 구축 이행 문서  
> 🧱 범위: EventBridge Scheduler, Lambda Collector, S3 Raw Bucket, SQS, Spring Batch Worker, RDS, OpenSearch, Secrets Manager, IRSA, GitOps  
> 📘 기준: Terraform 기반 AWS 인프라 구현 및 EKS GitOps 배포 구조  
> ✅ 목적: 공공데이터 API 데이터를 안정적으로 수집하고, 원천 보존 후 서비스에서 사용할 수 있는 프로그램 데이터와 혜택 데이터로 정제 및 적재

---

## 🧭 0. 문서 개요

이 문서는 MoMent 인프라 구축 과정 중 공공데이터 배치 파이프라인을 실제로 구성한 이행 내용을 정리한 문서이다.

MoMent 서비스는 서울시 및 공공데이터 포털에서 제공하는 프로그램, 돌봄 시설, 학원, 공공서비스 혜택 데이터를 기반으로 사용자에게 지역 기반 프로그램과 지원 혜택 정보를 제공한다.

공공데이터는 외부 API 상태, 응답 포맷, 호출 제한, 데이터 품질에 영향을 받기 때문에 Backend API가 사용자 요청 시점마다 외부 공공데이터 API를 직접 호출하는 구조는 운영 안정성 측면에서 적합하지 않다.

따라서 MoMent는 공공데이터 수집과 사용자 API 응답을 분리하였다.

공공데이터는 별도 배치 파이프라인에서 수집하고, 원천 데이터를 S3에 보존한 뒤, SQS를 통해 Spring Batch Worker가 비동기로 정제하여 RDS와 OpenSearch에 반영하는 구조로 구성하였다.

---

## 🎯 1. 공공데이터 배치 파이프라인 도입 배경

### ✅ 왜 별도 배치 파이프라인이 필요한가

공공데이터 API를 서비스 요청 시점에 직접 호출하면 다음 문제가 발생한다.

| 문제 | 설명 |
|---|---|
| 외부 API 장애 영향 | 공공데이터 API 장애가 곧바로 사용자 API 장애로 전파될 수 있음 |
| 응답 지연 | 외부 API 응답 시간이 길어지면 사용자 화면 로딩도 함께 지연됨 |
| 호출 제한 | API Key 제한, 일일 호출량 제한, 기관별 호출 정책 영향을 받음 |
| 데이터 품질 편차 | 기관별 응답 구조와 필드 품질이 일정하지 않을 수 있음 |
| 재처리 어려움 | 원천 데이터를 보존하지 않으면 장애 후 재처리나 데이터 검증이 어려움 |
| 검색 성능 저하 | 매 요청마다 외부 API를 조회하면 OpenSearch 기반 검색 최적화가 어려움 |

따라서 MoMent는 공공데이터를 운영 데이터로 변환하는 별도 수집 및 정제 계층을 두었다.

---

## 🧩 2. 최종 파이프라인 구성 개요

MoMent 공공데이터 파이프라인은 다음 흐름으로 구성된다.

| 단계 | 구성 요소 | 역할 |
|---|---|---|
| 1 | EventBridge Scheduler | 정해진 주기 또는 수동 검증 시 Lambda Collector 호출 |
| 2 | Lambda Collector | 공공데이터 API 호출, 페이지네이션 처리, 원천 응답 수집 |
| 3 | Public Data API | 서울 열린데이터광장 OpenAPI 및 data.go.kr 공공데이터 포털 API |
| 4 | S3 Raw Bucket | 원천 데이터와 실패 데이터를 보존 |
| 5 | SQS Main Queue | 수집된 S3 Object 처리 이벤트 전달 |
| 6 | Spring Batch Worker | SQS 메시지 소비 후 S3 원천 데이터 정제 |
| 7 | RDS PostgreSQL | 정제된 프로그램 및 혜택 데이터 저장 |
| 8 | OpenSearch | 검색용 인덱스 반영 |
| 9 | DLQ | 반복 실패 메시지 격리 및 장애 분석 근거 보존 |

---

## 🏗️ 3. 전체 아키텍처 흐름

<div align="center">

EventBridge Scheduler  
↓  
Lambda Collector  
↓  
Public Data API  
↓  
S3 Raw Bucket  
↓  
SQS Main Queue  
↓  
Spring Batch Worker on EKS  
↓  
RDS PostgreSQL + OpenSearch

</div>

<br>

| 흐름 | 설명 |
|---|---|
| 수집 트리거 | EventBridge Scheduler가 Lambda Collector를 호출 |
| 원천 수집 | Lambda가 공공데이터 API를 호출하여 응답 본문을 그대로 수집 |
| 원천 저장 | 수집 성공 데이터는 S3 raw 경로에 저장 |
| 실패 저장 | 수집 실패 정보는 S3 failed 경로에 저장 |
| 이벤트 전달 | 수집 성공 시 S3 Object Key와 메타데이터를 SQS 메시지로 전송 |
| 비동기 처리 | Batch Worker가 SQS 메시지를 소비하여 S3 원천 데이터를 읽음 |
| 데이터 정제 | 프로그램명, 기관, 지역, 일정, 비용, 모집 상태, 혜택 정보 등 서비스 필드로 정제 |
| 데이터 적재 | 정제 결과를 RDS에 저장하고 검색 대상은 OpenSearch에 반영 |
| 장애 격리 | 반복 실패 메시지는 DLQ에 보존하여 장애 분석 및 재처리 근거로 사용 |

---

## ⚙️ 4. Terraform 구현 구성

공공데이터 파이프라인은 Terraform 모듈을 조합하여 구성하였다.

| Terraform 경로 | 역할 |
|---|---|
| terraform/modules/data-pipeline | Lambda Collector, EventBridge Scheduler, Scheduler IAM Role 구성 |
| terraform/modules/s3 | Raw Bucket, Prefix, Lifecycle, Encryption, 접근 정책 구성 |
| terraform/modules/sqs | Main Queue, DLQ, Redrive Policy 구성 |
| terraform/modules/iam | Lambda Collector Role, SQS Send 권한, Raw Bucket 접근 권한 구성 |
| terraform/environments/dev | Dev 환경 S3, SQS, Data Pipeline, Secret Container 구성 |
| terraform/environments/prod | Prod 환경 S3, SQS, Data Pipeline, Secret Container 구성 |
| gitops/charts/batch-job | Batch Worker Helm Chart 구성 |
| gitops/values/dev/batch-job-values.yaml | Dev Batch Worker 런타임 설정 |
| gitops/values/prod/batch-job-values.yaml | Prod Batch Worker 런타임 설정 |
| gitops/argocd/dev/applications/batch-job-dev.yaml | Dev Batch Worker ArgoCD Application |
| gitops/argocd/prod/applications/batch-job-prod.yaml | Prod Batch Worker ArgoCD Application |

---

## 🧱 5. 주요 AWS 리소스 구성

### 공통 구성

| 리소스 | Dev | Prod |
|---|---|---|
| Lambda Collector | moment-dev-public-data-collector | moment-prod-public-data-collector |
| S3 Raw Bucket | moment-dev-raw-data-611058323802-ap-northeast-3 | moment-prod-raw-data-611058323802-ap-northeast-3 |
| SQS Main Queue | moment-dev-public-data-queue | moment-prod-public-data-queue |
| SQS DLQ | moment-dev-public-data-dlq | moment-prod-public-data-dlq |
| Secret Source Config | moment/dev/public-data/source-config | moment/prod/public-data/source-config |
| Seoul OpenAPI Secret | moment/dev/public-data/seoul-openapi | moment/prod/public-data/seoul-openapi |
| data.go.kr Secret | moment/dev/public-data/data-go-kr | moment/prod/public-data/data-go-kr |
| Batch Runtime Secret | moment/dev/batch-job | moment/prod/batch-job |

Dev와 Prod는 동일한 파이프라인 구조를 사용하되, Bucket, Queue, Secret, Lambda, EKS Worker를 환경별로 분리하였다.

이를 통해 개발 검증과 운영 검증의 영향 범위를 분리하고, Source Config와 API Key도 환경별로 독립 관리할 수 있도록 구성하였다.

---

## 📅 6. EventBridge Scheduler 구성

EventBridge Scheduler는 Lambda Collector를 호출하는 트리거 역할을 한다.

Terraform에서는 data-pipeline 모듈 안에서 Schedule Group, Schedule, Scheduler Invoke Role, Lambda Permission을 함께 구성한다.

| 항목 | 구성 |
|---|---|
| Schedule Group | 환경별 public-data schedule group |
| Schedule Name | 환경별 public-data collector schedule |
| Target | Lambda Collector |
| Invoke Role | EventBridge Scheduler 전용 IAM Role |
| Lambda Permission | scheduler.amazonaws.com이 Lambda를 호출할 수 있도록 허용 |
| Flexible Time Window | OFF |
| 기본 Schedule Expression | rate 1 day |
| 기본 Schedule State | DISABLED |

Schedule State를 기본적으로 DISABLED로 둔 이유는 공공데이터 API 호출이 외부 기관 API와 비용성 리소스에 영향을 줄 수 있기 때문이다.

따라서 실제 운영 전환, 리허설, 최종 검증 시점에만 명시적으로 활성화하는 방식을 선택하였다.

---

## 🧪 7. Lambda Collector 구성

Lambda Collector는 공공데이터 API 호출과 원천 데이터 저장을 담당한다.

| 항목 | 구성 |
|---|---|
| Runtime | python3.12 |
| Handler | collector.lambda_handler |
| 배포 방식 | Terraform archive_file로 collector.py 압축 후 Lambda 배포 |
| Timeout 기본값 | 30초 |
| Dev 보강값 | 300초 설정 가능 |
| Memory 기본값 | 128MB |
| Dev 보강값 | 256MB 설정 가능 |
| Log Group | /aws/lambda/환경별 Lambda Function Name |
| Log Retention | 기본 14일 |

Lambda Collector는 다음 환경 변수를 사용한다.

| 환경 변수 | 역할 |
|---|---|
| PROJECT_NAME | 프로젝트 이름 |
| ENVIRONMENT | dev 또는 prod |
| RAW_BUCKET_NAME | 원천 데이터 저장 S3 Bucket |
| QUEUE_URL | 수집 완료 이벤트를 보낼 SQS URL |
| PUBLIC_DATA_API_URL | Legacy 단일 API URL |
| DATA_PIPELINE_SOURCES_JSON | Inline Source Config |
| DATA_PIPELINE_SOURCES_SECRET_NAME | Source Config가 저장된 Secrets Manager Secret Name |

현재 구조에서는 수집 대상 목록을 Lambda 코드에 직접 고정하지 않고, Secrets Manager의 Source Config를 기준으로 동적으로 로드한다.

---

## 📚 8. Source Config 관리 방식

공공데이터 수집 대상은 Source Config로 관리한다.

Source Config는 여러 API 소스를 하나의 JSON 배열 또는 sources 배열 형태로 관리할 수 있다.

| 항목 | 설명 |
|---|---|
| sourceName | 수집 대상의 논리 이름 |
| sourceDetail | 세부 데이터 구분 |
| url 또는 urlTemplate | 공공데이터 API URL |
| method | HTTP Method |
| contentType | 응답 데이터 형식 |
| triggerType | 수집 트리거 유형 |
| updateFrequency | 갱신 주기 |
| enabled | 수집 활성 여부 |
| pagination | 페이지네이션 설정 |
| apiKeySecretName | API Key를 읽을 Secrets Manager Secret Name |
| apiKeySecretJsonKey | Secret JSON 내부에서 사용할 Key |
| apiKeyPathPlaceholder | URL Path에 API Key를 끼워 넣을 Placeholder |
| apiKeyQueryParam | Query String으로 API Key를 전달할 때 사용할 Param |
| apiKeyHeaderName | Header로 API Key를 전달할 때 사용할 Header Name |

Source Config를 Secrets Manager로 분리한 이유는 다음과 같다.

| 이유 | 설명 |
|---|---|
| Git Secret 원문 방지 | API Key와 민감 설정을 Git에 저장하지 않음 |
| 수집 대상 변경 유연성 | Terraform 코드 변경 없이 Source Config 교체 가능 |
| 환경 분리 | Dev와 Prod의 Source Config를 별도 Secret으로 관리 |
| 운영 안전성 | Secret Container는 Terraform으로 만들고 값은 Out-of-band로 관리 |

현재 Source Config에는 서울 공공서비스예약 프로그램 5종, 서울 돌봄 시설 데이터 4종, 서울 학원 및 교습소 데이터 1종, 정부24 공공서비스 혜택 데이터 1종이 등록되어 있으며, Dev와 Prod 모두 동일한 11개 Source를 기준으로 수집한다.

---

## 🗂️ 9. 현재 연동된 공공데이터 목록

MoMent 공공데이터 파이프라인은 Dev와 Prod 환경 모두 동일한 Source Config 기준으로 공공데이터를 수집한다.

현재 연결된 데이터 Source는 총 11개이며, 모두 enabled=true 상태로 관리된다.

| 구분 | Source Name | Source Detail | 데이터 내용 | 제공 기관 / API 계열 | 수집 방식 |
|---|---|---|---|---|---|
| 1 | seoul_public_program | education | 서울 공공서비스예약 교육 프로그램 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 2 | seoul_public_program | culture | 서울 공공서비스예약 문화 프로그램 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 3 | seoul_public_program | sport | 서울 공공서비스예약 체육 프로그램 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 4 | seoul_public_program | medical | 서울 공공서비스예약 진료 프로그램 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 5 | seoul_public_program | institution | 서울 공공서비스예약 기관 프로그램 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 6 | seoul_care | wooridongne_kium | 우리동네키움센터 정보 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 7 | seoul_care | joint_childcare_room | 공동육아방 정보 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 8 | seoul_care | local_child_center | 지역아동센터 정보 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 9 | seoul_care | joint_childcare_sharing | 공동육아나눔터 정보 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 10 | seoul_academy | academy_info | 서울시 학원 및 교습소 정보 | 서울 열린데이터광장 OpenAPI | seoul-openapi pagination |
| 11 | government_benefit | service_list | 정부24 공공서비스 혜택 목록 | data.go.kr 공공데이터 포털 | query pagination |

---

## 📌 10. 데이터 Source 분류 기준

현재 연동된 데이터는 크게 네 가지 그룹으로 나눌 수 있다.

| 그룹 | 포함 데이터 | 서비스 활용 목적 |
|---|---|---|
| 서울 공공서비스예약 프로그램 | 교육, 문화, 체육, 진료, 기관 프로그램 | 사용자에게 예약 가능 프로그램 목록 제공 |
| 서울 돌봄 시설 데이터 | 우리동네키움센터, 공동육아방, 지역아동센터, 공동육아나눔터 | 자녀 돌봄 및 지역 기반 시설 정보 제공 |
| 서울 학원 및 교습소 데이터 | 학원 및 교습소 정보 | 교육 관련 지역 정보 보강 |
| 정부 혜택 데이터 | 정부24 공공서비스 혜택 목록 | 자녀 및 가구 조건 기반 지원금과 혜택 정보 제공 |

이 데이터들은 단순 테스트 데이터가 아니라 MoMent 서비스 기능과 직접 연결되는 데이터이다.

| 서비스 기능 | 연결 데이터 |
|---|---|
| 프로그램 목록 | 서울 공공서비스예약 교육, 문화, 체육, 진료, 기관 프로그램 |
| 지역 기반 돌봄 정보 | 우리동네키움센터, 공동육아방, 지역아동센터, 공동육아나눔터 |
| 교육 정보 보강 | 서울시 학원 및 교습소 정보 |
| 지원금 및 혜택 추천 | 정부24 공공서비스 혜택 목록 |

---

## 🧭 11. 데이터별 수집 특성

현재 Source Config 기준 데이터별 수집 특성은 다음과 같다.

| Source Name | Source Detail | Page Size | Max Pages | API Key Secret |
|---|---|---:|---:|---|
| seoul_public_program | education | 1000 | 30 | moment/{env}/public-data/seoul-openapi |
| seoul_public_program | culture | 1000 | 30 | moment/{env}/public-data/seoul-openapi |
| seoul_public_program | sport | 1000 | 30 | moment/{env}/public-data/seoul-openapi |
| seoul_public_program | medical | 1000 | 30 | moment/{env}/public-data/seoul-openapi |
| seoul_public_program | institution | 1000 | 30 | moment/{env}/public-data/seoul-openapi |
| seoul_care | wooridongne_kium | 1000 | 10 | moment/{env}/public-data/seoul-openapi |
| seoul_care | joint_childcare_room | 1000 | 10 | moment/{env}/public-data/seoul-openapi |
| seoul_care | local_child_center | 1000 | 10 | moment/{env}/public-data/seoul-openapi |
| seoul_care | joint_childcare_sharing | 1000 | 10 | moment/{env}/public-data/seoul-openapi |
| seoul_academy | academy_info | 1000 | 30 | moment/{env}/public-data/seoul-openapi |
| government_benefit | service_list | 1000 | 30 | moment/{env}/public-data/data-go-kr |

서울 열린데이터광장 데이터는 startIndex와 endIndex를 사용하는 범위 기반 페이지네이션을 사용한다.

정부24 공공서비스 혜택 데이터는 page와 perPage Query Parameter를 사용하는 일반 Query 기반 페이지네이션을 사용한다.

---

## 🔐 12. API Key 분리 기준

공공데이터 API Key는 Source Config와 분리하여 Secrets Manager에 저장한다.

| API 계열 | Secret Name | JSON Key | 사용 대상 |
|---|---|---|---|
| 서울 열린데이터광장 OpenAPI | moment/{env}/public-data/seoul-openapi | apiKey | 서울 공공서비스예약, 돌봄 시설, 학원 및 교습소 데이터 |
| data.go.kr 공공데이터 포털 | moment/{env}/public-data/data-go-kr | serviceKey | 정부24 공공서비스 혜택 목록 |

이 구조를 통해 Source 목록은 source-config에서 관리하고, 실제 API Key 값은 별도 Secret으로 분리한다.

따라서 GitOps Repository와 Terraform 코드에는 API Key 원문이 저장되지 않는다.

---

## 🔁 13. Lambda Collector 수집 로직

Lambda Collector의 주요 처리 흐름은 다음과 같다.

| 단계 | 처리 내용 |
|---|---|
| 1 | 환경 변수에서 Raw Bucket, Queue URL, Environment, Project Name 조회 |
| 2 | Source Config를 Inline JSON, Secrets Manager, Legacy URL 순서로 로드 |
| 3 | smoke 또는 sourceName 조건이 있으면 특정 Source만 선택 |
| 4 | Source의 triggerType을 정규화 |
| 5 | SCHEDULED_API가 아닌 Source는 SKIPPED 처리 |
| 6 | 페이지네이션 설정에 따라 페이지별 API 호출 |
| 7 | 응답 Content Type에 따라 확장자 추론 |
| 8 | 수집 성공 데이터는 S3 raw 경로에 저장 |
| 9 | S3 Object 정보와 메타데이터를 SQS 메시지로 전송 |
| 10 | 수집 실패 시 실패 상세 JSON을 S3 failed 경로에 저장 |
| 11 | 실패가 있으면 statusCode 207, 전체 성공이면 statusCode 200 반환 |

Smoke Test 시에는 maxPages 또는 pageSize를 이벤트 입력으로 줄일 수 있도록 구성하였다.

이 방식은 전체 데이터를 수집하지 않고 특정 Source만 소량 호출하여 Lambda, API Key, S3, SQS 경로를 검증하기 위한 운영 안전 장치이다.

---

## 📄 14. 페이지네이션 처리 기준

공공데이터 API는 기관마다 페이지네이션 방식이 다르기 때문에 Collector에서 여러 방식을 지원한다.

| Pagination Type | 설명 |
|---|---|
| seoul-openapi | 서울 열린데이터광장 OpenAPI처럼 startIndex, endIndex 범위를 사용하는 방식 |
| index | startIndex, endIndex 범위 기반 방식 |
| range | 범위 기반 페이지 수집 방식 |
| query | page, perPage 또는 pageNo, pageSize Query Parameter 기반 방식 |
| page | 일반 페이지 번호 기반 방식 |

기본값은 다음과 같다.

| 항목 | 기본값 |
|---|---|
| Page Size | 1000 |
| Max Pages | 30 |
| Start Page | 1 |
| HTTP Timeout | 20초 |

페이지네이션을 Source Config에 분리한 이유는 공공데이터 API마다 페이지 처리 방식이 다르기 때문이다.

서울 열린데이터광장 API는 startIndex와 endIndex 범위를 URL Path에 포함하는 방식이고, data.go.kr API는 Query Parameter 기반으로 page와 perPage 값을 전달하는 방식이다.

---

## 🪣 15. S3 Raw Bucket 구성

S3 Raw Bucket은 외부 API 응답을 원천 그대로 보존하는 저장소이다.

| 항목 | 구성 |
|---|---|
| Public Access | 전체 차단 |
| Versioning | Enabled |
| Server Side Encryption | AES256 |
| Prevent Destroy | true |
| Force Destroy | false 기본 |
| Prefix | raw, processed, failed |
| Raw Expiration | 90일 기본 |
| Processed Expiration | 180일 기본 |
| Failed Expiration | 30일 기본 |
| Noncurrent Version Expiration | 30일 |

S3 Prefix는 다음 기준으로 사용한다.

| Prefix | 용도 |
|---|---|
| raw | 수집 성공한 원천 데이터 저장 |
| processed | 처리 완료 또는 후처리 산출물 저장 |
| failed | 수집 실패 상세 정보 저장 |

원천 데이터 Object Key는 Source 이름, 세부 Source, 수집 일자, 페이지 번호를 포함하도록 구성하였다.

| 유형 | 저장 경로 구조 |
|---|---|
| 성공 데이터 | raw/sourceName/sourceDetail/yyyy/mm/dd/timestamp-page0001.json |
| 실패 데이터 | failed/sourceName/sourceDetail/yyyy/mm/dd/timestamp-page0001.json |

이 구조를 통해 장애 발생 시 어느 Source의 어느 페이지에서 실패했는지 추적할 수 있다.

---

## 📬 16. SQS 구성

SQS는 Lambda Collector와 Spring Batch Worker 사이의 비동기 완충 계층이다.

Lambda가 데이터를 수집한 뒤 SQS 메시지를 보내고, Batch Worker가 메시지를 소비하여 S3 원천 데이터를 처리한다.

| 항목 | Dev | Prod |
|---|---|---|
| Main Queue | moment-dev-public-data-queue | moment-prod-public-data-queue |
| DLQ | moment-dev-public-data-dlq | moment-prod-public-data-dlq |
| Visibility Timeout | 환경 변수 기준 | 900초 |
| Message Retention | 환경 변수 기준 | 604800초 |
| DLQ Retention | 환경 변수 기준 | 1209600초 |
| Max Receive Count | 환경 변수 기준 | 5 |
| Long Polling | 환경 변수 기준 | 20초 |
| Max Message Size | 262144 bytes | 262144 bytes |
| Server Side Encryption | SQS Managed SSE | SQS Managed SSE |

SQS 메시지에는 다음 정보가 포함된다.

| 필드 | 설명 |
|---|---|
| schemaVersion | 메시지 스키마 버전 |
| sourceName | 수집 Source 이름 |
| sourceDetail | 세부 Source 이름 |
| triggerType | 수집 트리거 유형 |
| updateFrequency | 데이터 갱신 주기 |
| rawBucketName | 원천 데이터가 저장된 S3 Bucket |
| rawObjectKey | 원천 데이터 S3 Object Key |
| collectedAt | 수집 시각 |
| contentType | 응답 Content Type |
| recordCount | 추정 레코드 수 |
| totalCount | 전체 데이터 수 |
| environment | dev 또는 prod |
| page | 페이지 정보 |
| contentLength | 응답 Body 크기 |

SQS를 둔 이유는 Lambda 수집과 Batch 정제를 강하게 결합하지 않기 위해서이다.

수집은 성공했지만 정제에서 장애가 발생한 경우에도 S3 원천 데이터와 SQS 메시지를 기준으로 재처리할 수 있다.

---

## 🧵 17. Spring Batch Worker 구성

Batch Worker는 EKS 내부에서 실행되며, 현재 GitOps Values 기준으로 CronJob이 아니라 Worker Deployment 방식으로 동작한다.

| 항목 | Dev | Prod |
|---|---|---|
| 실행 모드 | worker | worker |
| Kubernetes 리소스 | Deployment | Deployment |
| Namespace | moment-dev | moment-prod |
| Replica | 1 | 1 |
| Spring Profile | dev,batch | prod,batch |
| Web Application Type | none | none |
| Spring Batch Job Enabled | false | false |
| SQS Consumer Enabled | true | true |
| Batch Job Name | public-data-collector | public-data-collector |
| Trigger Type | cron | cron |
| Update Frequency | hourly | hourly |
| Restart Policy | Deployment 기준 | Deployment 기준 |
| 배포 전략 | RollingUpdate | RollingUpdate |

현재 Chart에는 CronJob 템플릿도 존재하지만, 환경별 Values에서 mode를 worker로 지정하여 SQS Consumer 기반 상시 Worker로 운영한다.

이 구조를 선택한 이유는 다음과 같다.

| 이유 | 설명 |
|---|---|
| 메시지 기반 처리 | 수집된 데이터가 SQS에 들어오는 즉시 처리 가능 |
| 장애 복구 용이 | Worker 장애 시 SQS Visibility Timeout 이후 메시지 재처리 가능 |
| 원천 데이터 보존 | S3 Object Key 기반으로 동일 데이터를 다시 읽을 수 있음 |
| 운영 분리 | 수집 주기와 정제 처리 속도를 독립적으로 조절 가능 |
| 배포 안정성 | RollingUpdate로 Worker 이미지를 교체 가능 |

---

## 🧭 18. Batch Worker 런타임 설정

Batch Worker는 ConfigMap과 Secret을 함께 사용한다.

ConfigMap에는 민감하지 않은 런타임 설정을 넣고, DB 계정과 API Key 등 민감 정보는 ExternalSecret으로 전달한다.

### ConfigMap 주요 값

| 항목 | Dev | Prod |
|---|---|---|
| AWS_REGION | ap-northeast-3 | ap-northeast-3 |
| SQS_QUEUE_NAME | moment-dev-public-data-queue | moment-prod-public-data-queue |
| SQS_QUEUE_URL | Dev SQS URL | Prod SQS URL |
| S3_RAW_BUCKET | Dev Raw Bucket | Prod Raw Bucket |
| DB_HOST | Dev RDS Endpoint | Prod RDS Endpoint |
| DB_PORT | 5432 | 5432 |
| DB_NAME | moment | moment |
| OPENSEARCH_SCHEME | https | https |
| OPENSEARCH_PORT | 443 | 443 |
| OPENSEARCH_HOST | Dev OpenSearch Endpoint | Prod OpenSearch Endpoint |

### Secret 주요 값

| 환경 변수 | 용도 |
|---|---|
| DB_USERNAME | RDS 접속 사용자 |
| DB_PASSWORD | RDS 접속 비밀번호 |
| SPRING_DATASOURCE_USERNAME | Spring Datasource 사용자 |
| SPRING_DATASOURCE_PASSWORD | Spring Datasource 비밀번호 |
| SPRING_FLYWAY_USER | Flyway 사용자 |
| SPRING_FLYWAY_PASSWORD | Flyway 비밀번호 |
| PUBLIC_DATA_API_KEY | 공공데이터 API Key |
| PUBLIC_DATA_DATA_GO_KR_SERVICE_KEY | data.go.kr API Key |
| JWT_SECRET_KEY | 애플리케이션 Secret |

---

## 🔐 19. Secret Delivery 구성

공공데이터 파이프라인은 Secret 원문을 Git에 저장하지 않는다.

Secrets Manager와 External Secrets Operator를 사용하여 Kubernetes Secret으로 전달한다.

| 단계 | 구성 요소 | 설명 |
|---|---|---|
| 1 | AWS Secrets Manager | batch-job, public-data source-config, API Key Secret 저장 |
| 2 | ClusterSecretStore | External Secrets Operator가 Secrets Manager 접근 |
| 3 | ExternalSecret | 어떤 Secret 값을 어떤 Kubernetes Secret으로 만들지 선언 |
| 4 | Kubernetes Secret | Batch Worker Pod가 환경 변수로 사용 |
| 5 | Deployment | secretKeyRef로 필요한 값을 주입 |

환경별 Secret은 다음처럼 분리되어 있다.

| 환경 | Batch Runtime Secret | Public Data Source Config | Seoul API Key | data.go.kr API Key |
|---|---|---|---|---|
| Dev | moment/dev/batch-job | moment/dev/public-data/source-config | moment/dev/public-data/seoul-openapi | moment/dev/public-data/data-go-kr |
| Prod | moment/prod/batch-job | moment/prod/public-data/source-config | moment/prod/public-data/seoul-openapi | moment/prod/public-data/data-go-kr |

Secret 값은 Terraform에 직접 저장하지 않고, Secret Container만 Terraform으로 관리한다.

---

## 🪪 20. IAM 및 IRSA 구성

공공데이터 파이프라인은 Lambda Collector와 Batch Worker가 서로 다른 권한을 가진다.

| 대상 | 권한 방식 | 주요 권한 |
|---|---|---|
| Lambda Collector | IAM Role | CloudWatch Logs, S3 PutObject, SQS SendMessage, 필요 시 Secrets Manager Read |
| EventBridge Scheduler | IAM Role | Lambda InvokeFunction |
| Batch Worker | IRSA ServiceAccount | S3 GetObject, S3 PutObject, SQS ReceiveMessage, DeleteMessage, ChangeMessageVisibility, OpenSearch 접근 |
| External Secrets Operator | IRSA ServiceAccount | Secrets Manager GetSecretValue |
| GitHub Actions | OIDC IAM Role | Batch Image Build 및 ECR Push |

권한을 분리한 이유는 다음과 같다.

| 원칙 | 설명 |
|---|---|
| 최소 권한 | Lambda는 수집과 메시지 전송에 필요한 권한 중심 |
| 역할 분리 | Batch Worker는 SQS 소비와 데이터 적재 권한 중심 |
| Node Role 집중 방지 | EKS Node Role에 애플리케이션 권한을 몰아주지 않음 |
| 환경 분리 | Dev와 Prod 권한 및 Secret 경로 분리 |
| 감사 가능성 | 어떤 워크로드가 어떤 AWS 리소스에 접근하는지 추적 가능 |

---

## 🚀 21. GitOps 배포 구성

Batch Worker는 Helm Chart와 ArgoCD Application을 통해 배포된다.

| 구성 | 역할 |
|---|---|
| gitops/charts/batch-job | 공통 Batch Worker Chart |
| gitops/values/dev/batch-job-values.yaml | Dev 환경 Values |
| gitops/values/prod/batch-job-values.yaml | Prod 환경 Values |
| gitops/argocd/dev/applications/batch-job-dev.yaml | Dev ArgoCD Application |
| gitops/argocd/prod/applications/batch-job-prod.yaml | Prod ArgoCD Application |

배포 흐름은 다음과 같다.

| 단계 | 구성 요소 | 설명 |
|---|---|---|
| 1 | Batch 애플리케이션 코드 변경 | Spring Batch Worker 코드 수정 |
| 2 | GitHub Actions | Docker Image Build 및 ECR Push |
| 3 | ECR | 환경별 Batch Image 저장 |
| 4 | GitOps Values | image tag 갱신 |
| 5 | ArgoCD | Git 기준으로 Batch Worker 동기화 |
| 6 | EKS | Deployment RollingUpdate 수행 |
| 7 | Worker | SQS 메시지 소비 및 데이터 처리 |

---

## 🧪 22. Dev / Prod 차등 구성

Dev와 Prod는 동일한 파이프라인 구조를 사용하지만 운영 목적에 따라 리소스 설정이 다르다.

| 항목 | Dev | Prod |
|---|---|---|
| 목적 | 개발, Smoke Test, Source Config 검증 | 운영 기준 검증, 장애 대응, 최종 시연 |
| Batch Image | Dev ECR | Prod ECR |
| Namespace | moment-dev | moment-prod |
| ServiceAccount | moment-dev-batch-job-sa | moment-prod-batch-job-sa |
| Node 배치 | batch 워크로드 기준 | batch 워크로드 기준 |
| Resource Request | CPU 250m, Memory 512Mi 기준 | CPU 500m, Memory 1Gi 기준 |
| Resource Limit | CPU 500m, Memory 1Gi 기준 | CPU 1000m, Memory 2Gi 기준 |
| SQS Queue | Dev Queue | Prod Queue |
| Raw Bucket | Dev Raw Bucket | Prod Raw Bucket |
| RDS | Dev RDS | Prod RDS |
| OpenSearch | Dev OpenSearch | Prod OpenSearch |
| Secret 경로 | moment/dev | moment/prod |
| Scheduler State | 기본 DISABLED | 기본 DISABLED |

Prod는 운영 검증 환경이므로 Dev보다 Batch Worker 리소스를 크게 잡고, Dev는 Smoke Test와 Source Config 검증 중심으로 운영한다.

---

## 📊 23. Monitoring 및 Alert 연계

공공데이터 파이프라인은 Kubernetes 메트릭과 AWS Managed Service 메트릭을 함께 본다.

| 대상 | 관측 지표 |
|---|---|
| Lambda Collector | Invocation, Error, Duration, CloudWatch Logs |
| S3 Raw Bucket | Object 생성 여부, raw 또는 failed Prefix |
| SQS Main Queue | ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage |
| SQS DLQ | DLQ Messages Visible |
| Batch Worker Pod | Pod Running, Restart, Unavailable, Log |
| RDS | Connection, CPU, FreeStorage |
| OpenSearch | Cluster Status, JVM Memory Pressure, CPU, FreeStorage |
| Grafana Dashboard | Application, Business, Alert Overview |
| Slack Alert | SQS Backlog, DLQ 적체, Batch Worker Unavailable 등 |

운영 관점에서 중요한 알림은 다음과 같다.

| 알림 | 의미 |
|---|---|
| SQS Backlog High | Worker 처리 속도보다 메시지 적재 속도가 빠름 |
| SQS Old Message High | 오래된 메시지가 처리되지 않고 남아 있음 |
| SQS DLQ Messages Visible | 반복 실패 메시지가 DLQ로 이동함 |
| Batch Worker Unavailable | Worker Pod가 정상 처리 불가 상태 |
| Lambda Errors | 수집 Lambda 호출 실패 |
| OpenSearch Yellow 또는 Red | 검색 인덱스 반영 계층 이상 |
| RDS Connection High | 정제 작업 또는 API 요청으로 DB 연결 부족 위험 |

---

## ✅ 24. 구축 후 검증 항목

공공데이터 파이프라인 구축 후 다음 항목을 기준으로 검증한다.

| 검증 항목 | 확인 내용 |
|---|---|
| Terraform Resource 확인 | S3, SQS, Lambda, Scheduler, IAM Role 생성 여부 |
| Lambda 환경 변수 확인 | RAW_BUCKET_NAME, QUEUE_URL, DATA_PIPELINE_SOURCES_SECRET_NAME 확인 |
| Source Config 확인 | Secrets Manager에 Source Config Secret 존재 여부 |
| 연결 데이터 Source 확인 | Dev/Prod Source Config에 11개 Source가 enabled=true인지 확인 |
| API Key Secret 확인 | 서울시 OpenAPI, data.go.kr Secret 존재 여부 |
| Scheduler 상태 확인 | 기본 DISABLED 또는 의도한 상태인지 확인 |
| Lambda Smoke Test | sourceName 기반 소량 수집 성공 여부 |
| S3 Raw 확인 | raw Prefix에 원천 데이터 Object 생성 여부 |
| S3 Failed 확인 | 실패 시 failed Prefix에 실패 JSON 생성 여부 |
| SQS 메시지 확인 | Main Queue에 수집 이벤트 메시지 적재 여부 |
| Batch Worker 확인 | EKS Pod Running 및 SQS Consumer 동작 여부 |
| RDS 적재 확인 | 프로그램 및 혜택 데이터 저장 여부 |
| OpenSearch 반영 확인 | 검색 인덱스 문서 반영 여부 |
| DLQ 확인 | 반복 실패 메시지 격리 여부 |
| Grafana 확인 | SQS, Batch, Application 지표 확인 |
| Slack Alert 확인 | SQS, DLQ, Batch Worker 알림 동작 확인 |

---

## 🧯 25. 장애 대응 기준

공공데이터 파이프라인에서 발생 가능한 장애와 대응 기준은 다음과 같다.

| 장애 | 원인 | 조치 |
|---|---|---|
| Lambda Collector 실패 | API Key 누락, Source Config 오류, 외부 API 장애 | CloudWatch Logs 확인, failed Prefix 확인, Source Config 수정 |
| 특정 Source만 실패 | 해당 기관 API 장애, URL Template 오류, 페이지네이션 오류 | Source별 failed Object 확인 후 해당 Source Config 수정 |
| S3 저장 실패 | IAM 권한 부족, Bucket 정책 문제 | Lambda Role의 Raw Bucket 접근 정책 확인 |
| SQS Send 실패 | Queue URL 오류, IAM 권한 부족 | Lambda Role의 SQS SendMessage 권한 확인 |
| SQS Backlog 증가 | Worker 처리 지연, Worker 장애, DB 지연 | Worker Pod 상태, RDS 상태, OpenSearch 상태 확인 |
| DLQ 메시지 발생 | 같은 메시지 반복 처리 실패 | DLQ 메시지 본문 확인 후 S3 Object 기준 재처리 |
| Batch Worker CrashLoop | Secret 누락, DB 연결 실패, 이미지 오류 | ExternalSecret, ConfigMap, Pod Logs 확인 |
| RDS 적재 실패 | DB 연결 정보 오류, 스키마 오류, Lock 또는 Connection 부족 | RDS Metric, Backend Schema, Batch Logs 확인 |
| OpenSearch 적재 실패 | Endpoint 오류, 권한 오류, Cluster 상태 이상 | OpenSearch Cluster Status 및 Worker Logs 확인 |
| Source 일부 SKIPPED | triggerType이 Scheduled Collector 대상이 아님 | Source Config의 triggerType 확인 |
| 전체 수집 과다 실행 | Scheduler 활성화 상태 오인 | Schedule State 확인 및 DISABLED 복구 |

---

## 🛡️ 26. 보안 기준

공공데이터 파이프라인 구축 시 다음 보안 기준을 적용하였다.

| 항목 | 적용 내용 |
|---|---|
| Raw Bucket Public Access | 전체 차단 |
| Raw Bucket Versioning | 활성화 |
| Raw Bucket Encryption | AES256 |
| Raw Bucket Destroy 방지 | prevent_destroy 적용 |
| Secret 원문 | Git 저장 금지 |
| Source Config | Secrets Manager 기반 관리 |
| API Key | Secrets Manager 기반 관리 |
| Batch Secret | External Secrets Operator로 Kubernetes Secret 동기화 |
| Pod 권한 | IRSA 기반 ServiceAccount별 Role 분리 |
| Lambda 권한 | Collector 전용 IAM Role 사용 |
| SQS 암호화 | SQS Managed SSE 활성화 |
| 환경 분리 | Dev와 Prod Secret, Queue, Bucket 분리 |
| 운영 접근 | IAM/MFA 및 제한된 운영 접근 경로 기준 |

---

## 🔄 27. 재처리 및 복구 기준

공공데이터 파이프라인은 재처리를 고려하여 설계하였다.

| 상황 | 재처리 기준 |
|---|---|
| 수집 성공, 정제 실패 | S3 raw Object와 SQS 메시지 기준으로 재처리 |
| 수집 실패 | S3 failed Object의 error와 event 확인 후 Source Config 수정 |
| 특정 Source 실패 | sourceName, sourceDetail 기준으로 해당 Source만 Smoke 재실행 |
| DLQ 적재 | DLQ 메시지 본문과 rawObjectKey 확인 후 원인 수정 |
| 외부 API 일시 장애 | Scheduler 재실행 또는 Lambda 수동 Smoke 실행 |
| Batch Worker 장애 | Pod 복구 후 SQS Visibility Timeout 이후 재처리 |
| OpenSearch 반영 실패 | RDS 기준으로 인덱스 재생성 또는 재색인 |

핵심은 원천 데이터를 S3에 먼저 보존한다는 점이다.

정제 단계가 실패하더라도 원천 데이터가 남아 있으므로 동일 데이터를 다시 읽어 재처리할 수 있다.

---

<div align="center">

[◀ ☸️ EKS 클러스터 구축](./EKS-클러스터-구축) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 📥 공공데이터 배치 파이프라인 구축 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 📊 Monitoring / Alert 구성 ▶

</div>