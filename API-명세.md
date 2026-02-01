## API 개요

본 문서는 ittda 서비스의 API 명세를 정리한다.

API는 REST 기반이며, 인증/권한은 JWT + RBAC 모델을 따른다.

> ⚠️ WebSocket 관련 명세는 현재 포함되어 있지 않다.
> 

---

## API Prefix / Versioning

- 모든 API는 `/v1/...` prefix를 사용한다.
- Breaking change 발생 시 v2로 분리한다.

---

## 공통 응답 포맷

### 성공 응답

```json
{
	"success":true,
	"data":{},
	"meta":{},
	"error":null
}

```

### 에러 응답

```json
{
	"success":false,
	"data":null,
	"error":{
	"code":"GROUP_FORBIDDEN",
	"message":"권한이 없습니다.",
	"details":{}
	}
}

```

---

## 인증 개요

- 로그인 이전에도 서비스 이용이 가능해야 한다.
- OAuth 로그인(Google / Kakao)을 지원한다.
- 로그인 이전 활동 데이터는 로그인 이후 **명시적으로 이관(merge)** 된다.
- 인증 모델은 **Guest Session + JWT(User)** 기반이다.

👉 자세한 내용은 auth 모듈 문서 참고.

---

## 전체 API 명세 테이블

- 전체 API 목록은 노션 DB로 관리한다.
- 위키에는 **핵심 설계와 주요 API만 요약**한다.

👉 [명세 테이블 (Notion)](https://long-cowl-6f3.notion.site/2e018227616c807bba58ce59440d1fa1?v=2e018227616c80c187b4000c119ee5f3&source=copy_link)