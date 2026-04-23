# 🧾 API 명세서

> **Base URL** `https://api.moment.com/v1`
> **인증 방식** 카카오 OAuth 2.0 → 백엔드 JWT 발급
> **공통 헤더** `Authorization: Bearer {token}`

**공통 응답 형식**
```json
{
  "success": true,
  "data": {},
  "message": "ok"
}
```

---

## 🔑 1. 인증 (Auth)

### 카카오 로그인

| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/auth/kakao` |
| **인증 필요** | ❌ |
| **설명** | 카카오 OAuth 인가 코드로 JWT 발급 |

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

---

## 👤 2. 사용자 / 자녀 프로필 (User)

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
        "age": 8,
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
  "age": 8,
  "ageGroup": "ELEMENTARY_LOW",
  "concerns": ["CARE", "STUDY"]
}
```

> `ageGroup`: `INFANT` (0 ~ 5세) / `ELEMENTARY_LOW` (6 ~ 9세) / `ELEMENTARY_HIGH` (10 ~ 13세)
> `concerns`: `LANGUAGE` `SOCIAL` `CARE` `STUDY` `SELF_DIRECTED` `CAREER`

---

### 자녀 프로필 수정

| 항목 | 내용 |
|---|---|
| **Method** | `PUT` |
| **Endpoint** | `/users/children/{childId}` |
| **인증 필요** | ✅ |

**Request Body**
```json
{
  "age": 8,
  "ageGroup": "ELEMENTARY_LOW",
  "concerns": ["CARE", "STUDY"]
}
```

---

### 자녀 프로필 삭제

| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/users/children/{childId}` |
| **인증 필요** | ✅ |

---

## 🎯 3. 추천 엔진 (Recommendation)

### 맞춤 추천 조회

| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/recommendations` |
| **인증 필요** | ✅ |
| **설명** | 필터 조건 기반 추천 기관 리스트 반환 (가중치 점수 계산 포함) |

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `childId` | Long | ✅ | 자녀 ID |
| `district` | String | ✅ | 자치구 (예: `강남구`) |
| `budget` | String | ✅ | `FREE` `0_10` `10_20` `20_PLUS` `ANY` |
| `distance` | String | ✅ | `WALK` `CAR_10` `CAR_20` `ANY` |
| `online` | String | ✅ | `ONLINE` `OFFLINE` `ANY` |
| `category` | String | ❌ | `PUBLIC` `PRIVATE` `ONLINE` `SUBSIDY` |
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
        "institutionId": 101,
        "name": "강남구 방과후 프로그램",
        "category": "PUBLIC",
        "score": 87.5,
        "distance": 1.2,
        "cost": 0,
        "lat": 37.5172,
        "lng": 127.0473,
        "status": "OPEN",
        "pinColor": "BLUE"
      }
    ]
  }
}
```

> **점수 계산**: `거리×0.30 + 비용×0.25 + 공공우선×0.20 + 연령적합도×0.15 + 신청가능×0.10`
> **pinColor**: `BLUE`(공공) / `GREEN`(모집중) / `ORANGE`(민간) / `GRAY`(마감)

---

### 기관 상세 조회

| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/institutions/{institutionId}` |
| **인증 필요** | ✅ |

**Response**
```json
{
  "success": true,
  "data": {
    "institutionId": 101,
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

> `applyType`: `IN_APP`(앱 내 예약) / `LINK_OUT`(외부 링크)

---

## 🎟️ 4. 예약 · 결제 (Reservation)

### 예약 가능 여부 확인

| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/reservations/availability/{institutionId}` |
| **인증 필요** | ✅ |
| **설명** | Redis 분산 락 적용 전 재고 확인 |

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

### 예약 신청 (선착순)

| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/reservations` |
| **인증 필요** | ✅ |
| **설명** | Redis SETNX 분산 락 → 재고 확인 → DB 저장 |

**Request Body**
```json
{
  "institutionId": 101,
  "childId": 1,
  "paymentMethod": "KAKAO_PAY"
}
```

**Response (성공)**
```json
{
  "success": true,
  "data": {
    "reservationId": 999,
    "status": "PENDING_PAYMENT",
    "paymentUrl": "https://payment.kakao.com/..."
  }
}
```

**Response (마감)**
```json
{
  "success": false,
  "message": "마감되었습니다."
}
```

---

### 결제 완료 처리

| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/reservations/{reservationId}/payment` |
| **인증 필요** | ✅ |

**Request Body**
```json
{
  "paymentKey": "카카오페이_결제키",
  "amount": 50000
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "reservationId": 999,
    "status": "CONFIRMED"
  }
}
```

---

### 내 예약 목록 조회

| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/reservations/me` |
| **인증 필요** | ✅ |

**Response**
```json
{
  "success": true,
  "data": [
    {
      "reservationId": 999,
      "institutionName": "강남구 방과후 프로그램",
      "status": "CONFIRMED",
      "reservedAt": "2026-04-20T10:30:00"
    }
  ]
}
```

> `status`: `PENDING_PAYMENT` / `CONFIRMED` / `CANCELLED`

---

### 예약 취소

| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/reservations/{reservationId}` |
| **인증 필요** | ✅ |

---

## 💰 5. 정부 지원금 (Subsidy)

### 지원금 자격 매칭 조회

| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/subsidies/match` |
| **인증 필요** | ✅ |
| **설명** | 부모 프로필 기반 수급 자격 자동 매칭 |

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
      "subsidyId": 1,
      "name": "조부모 돌봄 수당",
      "description": "조부모가 손자녀를 돌볼 경우 월 최대 30만원 지원",
      "targetAge": "0~12세",
      "applyUrl": "https://umppa.seoul.go.kr/...",
      "source": "몽땅정보통"
    }
  ]
}
```

---

### 지원금 전체 목록 조회

| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/subsidies` |
| **인증 필요** | ✅ |

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `ageGroup` | String | ❌ | `INFANT` `ELEMENTARY_LOW` `ELEMENTARY_HIGH` |
| `category` | String | ❌ | `CARE` `EDUCATION` `ALLOWANCE` |

---

## 💬 6. 커뮤니티 (Community)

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
| `ageGroup` | String | ❌ | 연령대 필터 |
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
  "district": "강남구",
  "ageGroup": "ELEMENTARY_LOW",
  "institutionId": 101
}
```

---

### 게시글 상세 조회

| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/posts/{postId}` |
| **인증 필요** | ✅ |

**Response**
```json
{
  "success": true,
  "data": {
    "postId": 1,
    "title": "강남구 방과후 후기 공유해요",
    "content": "...",
    "author": "아름맘",
    "district": "강남구",
    "ageGroup": "ELEMENTARY_LOW",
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
| **인증 필요** | ✅ |

---

### 게시글 삭제

| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/posts/{postId}` |
| **인증 필요** | ✅ |

---

### 기관 후기 등록

| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/institutions/{institutionId}/reviews` |
| **인증 필요** | ✅ |
| **설명** | 별점 등록 → 추천 엔진 점수 자동 반영 |

**Request Body**
```json
{
  "score": 5,
  "content": "정말 좋은 프로그램이에요!"
}
```

---

### 기관 후기 목록 조회

| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/institutions/{institutionId}/reviews` |
| **인증 필요** | ✅ |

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

### 북마크 추가

| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/bookmarks/{institutionId}` |
| **인증 필요** | ✅ |

---

### 북마크 삭제

| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/bookmarks/{institutionId}` |
| **인증 필요** | ✅ |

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
      "institutionId": 101,
      "name": "강남구 방과후 프로그램",
      "category": "PUBLIC",
      "status": "OPEN"
    }
  ]
}
```

---

## 🔔 7. 알림 (Notification)

### 알림 목록 조회

| 항목 | 내용 |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `/notifications` |
| **인증 필요** | ✅ |

**Response**
```json
{
  "success": true,
  "data": [
    {
      "notificationId": 1,
      "type": "OPEN",
      "message": "강남구 방과후 프로그램 모집이 시작되었습니다.",
      "isRead": false,
      "createdAt": "2026-04-20T09:00:00"
    }
  ]
}
```

> `type`: `OPEN`(모집 오픈) / `DEADLINE`(마감 임박) / `CONFIRMED`(신청 확정)

---

### 알림 읽음 처리

| 항목 | 내용 |
|---|---|
| **Method** | `PATCH` |
| **Endpoint** | `/notifications/{notificationId}/read` |
| **인증 필요** | ✅ |

---

### 관심 기관 알림 등록

| 항목 | 내용 |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `/notifications/subscribe/{institutionId}` |
| **인증 필요** | ✅ |
| **설명** | 모집 오픈 시 푸시 알림 수신 등록 |

---

### 관심 기관 알림 해제

| 항목 | 내용 |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `/notifications/subscribe/{institutionId}` |
| **인증 필요** | ✅ |

---

## 📊 공통 에러 코드

| HTTP Status | 코드 | 설명 |
|---|---|---|
| `400` | `INVALID_PARAM` | 잘못된 요청 파라미터 |
| `401` | `UNAUTHORIZED` | 인증 토큰 없음 또는 만료 |
| `403` | `FORBIDDEN` | 권한 없음 |
| `404` | `NOT_FOUND` | 리소스 없음 |
| `409` | `ALREADY_RESERVED` | 이미 예약한 기관 |
| `410` | `SOLD_OUT` | 선착순 마감 |
| `500` | `INTERNAL_ERROR` | 서버 내부 오류 |

---

<div align="center">

[◀ ☁️인프라 설계](./) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🧾 API 명세서&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [📊 데이터 모델 및 ERD ▶](./)

</div>
