# 🧾 API 명세서
 
> **Base URL** `https://api.moment.com/v1`
> **인증 방식** 카카오 OAuth 2.0 → 백엔드 JWT 발급
> **공통 헤더** `Authorization: Bearer {accessToken}`
> **Content-Type** `application/json`
 
**공통 응답 형식**
 
```json
{
  "success": true,
  "data": {},
  "message": "ok"
}
```
 
**공통 에러 코드**
 
| HTTP Status | 코드 | 설명 |
|---|---|---|
| 400 | `INVALID_PARAM` | 잘못된 요청 파라미터 |
| 401 | `UNAUTHORIZED` | 인증 토큰 없음 또는 만료 |
| 403 | `FORBIDDEN` | 권한 없음 |
| 404 | `NOT_FOUND` | 리소스 없음 |
| 409 | `ALREADY_APPLIED` | 이미 신청한 기관 |
| 410 | `SOLD_OUT` | 선착순 마감 |
| 500 | `INTERNAL_ERROR` | 서버 내부 오류 |
 
---
 
## 🔑 1. 인증 (Auth)
 
### 카카오 로그인
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/auth/kakao` |
| **인증 필요** | ❌ |
| **설명** | 카카오 OAuth 인가 코드로 JWT accessToken / refreshToken 발급 |
 
**Request Body**
```json
{
  "code": "카카오_인가_코드"
}
```
 
**Response**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGci...",
    "refreshToken": "eyJhbGci...",
    "isNewUser": true
  }
}
```
 
---
 
### 토큰 재발급
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/auth/refresh` |
| **인증 필요** | ❌ |
| **설명** | refreshToken으로 accessToken 재발급 |
 
**Request Body**
```json
{
  "refreshToken": "eyJhbGci..."
}
```
 
**Response**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGci..."
  }
}
```
 
---
 
### 로그아웃
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/auth/logout` |
| **인증 필요** | ✅ |
| **설명** | Redis blacklist에 refreshToken 등록 후 DB refresh_token 삭제 |
 
**Response**
```json
{
  "success": true,
  "data": null,
  "message": "로그아웃 완료"
}
```
 
---
 
## 👤 2. 사용자 & 자녀 프로필 (User)
 
### 내 프로필 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/users/me` |
| **인증 필요** | ✅ |
 
**Response**
```json
{
  "success": true,
  "data": {
    "userId": 1,
    "nickname": "아름맘",
    "children": [
      {
        "childId": 1,
        "childName": "아름이",
        "birthDate": "2016-03-15",
        "ageGroup": "ELEMENTARY_LOW"
      }
    ]
  }
}
```
 
---
 
### 자녀 프로필 등록
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/users/children` |
| **인증 필요** | ✅ |
 
**Request Body**
```json
{
  "childName": "아름이",
  "birthDate": "2016-03-15",
  "concerns": ["LEARNING", "CAREER"]
}
```
 
**Enum — `ageGroup`** (서비스 자동 계산)
 
| 값 | 설명 |
|---|---|
| `PRESCHOOL` | 미취학 아동 |
| `ELEMENTARY_LOW` | 6 ~ 9세 |
| `ELEMENTARY_HIGH` | 10 ~ 13세 |
 
**Enum — `concerns`**
 
| 값 | 설명 |
|---|---|
| `LEARNING` | 학습 |
| `FRIENDSHIP` | 친구관계 / 사회성 |
| `PERSONALITY` | 성격 발달 / 인성 |
| `CAREER` | 진로 |
| `ETC` | 기타 |
 
---
 
### 자녀 프로필 수정
 
| 항목 | 내용 |
|---|---|
| **Method** | `PUT` |
| **Endpoint** | `/users/children/{childId}` |
| **인증 필요** | ✅ |
| **Path Param** | `childId` — 자녀 ID (Long) |
 
**Request Body**
```json
{
  "childName": "아름이",
  "birthDate": "2016-03-15",
  "concerns": ["LEARNING", "CAREER"]
}
```
 
---
 
### 자녀 프로필 삭제
 
| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/users/children/{childId}` |
| **인증 필요** | ✅ |
| **Path Param** | `childId` — 자녀 ID (Long) |
 
