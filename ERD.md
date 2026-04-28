# 📊 데이터 모델 및 ERD

MoMent 서비스의 데이터 모델은  
사용자 자녀 맞춤 추천, 프로그램 신청/결제, 정부지원금 매칭, AI 리포트 생성, 커뮤니티, 검색 및 알림 기능을 안정적으로 지원하기 위해 설계되었습니다.

최신 ERD는 총 23개 테이블로 구성되며, 각 기능 도메인별로 독립성과 확장성을 고려하여 분리하였습니다.

---

## 🖼️ 전체 ERD 이미지

> ERDCloud 최신 내보내기 이미지 삽입

<img width="1033" height="1000" alt="Untitled" src="https://github.com/user-attachments/assets/2b23ed95-cc70-4210-9b9e-4fd709f75b3d" />

---

# 1. 인증 / 사용자 도메인

사용자 로그인 및 자녀 프로필 관리를 담당하는 핵심 도메인입니다.

### 포함 테이블
- `users`
- `refresh_tokens`
- `child_profile`
- `child_concern`

### 주요 역할
- 카카오 OAuth 기반 사용자 정보 저장
- JWT Refresh Token 관리
- 자녀 이름, 생년월일, 성별, 지역 정보 저장
- 자녀 고민 태그 다중 선택 저장

---

# 2. 추천 / 프로그램 도메인

사용자 필터 기반 맞춤 추천 및 프로그램 상세 조회를 담당합니다.

### 포함 테이블
- `recommendation_preference`
- `institution`
- `program`
- `program_tag`
- `review`
- `ai_recommendation`

### 주요 역할
- 추천 필터 조건 저장 (예산, 이동거리, 온라인 여부 등)
- 기관 기본 정보 및 위치 정보 저장
- 프로그램 상세 및 모집 상태 관리
- 프로그램 태그 기반 분류
- 후기 평점 저장
- AI 추천 결과 점수 및 추천 사유 저장

### AI 추천 점수 구성
- 거리 적합도 (`score_distance`)
- 예산 적합도 (`score_budget`)
- 연령 적합도 (`score_age`)
- 고민 키워드 적합도 (`score_keyword`)
- 수업 방식 적합도 (`score_class_type`)
- 모집중 여부 점수 (`score_recruiting`)
- 후기 만족도 점수 (`score_review`)

---

# 3. 신청 / 결제 도메인

프로그램 신청 및 결제 상태를 관리하는 도메인입니다.

### 포함 테이블
- `application`
- `payment`

### 주요 역할
- 프로그램 신청 정보 저장
- 신청 상태 관리
- 카카오페이/토스 결제 상태 관리
- 결제 완료 후 신청 확정 처리

### application.status 상태값
- `PENDING`
- `PAYMENT_READY`
- `CONFIRMED`
- `COMPLETED`
- `CANCELED`

### payment.status 상태값
- `READY`
- `PAID`
- `FAILED`
- `CANCELED`

---

# 4. 정부지원금 / AI 리포트 도메인

양육 부담 완화 정책과 AI 종합 분석 결과를 제공하는 핵심 도메인입니다.

### 포함 테이블
- `benefit_master`
- `benefit_match`
- `ai_report`

### 주요 역할
- 정부 및 지자체 지원금 메타데이터 저장
- 자녀 조건 기반 지원금 자동 매칭
- AI 육아 종합 분석 리포트 저장

### AI 리포트 제공 항목
- 지원금 매칭 개수
- 무료 공공 프로그램 개수
- 추천 프로그램 개수
- 예상 월 절감 금액
- AI 매칭 점수
- 종합 요약 메시지

---

# 5. 커뮤니티 도메인

부모 간 정보 공유 및 후기 소통 기능을 담당합니다.

### 포함 테이블
- `community_post`
- `community_comment`
- `post_like`
- `comment_like`

### 주요 역할
- 게시글 작성 및 태그 관리
- 댓글 작성
- 게시글 좋아요
- 댓글 좋아요

---

# 6. 검색 / 알림 / 마이페이지 도메인

사용자 편의 기능 및 재방문 유도 기능을 담당합니다.

### 포함 테이블
- `search_history`
- `ai_search_suggestion`
- `bookmark`
- `notification`

### 주요 역할
- 최근 검색어 저장
- AI 추천 검색어 저장
- 찜한 프로그램 저장
- 모집 마감 임박 / 결제 완료 / 새 추천 알림 저장

---

# 📑 주요 테이블 컬럼 설명

## users

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | BIGINT | 사용자 PK |
| kakao_id | VARCHAR | 카카오 고유 ID |
| parent_name | VARCHAR | 부모 이름 |
| email | VARCHAR | 이메일 |
| phone | VARCHAR | 연락처 |
| created_at | TIMESTAMP | 가입일 |

---

## child_profile

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | BIGINT | 자녀 PK |
| user_id | BIGINT | 사용자 FK |
| child_name | VARCHAR | 자녀 이름 |
| birth_date | DATE | 생년월일 |
| gender | VARCHAR | 성별 |
| region | VARCHAR | 거주 지역 |

---

## program

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | BIGINT | 프로그램 PK |
| institution_id | BIGINT | 기관 FK |
| title | VARCHAR | 프로그램명 |
| category | VARCHAR | 카테고리 |
| fee | INT | 수강료 |
| remain_capacity | INT | 잔여 정원 |
| recruit_status | VARCHAR | 모집 상태 |

---

## application

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | BIGINT | 신청 PK |
| child_id | BIGINT | 자녀 FK |
| program_id | BIGINT | 프로그램 FK |
| status | VARCHAR | 신청 상태 |
| applied_at | TIMESTAMP | 신청일 |

---

## payment

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | BIGINT | 결제 PK |
| application_id | BIGINT | 신청 FK |
| amount | INT | 결제 금액 |
| payment_method | VARCHAR | 결제 수단 |
| status | VARCHAR | 결제 상태 |

---

## ai_report

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | BIGINT | AI 리포트 PK |
| child_id | BIGINT | 자녀 FK |
| total_support_count | INT | 지원금 개수 |
| total_free_program_count | INT | 무료 프로그램 개수 |
| total_recommend_count | INT | 추천 프로그램 개수 |
| total_monthly_saving | INT | 월 절감 예상 금액 |
| ai_match_score | DECIMAL | AI 매칭 점수 |
| summary_message | TEXT | 종합 분석 메시지 |

---

# 🚀 주요 인덱스 설계

- `users.kakao_id` UNIQUE
- `child_profile.user_id` INDEX
- `program.institution_id` INDEX
- `application.program_id` INDEX
- `payment.application_id` UNIQUE
- `benefit_match.child_id` INDEX
- `ai_recommendation(child_id, preference_id)` COMPOSITE INDEX
- `community_comment.post_id` INDEX
- `notification.user_id` INDEX

---

# 🔄 상태 전이 다이어그램

## application.status

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PAYMENT_READY
    PAYMENT_READY --> CONFIRMED
    CONFIRMED --> COMPLETED
    PAYMENT_READY --> CANCELED