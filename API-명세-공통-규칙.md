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