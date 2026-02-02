# POST /v1/auth/guest

## 목적

로그인 이전 활동을 위한 **Guest Session 발급**

---

## Request

```
POST /v1/auth/guest
```

- 인증: 필요 없음
- 파라미터: 없음

---

## Response

### 성공 (201 Created)

```json
{
	"success":true,
	"data": {
		"guest":true,
		"guestSessionId":"gs_abc123",
		"expiresAt":"2026-01-14T12:00:00Z"
	},
	"meta":{},
	"error":null
}

```

---

## 서버 동작

1. guestSession 엔티티 생성
2. 만료 시각 설정
3. guestSessionId 발급
4. 이후 모든 Guest API는 해당 ID 기준으로 처리

---

## 에러

- 대부분 400 (잘못된 요청)
- 500 (Internal Server Error)