---
 
## 🧒 3. 자녀 (Children)
 
### 자녀 목록 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/children` |
| **인증 필요** | ✅ |
 
---
 
### 자녀 상세 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/children/{childId}` |
| **인증 필요** | ✅ |
| **Path Param** | `childId` — 자녀 ID (Long) |
 
---
 
## 🤖 4. 추천 엔진 (Recommendation)
 
### 맞춤 추천 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/recommendations` |
| **인증 필요** | ✅ |
| **설명** | 7단계 필터 기반 가중치 점수 계산 후 추천 프로그램 리스트 반환 |
 
**Query Parameters**
 
| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `childId` | Long | ✅ | 자녀 ID |
| `district` | String | ✅ | 자치구 (예: 강남구) |
| `budget` | String | ✅ | `FREE` \| `0_10` \| `10_20` \| `20_PLUS` \| `ANY` |
| `distance` | String | ✅ | `WALK` \| `CAR_10` \| `CAR_20` \| `ANY` |
| `online` | String | ✅ | `ONLINE_OK` \| `OFFLINE_ONLY` \| `ANY` |
| `category` | String | ❌ | `PUBLIC` \| `PRIVATE` \| `ONLINE` \| `SUBSIDY` |
| `lat` | Double | ❌ | 현재 위도 |
| `lng` | Double | ❌ | 현재 경도 |
 
**Response**
```json
{
  "success": true,
  "data": {
    "total": 42,
    "items": [
      {
        "programId": 101,
        "programTitle": "구립 방과후 미술교실",
        "institutionName": "강남구 청소년센터",
        "totalScore": 87.5,
        "rankNo": 1,
        "isTop3": true,
        "scores": {
          "distance": 22.5,
          "budget": 20,
          "age": 15,
          "keyword": 13,
          "classType": 8,
          "recruiting": 10,
          "review": 4
        },
        "recommendReason": "거리와 예산 조건이 잘 맞고 후기 만족도가 높아요."
      }
    ]
  }
}
```
 
**점수 가중치**
 
| 항목 | 가중치 |
|---|---|
| 거리 / 지역 적합도 | 30% |
| 예산 / 무료 여부 | 25% |
| 공공 우선 | 20% |
| 연령 적합도 | 15% |
| 신청 가능 여부 | 10% |
 
**Enum — `pinColor`**
 
| 값 | 의미 |
|---|---|
| `BLUE` | 공공 기관 |
| `GREEN` | 모집중 민간 |
| `ORANGE` | 민간 기관 |
| `GRAY` | 마감 |
 
---
 
## 🏫 5. 프로그램 (Programs)
 
### 프로그램 목록 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/programs` |
| **인증 필요** | ✅ |
 
---
 
### 프로그램 지도 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/programs/map` |
| **인증 필요** | ✅ |
 
---
 
### 프로그램 상세 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/programs/{programId}` |
| **인증 필요** | ✅ |
| **Path Param** | `programId` — 프로그램 ID (Long) |
 
**Response**
```json
{
  "success": true,
  "data": {
    "programId": 101,
    "name": "강남구 방과후 프로그램",
    "category": "PUBLIC",
    "address": "서울시 강남구 ...",
    "lat": 37.5172,
    "lng": 127.0473,
    "operatingHours": "09:00 ~ 18:00",
    "cost": 0,
    "photos": ["https://..."],
    "status": "OPEN",
    "capacity": 30,
    "remaining": 5,
    "reviewScore": 4.3,
    "reviewCount": 21,
    "applyType": "IN_APP"
  }
}
```
 
**Enum — `applyType`**
 
| 값 | 설명 |
|---|---|
| `IN_APP` | 앱 내 신청 처리 |
| `LINK_OUT` | 외부 링크로 이동 |
 
---
 
### 프로그램 후기 목록 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/programs/{programId}/reviews` |
| **인증 필요** | ✅ |
| **Path Param** | `programId` — 프로그램 ID (Long) |
 
