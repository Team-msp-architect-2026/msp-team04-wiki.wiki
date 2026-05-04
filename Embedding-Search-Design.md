# 🔍 검색 & 임베딩 설계 (AI 검색 아키텍처)
 
> MoMent 의미 기반 검색 및 AI 추천 아키텍처 설계 문서  
> 버전: V0.1 / 작성일: 2026.04.30  
> 프로젝트 기간: 2026.04.19 – 2026.06.19
 
---
 
## 1. AI 검색 전체 흐름도
 
```
[사용자 앱]
    ↓ 자연어 검색어 입력 (semantic=true)
[Spring Boot Backend API]
    ↓ AI Service 호출
[Embedding Service]
    ↓ 검색어 임베딩 생성 (Claude/OpenAI Embedding API)
[pgvector / OpenSearch Vector Search]
    ↓ 코사인 유사도 기반 후보 프로그램 추출
[Reranker Service]
    ↓ Claude Sonnet API → 매칭률 및 추천 사유 생성
[Redis Cache]
    ↓ 결과 캐싱 (TTL 6시간)
[사용자 앱]
    ← 추천 결과 반환
```
 
### 처리 레이어 구성
 
| Layer | 처리 내용 | 기술 |
|---|---|---|
| Layer 1 | 규칙 기반 필터링 (나이·지역·예산 조건) | PostgreSQL DB 필터 (빠른 사전 필터) |
| Layer 2 | 벡터 유사도 검색 | pgvector 임베딩 기반 의미 유사 프로그램 검색 |
| Layer 3 | LLM 랭킹 및 설명 생성 | Claude Sonnet으로 매칭률 계산 + 추천 사유 생성 |
| Layer 4 | 결과 캐싱 | Redis에 유사 조건 캐싱 (TTL 6시간) |
 
---
 
## 2. Backend API ↔ AI Service 연동 구조
 
### 컴포넌트별 역할
 
| 컴포넌트 | 역할 | 기술 | 비고 |
|---|---|---|---|
| 추천 엔진 | 자녀 조건 기반 프로그램 랭킹 | pgvector + Claude API | 배치 임베딩 |
| 의미 검색 엔진 | 자연어 검색어 해석 및 결과 매핑 | 임베딩 유사도 검색 | 실시간 처리 |
| 리포트 생성기 | AI 육아 종합 분석 리포트 텍스트 생성 | Claude Sonnet API | 사용자당 1회/일 |
| 혜택 매칭기 | 공공데이터 기반 지원 혜택 자동 탐지 | 규칙 엔진 + LLM | 공공데이터 연동 |
| 후기 분석기 | 후기 텍스트에서 키워드 추출 | Claude API + 정규화 | 배치 처리 |
| 토픽 분석기 | 커뮤니티 인기 토픽 추출 | TF-IDF + LLM 정제 | 일 1회 배치 |
 
### 연동 방식
 
- Backend API와 AI Service Pod는 **클러스터 내부 HTTP 통신**으로 연동
- AI Service는 별도 NodeGroup(`ai-nodegroup`)에 배치
- NetworkPolicy로 외부 직접 접근 차단
---
 
## 3. Embedding Service 구성
 
### 책임 범위
 
- 신규 프로그램 등록 시 텍스트 임베딩 생성 (Claude/OpenAI Embedding API)
- pgvector 익스텐션을 통해 PostgreSQL(RDS)에 벡터 저장
- 배치 스케줄러: AWS EventBridge + Lambda 기반 일 1회 배치 임베딩 처리
### 임베딩 대상 텍스트
 
프로그램 텍스트(제목, 카테고리, 태그, 설명) 기반 임베딩 생성.
 
### 임베딩 생성 전략
 
- 신규 프로그램 누적 후 **일 1회 배치 처리** (비용 절감 60%+)
- `external_source + external_id` 복합 유니크 인덱스로 중복 적재 방지
- 실시간 임베딩 생성은 LLM API 비용 측면에서 지양
---
 
## 4. Vector Indexing 구조
 
| 항목 | 설정 |
|---|---|
| 벡터 저장소 | PostgreSQL + pgvector 익스텐션 |
| 임베딩 차원 | Claude/OpenAI 임베딩 모델 기준 설정 |
| 인덱스 방식 | **HNSW** 또는 **IVFFlat** (검색 속도 최적화) |
 
### HNSW vs IVFFlat 선택 기준
 
| 방식 | 특성 | 적합 상황 |
|---|---|---|
| HNSW | 검색 속도 빠름, 인덱스 구축 비용 높음 | 실시간 검색, 데이터 변경 빈도 낮음 |
| IVFFlat | 인덱스 구축 빠름, 대규모 데이터 적합 | 데이터 변경 빈번, 대용량 벡터 |
 
---
 
## 5. OpenSearch Vector Search 구성
 
- pgvector 기반 1차 벡터 유사도 검색 수행
- 검색 실패 시 키워드 기반 LIKE 검색으로 대체 (Fallback)
### 배포 구성
 
| 환경 | 구성 |
|---|---|
| PROD | Multi-AZ Node 구성 |
| DEV | Single Node 또는 Optional 구성 |
 
---
 
## 6. Spring Boot ↔ AI Service REST 호출 방식
 
