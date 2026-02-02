# 🎼 API 명세 (API Spec)

ittda 서비스의 API 명세 문서입니다.  
본 문서는 **공통 규칙 → 도메인별 설계 → 개별 API 명세** 구조로 구성됩니다.

> ⚠️ WebSocket 관련 명세는 현재 포함되어 있지 않습니다.

---

## 📌 공통 규칙

- [API 개요 및 공통 규칙](API-명세-공통-규칙)
  - API Prefix / Versioning
  - 공통 응답 포맷
  - 공통 에러 포맷

---

## 🔐 인증 / 세션 (Auth)

<details>
<summary><strong>Auth 모듈 보기</strong></summary>

- [인증 / 세션 모델 설계](API-Auth-README)
  - 로그인 이전에도 서비스 이용이 가능해야 한다.
  - OAuth 로그인(Google / Kakao)을 지원한다.
  - 로그인 이전 활동 데이터는 로그인 이후 **명시적으로 이관(merge)** 된다.
  - 인증 모델은 **Guest Session + JWT(User)** 기반이다.

👉 자세한 내용은 auth 모듈 문서 참고.

### Auth APIs

- [POST /v1/auth/guest](API-Auth-Guest)
- [GET /v1/auth/google](API-Auth-Google)
- [GET /v1/auth/google/callback](API-Auth-Google-Callback)
- [POST /v1/auth/refresh](API-Auth-Refresh)

</details>

---

## 👤 사용자 (Users)

<details>
<summary><strong>User 모듈 보기</strong></summary>

- [User 도메인 개요](API-Users-README)

### User APIs
- GET /v1/me
- PATCH /v1/me/profile

</details>

---

## 👥 그룹 (Groups)

<details>
<summary><strong>Group 모듈 보기</strong></summary>

- [Group / RBAC 설계](API-Groups-README)

### Group APIs
- POST /v1/groups
- GET /v1/groups/:groupId
- GET /v1/groups/:groupId/records

</details>

---

## 📝 기록 (Records)

<details>
<summary><strong>Record 모듈 보기</strong></summary>

- [Record 도메인 개요](API-Records-README)

### Record APIs
- POST /v1/records
- GET /v1/me/records
- GET /v1/groups/:groupId/records

</details>

---

## 🖼️ 미디어 (Media)

<details>
<summary><strong>Media 모듈 보기</strong></summary>

- [Media / Object Storage 설계](API-Media-README)

### Media APIs
- POST /v1/media/presign
- POST /v1/media/complete

</details>

---

## 📊 통계 (Stats)

<details>
<summary><strong>Stats 모듈 보기</strong></summary>

- [Stats 도메인 개요](API-Stats-README)

### Stats APIs
- GET /v1/stats/me
- GET /v1/stats/groups/:groupId

</details>

---

## 📚 전체 API 목록

- 전체 API 목록 및 세부 필드는 노션 DB에서 관리합니다.
- 위키에는 **핵심 설계와 주요 API만 요약**합니다.

👉 [전체 명세 테이블 (Notion)](https://long-cowl-6f3.notion.site/2e018227616c807bba58ce59440d1fa1?v=2e018227616c80c187b4000c119ee5f3&source=copy_link)