**Response**
```json
{
  "success": true,
  "data": [
    {
      "reviewId": 1,
      "author": "아름맘",
      "score": 5,
      "content": "정말 좋은 프로그램이에요!",
      "createdAt": "2026-04-20T10:30:00"
    }
  ]
}
```
 
---
 
### 프로그램 후기 등록
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/programs/{programId}/reviews` |
| **인증 필요** | ✅ |
| **Path Param** | `programId` — 프로그램 ID (Long) |
| **설명** | 실수강자(CONFIRMED 신청)만 작성 가능. 별점은 추천 엔진 score_review에 자동 반영 |
 
**Request Body**
```json
{
  "score": 5,
  "content": "정말 좋은 프로그램이에요!"
}
```
 
---
 
## 📋 6. 신청 & 결제 (Application)
 
### 신청 가능 여부 확인
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/applications/availability/{programId}` |
| **인증 필요** | ✅ |
| **설명** | Redis 분산 락 적용 전 잔여석 실시간 확인 |
 
**Response**
```json
{
  "success": true,
  "data": {
    "available": true,
    "remaining": 5
  }
}
```
 
---
 
### 신청 생성 (선착순)
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/applications` |
| **인증 필요** | ✅ |
| **설명** | Redis SETNX 분산 락 → 잔여석 확인 → DB 저장. seat_locked_until 내 미결제 시 자동 해제 |
 
**Request Body**
```json
{
  "programId": 101,
  "childId": 1,
  "paymentMethod": "KAKAO_PAY"
}
```
 
**Response — 성공 (HTTP 201)**
```json
{
  "success": true,
  "data": {
    "applicationId": 999,
    "status": "PENDING",
    "paymentUrl": "https://payment.kakao.com/..."
  }
}
```
 
**Response — 선착순 마감 (HTTP 410)**
```json
{
  "success": false,
  "data": null,
  "message": "마감되었습니다."
}
```
 
---
 
### 신청 목록 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/applications` |
| **인증 필요** | ✅ |
 
**Response**
```json
{
  "success": true,
  "data": [
    {
      "applicationId": 999,
      "institutionName": "강남구 방과후 프로그램",
      "status": "CONFIRMED",
      "appliedAt": "2026-04-20T10:30:00"
    }
  ]
}
```
 
---
 
### 신청 상세 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/applications/{applicationId}` |
| **인증 필요** | ✅ |
| **Path Param** | `applicationId` — 신청 ID (Long) |
 
---
 
### 신청 취소
 
| 항목 | 내용 |
|---|---|
| **Method** | `PATCH` |
| **Endpoint** | `/applications/{applicationId}/cancel` |
| **인증 필요** | ✅ |
| **Path Param** | `applicationId` — 신청 ID (Long) |
| **설명** | CONFIRMED 상태 취소 시 remain_capacity 복구. PG사 환불 처리 병행 |
 
---
 
### 후기 작성 (신청 기반)
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/applications/{applicationId}/review` |
| **인증 필요** | ✅ |
| **Path Param** | `applicationId` — 신청 ID (Long) |
 
---
 
**Enum — `applicationStatus`**
 
| 값 | 설명 |
|---|---|
| `PENDING` | 신청 완료, 결제 대기 |
| `PAYMENT_READY` | 결제 준비 완료 |
| `CONFIRMED` | 결제 완료 및 신청 확정 |
| `CANCELED` | 신청 취소됨 |
| `COMPLETED` | 이용 완료 |
 
---
 
## 💳 7. 결제 (Payments)
 
### 카카오페이 결제 준비
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/payments/kakao/ready` |
| **인증 필요** | ✅ |
 
---
 
### 카카오페이 결제 승인
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/payments/kakao/approve` |
| **인증 필요** | ✅ |
 
---
 
### 토스페이 결제 확인
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/payments/toss/confirm` |
| **인증 필요** | ✅ |
 
---
 
### 결제 취소
 
| 항목 | 내용 |
|---|---|
| **Method** | `PATCH` |
| **Endpoint** | `/payments/{paymentId}/cancel` |
| **인증 필요** | ✅ |
| **Path Param** | `paymentId` — 결제 ID (Long) |
 
