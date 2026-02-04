
# POST /v1/auth/{provider}/callback

OAuth Provider 인증이 완료된 이후, 서버가 callback을 통해 사용자 로그인/가입을 처리하고 **Access Token 발급 + (선택) Guest 데이터 이관(Merge)** 를 수행한다.

- 지원 Provider: `{provider}` = `google` | `kakao`
- Refresh Token은 **httpOnly Cookie** 로 설정된다.

---

## Request

### Endpoint

```
POST /v1/auth/{provider}/callback

```

예시:

```
POST /v1/auth/google/callback

```

### Headers (선택)

게스트 세션을 보유한 상태에서 OAuth 로그인을 수행한 경우, 게스트 세션 식별자를 함께 전달한다.

```
X-Guest-Session-Id: gs_abc123

```

- 전달 방식은 아래 중 하나를 사용한다.
    - `X-Guest-Session-Id` 헤더
    - 또는 Cookie 기반 전달

---

## Response

### 성공 응답

```json
{
  "user":{
  "id":"u1",
  "nickname":"동글",
  "profileImageUrl":"...",
  "updatedAt":"..."
  },
  "accessToken":"eyJhbGciOiJIUzI1Ni..."
}

```

### 쿠키 설정

- Refresh Token은 응답 시 **httpOnly Cookie** 로 설정된다.

---

## 서버 동작 순서 (중요)

```
1. OAuth provider 인증 성공
2. providerId 기준으로 user 조회
   - 없으면 신규 user 생성
3. Access Token 발급 (15분)
4. Refresh Token 발급 → httpOnly Cookie 저장
5. guestSessionId 존재 시:
   - guestSession 소유 데이터 조회
   - userId로 소유권 이전 (transaction)
   - guestSession 만료 처리

```

---

## Error

- 대부분 `400`, `500` (Internal Server)

---

## Notes

- `guestSessionId`가 전달되지 않은 경우에는 **Guest 데이터 이관 단계는 수행되지 않는다.**
- `guestSessionId`가 전달된 경우, 서버는 해당 Guest 세션에 귀속된 데이터를 조회하여 **userId로 소유권을 이전**하고, Guest 세션을 만료 처리한다.