### API 엔드포인트 (MVP 범위)
 
| 화면 | API | 연관 AI 기능 |
|---|---|---|
| 홈 (아이 정보 등록) | `/ai/recommendations`, `/ai/report` | AI-005 (TOP 3), AI-002 (리포트), AI-004 (혜택) |
| 맞춤 추천 결과 | `/ai/recommendations` | AI-001 (추천 결과), AI-005 (TOP 3) |
| 프로그램 상세 (상단) | `/ai/recommend-reason/{program_id}` | AI-006 (추천 사유) |
| 프로그램 상세 (하단) | `/ai/review-keywords/{program_id}` | AI-008 (후기 키워드) |
| 신청 정보 입력 | `/ai/optimal-date` | AI-007 (최적 시작일) |
| 신청 완료 | `/ai/next-recommendations` | AI-010 (다음 추천) |
| AI 육아 종합 리포트 | `/ai/report/{child_id}` | AI-002 (종합 리포트) |
| 검색 | `/search`, `/ai/search-suggestions` | AI-003 (자연어 검색), AI-011 (검색어 추천) |
| 검색 결과 | `/search?semantic=true` | AI-003 (의미 검색 결과) |
| 커뮤니티 | `/ai/community-topics` | AI-009 (인기 토픽) |
 
---
 
## 7. Timeout / Retry / Fallback 정책
 
| 상황 | Fallback 전략 |
|---|---|
| LLM API 타임아웃 (>10초) | 규칙 기반 점수만으로 추천 결과 반환 (LLM 사유 제외) |
| LLM API 오류 (5xx) | 최근 캐시된 결과 반환 또는 기본 필터 결과 반환 |
| JSON 파싱 실패 | 응답 재시도 1회 후 실패 시 기본값 반환 |
| 임베딩 검색 실패 | 키워드 기반 LIKE 검색으로 대체 |
| 공공 API 연동 실패 | 기존 DB 데이터로 서비스 지속, Slack 알림 발송 |
 
---
 
## 8. Reranker Service 구성
 
- 1차 벡터 유사도 검색 후보군을 LLM(Claude Sonnet)으로 재랭킹
- 매칭 점수(`total_score`) 및 추천 사유(`recommend_reason`) 동시 생성
- 타임아웃(>10초) 시 규칙 기반 점수만으로 결과 반환 (Fallback)
### Reranker 재정렬 Flow
 
```
① 1차: 규칙 기반 필터 (나이·지역·예산 조건) → 후보군 추출
② 2차: pgvector 임베딩 유사도 검색 → 후보군 정제
③ 3차: Claude API 호출 → 매칭률 및 추천 사유 생성
④ 결과 Redis 캐싱 후 클라이언트 반환
```
 
---
 
## 9. Compare / Summary Service 구성
 
- **AI-002 리포트**: 지원금·무료 프로그램·추천 건수 집계 후 Claude API로 요약 메시지 생성
- **SSE 스트리밍 응답**으로 첫 응답 지연 최소화
- 당일 생성 리포트 DB 캐시 우선 반환 (LLM 재호출 없음)
---
 
## 10. Redis AI 응답 캐싱 전략
 
| 전략 | 대상 기능 | 방법 | 예상 절감 |
|---|---|---|---|
| 결과 캐싱 | AI-001, AI-002 | Redis TTL 6시간 캐시 (동일 조건 재호출 방지) | 70~80% |
| 배치 임베딩 | 임베딩 생성 | 신규 프로그램 누적 후 일 1회 배치 처리 | 60%+ |
| 입력 토큰 최소화 | 전체 LLM 호출 | 핵심 필드만 컨텍스트 전달, 불필요 필드 제거 | 30~40% |
| 스트리밍 응답 | AI-002 리포트 | SSE 스트리밍으로 첫 응답 지연 최소화 | UX 개선 |
| 요청 배치화 | AI-008 후기 분석 | 프로그램별 후기 일 1회 배치 분석 | 50%+ |
 
---
 
## 11. AI 보안 및 접근 제어
 
- 모든 AI API: Bearer Token (JWT) 인증 적용
- 비로그인 사용자: 자연어 검색 (AI-003)만 허용
- 사용자별 AI 리포트·추천 데이터는 `child_id` 기반 접근 제어
---
 
## 12. AI 설계 원칙
 
- 모든 AI 처리는 **비동기**로 설계하여 사용자 응답성 최우선
- 모든 LLM 호출은 **JSON 응답만 반환**하도록 강제하여 파싱 실패 방지
- 시스템 프롬프트에 출력 포맷(JSON 스키마)을 명시하고 예시 제공
- 할루시네이션 방지: LLM이 참조할 수 있는 데이터만 컨텍스트로 전달
- 토큰 비용 절감: 핵심 필드만 전달, 불필요한 설명 필드 제외
- 한국어 출력 명시, 부모 친화적인 따뜻한 톤 유지

---

<div align="center">

[◀ 🚀 설치 가이드](./설치-가이드) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 🔍 검색 & 임베딩 설계 (AI 검색 아키텍처) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 👨‍👩‍👧 [페르소나 & 유저 스토리 ▶](./Persona-&-User-Story) 

</div>