---
 
## 💰 8. 정부 지원금 (Benefits)
 
### 지원금 자격 매칭 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/benefits/match` |
| **인증 필요** | ✅ |
| **설명** | 자녀 프로필(연령·지역) 기반 수급 자격 자동 매칭. Spring Batch가 주기적으로 benefit_master 갱신 |
 
**Query Parameters**
 
| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `childId` | Long | ✅ | 자녀 ID |
 
**Response**
```json
{
  "success": true,
  "data": [
    {
      "benefitId": 1,
      "name": "조부모 돌봄 수당",
      "description": "조부모가 손자녀를 돌볼 경우 월 최대 30만원 지원",
      "targetAge": "0~12세",
      "applyUrl": "https://umppa.seoul.go.kr/...",
      "source": "몽땅정보통",
      "expectedMonthlySaving": 300000
    }
  ]
}
```
 
---
 
### 지원금 전체 목록 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/benefits` |
| **인증 필요** | ✅ |
 
**Query Parameters**
 
| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `ageGroup` | String | ❌ | `PRESCHOOL` \| `ELEMENTARY_LOW` \| `ELEMENTARY_HIGH` |
| `category` | String | ❌ | `CARE` \| `EDUCATION` \| `ALLOWANCE` |
| `page` | Int | ❌ | 페이지 번호 (기본값: 0) |
| `size` | Int | ❌ | 페이지 크기 (기본값: 20) |
 
---
 
## 🔍 9. 검색 (Search)
 
### 통합 검색
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/search?q=` |
| **인증 필요** | ✅ |
 
---
 
### 시맨틱 검색
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/search/semantic?q=` |
| **인증 필요** | ✅ |
 
---
 
### 검색 히스토리 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/search/histories` |
| **인증 필요** | ✅ |
 
---
 
### 검색 히스토리 삭제
 
| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/search/histories/{historyId}` |
| **인증 필요** | ✅ |
| **Path Param** | `historyId` — 히스토리 ID (Long) |
 
---
 
### 검색 자동완성
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/search/suggestions` |
| **인증 필요** | ✅ |
 
---
 
## 💬 10. 커뮤니티 (Community)
 
### 게시글 목록 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/posts` |
| **인증 필요** | ✅ |
 
**Query Parameters**
 
| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `district` | String | ❌ | 자치구 필터 |
| `ageGroup` | String | ❌ | `PRESCHOOL` \| `ELEMENTARY_LOW` \| `ELEMENTARY_HIGH` |
| `page` | Int | ❌ | 페이지 번호 (기본값: 0) |
| `size` | Int | ❌ | 페이지 크기 (기본값: 20) |
 
---
 
### 게시글 작성
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/posts` |
| **인증 필요** | ✅ |
 
**Request Body**
```json
{
  "title": "강남구 방과후 후기 공유해요",
  "content": "...",
  "category": "후기",
  "district": "강남구",
  "ageGroup": "ELEMENTARY_LOW",
  "programId": 101
}
```
 
**Enum — `category`**
 
| 값 | 설명 |
|---|---|
| `후기` | 시설·프로그램 후기 |
| `질문` | 육아 질문 |
| `정보` | 정보 공유 |
| `교육` | 교육 관련 |
| `돌봄` | 돌봄 관련 |
 
---
 
### 게시글 상세 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/posts/{postId}` |
| **인증 필요** | ✅ |
| **Path Param** | `postId` — 게시글 ID (Long) |
 
**Response**
```json
{
  "success": true,
  "data": {
    "postId": 1,
    "title": "강남구 방과후 후기 공유해요",
    "content": "...",
    "author": "아름맘",
    "category": "후기",
    "district": "강남구",
    "ageGroup": "ELEMENTARY_LOW",
    "likeCount": 12,
    "commentCount": 3,
    "createdAt": "2026-04-20T10:30:00"
  }
}
```
 
---
 
### 게시글 수정
 
| 항목 | 내용 |
|---|---|
| **Method** | `PUT` |
| **Endpoint** | `/posts/{postId}` |
| **인증 필요** | ✅ (작성자 본인) |
| **Path Param** | `postId` — 게시글 ID (Long) |
 
