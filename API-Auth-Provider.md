# GET /v1/auth/{provider}

OAuth 인증을 시작하는 엔드포인트이다.

---

## Path Parameter

| 이름 | 설명 |
|---|---|
| provider | OAuth Provider (`google` \| `kakao`) |

---

## 동작 방식

- Passport Strategy를 사용한다.
- 요청 시 서버는 지정된 OAuth Provider의 로그인 화면으로 Redirect 한다.
- 클라이언트는 이 API의 응답을 직접 처리하지 않는다.

---

## Redirect Flow

```text
GET /v1/auth/{provider}
 → OAuth Provider 로그인 페이지로 Redirect
 → 사용자 인증 완료
 → Provider가 서버 callback URL로 Redirect
