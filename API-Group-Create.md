# POST /v1/groups

**Required Role**: 🟢 **Authenticated User**

새로운 그룹을 생성한다.

그룹 생성자는 자동으로 해당 그룹의 **관리자(ADMIN)** 권한을 부여받는다.

---

## Request

### Endpoint

```
POST /v1/groups

```

### 인증

- Access Token: ⭕️ 필요
    - `Authorization: Bearer <accessToken>`

---

### Request Body

```json
{
	"name":"..."
}
```

### 입력 규칙

- 길이: **2자 이상, 10자 이하**
- 허용 문자: **한글 / 영문 / 숫자 / 공백**
- 특수문자 ❌

> 그룹 이름 유효성 검증 실패 시 `GROUP_NAME_INVALID` 에러가 반환된다.

---

## Response

### 응답 필드 설명

|필드|타입|객체 / 객체 필드 타입|
|---|---|---|
|`groupId`|string||
|`name`|string||
|`cover`|nullable|그룹 커버 이미지|
||`assetId`|string|
||`width`|number|
||`height`|number|
||`mimeType`|string|
|`memberCount`|number|그룹 멤버 수|
|`recordCount`|number|그룹 내 기록 수|
|`createdAt`|string|그룹 생성 시각|
|`lastActivityAt`|string|마지막 활동 시각|
|`latestPost`|nullable|최근 게시글 요약|
||`postId`|string|
||`title`|string|
||`eventAt`|string|
||`placeName`|string|

---

### 성공 응답 예시 (201)

```json
{
	"groupId":"uuid",
	"name":"우리들의 기록",
	"cover":null,
	"memberCount":1,
	"recordCount":0,
	"createdAt":"2026-01-19T03:20:10Z",
	"lastActivityAt":"2026-01-19T03:20:10Z",
	"latestPost":null
}
```

---

## Error

아래 경우를 제외하면 대부분 `400`, `500 (Internal Server)` 에러를 반환한다.

|오류 상황|Status Code|Message|
|---|---|---|
|Access Token / userId 인가 오류|**401 UNAUTHORIZED**|`Access token is required.`|
|인증 실패|**401 UNAUTHORIZED**|`Unauthorized` (UserGuard 기본 메시지)|
|Request Body 오류|**400 BAD_REQUEST**|DTO 유효성 검사 오류|
|그룹 이름 유효성 오류|**400 BAD_REQUEST**|`GROUP_NAME_INVALID`<br/>`닉네임은 2자 이상 10자 이하이어야 합니다.`<br/>`닉네임은 한글, 영문, 숫자, 공백만 허용됩니다.`|
|유저 유효성 오류|**404 NOT_FOUND**||

> ⚠️ 에러 메시지는 클라이언트 표시용이며,
> 
> 내부적으로는 **그룹 이름(name)** 검증 오류이다.

---

## Notes

- 그룹 생성 직후:
    
    - 생성자는 해당 그룹의 **ADMIN 권한**을 가진 멤버로 자동 등록된다.
    - `memberCount`는 `1`로 시작한다.
    - `recordCount`는 `0`으로 초기화된다.
- 그룹 커버 이미지는 생성 시점에는 존재하지 않으며,
    
    별도의 커버 변경 API를 통해 설정한다.
    

---