---
 
### 게시글 삭제
 
| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/posts/{postId}` |
| **인증 필요** | ✅ (작성자 본인) |
| **Path Param** | `postId` — 게시글 ID (Long) |
 
---
 
### 게시글 좋아요
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/community/posts/{postId}/likes` |
| **인증 필요** | ✅ |
| **Path Param** | `postId` — 게시글 ID (Long) |
 
---
 
### 댓글 목록 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/community/posts/{postId}/comments` |
| **인증 필요** | ✅ |
| **Path Param** | `postId` — 게시글 ID (Long) |
 
---
 
### 댓글 작성
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/community/posts/{postId}/comments` |
| **인증 필요** | ✅ |
| **Path Param** | `postId` — 게시글 ID (Long) |
 
---
 
### 댓글 삭제
 
| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/community/comments/{commentId}` |
| **인증 필요** | ✅ (작성자 본인) |
| **Path Param** | `commentId` — 댓글 ID (Long) |
 
---
 
### 댓글 좋아요
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/community/comments/{commentId}/likes` |
| **인증 필요** | ✅ |
| **Path Param** | `commentId` — 댓글 ID (Long) |
 
---
 
## 🔖 11. 북마크 (Bookmark)
 
### 북마크 추가
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/bookmarks/{programId}` |
| **인증 필요** | ✅ |
| **Path Param** | `programId` — 프로그램 ID (Long) |
| **설명** | (user_id, program_id) 복합 unique 인덱스로 중복 찜 방지 |
 
---
 
### 북마크 삭제
 
| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/bookmarks/{programId}` |
| **인증 필요** | ✅ |
| **Path Param** | `programId` — 프로그램 ID (Long) |
 
---
 
### 북마크 목록 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/bookmarks` |
| **인증 필요** | ✅ |
 
**Response**
```json
{
  "success": true,
  "data": [
    {
      "programId": 101,
      "name": "강남구 방과후 프로그램",
      "category": "PUBLIC",
      "status": "OPEN"
    }
  ]
}
```
 
---
 
## 🤖 12. AI 리포트 (AI Reports)
 
### AI 리포트 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/ai-reports/children/{childId}` |
| **인증 필요** | ✅ |
| **Path Param** | `childId` — 자녀 ID (Long) |
 
---
 
### AI 리포트 생성
 
| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/ai-reports/children/{childId}/generate` |
| **인증 필요** | ✅ |
| **Path Param** | `childId` — 자녀 ID (Long) |
 
---
 
## 🔔 13. 알림 (Notification)
 
### 알림 목록 조회
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/notifications` |
| **인증 필요** | ✅ |
| **설명** | SNS/SQS 비동기 이벤트로 생성된 알림 목록 반환 |
 
**Response**
```json
{
  "success": true,
  "data": [
    {
      "notificationId": 1,
      "type": "RECRUITING_OPEN",
      "message": "강남구 방과후 프로그램 모집이 시작되었습니다.",
      "isRead": false,
      "createdAt": "2026-04-20T09:00:00"
    }
  ]
}
```
 
**Enum — `type`**
 
| 값 | 설명 |
|---|---|
| `AI_RECOMMENDATION` | AI 맞춤 추천 도착 |
| `RECRUITING_OPEN` | 관심 기관 모집 오픈 |
| `DEADLINE_SOON` | 마감 임박 알림 |
| `APPLICATION_DONE` | 신청 완료 |
| `PAYMENT_DONE` | 결제 완료 |
| `BENEFIT_MATCHED` | 신규 지원금 매칭 |
| `COMMENT_ADDED` | 내 게시글에 댓글 등록 |
 
---
 
### 알림 읽음 처리
 
| 항목 | 내용 |
|---|---|
| **Method** | `PATCH` |
| **Endpoint** | `/notifications/{notificationId}/read` |
| **인증 필요** | ✅ |
| **Path Param** | `notificationId` — 알림 ID (Long) |
 
---
 
## 📁 14. 파일 (Files)
 
### Presigned URL 발급
 
| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/files/presigned-url` |
| **인증 필요** | ✅ |
 
---
 
## 📌 전체 엔드포인트 요약
 
| Method | Endpoint | 설명 |
|---|---|---|
| `POST` | `/auth/kakao` | 카카오 로그인 (JWT 발급) |
| `POST` | `/auth/refresh` | 토큰 재발급 |
| `POST` | `/auth/logout` | 로그아웃 |
| `GET` | `/users/me` | 내 프로필 조회 |
| `POST` | `/users/children` | 자녀 프로필 등록 |
| `PUT` | `/users/children/{childId}` | 자녀 프로필 수정 |
| `DELETE` | `/users/children/{childId}` | 자녀 프로필 삭제 |
| `GET` | `/children` | 자녀 목록 조회 |
| `GET` | `/children/{childId}` | 자녀 상세 조회 |
| `GET` | `/recommendations` | 맞춤 추천 조회 |
| `GET` | `/programs` | 프로그램 목록 조회 |
| `GET` | `/programs/map` | 프로그램 지도 조회 |
| `GET` | `/programs/{programId}` | 프로그램 상세 조회 |
| `GET` | `/programs/{programId}/reviews` | 프로그램 후기 목록 |
| `POST` | `/programs/{programId}/reviews` | 프로그램 후기 등록 |
| `GET` | `/applications/availability/{programId}` | 신청 가능 여부 확인 |
| `POST` | `/applications` | 신청 생성 (선착순) |
| `GET` | `/applications` | 신청 목록 조회 |
| `GET` | `/applications/{applicationId}` | 신청 상세 조회 |
| `PATCH` | `/applications/{applicationId}/cancel` | 신청 취소 |
| `POST` | `/applications/{applicationId}/review` | 신청 기반 후기 작성 |
| `POST` | `/payments/kakao/ready` | 카카오페이 결제 준비 |
| `POST` | `/payments/kakao/approve` | 카카오페이 결제 승인 |
| `POST` | `/payments/toss/confirm` | 토스페이 결제 확인 |
| `PATCH` | `/payments/{paymentId}/cancel` | 결제 취소 |
| `GET` | `/benefits/match` | 지원금 자격 매칭 |
| `GET` | `/benefits` | 지원금 전체 목록 |
| `GET` | `/search?q=` | 통합 검색 |
| `GET` | `/search/semantic?q=` | 시맨틱 검색 |
| `GET` | `/search/histories` | 검색 히스토리 조회 |
| `DELETE` | `/search/histories/{historyId}` | 검색 히스토리 삭제 |
| `GET` | `/search/suggestions` | 검색 자동완성 |
| `GET` | `/posts` | 게시글 목록 조회 |
| `POST` | `/posts` | 게시글 작성 |
| `GET` | `/posts/{postId}` | 게시글 상세 조회 |
| `PUT` | `/posts/{postId}` | 게시글 수정 |
| `DELETE` | `/posts/{postId}` | 게시글 삭제 |
| `POST` | `/community/posts/{postId}/likes` | 게시글 좋아요 |
| `GET` | `/community/posts/{postId}/comments` | 댓글 목록 조회 |
| `POST` | `/community/posts/{postId}/comments` | 댓글 작성 |
| `DELETE` | `/community/comments/{commentId}` | 댓글 삭제 |
| `POST` | `/community/comments/{commentId}/likes` | 댓글 좋아요 |
| `POST` | `/bookmarks/{programId}` | 북마크 추가 |
| `DELETE` | `/bookmarks/{programId}` | 북마크 삭제 |
| `GET` | `/bookmarks` | 북마크 목록 조회 |
| `GET` | `/ai-reports/children/{childId}` | AI 리포트 조회 |
| `POST` | `/ai-reports/children/{childId}/generate` | AI 리포트 생성 |
| `GET` | `/notifications` | 알림 목록 조회 |
| `PATCH` | `/notifications/{notificationId}/read` | 알림 읽음 처리 |
| `GET` | `/files/presigned-url` | Presigned URL 발급 |
 
---
 
*Confidential · MoMent · 2026*