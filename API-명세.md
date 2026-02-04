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
- [GET /v1/auth/{provider}](API-Auth-Provider)
- [GET /v1/auth/{provider}/callback](API-Auth-Provider-Callback)
- [POST /v1/auth/refresh](API-Auth-Refresh)
- [POST /v1/auth/logout](API-Logout)

</details>

---

## 👤 사용자 (Users)

<details>
<summary><strong>User 모듈 보기</strong></summary>

- [User 도메인 개요](API-Users-README)

### User APIs
- [GET /v1/me](API-User-Me)  
- [PATCH /v1/me](API-User-Me-Update)  
- [DELETE /v1/me](API-User-Me-Delete)  

</details>

---

## 👥 그룹 (Groups)
Group 도메인은 사용자가 그룹을 생성하고,
그룹 단위로 기록을 공유하며,
멤버 권한(RBAC)을 기반으로 협업할 수 있도록 한다.

<details>
<summary><strong>Group 모듈 보기</strong></summary>

### 📘 Group 모듈 보기
- [Group / RBAC 설계](API-Groups-README)

---

### 🚀 핵심 API

- [POST /v1/groups](API-Group-Create)
- [GET /v1/groups/:groupId](API-Group-Get)
- [GET /v1/groups/:groupId/records](API-Group-Records)

---

### 📂 세부 API 분류

- **그룹 기본 관리**
  - [GET /v1/groups](API-Group-List)
  - [PATCH /v1/groups/:groupId](API-Group-Update)
  - [DELETE /v1/groups/:groupId](API-Group-Delete)

- **그룹 커버 관리**
  - [GET /v1/groups/:groupId/cover-candidates](API-Group-Cover-Candidates)
  - [PATCH /v1/groups/:groupId/cover](API-Group-Cover-Update)

- **그룹 멤버 관리**
  - [GET /v1/groups/:groupId/settings](API-Group-Settings)
  - [DELETE /v1/groups/:groupId/members/:memberId](API-Group-Member-Kick)
  - [PATCH /v1/groups/:groupId/members/:userId/role](API-Group-Member-Role-Update)

- **그룹 내 내 설정**
  - [GET /v1/groups/:groupId/members/me](API-Group-Me-Get)
  - [PATCH /v1/groups/:groupId/members/me](API-Group-Me-Update)
  - [GET /v1/groups/:groupId/members/me/role](API-Group-Me-Role)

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

### 전체 명세 테이블 

---
title: ITTDA API v1.0
language_tabs:
  - shell: Shell
  - http: HTTP
  - javascript: JavaScript
  - ruby: Ruby
  - python: Python
  - php: PHP
  - java: Java
  - go: Go
toc_footers: []
includes: []
search: true
highlight_theme: darkula
headingLevel: 2

---

<!-- Generator: Widdershins v4.0.1 -->

<h1 id="ittda-api">ITTDA API v1.0</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

ITTDA backend API docs

Base URLs:

# Authentication

- HTTP Authentication, scheme: bearer 

<h1 id="ittda-api-app">App</h1>

## AppController_getHello

<a id="opIdAppController_getHello"></a>

> Code samples

```shell
# You can also use wget
curl -X GET / \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET / HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /`

<h3 id="appcontroller_gethello-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## AppController_ignoreDefaultRequests

<a id="opIdAppController_ignoreDefaultRequests"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /.well-known/appspecific/com.chrome.devtools.json \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /.well-known/appspecific/com.chrome.devtools.json HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/.well-known/appspecific/com.chrome.devtools.json',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/.well-known/appspecific/com.chrome.devtools.json',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/.well-known/appspecific/com.chrome.devtools.json', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/.well-known/appspecific/com.chrome.devtools.json', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/.well-known/appspecific/com.chrome.devtools.json");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/.well-known/appspecific/com.chrome.devtools.json", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /.well-known/appspecific/com.chrome.devtools.json`

<h3 id="appcontroller_ignoredefaultrequests-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-posts">posts</h1>

## PostController_getOne_v1

<a id="opIdPostController_getOne_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/posts/{id} \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/posts/{id} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/posts/{id}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/posts/{id}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/posts/{id}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/posts/{id}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/posts/{id}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/posts/{id}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/posts/{id}`

*게시글 상세 조회*

특정 ID의 게시글 상세 정보를 조회합니다. 조회 권한이 필요합니다.

<h3 id="postcontroller_getone_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|게시글 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "scope": "PERSONAL",
    "ownerUserId": "283eeac5-beea-465a-80a5-763009480d0f",
    "groupId": {},
    "title": "string",
    "createdAt": "2019-08-24T14:15:22Z",
    "updatedAt": "2019-08-24T14:15:22Z",
    "blocks": [
      {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "type": "DATE",
        "value": {},
        "layout": {
          "row": 0,
          "col": 0,
          "span": 0
        }
      }
    ],
    "contributors": [
      {
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "role": "AUTHOR",
        "nickname": "string",
        "groupNickname": {},
        "profileImageId": {},
        "groupProfileImageId": {}
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="postcontroller_getone_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="postcontroller_getone_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[PostDetailDto](#schemapostdetaildto)|true|none|none|
|»» id|string(uuid)|true|none|none|
|»» scope|string|true|none|none|
|»» ownerUserId|string(uuid)|true|none|none|
|»» groupId|object(uuid)|false|none|none|
|»» title|string|true|none|none|
|»» createdAt|string(date-time)|true|none|none|
|»» updatedAt|string(date-time)|true|none|none|
|»» blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|
|»»» id|string(uuid)|false|none|none|
|»»» type|string|true|none|none|
|»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»» lat|number|true|none|none|
|»»»»» lng|number|true|none|none|
|»»»»» address|string|true|none|none|
|»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»» title|string|true|none|none|
|»»»»» type|string|true|none|none|
|»»»»» externalId|string|true|none|none|
|»»»»» year|string|false|none|none|
|»»»»» imageUrl|string|false|none|none|
|»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»» row|number|true|none|none|
|»»»» col|number|true|none|none|
|»»»» span|number|true|none|none|
|»» contributors|[[PostContributorDto](#schemapostcontributordto)]|true|none|none|
|»»» userId|string(uuid)|true|none|none|
|»»» role|string|true|none|none|
|»»» nickname|string|false|none|none|
|»»» groupNickname|object|false|none|none|
|»»» profileImageId|object(uuid)|false|none|none|
|»»» groupProfileImageId|object(uuid)|false|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|
|role|AUTHOR|
|role|EDITOR|
|role|VIEWER|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PostController_deleteOne_v1

<a id="opIdPostController_deleteOne_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /v1/posts/{id} \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /v1/posts/{id} HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/posts/{id}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/v1/posts/{id}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/v1/posts/{id}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/v1/posts/{id}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/posts/{id}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/v1/posts/{id}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /v1/posts/{id}`

*게시글 삭제*

특정 ID의 게시글을 삭제합니다. 작성자만 삭제 가능합니다.

<h3 id="postcontroller_deleteone_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|게시글 ID|

<h3 id="postcontroller_deleteone_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|none|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PostController_getEditSnapshot_v1

<a id="opIdPostController_getEditSnapshot_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/posts/{postId}/edit \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/posts/{postId}/edit HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/posts/{postId}/edit',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/posts/{postId}/edit',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/posts/{postId}/edit', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/posts/{postId}/edit', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/posts/{postId}/edit");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/posts/{postId}/edit", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/posts/{postId}/edit`

*게시글 수정 스냅샷 조회*

게시글 수정을 위한 스냅샷을 조회합니다. 그룹 글은 ADMIN/EDITOR 권한만 수정 가능합니다.

<h3 id="postcontroller_geteditsnapshot_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|postId|path|string|true|게시글 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "title": "string",
    "thumbnailMediaId": "f5483741-a716-4c51-87f4-b383a79237c8",
    "blocks": [
      {
        "type": "DATE",
        "value": {
          "date": "2025-01-14"
        },
        "layout": {
          "row": 1,
          "col": 1,
          "span": 1
        }
      },
      {
        "type": "TIME",
        "value": {
          "time": "13:30"
        },
        "layout": {
          "row": 1,
          "col": 2,
          "span": 1
        }
      },
      {
        "type": "TEXT",
        "value": {
          "text": "본문"
        },
        "layout": {
          "row": 2,
          "col": 1,
          "span": 2
        }
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="postcontroller_geteditsnapshot_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="postcontroller_geteditsnapshot_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[EditPostDto](#schemaeditpostdto)|true|none|none|
|»» title|string|true|none|none|
|»» thumbnailMediaId|string(uuid)|false|none|none|
|»» blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|
|»»» id|string(uuid)|false|none|none|
|»»» type|string|true|none|none|
|»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»» lat|number|true|none|none|
|»»»»» lng|number|true|none|none|
|»»»»» address|string|true|none|none|
|»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»» title|string|true|none|none|
|»»»»» type|string|true|none|none|
|»»»»» externalId|string|true|none|none|
|»»»»» year|string|false|none|none|
|»»»»» imageUrl|string|false|none|none|
|»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»» row|number|true|none|none|
|»»»» col|number|true|none|none|
|»»»» span|number|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PostController_create_v1

<a id="opIdPostController_create_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/posts \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/posts HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "scope": "PERSONAL",
  "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",
  "title": "string",
  "thumbnailMediaId": "f5483741-a716-4c51-87f4-b383a79237c8",
  "blocks": [
    {
      "type": "DATE",
      "value": {
        "date": "2025-01-14"
      },
      "layout": {
        "row": 1,
        "col": 1,
        "span": 1
      }
    },
    {
      "type": "TIME",
      "value": {
        "time": "13:30"
      },
      "layout": {
        "row": 1,
        "col": 2,
        "span": 1
      }
    },
    {
      "type": "TEXT",
      "value": {
        "text": "본문"
      },
      "layout": {
        "row": 2,
        "col": 1,
        "span": 2
      }
    }
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/posts',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/posts',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/posts', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/posts', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/posts");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/posts", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/posts`

*게시글 생성*

새로운 게시글을 작성합니다. 블록 단위로 본문을 구성합니다.

> Body parameter

```json
{
  "scope": "PERSONAL",
  "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",
  "title": "string",
  "thumbnailMediaId": "f5483741-a716-4c51-87f4-b383a79237c8",
  "blocks": [
    {
      "type": "DATE",
      "value": {
        "date": "2025-01-14"
      },
      "layout": {
        "row": 1,
        "col": 1,
        "span": 1
      }
    },
    {
      "type": "TIME",
      "value": {
        "time": "13:30"
      },
      "layout": {
        "row": 1,
        "col": 2,
        "span": 1
      }
    },
    {
      "type": "TEXT",
      "value": {
        "text": "본문"
      },
      "layout": {
        "row": 2,
        "col": 1,
        "span": 2
      }
    }
  ]
}
```

<h3 id="postcontroller_create_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CreatePostDto](#schemacreatepostdto)|true|MOOD 블록의 value.mood는 [행복, 좋음, 만족, 재미, 보통, 피곤, 놀람, 화남, 슬픔, 아픔, 짜증] 중 하나여야 합니다.<br/>LOCATION 블록은 lat/lng/address가 필요하며 placeName은 선택입니다.<br/>RATING 블록의 value.rating은 소수점 한 자리까지 허용됩니다.<br/>MEDIA 블록의 value에는 title, type, externalId가 필수이며 year/imageUrl/originalTitle은 선택입니다.|

> Example responses

> 201 Response

```json
{
  "success": true,
  "data": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "scope": "PERSONAL",
    "ownerUserId": "283eeac5-beea-465a-80a5-763009480d0f",
    "groupId": {},
    "title": "string",
    "createdAt": "2019-08-24T14:15:22Z",
    "updatedAt": "2019-08-24T14:15:22Z",
    "blocks": [
      {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "type": "DATE",
        "value": {},
        "layout": {
          "row": 0,
          "col": 0,
          "span": 0
        }
      }
    ],
    "contributors": [
      {
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "role": "AUTHOR",
        "nickname": "string",
        "groupNickname": {},
        "profileImageId": {},
        "groupProfileImageId": {}
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="postcontroller_create_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|Inline|

<h3 id="postcontroller_create_v1-responseschema">Response Schema</h3>

Status Code **201**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[PostDetailDto](#schemapostdetaildto)|true|none|none|
|»» id|string(uuid)|true|none|none|
|»» scope|string|true|none|none|
|»» ownerUserId|string(uuid)|true|none|none|
|»» groupId|object(uuid)|false|none|none|
|»» title|string|true|none|none|
|»» createdAt|string(date-time)|true|none|none|
|»» updatedAt|string(date-time)|true|none|none|
|»» blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|
|»»» id|string(uuid)|false|none|none|
|»»» type|string|true|none|none|
|»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»» lat|number|true|none|none|
|»»»»» lng|number|true|none|none|
|»»»»» address|string|true|none|none|
|»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»» title|string|true|none|none|
|»»»»» type|string|true|none|none|
|»»»»» externalId|string|true|none|none|
|»»»»» year|string|false|none|none|
|»»»»» imageUrl|string|false|none|none|
|»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»» row|number|true|none|none|
|»»»» col|number|true|none|none|
|»»»» span|number|true|none|none|
|»» contributors|[[PostContributorDto](#schemapostcontributordto)]|true|none|none|
|»»» userId|string(uuid)|true|none|none|
|»»» role|string|true|none|none|
|»»» nickname|string|false|none|none|
|»»» groupNickname|object|false|none|none|
|»»» profileImageId|object(uuid)|false|none|none|
|»»» groupProfileImageId|object(uuid)|false|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|
|role|AUTHOR|
|role|EDITOR|
|role|VIEWER|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PostController_updatePost_v1

<a id="opIdPostController_updatePost_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/posts/{postId} \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/posts/{postId} HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "title": "string",
  "thumbnailMediaId": "f5483741-a716-4c51-87f4-b383a79237c8",
  "blocks": [
    {
      "type": "DATE",
      "value": {
        "date": "2025-01-14"
      },
      "layout": {
        "row": 1,
        "col": 1,
        "span": 1
      }
    },
    {
      "type": "TIME",
      "value": {
        "time": "13:30"
      },
      "layout": {
        "row": 1,
        "col": 2,
        "span": 1
      }
    },
    {
      "type": "TEXT",
      "value": {
        "text": "본문"
      },
      "layout": {
        "row": 2,
        "col": 1,
        "span": 2
      }
    }
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/posts/{postId}',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/posts/{postId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/posts/{postId}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/posts/{postId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/posts/{postId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/posts/{postId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/posts/{postId}`

*게시글 수정*

기존 게시글을 수정합니다. 블록 전체를 교체합니다. 그룹 글은 ADMIN/EDITOR 권한만 수정 가능합니다.

> Body parameter

```json
{
  "title": "string",
  "thumbnailMediaId": "f5483741-a716-4c51-87f4-b383a79237c8",
  "blocks": [
    {
      "type": "DATE",
      "value": {
        "date": "2025-01-14"
      },
      "layout": {
        "row": 1,
        "col": 1,
        "span": 1
      }
    },
    {
      "type": "TIME",
      "value": {
        "time": "13:30"
      },
      "layout": {
        "row": 1,
        "col": 2,
        "span": 1
      }
    },
    {
      "type": "TEXT",
      "value": {
        "text": "본문"
      },
      "layout": {
        "row": 2,
        "col": 1,
        "span": 2
      }
    }
  ]
}
```

<h3 id="postcontroller_updatepost_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|postId|path|string|true|게시글 ID|
|body|body|[EditPostDto](#schemaeditpostdto)|true|게시글 편집 스냅샷 전체를 전달합니다.|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "scope": "PERSONAL",
    "ownerUserId": "283eeac5-beea-465a-80a5-763009480d0f",
    "groupId": {},
    "title": "string",
    "createdAt": "2019-08-24T14:15:22Z",
    "updatedAt": "2019-08-24T14:15:22Z",
    "blocks": [
      {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "type": "DATE",
        "value": {},
        "layout": {
          "row": 0,
          "col": 0,
          "span": 0
        }
      }
    ],
    "contributors": [
      {
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "role": "AUTHOR",
        "nickname": "string",
        "groupNickname": {},
        "profileImageId": {},
        "groupProfileImageId": {}
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="postcontroller_updatepost_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="postcontroller_updatepost_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[PostDetailDto](#schemapostdetaildto)|true|none|none|
|»» id|string(uuid)|true|none|none|
|»» scope|string|true|none|none|
|»» ownerUserId|string(uuid)|true|none|none|
|»» groupId|object(uuid)|false|none|none|
|»» title|string|true|none|none|
|»» createdAt|string(date-time)|true|none|none|
|»» updatedAt|string(date-time)|true|none|none|
|»» blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|
|»»» id|string(uuid)|false|none|none|
|»»» type|string|true|none|none|
|»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»» lat|number|true|none|none|
|»»»»» lng|number|true|none|none|
|»»»»» address|string|true|none|none|
|»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»» title|string|true|none|none|
|»»»»» type|string|true|none|none|
|»»»»» externalId|string|true|none|none|
|»»»»» year|string|false|none|none|
|»»»»» imageUrl|string|false|none|none|
|»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»» row|number|true|none|none|
|»»»» col|number|true|none|none|
|»»»» span|number|true|none|none|
|»» contributors|[[PostContributorDto](#schemapostcontributordto)]|true|none|none|
|»»» userId|string(uuid)|true|none|none|
|»»» role|string|true|none|none|
|»»» nickname|string|false|none|none|
|»»» groupNickname|object|false|none|none|
|»»» profileImageId|object(uuid)|false|none|none|
|»»» groupProfileImageId|object(uuid)|false|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|
|role|AUTHOR|
|role|EDITOR|
|role|VIEWER|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-drafts">drafts</h1>

## PostDraftController_enterGroupDraft_v1

<a id="opIdPostDraftController_enterGroupDraft_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/posts/new \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/posts/new HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/posts/new',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/posts/new',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/posts/new', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/posts/new', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/posts/new");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/posts/new", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/posts/new`

<h3 id="postdraftcontroller_entergroupdraft_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|none|

<h3 id="postdraftcontroller_entergroupdraft_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Redirects to the active draft edit URL. 그룹 ADMIN/EDITOR만 접근 가능합니다.|None|

### Response Headers

|Status|Header|Type|Format|Description|
|---|---|---|---|---|
|200|Location|string||Draft edit URL.|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PostDraftController_enterGroupEditDraft_v1

<a id="opIdPostDraftController_enterGroupEditDraft_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/groups/{groupId}/posts/{postId}/edit \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/groups/{groupId}/posts/{postId}/edit HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/posts/{postId}/edit',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/groups/{groupId}/posts/{postId}/edit',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/groups/{groupId}/posts/{postId}/edit', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/groups/{groupId}/posts/{postId}/edit', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/posts/{postId}/edit");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/groups/{groupId}/posts/{postId}/edit", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/groups/{groupId}/posts/{postId}/edit`

*그룹 게시글 공동 수정 드래프트 생성/재사용*

그룹 게시글 수정용 드래프트를 생성하거나 기존 드래프트를 반환합니다. 그룹 ADMIN/EDITOR만 접근 가능합니다.

<h3 id="postdraftcontroller_entergroupeditdraft_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|postId|path|string|true|게시글 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "url": "/groups/{groupId}/posts/{draftId}/edit"
  },
  "meta": {},
  "error": null
}
```

<h3 id="postdraftcontroller_entergroupeditdraft_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Returns edit draft entry URL.|Inline|

<h3 id="postdraftcontroller_entergroupeditdraft_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[DraftEntryResponseDto](#schemadraftentryresponsedto)|true|none|none|
|»» url|string|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PostDraftController_getGroupDraft_v1

<a id="opIdPostDraftController_getGroupDraft_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/drafts/{draftId} \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/drafts/{draftId} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/drafts/{draftId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/drafts/{draftId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/drafts/{draftId}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/drafts/{draftId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/drafts/{draftId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/drafts/{draftId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/drafts/{draftId}`

*그룹 드래프트 스냅샷 조회*

특정 드래프트의 최신 스냅샷과 버전을 조회합니다. 그룹 ADMIN/EDITOR만 접근 가능합니다.

<h3 id="postdraftcontroller_getgroupdraft_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|draftId|path|string|true|드래프트 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "snapshot": {
      "scope": "PERSONAL",
      "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",
      "title": "string",
      "thumbnailMediaId": "f5483741-a716-4c51-87f4-b383a79237c8",
      "blocks": [
        {
          "type": "DATE",
          "value": {
            "date": "2025-01-14"
          },
          "layout": {
            "row": 1,
            "col": 1,
            "span": 1
          }
        },
        {
          "type": "TIME",
          "value": {
            "time": "13:30"
          },
          "layout": {
            "row": 1,
            "col": 2,
            "span": 1
          }
        },
        {
          "type": "TEXT",
          "value": {
            "text": "본문"
          },
          "layout": {
            "row": 2,
            "col": 1,
            "span": 2
          }
        }
      ]
    },
    "version": 0,
    "ownerActorId": "7489ec5e-dd90-4fe5-bb3a-4656813837ab"
  },
  "meta": {},
  "error": null
}
```

<h3 id="postdraftcontroller_getgroupdraft_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Returns draft snapshot with version metadata.|Inline|

<h3 id="postdraftcontroller_getgroupdraft_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[DraftSnapshotResponseDto](#schemadraftsnapshotresponsedto)|true|none|none|
|»» snapshot|[CreatePostDto](#schemacreatepostdto)|true|none|none|
|»»» scope|string|true|none|none|
|»»» groupId|string(uuid)|false|none|none|
|»»» title|string|true|none|none|
|»»» thumbnailMediaId|string(uuid)|false|none|none|
|»»» blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|
|»»»» id|string(uuid)|false|none|none|
|»»»» type|string|true|none|none|
|»»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»»» lat|number|true|none|none|
|»»»»»» lng|number|true|none|none|
|»»»»»» address|string|true|none|none|
|»»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»»» title|string|true|none|none|
|»»»»»» type|string|true|none|none|
|»»»»»» externalId|string|true|none|none|
|»»»»»» year|string|false|none|none|
|»»»»»» imageUrl|string|false|none|none|
|»»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»»» row|number|true|none|none|
|»»»»» col|number|true|none|none|
|»»»»» span|number|true|none|none|
|»» version|number|true|none|none|
|»» ownerActorId|string(uuid)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PostDraftController_publishGroupDraft_v1

<a id="opIdPostDraftController_publishGroupDraft_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/groups/{groupId}/posts/publish \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/groups/{groupId}/posts/publish HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "draftId": "dfb8a430-52c9-4ba8-8878-6bd070da9488",
  "draftVersion": 0
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/posts/publish',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/groups/{groupId}/posts/publish',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/groups/{groupId}/posts/publish', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/groups/{groupId}/posts/publish', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/posts/publish");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/groups/{groupId}/posts/publish", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/groups/{groupId}/posts/publish`

*드래프트 발행*

완성된 드래프트를 실제 게시글로 변환하여 발행합니다.

> Body parameter

```json
{
  "draftId": "dfb8a430-52c9-4ba8-8878-6bd070da9488",
  "draftVersion": 0
}
```

<h3 id="postdraftcontroller_publishgroupdraft_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|body|body|[PublishDraftDto](#schemapublishdraftdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "scope": "PERSONAL",
    "ownerUserId": "283eeac5-beea-465a-80a5-763009480d0f",
    "groupId": {},
    "title": "string",
    "createdAt": "2019-08-24T14:15:22Z",
    "updatedAt": "2019-08-24T14:15:22Z",
    "blocks": [
      {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "type": "DATE",
        "value": {},
        "layout": {
          "row": 0,
          "col": 0,
          "span": 0
        }
      }
    ],
    "contributors": [
      {
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "role": "AUTHOR",
        "nickname": "string",
        "groupNickname": {},
        "profileImageId": {},
        "groupProfileImageId": {}
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="postdraftcontroller_publishgroupdraft_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="postdraftcontroller_publishgroupdraft_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[PostDetailDto](#schemapostdetaildto)|true|none|none|
|»» id|string(uuid)|true|none|none|
|»» scope|string|true|none|none|
|»» ownerUserId|string(uuid)|true|none|none|
|»» groupId|object(uuid)|false|none|none|
|»» title|string|true|none|none|
|»» createdAt|string(date-time)|true|none|none|
|»» updatedAt|string(date-time)|true|none|none|
|»» blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|
|»»» id|string(uuid)|false|none|none|
|»»» type|string|true|none|none|
|»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»» lat|number|true|none|none|
|»»»»» lng|number|true|none|none|
|»»»»» address|string|true|none|none|
|»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»» title|string|true|none|none|
|»»»»» type|string|true|none|none|
|»»»»» externalId|string|true|none|none|
|»»»»» year|string|false|none|none|
|»»»»» imageUrl|string|false|none|none|
|»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»» row|number|true|none|none|
|»»»» col|number|true|none|none|
|»»»» span|number|true|none|none|
|»» contributors|[[PostContributorDto](#schemapostcontributordto)]|true|none|none|
|»»» userId|string(uuid)|true|none|none|
|»»» role|string|true|none|none|
|»»» nickname|string|false|none|none|
|»»» groupNickname|object|false|none|none|
|»»» profileImageId|object(uuid)|false|none|none|
|»»» groupProfileImageId|object(uuid)|false|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|
|role|AUTHOR|
|role|EDITOR|
|role|VIEWER|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## PostDraftController_publishGroupEditDraft_v1

<a id="opIdPostDraftController_publishGroupEditDraft_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/groups/{groupId}/posts/{postId}/edit/publish \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/groups/{groupId}/posts/{postId}/edit/publish HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "draftId": "dfb8a430-52c9-4ba8-8878-6bd070da9488",
  "draftVersion": 0
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/posts/{postId}/edit/publish',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/groups/{groupId}/posts/{postId}/edit/publish',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/groups/{groupId}/posts/{postId}/edit/publish', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/groups/{groupId}/posts/{postId}/edit/publish', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/posts/{postId}/edit/publish");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/groups/{groupId}/posts/{postId}/edit/publish", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/groups/{groupId}/posts/{postId}/edit/publish`

*그룹 게시글 수정 드래프트 반영*

수정 드래프트를 실제 게시글에 반영합니다.

> Body parameter

```json
{
  "draftId": "dfb8a430-52c9-4ba8-8878-6bd070da9488",
  "draftVersion": 0
}
```

<h3 id="postdraftcontroller_publishgroupeditdraft_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|postId|path|string|true|게시글 ID|
|body|body|[PublishDraftDto](#schemapublishdraftdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "scope": "PERSONAL",
    "ownerUserId": "283eeac5-beea-465a-80a5-763009480d0f",
    "groupId": {},
    "title": "string",
    "createdAt": "2019-08-24T14:15:22Z",
    "updatedAt": "2019-08-24T14:15:22Z",
    "blocks": [
      {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "type": "DATE",
        "value": {},
        "layout": {
          "row": 0,
          "col": 0,
          "span": 0
        }
      }
    ],
    "contributors": [
      {
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "role": "AUTHOR",
        "nickname": "string",
        "groupNickname": {},
        "profileImageId": {},
        "groupProfileImageId": {}
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="postdraftcontroller_publishgroupeditdraft_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="postdraftcontroller_publishgroupeditdraft_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[PostDetailDto](#schemapostdetaildto)|true|none|none|
|»» id|string(uuid)|true|none|none|
|»» scope|string|true|none|none|
|»» ownerUserId|string(uuid)|true|none|none|
|»» groupId|object(uuid)|false|none|none|
|»» title|string|true|none|none|
|»» createdAt|string(date-time)|true|none|none|
|»» updatedAt|string(date-time)|true|none|none|
|»» blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|
|»»» id|string(uuid)|false|none|none|
|»»» type|string|true|none|none|
|»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»» lat|number|true|none|none|
|»»»»» lng|number|true|none|none|
|»»»»» address|string|true|none|none|
|»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»» title|string|true|none|none|
|»»»»» type|string|true|none|none|
|»»»»» externalId|string|true|none|none|
|»»»»» year|string|false|none|none|
|»»»»» imageUrl|string|false|none|none|
|»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»» row|number|true|none|none|
|»»»» col|number|true|none|none|
|»»»» span|number|true|none|none|
|»» contributors|[[PostContributorDto](#schemapostcontributordto)]|true|none|none|
|»»» userId|string(uuid)|true|none|none|
|»»» role|string|true|none|none|
|»»» nickname|string|false|none|none|
|»»» groupNickname|object|false|none|none|
|»»» profileImageId|object(uuid)|false|none|none|
|»»» groupProfileImageId|object(uuid)|false|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|
|role|AUTHOR|
|role|EDITOR|
|role|VIEWER|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-auth">auth</h1>

## AuthController_googleLogin_v1

<a id="opIdAuthController_googleLogin_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/auth/google \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/auth/google HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/auth/google',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/auth/google',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/auth/google', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/auth/google', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/auth/google");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/auth/google", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/auth/google`

*Google 로그인*

Google OAuth2 로그인 페이지로 리다이렉트합니다.

<h3 id="authcontroller_googlelogin_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## AuthController_googleCallback_v1

<a id="opIdAuthController_googleCallback_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/auth/google/callback \
  -H 'x-guest-session-id: string' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/auth/google/callback HTTP/1.1

x-guest-session-id: string

```

```javascript

const headers = {
  'x-guest-session-id':'string',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/auth/google/callback',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'x-guest-session-id' => 'string',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/auth/google/callback',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'x-guest-session-id': 'string',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/auth/google/callback', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'x-guest-session-id' => 'string',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/auth/google/callback', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/auth/google/callback");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "x-guest-session-id": []string{"string"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/auth/google/callback", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/auth/google/callback`

*Google 로그인 콜백*

Google 인증 완료 후 호출되며, FE로 리다이렉트합니다.

<h3 id="authcontroller_googlecallback_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-guest-session-id|header|string|true|none|

<h3 id="authcontroller_googlecallback_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## AuthController_kakaoLogin_v1

<a id="opIdAuthController_kakaoLogin_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/auth/kakao \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/auth/kakao HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/auth/kakao',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/auth/kakao',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/auth/kakao', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/auth/kakao', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/auth/kakao");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/auth/kakao", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/auth/kakao`

*Kakao 로그인*

Kakao OAuth2 로그인 페이지로 리다이렉트합니다.

<h3 id="authcontroller_kakaologin_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## AuthController_kakaoCallback_v1

<a id="opIdAuthController_kakaoCallback_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/auth/kakao/callback \
  -H 'x-guest-session-id: string' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/auth/kakao/callback HTTP/1.1

x-guest-session-id: string

```

```javascript

const headers = {
  'x-guest-session-id':'string',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/auth/kakao/callback',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'x-guest-session-id' => 'string',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/auth/kakao/callback',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'x-guest-session-id': 'string',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/auth/kakao/callback', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'x-guest-session-id' => 'string',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/auth/kakao/callback', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/auth/kakao/callback");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "x-guest-session-id": []string{"string"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/auth/kakao/callback", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/auth/kakao/callback`

*Kakao 로그인 콜백*

Kakao 인증 완료 후 호출되며, FE로 리다이렉트합니다.

<h3 id="authcontroller_kakaocallback_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-guest-session-id|header|string|true|none|

<h3 id="authcontroller_kakaocallback_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## AuthController_exchangeCode_v1

<a id="opIdAuthController_exchangeCode_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/auth/exchange \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/auth/exchange HTTP/1.1

Content-Type: application/json

```

```javascript
const inputBody = '{
  "code": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/auth/exchange',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/auth/exchange',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/auth/exchange', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/auth/exchange', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/auth/exchange");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/auth/exchange", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/auth/exchange`

*인증 코드 교환*

OAuth 콜백에서 받은 코드를 Access Token과 Refresh Token으로 교환합니다.

> Body parameter

```json
{
  "code": "string"
}
```

<h3 id="authcontroller_exchangecode_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|true|none|
|» code|body|string|true|인증 코드|

<h3 id="authcontroller_exchangecode_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|인증 성공 (토큰은 쿠키 및 헤더에 설정됨)|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## AuthController_refresh_v1

<a id="opIdAuthController_refresh_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/auth/refresh \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/auth/refresh HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/auth/refresh',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/auth/refresh',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/auth/refresh', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/auth/refresh', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/auth/refresh");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/auth/refresh", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/auth/refresh`

*Access Token 갱신*

Refresh Token 쿠키를 사용하여 새로운 Access Token을 발급받습니다.

<h3 id="authcontroller_refresh_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|갱신 성공 (새 토큰은 쿠키 및 헤더에 설정됨)|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## AuthController_logout_v1

<a id="opIdAuthController_logout_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/auth/logout \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/auth/logout HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/auth/logout',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/auth/logout',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/auth/logout', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/auth/logout', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/auth/logout");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/auth/logout", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/auth/logout`

*로그아웃*

세션을 종료하고 Refresh Token 쿠키를 삭제합니다.

<h3 id="authcontroller_logout_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|로그아웃 성공|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## AuthController_issueDevToken_v1

<a id="opIdAuthController_issueDevToken_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/auth/dev/token \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'x-dev-key: string' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/auth/dev/token HTTP/1.1

Content-Type: application/json
Accept: application/json
x-dev-key: string

```

```javascript
const inputBody = '{
  "provider": "kakao",
  "providerId": "dev-user-001",
  "nickname": "dev-user",
  "email": "dev@example.com"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'x-dev-key':'string',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/auth/dev/token',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'x-dev-key' => 'string',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/auth/dev/token',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'x-dev-key': 'string',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/auth/dev/token', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'x-dev-key' => 'string',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/auth/dev/token', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/auth/dev/token");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "x-dev-key": []string{"string"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/auth/dev/token", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/auth/dev/token`

*개발용 토큰 발급*

개발 또는 테스트 환경에서 특정 유저의 토큰을 간편하게 발급받습니다.

> Body parameter

```json
{
  "provider": "kakao",
  "providerId": "dev-user-001",
  "nickname": "dev-user",
  "email": "dev@example.com"
}
```

<h3 id="authcontroller_issuedevtoken_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-dev-key|header|string|true|none|
|body|body|[DevTokenRequestDto](#schemadevtokenrequestdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="authcontroller_issuedevtoken_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="authcontroller_issuedevtoken_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GuestController_startGuest_v1

<a id="opIdGuestController_startGuest_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/auth/guest \
  -H 'Accept: application/json' \
  -H 'Authorization: string'

```

```http
POST /v1/auth/guest HTTP/1.1

Accept: application/json
Authorization: string

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'string'
};

fetch('/v1/auth/guest',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'string'
}

result = RestClient.post '/v1/auth/guest',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'string'
}

r = requests.post('/v1/auth/guest', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'string',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/auth/guest', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/auth/guest");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"string"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/auth/guest", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/auth/guest`

*게스트 세션 발급*

로그인하지 않은 사용자를 위한 임시 세션을 발급합니다. 응답 헤더의 Authorization에 Access Token이 담겨 반환됩니다.

<h3 id="guestcontroller_startguest_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|Authorization|header|string|false|Bearer {accessToken}|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "guest": true,
    "guestSessionId": "string",
    "expiresAt": "2019-08-24T14:15:22Z"
  },
  "meta": {},
  "error": null
}
```

<h3 id="guestcontroller_startguest_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="guestcontroller_startguest_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[GuestResponseDto](#schemaguestresponsedto)|true|none|none|
|»» guest|boolean|true|none|게스트 유저인지 여부|
|»» guestSessionId|string|true|none|게스트 세션 ID|
|»» expiresAt|string(date-time)|true|none|세션 만료 일시|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-user">user</h1>

## UserController_getMonthlyArchive_v1

<a id="opIdUserController_getMonthlyArchive_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/user/archives/months \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/user/archives/months HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/user/archives/months',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/user/archives/months',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/user/archives/months', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/user/archives/months', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/user/archives/months");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/user/archives/months", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/user/archives/months`

*사용자 월별 아카이브 조회*

로그인한 사용자의 월별 기록 요약 목록을 조회합니다.

<h3 id="usercontroller_getmonthlyarchive_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|year|query|number|false|조회할 연도|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "month": "2026-01",
      "count": 10,
      "coverAssetId": "123e4567-e89b-12d3-a456-426614174000",
      "latestTitle": "오늘의 일기",
      "latestLocation": "관악산"
    }
  ],
  "meta": {},
  "error": null
}
```

<h3 id="usercontroller_getmonthlyarchive_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="usercontroller_getmonthlyarchive_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[MonthRecordResponseDto](#schemamonthrecordresponsedto)]|true|none|none|
|»» month|string|true|none|월 (YYYY-MM 형식)|
|»» count|number|true|none|해당 월의 전체 기록 수|
|»» coverAssetId|object¦null|true|none|커버 이미지 Asset ID|
|»» latestTitle|string|true|none|최신 기록 제목|
|»» latestLocation|object¦null|true|none|최신 기록 위치 (장소명)|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## UserController_updateMonthCover_v1

<a id="opIdUserController_updateMonthCover_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/user/archives/months/{yyyy_mm}/cover \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/user/archives/months/{yyyy_mm}/cover HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "coverAssetId": "123e4567-e89b-12d3-a456-426614174000",
  "sourcePostId": "123e4567-e89b-12d3-a456-426614174000"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/user/archives/months/{yyyy_mm}/cover',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/user/archives/months/{yyyy_mm}/cover',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/user/archives/months/{yyyy_mm}/cover', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/user/archives/months/{yyyy_mm}/cover', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/user/archives/months/{yyyy_mm}/cover");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/user/archives/months/{yyyy_mm}/cover", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/user/archives/months/{yyyy_mm}/cover`

*사용자 월별 커버 변경*

특정 월의 카드 커버 이미지를 변경합니다.

> Body parameter

```json
{
  "coverAssetId": "123e4567-e89b-12d3-a456-426614174000",
  "sourcePostId": "123e4567-e89b-12d3-a456-426614174000"
}
```

<h3 id="usercontroller_updatemonthcover_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|yyyy_mm|path|string|true|연-월 (예: 2026-01)|
|body|body|[UpdateMonthCoverBodyDto](#schemaupdatemonthcoverbodydto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="usercontroller_updatemonthcover_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="usercontroller_updatemonthcover_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## UserController_getDailyArchive_v1

<a id="opIdUserController_getDailyArchive_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/user/archives/days?month=2025-12 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/user/archives/days?month=2025-12 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/user/archives/days?month=2025-12',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/user/archives/days',
  params: {
  'month' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/user/archives/days', params={
  'month': '2025-12'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/user/archives/days', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/user/archives/days?month=2025-12");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/user/archives/days", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/user/archives/days`

*사용자 일별 아카이브 조회*

로그인한 사용자의 특정 월 일별 기록 요약 목록을 조회합니다.

<h3 id="usercontroller_getdailyarchive_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|month|query|string|true|YYYY-MM 형식의 월|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-01-15",
      "postCount": 2,
      "coverAssetId": "888e4567-e89b-12d3-a456-426614174000",
      "latestPostTitle": "맛있는 점심",
      "latestPlaceName": "마루아라"
    }
  ],
  "meta": {},
  "error": null
}
```

<h3 id="usercontroller_getdailyarchive_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="usercontroller_getdailyarchive_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[DayRecordResponseDto](#schemadayrecordresponsedto)]|true|none|none|
|»» date|string|true|none|날짜 (YYYY-MM-DD 형식)|
|»» postCount|number|true|none|해당 일의 전체 기록 수|
|»» coverAssetId|object¦null|true|none|커버 이미지 Asset ID|
|»» latestPostTitle|string|true|none|최신 기록 제목|
|»» latestPlaceName|object¦null|true|none|최신 기록 위치 (장소명)|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## UserController_getRecordedDays_v1

<a id="opIdUserController_getRecordedDays_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/user/archives/record-days?month=2025-12 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/user/archives/record-days?month=2025-12 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/user/archives/record-days?month=2025-12',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/user/archives/record-days',
  params: {
  'month' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/user/archives/record-days', params={
  'month': '2025-12'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/user/archives/record-days', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/user/archives/record-days?month=2025-12");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/user/archives/record-days", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/user/archives/record-days`

*기록이 있는 날짜 조회*

특정 월 중 기록이 있는 날짜 목록을 조회합니다.

<h3 id="usercontroller_getrecordeddays_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|month|query|string|true|YYYY-MM 형식의 월|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {}
  ],
  "meta": {},
  "error": null
}
```

<h3 id="usercontroller_getrecordeddays_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="usercontroller_getrecordeddays_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[String](#schemastring)]|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## UserController_getArchivesMonthCover_v1

<a id="opIdUserController_getArchivesMonthCover_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/user/archives/monthcover?year=2025-01 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/user/archives/monthcover?year=2025-01 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/user/archives/monthcover?year=2025-01',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/user/archives/monthcover',
  params: {
  'year' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/user/archives/monthcover', params={
  'year': '2025-01'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/user/archives/monthcover', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/user/archives/monthcover?year=2025-01");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/user/archives/monthcover", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/user/archives/monthcover`

*사용자 월별 커버 후보 이미지 조회*

특정 월의 모든 기록에서 사용된 이미지 목록을 조회합니다.

<h3 id="usercontroller_getarchivesmonthcover_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|year|query|string|true|조회할 연도-월 (YYYY-MM)|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "userId": "user_123456",
    "sections": [
      {
        "date": "2026-01-14",
        "items": [
          {
            "mediaId": "uuid",
            "postId": "uuid",
            "postTitle": "부산 여행 1일차",
            "eventAt": "2026-01-14T18:30:00Z",
            "width": 1080,
            "height": 1350,
            "mimeType": "image/jpeg"
          }
        ]
      }
    ],
    "pageInfo": {
      "hasNext": false,
      "nextCursor": null
    }
  },
  "meta": {},
  "error": null
}
```

<h3 id="usercontroller_getarchivesmonthcover_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="usercontroller_getarchivesmonthcover_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[UserCoverCandidatesResponseDto](#schemausercovercandidatesresponsedto)|true|none|none|
|»» userId|string|true|none|사용자 ID|
|»» sections|[[UserCoverCandidateSectionDto](#schemausercovercandidatesectiondto)]|true|none|none|
|»»» date|string|true|none|날짜|
|»»» items|[[UserCoverCandidateItemDto](#schemausercovercandidateitemdto)]|true|none|none|
|»»»» mediaId|string|true|none|Media Asset ID|
|»»»» postId|string|true|none|게시글 ID|
|»»»» postTitle|string|true|none|게시글 제목|
|»»»» eventAt|string(date-time)|true|none|기록 일시|
|»»»» width|number|false|none|이미지 너비|
|»»»» height|number|false|none|이미지 높이|
|»»»» mimeType|string|false|none|MIME 타입|
|»» pageInfo|[UserCoverPageInfoDto](#schemausercoverpageinfodto)|true|none|none|
|»»» hasNext|boolean|true|none|다음 페이지 존재 여부|
|»»» nextCursor|object¦null|true|none|다음 페이지 커서|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-groups">groups</h1>

## GroupController_getGroups_v1

<a id="opIdGroupController_getGroups_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups`

*그룹 목록 조회*

로그인한 사용자가 속한 그룹 목록을 조회합니다. (최신 활동 순)

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "groupId": "string",
        "name": "string",
        "cover": {
          "assetId": "string",
          "width": 0,
          "height": 0,
          "mimeType": "string"
        },
        "memberCount": 0,
        "recordCount": 0,
        "createdAt": "2019-08-24T14:15:22Z",
        "lastActivityAt": {},
        "latestPost": {
          "postId": "string",
          "title": "string",
          "eventAt": "2019-08-24T14:15:22Z",
          "placeName": {}
        }
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="groupcontroller_getgroups_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupcontroller_getgroups_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[GetGroupsResponseDto](#schemagetgroupsresponsedto)|true|none|none|
|»» items|[[GroupItemDto](#schemagroupitemdto)]|true|none|그룹 목록|
|»»» groupId|string|true|none|그룹 ID|
|»»» name|string|true|none|그룹 이름|
|»»» cover|[GroupCoverDto](#schemagroupcoverdto)¦null|true|none|그룹 커버 이미지|
|»»»» assetId|string|true|none|커버 이미지 Asset ID|
|»»»» width|number|true|none|이미지 너비|
|»»»» height|number|true|none|이미지 높이|
|»»»» mimeType|string|true|none|MIME 타입|
|»»» memberCount|number|true|none|멤버 수|
|»»» recordCount|number|true|none|기록 수|
|»»» createdAt|string(date-time)|true|none|생성 일시|
|»»» lastActivityAt|object¦null|true|none|최근 활동 일시|
|»»» latestPost|[GroupLatestPostDto](#schemagrouplatestpostdto)¦null|true|none|최근 게시글 정보|
|»»»» postId|string|true|none|게시글 ID|
|»»»» title|string|true|none|게시글 제목|
|»»»» eventAt|string(date-time)|true|none|이벤트 시간|
|»»»» placeName|object¦null|true|none|장소명|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupController_createGroup_v1

<a id="opIdGroupController_createGroup_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/groups \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/groups HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "name": "새로운 그룹"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/groups',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/groups', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/groups', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/groups", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/groups`

*그룹 생성*

로그인한 사용자가 새로운 그룹을 생성합니다.

> Body parameter

```json
{
  "name": "새로운 그룹"
}
```

<h3 id="groupcontroller_creategroup_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|true|none|
|» name|body|string|false|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupcontroller_creategroup_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupcontroller_creategroup_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupController_deleteGroup_v1

<a id="opIdGroupController_deleteGroup_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /v1/groups/{groupId} \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /v1/groups/{groupId} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/v1/groups/{groupId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/v1/groups/{groupId}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/v1/groups/{groupId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/v1/groups/{groupId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /v1/groups/{groupId}`

*그룹 삭제*

관리자(방장)가 그룹을 삭제합니다.

<h3 id="groupcontroller_deletegroup_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupcontroller_deletegroup_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupcontroller_deletegroup_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupController_updateGroup_v1

<a id="opIdGroupController_updateGroup_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/groups/{groupId} \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/groups/{groupId} HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "name": "새로운그룹명"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/groups/{groupId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/groups/{groupId}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/groups/{groupId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/groups/{groupId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/groups/{groupId}`

*그룹 정보 수정*

관리자가 그룹의 이름을 수정합니다.

> Body parameter

```json
{
  "name": "새로운그룹명"
}
```

<h3 id="groupcontroller_updategroup_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|body|body|[UpdateGroupDto](#schemaupdategroupdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupcontroller_updategroup_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupcontroller_updategroup_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupManagementController_addMember_v1

<a id="opIdGroupManagementController_addMember_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/groups/{groupId}/members \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/groups/{groupId}/members HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "userId": "123e4567-e89b-12d3-a456-426614174000",
  "role": "EDITOR"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/members',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/groups/{groupId}/members',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/groups/{groupId}/members', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/groups/{groupId}/members', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/members");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/groups/{groupId}/members", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/groups/{groupId}/members`

*멤버 추가*

관리자가 특정 유저를 그룹 멤버로 추가합니다.

> Body parameter

```json
{
  "userId": "123e4567-e89b-12d3-a456-426614174000",
  "role": "EDITOR"
}
```

<h3 id="groupmanagementcontroller_addmember_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|body|body|[AddMemberDto](#schemaaddmemberdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupmanagementcontroller_addmember_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupmanagementcontroller_addmember_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupManagementController_updateRole_v1

<a id="opIdGroupManagementController_updateRole_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/groups/{groupId}/members/{userId}/role \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/groups/{groupId}/members/{userId}/role HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "role": "EDITOR"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/members/{userId}/role',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/groups/{groupId}/members/{userId}/role',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/groups/{groupId}/members/{userId}/role', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/groups/{groupId}/members/{userId}/role', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/members/{userId}/role");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/groups/{groupId}/members/{userId}/role", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/groups/{groupId}/members/{userId}/role`

*멤버 권한 수정*

관리자가 특정 멤버의 권한을 수정합니다.

> Body parameter

```json
{
  "role": "EDITOR"
}
```

<h3 id="groupmanagementcontroller_updaterole_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|userId|path|string|true|멤버의 유저 ID|
|body|body|object|true|none|
|» role|body|string|false|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|» role|ADMIN|
|» role|EDITOR|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupmanagementcontroller_updaterole_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupmanagementcontroller_updaterole_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupManagementController_updateGroupCover_v1

<a id="opIdGroupManagementController_updateGroupCover_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/groups/{groupId}/cover \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/groups/{groupId}/cover HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "assetId": "string",
  "sourcePostId": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/cover',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/groups/{groupId}/cover',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/groups/{groupId}/cover', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/groups/{groupId}/cover', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/cover");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/groups/{groupId}/cover", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/groups/{groupId}/cover`

*그룹 커버 이미지 수정*

그룹의 커버 이미지를 특정 게시글의 이미지로 변경합니다.

> Body parameter

```json
{
  "assetId": "string",
  "sourcePostId": "string"
}
```

<h3 id="groupmanagementcontroller_updategroupcover_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|body|body|[UpdateGroupCoverDto](#schemaupdategroupcoverdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "groupId": "string",
    "cover": {
      "assetId": "string",
      "width": 0,
      "height": 0,
      "mimeType": "string"
    },
    "updatedAt": "2019-08-24T14:15:22Z"
  },
  "meta": {},
  "error": null
}
```

<h3 id="groupmanagementcontroller_updategroupcover_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupmanagementcontroller_updategroupcover_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[UpdateGroupCoverResponseDto](#schemaupdategroupcoverresponsedto)|true|none|none|
|»» groupId|string|true|none|그룹 ID|
|»» cover|[GroupCoverDto](#schemagroupcoverdto)|true|none|업데이트된 커버 정보|
|»»» assetId|string|true|none|커버 이미지 Asset ID|
|»»» width|number|true|none|이미지 너비|
|»»» height|number|true|none|이미지 높이|
|»»» mimeType|string|true|none|MIME 타입|
|»» updatedAt|string(date-time)|true|none|업데이트 일시|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupManagementController_getGroupSettings_v1

<a id="opIdGroupManagementController_getGroupSettings_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/settings \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/settings HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/settings',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/settings',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/settings', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/settings', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/settings");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/settings", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/settings`

*그룹 정보 조회*

그룹의 기본 정보와 내 정보, 전체 멤버 목록을 조회합니다.

<h3 id="groupmanagementcontroller_getgroupsettings_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "group": {
      "groupId": "string",
      "name": "string",
      "createdAt": "2019-08-24T14:15:22Z",
      "ownerUserId": "string",
      "cover": {
        "assetId": "string",
        "sourcePostId": "string"
      }
    },
    "me": {
      "userId": "string",
      "name": "string",
      "profileImage": {
        "assetId": "string"
      },
      "role": "ADMIN",
      "nicknameInGroup": {},
      "joinedAt": "2019-08-24T14:15:22Z"
    },
    "members": [
      {
        "userId": "string",
        "name": "string",
        "profileImage": {
          "assetId": "string"
        },
        "role": "ADMIN",
        "nicknameInGroup": {},
        "joinedAt": "2019-08-24T14:15:22Z"
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="groupmanagementcontroller_getgroupsettings_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupmanagementcontroller_getgroupsettings_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[GetGroupSettingsResponseDto](#schemagetgroupsettingsresponsedto)|true|none|none|
|»» group|[GroupSettingInfoDto](#schemagroupsettinginfodto)|true|none|그룹 정보|
|»»» groupId|string|true|none|그룹 ID|
|»»» name|string|true|none|그룹 이름|
|»»» createdAt|string(date-time)|true|none|생성 일시|
|»»» ownerUserId|string|true|none|방장 유저 ID|
|»»» cover|[GroupSettingCoverDto](#schemagroupsettingcoverdto)¦null|true|none|커버 이미지 정보|
|»»»» assetId|string|true|none|Asset ID|
|»»»» sourcePostId|string|true|none|Source Post ID|
|»» me|[GroupSettingMemberDto](#schemagroupsettingmemberdto)|true|none|내 정보|
|»»» userId|string|true|none|유저 ID|
|»»» name|string|true|none|닉네임|
|»»» profileImage|[GroupProfileImageDto](#schemagroupprofileimagedto)¦null|true|none|프로필 이미지|
|»»»» assetId|string|true|none|프로필 이미지 Asset ID|
|»»» role|string|true|none|그룹 내 역할|
|»»» nicknameInGroup|object|true|none|그룹 내 닉네임|
|»»» joinedAt|string(date-time)|true|none|가입 일시|
|»» members|[[GroupSettingMemberDto](#schemagroupsettingmemberdto)]|true|none|전체 멤버 목록 (나 포함)|
|»»» userId|string|true|none|유저 ID|
|»»» name|string|true|none|닉네임|
|»»» profileImage|[GroupProfileImageDto](#schemagroupprofileimagedto)¦null|true|none|프로필 이미지|
|»»»» assetId|string|true|none|프로필 이미지 Asset ID|
|»»» role|string|true|none|그룹 내 역할|
|»»» nicknameInGroup|object|true|none|그룹 내 닉네임|
|»»» joinedAt|string(date-time)|true|none|가입 일시|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|role|ADMIN|
|role|EDITOR|
|role|VIEWER|
|role|ADMIN|
|role|EDITOR|
|role|VIEWER|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupManagementController_getGroupMemberMe_v1

<a id="opIdGroupManagementController_getGroupMemberMe_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/members/me \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/members/me HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/members/me',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/members/me',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/members/me', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/members/me', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/members/me");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/members/me", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/members/me`

*그룹 내 내 설정 조회*

특정 그룹 내에서의 내 설정(닉네임, 커버 이미지, 역할 등)을 조회합니다.

<h3 id="groupmanagementcontroller_getgroupmemberme_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "groupId": "string",
    "userId": "string",
    "name": "string",
    "nicknameInGroup": "string",
    "cover": {
      "assetId": "asset_cover_001"
    },
    "role": "ADMIN",
    "updatedAt": "2019-08-24T14:15:22Z"
  },
  "meta": {},
  "error": null
}
```

<h3 id="groupmanagementcontroller_getgroupmemberme_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupmanagementcontroller_getgroupmemberme_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[GetGroupMemberMeResponseDto](#schemagetgroupmembermeresponsedto)|true|none|none|
|»» groupId|string|true|none|그룹 ID|
|»» userId|string|true|none|유저 ID|
|»» name|string|true|none|유저 글로벌 닉네임|
|»» nicknameInGroup|string|true|none|그룹 내 닉네임|
|»» cover|[GroupMemberCoverDto](#schemagroupmembercoverdto)¦null|true|none|커버 이미지 정보 (프로필 이미지)|
|»»» assetId|string|true|none|에셋 ID|
|»» role|string|true|none|그룹 내 역할|
|»» updatedAt|string(date-time)|true|none|수정 일시|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|role|ADMIN|
|role|EDITOR|
|role|VIEWER|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupManagementController_updateGroupMemberMe_v1

<a id="opIdGroupManagementController_updateGroupMemberMe_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/groups/{groupId}/members/me \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/groups/{groupId}/members/me HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "nicknameInGroup": "멋진별명",
  "profileMediaId": "uuid"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/members/me',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/groups/{groupId}/members/me',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/groups/{groupId}/members/me', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/groups/{groupId}/members/me', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/members/me");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/groups/{groupId}/members/me", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/groups/{groupId}/members/me`

*그룹 내 내 설정 수정*

그룹 내에서 사용하는 닉네임과 프로필 이미지를 수정합니다.

> Body parameter

```json
{
  "nicknameInGroup": "멋진별명",
  "profileMediaId": "uuid"
}
```

<h3 id="groupmanagementcontroller_updategroupmemberme_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|body|body|[UpdateGroupMemberMeDto](#schemaupdategroupmembermedto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "groupId": "string",
    "userId": "string",
    "name": "string",
    "nicknameInGroup": "string",
    "cover": {
      "assetId": "asset_cover_001"
    },
    "role": "ADMIN",
    "updatedAt": "2019-08-24T14:15:22Z"
  },
  "meta": {},
  "error": null
}
```

<h3 id="groupmanagementcontroller_updategroupmemberme_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupmanagementcontroller_updategroupmemberme_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[GetGroupMemberMeResponseDto](#schemagetgroupmembermeresponsedto)|true|none|none|
|»» groupId|string|true|none|그룹 ID|
|»» userId|string|true|none|유저 ID|
|»» name|string|true|none|유저 글로벌 닉네임|
|»» nicknameInGroup|string|true|none|그룹 내 닉네임|
|»» cover|[GroupMemberCoverDto](#schemagroupmembercoverdto)¦null|true|none|커버 이미지 정보 (프로필 이미지)|
|»»» assetId|string|true|none|에셋 ID|
|»» role|string|true|none|그룹 내 역할|
|»» updatedAt|string(date-time)|true|none|수정 일시|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|role|ADMIN|
|role|EDITOR|
|role|VIEWER|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupManagementController_leaveGroup_v1

<a id="opIdGroupManagementController_leaveGroup_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /v1/groups/{groupId}/members/me \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /v1/groups/{groupId}/members/me HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/members/me',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/v1/groups/{groupId}/members/me',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/v1/groups/{groupId}/members/me', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/v1/groups/{groupId}/members/me', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/members/me");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/v1/groups/{groupId}/members/me", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /v1/groups/{groupId}/members/me`

*그룹 나가기*

사용자 본인이 그룹에서 탈퇴합니다.

<h3 id="groupmanagementcontroller_leavegroup_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupmanagementcontroller_leavegroup_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupmanagementcontroller_leavegroup_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupManagementController_removeMember_v1

<a id="opIdGroupManagementController_removeMember_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /v1/groups/{groupId}/members/{memberId} \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /v1/groups/{groupId}/members/{memberId} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/members/{memberId}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/v1/groups/{groupId}/members/{memberId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/v1/groups/{groupId}/members/{memberId}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/v1/groups/{groupId}/members/{memberId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/members/{memberId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/v1/groups/{groupId}/members/{memberId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /v1/groups/{groupId}/members/{memberId}`

*멤버 추방*

관리자가 특정 멤버를 그룹에서 추방합니다.

<h3 id="groupmanagementcontroller_removemember_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|memberId|path|string|true|추방할 멤버의 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupmanagementcontroller_removemember_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupmanagementcontroller_removemember_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupManagementController_getGroupMembers_v1

<a id="opIdGroupManagementController_getGroupMembers_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/current-members \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/current-members HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/current-members',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/current-members',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/current-members', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/current-members', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/current-members");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/current-members", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/current-members`

*그룹 멤버 목록 조회*

현재 그룹에 속한 멤버들의 정보를 조회합니다.

<h3 id="groupmanagementcontroller_getgroupmembers_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "groupName": "부스트캠프 25조",
    "groupMemberCount": 5,
    "members": [
      {
        "memberId": "123e4567-e89b-12d3-a456-426614174000",
        "profileImageId": "888e4567-e89b-12d3-a456-426614174000"
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="groupmanagementcontroller_getgroupmembers_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupmanagementcontroller_getgroupmembers_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[GetGroupMembersResponseDto](#schemagetgroupmembersresponsedto)|true|none|none|
|»» groupName|string|true|none|그룹 이름|
|»» groupMemberCount|number|true|none|그룹 총 멤버 수|
|»» members|[[GroupMemberResponseDto](#schemagroupmemberresponsedto)]|true|none|그룹 멤버 목록|
|»»» memberId|string|true|none|멤버 ID|
|»»» profileImageId|object¦null|true|none|멤버 프로필 이미지 ID|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupInviteController_createInvite_v1

<a id="opIdGroupInviteController_createInvite_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/groups/{groupId}/invites \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/groups/{groupId}/invites HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "permission": "EDITOR",
  "expiresInSeconds": 3600
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/invites',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/groups/{groupId}/invites',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/groups/{groupId}/invites', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/groups/{groupId}/invites', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/invites");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/groups/{groupId}/invites", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/groups/{groupId}/invites`

*초대 링크 생성*

관리자가 그룹에 초대할 수 있는 고유 링크 코드를 생성합니다.

> Body parameter

```json
{
  "permission": "EDITOR",
  "expiresInSeconds": 3600
}
```

<h3 id="groupinvitecontroller_createinvite_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|body|body|[CreateInviteDto](#schemacreateinvitedto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupinvitecontroller_createinvite_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupinvitecontroller_createinvite_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupInviteController_getInvite_v1

<a id="opIdGroupInviteController_getInvite_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/invites/{code} \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/invites/{code} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/invites/{code}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/invites/{code}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/invites/{code}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/invites/{code}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/invites/{code}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/invites/{code}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/invites/{code}`

*초대 코드 정보 조회*

초대 코드의 유효성과 대상 그룹 정보를 확인합니다.

<h3 id="groupinvitecontroller_getinvite_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|code|path|string|true|초대 코드|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupinvitecontroller_getinvite_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupinvitecontroller_getinvite_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupInviteController_joinGroupViaInvite_v1

<a id="opIdGroupInviteController_joinGroupViaInvite_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/groups/invites/{code}/join \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/groups/invites/{code}/join HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/invites/{code}/join',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/groups/invites/{code}/join',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/groups/invites/{code}/join', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/groups/invites/{code}/join', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/invites/{code}/join");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/groups/invites/{code}/join", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/groups/invites/{code}/join`

*초대 코드로 그룹 가입*

로그인한 사용자가 초대 코드를 사용하여 그룹에 가입합니다.

<h3 id="groupinvitecontroller_joingroupviainvite_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|code|path|string|true|초대 코드|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupinvitecontroller_joingroupviainvite_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupinvitecontroller_joingroupviainvite_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupInviteController_deleteInvite_v1

<a id="opIdGroupInviteController_deleteInvite_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /v1/groups/{groupId}/invites/{inviteId} \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /v1/groups/{groupId}/invites/{inviteId} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/invites/{inviteId}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/v1/groups/{groupId}/invites/{inviteId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/v1/groups/{groupId}/invites/{inviteId}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/v1/groups/{groupId}/invites/{inviteId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/invites/{inviteId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/v1/groups/{groupId}/invites/{inviteId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /v1/groups/{groupId}/invites/{inviteId}`

*초대 링크 삭제*

관리자가 생성된 초대 링크를 비활성화(삭제)합니다.

<h3 id="groupinvitecontroller_deleteinvite_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|inviteId|path|string|true|초대 ID|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="groupinvitecontroller_deleteinvite_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="groupinvitecontroller_deleteinvite_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-group-records">group-records</h1>

## GroupRecordController_updateMonthCover_v1

<a id="opIdGroupRecordController_updateMonthCover_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/groups/{groupId}/archives/months/{yyyy_mm}/cover \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/groups/{groupId}/archives/months/{yyyy_mm}/cover HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "assetId": "123e4567-e89b-12d3-a456-426614174000",
  "sourcePostId": "123e4567-e89b-12d3-a456-426614174001"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/archives/months/{yyyy_mm}/cover',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/groups/{groupId}/archives/months/{yyyy_mm}/cover',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/groups/{groupId}/archives/months/{yyyy_mm}/cover', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/groups/{groupId}/archives/months/{yyyy_mm}/cover', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/archives/months/{yyyy_mm}/cover");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/groups/{groupId}/archives/months/{yyyy_mm}/cover", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/groups/{groupId}/archives/months/{yyyy_mm}/cover`

*그룹 월별 커버 변경*

특정 월의 카드 커버 이미지를 변경합니다. EDITOR 이상의 권한이 필요합니다.

> Body parameter

```json
{
  "assetId": "123e4567-e89b-12d3-a456-426614174000",
  "sourcePostId": "123e4567-e89b-12d3-a456-426614174001"
}
```

<h3 id="grouprecordcontroller_updatemonthcover_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|yyyy_mm|path|string|true|연-월 (예: 2026-01)|
|body|body|[UpdateGroupMonthCoverDto](#schemaupdategroupmonthcoverdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="grouprecordcontroller_updatemonthcover_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="grouprecordcontroller_updatemonthcover_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupRecordController_getMonthlyArchive_v1

<a id="opIdGroupRecordController_getMonthlyArchive_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/archives/months \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/archives/months HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/archives/months',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/archives/months',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/archives/months', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/archives/months', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/archives/months");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/archives/months", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/archives/months`

*그룹 월별 아카이브 조회*

그룹의 월별 기록 요약 목록을 조회합니다.

<h3 id="grouprecordcontroller_getmonthlyarchive_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|year|query|number|false|조회할 연도|
|sort|query|string|false|정렬 방식 (latest: 최신순, oldest: 오래된순, mostRecords: 기록 많은순)|
|cursor|query|string|false|페이지네이션 커서 (Base64 인코딩)|
|limit|query|number|false|페이지당 개수|

#### Enumerated Values

|Parameter|Value|
|---|---|
|sort|latest|
|sort|oldest|
|sort|mostRecords|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "month": "2026-01",
      "coverAssetId": "123e4567-e89b-12d3-a456-426614174000",
      "sourcePostId": "123e4567-e89b-12d3-a456-426614174001",
      "count": 15,
      "latestTitle": "제주도 여행 첫째 날",
      "latestLocation": "제주 국제공항"
    }
  ],
  "meta": {},
  "error": null
}
```

<h3 id="grouprecordcontroller_getmonthlyarchive_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="grouprecordcontroller_getmonthlyarchive_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[GroupMonthRecordResponseDto](#schemagroupmonthrecordresponsedto)]|true|none|none|
|»» month|string|true|none|월 (YYYY-MM 형식)|
|»» coverAssetId|object¦null|true|none|커버 이미지 Asset ID|
|»» sourcePostId|object¦null|true|none|커버 이미지 소스 게시글 ID|
|»» count|number|true|none|해당 월의 전체 기록 수|
|»» latestTitle|string|true|none|최신 기록 제목|
|»» latestLocation|object¦null|true|none|최신 기록 위치 (장소명)|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupRecordController_getDailyArchive_v1

<a id="opIdGroupRecordController_getDailyArchive_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/archives/days?month=2026-01 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/archives/days?month=2026-01 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/archives/days?month=2026-01',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/archives/days',
  params: {
  'month' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/archives/days', params={
  'month': '2026-01'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/archives/days', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/archives/days?month=2026-01");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/archives/days", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/archives/days`

*그룹 일별 아카이브 조회*

특정 월의 일별 기록 요약 목록을 조회합니다.

<h3 id="grouprecordcontroller_getdailyarchive_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|month|query|string|true|YYYY-MM 형식의 월|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-01-15",
      "postCount": 3,
      "coverAssetId": "123e4567-e89b-12d3-a456-426614174000",
      "latestPostTitle": "제주도 여행 첫째 날",
      "latestPlaceName": "제주 국제공항"
    }
  ],
  "meta": {},
  "error": null
}
```

<h3 id="grouprecordcontroller_getdailyarchive_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="grouprecordcontroller_getdailyarchive_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[GroupDayRecordResponseDto](#schemagroupdayrecordresponsedto)]|true|none|none|
|»» date|string|true|none|날짜 (YYYY-MM-DD 형식)|
|»» postCount|number|true|none|해당 일의 전체 기록 수|
|»» coverAssetId|object¦null|true|none|커버 에셋 이미지 ID|
|»» latestPostTitle|string|true|none|최신 기록 제목|
|»» latestPlaceName|object¦null|true|none|최신 기록 위치 (장소명)|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupRecordController_getMonthImages_v1

<a id="opIdGroupRecordController_getMonthImages_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/archives/monthcover?yearMonth=2026-01 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/archives/monthcover?yearMonth=2026-01 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/archives/monthcover?yearMonth=2026-01',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/archives/monthcover',
  params: {
  'yearMonth' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/archives/monthcover', params={
  'yearMonth': '2026-01'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/archives/monthcover', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/archives/monthcover?yearMonth=2026-01");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/archives/monthcover", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/archives/monthcover`

*그룹 월별 커버 후보 이미지 조회*

특정 월의 모든 기록에서 사용된 이미지 목록을 조회합니다.

<h3 id="grouprecordcontroller_getmonthimages_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|yearMonth|query|string|true|YYYY-MM 형식의 월|
|cursor|query|string|false|페이지네이션 커서 (Base64 인코딩)|
|limit|query|number|false|페이지당 개수|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "groupId": "grp_123456",
    "sections": [
      {
        "date": "2026-01-14",
        "items": [
          {
            "mediaId": "uuid",
            "postId": "uuid",
            "postTitle": "부산 여행 1일차",
            "eventAt": "2026-01-14T18:30:00Z",
            "width": 1080,
            "height": 1350,
            "mimeType": "image/jpeg"
          }
        ]
      }
    ],
    "pageInfo": {
      "hasNext": false,
      "nextCursor": null
    }
  },
  "meta": {},
  "error": null
}
```

<h3 id="grouprecordcontroller_getmonthimages_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="grouprecordcontroller_getmonthimages_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[GroupCoverCandidatesResponseDto](#schemagroupcovercandidatesresponsedto)|true|none|none|
|»» groupId|string|true|none|그룹 ID|
|»» sections|[[GroupCoverCandidateSectionDto](#schemagroupcovercandidatesectiondto)]|true|none|none|
|»»» date|string|true|none|날짜|
|»»» items|[[GroupCoverCandidateItemDto](#schemagroupcovercandidateitemdto)]|true|none|none|
|»»»» mediaId|string|true|none|Media Asset ID|
|»»»» postId|string|true|none|게시글 ID|
|»»»» postTitle|string|true|none|게시글 제목|
|»»»» eventAt|string(date-time)|true|none|기록 일시|
|»»»» width|number|false|none|이미지 너비|
|»»»» height|number|false|none|이미지 높이|
|»»»» mimeType|string|false|none|MIME 타입|
|»» pageInfo|[PageInfoDto](#schemapageinfodto)|true|none|none|
|»»» hasNext|boolean|true|none|다음 페이지 존재 여부|
|»»» nextCursor|object¦null|true|none|다음 페이지 커서|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupRecordController_getCoverCandidates_v1

<a id="opIdGroupRecordController_getCoverCandidates_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/cover-candidates \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/cover-candidates HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/cover-candidates',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/cover-candidates',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/cover-candidates', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/cover-candidates', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/cover-candidates");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/cover-candidates", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/cover-candidates`

*그룹 커버 후보 조회*

그룹의 모든 기록에서 사용된 이미지 목록을 날짜별로 그룹화하여 조회합니다.

<h3 id="grouprecordcontroller_getcovercandidates_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|cursor|query|string|false|페이지네이션 커서 (Base64 인코딩)|
|limit|query|number|false|페이지당 개수|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "groupId": "grp_123456",
    "sections": [
      {
        "date": "2026-01-14",
        "items": [
          {
            "mediaId": "uuid",
            "postId": "uuid",
            "postTitle": "부산 여행 1일차",
            "eventAt": "2026-01-14T18:30:00Z",
            "width": 1080,
            "height": 1350,
            "mimeType": "image/jpeg"
          }
        ]
      }
    ],
    "pageInfo": {
      "hasNext": false,
      "nextCursor": null
    }
  },
  "meta": {},
  "error": null
}
```

<h3 id="grouprecordcontroller_getcovercandidates_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="grouprecordcontroller_getcovercandidates_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[GroupCoverCandidatesResponseDto](#schemagroupcovercandidatesresponsedto)|true|none|none|
|»» groupId|string|true|none|그룹 ID|
|»» sections|[[GroupCoverCandidateSectionDto](#schemagroupcovercandidatesectiondto)]|true|none|none|
|»»» date|string|true|none|날짜|
|»»» items|[[GroupCoverCandidateItemDto](#schemagroupcovercandidateitemdto)]|true|none|none|
|»»»» mediaId|string|true|none|Media Asset ID|
|»»»» postId|string|true|none|게시글 ID|
|»»»» postTitle|string|true|none|게시글 제목|
|»»»» eventAt|string(date-time)|true|none|기록 일시|
|»»»» width|number|false|none|이미지 너비|
|»»»» height|number|false|none|이미지 높이|
|»»»» mimeType|string|false|none|MIME 타입|
|»» pageInfo|[PageInfoDto](#schemapageinfodto)|true|none|none|
|»»» hasNext|boolean|true|none|다음 페이지 존재 여부|
|»»» nextCursor|object¦null|true|none|다음 페이지 커서|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## GroupRecordController_getRecordedDays_v1

<a id="opIdGroupRecordController_getRecordedDays_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/groups/{groupId}/archives/record-days?month=2026-01 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/groups/{groupId}/archives/record-days?month=2026-01 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/groups/{groupId}/archives/record-days?month=2026-01',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/groups/{groupId}/archives/record-days',
  params: {
  'month' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/groups/{groupId}/archives/record-days', params={
  'month': '2026-01'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/groups/{groupId}/archives/record-days', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/groups/{groupId}/archives/record-days?month=2026-01");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/groups/{groupId}/archives/record-days", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/groups/{groupId}/archives/record-days`

*기록이 있는 날짜 조회*

특정 월 중 기록이 있는 날짜 목록을 조회합니다.

<h3 id="grouprecordcontroller_getrecordeddays_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|month|query|string|true|YYYY-MM 형식의 월|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {}
  ],
  "meta": {},
  "error": null
}
```

<h3 id="grouprecordcontroller_getrecordeddays_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="grouprecordcontroller_getrecordeddays_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[String](#schemastring)]|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-feed">feed</h1>

## FeedController_getFeed_v1

<a id="opIdFeedController_getFeed_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/feed?date=2026-01-28 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/feed?date=2026-01-28 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/feed?date=2026-01-28',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/feed',
  params: {
  'date' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/feed', params={
  'date': '2026-01-28'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/feed', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/feed?date=2026-01-28");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/feed", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/feed`

*통합 피드 조회*

나의 기록과 내가 속한 그룹의 기록을 통합하여 조회합니다.

<h3 id="feedcontroller_getfeed_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|date|query|string|true|YYYY-MM-DD 형식의 날짜|
|tz|query|string|false|타임존 (예: Asia/Seoul). 미지정 시 서버 기본 타임존 사용 (KST)|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "postId": "1d33c5d7-f0cb-41cc-a647-907f16832fc3",
      "scope": "ME",
      "groupId": {},
      "title": "부스트캠프 회식",
      "eventAt": "2026-01-28T18:59:34.000Z",
      "createdAt": "2019-08-24T14:15:22Z",
      "updatedAt": "2019-08-24T14:15:22Z",
      "location": {
        "lat": 37.5665,
        "lng": 126.978,
        "address": "서울특별시 강남구"
      },
      "tags": [
        "회식",
        "강남"
      ],
      "emotion": [
        "행복"
      ],
      "rating": 4.5,
      "blocks": [
        {
          "type": "DATE",
          "value": {},
          "layout": {
            "row": 0,
            "col": 0,
            "span": 0
          }
        }
      ]
    }
  ],
  "meta": {
    "warnings": [],
    "feedLength": 3
  },
  "error": null
}
```

<h3 id="feedcontroller_getfeed_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="feedcontroller_getfeed_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[FeedCardResponseDto](#schemafeedcardresponsedto)]|true|none|none|
|»» postId|string(uuid)|true|none|none|
|»» scope|string|true|none|none|
|»» groupId|object(uuid)|false|none|none|
|»» title|string|true|none|none|
|»» eventAt|string(date-time)|true|none|none|
|»» createdAt|string(date-time)|true|none|none|
|»» updatedAt|string(date-time)|true|none|none|
|»» location|object|false|none|위치 정보|
|»» tags|object|false|none|none|
|»» emotion|string|false|none|none|
|»» rating|object|false|none|none|
|»» blocks|[[FeedBlockDto](#schemafeedblockdto)]|true|none|none|
|»»» type|string|true|none|none|
|»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»» lat|number|true|none|none|
|»»»»» lng|number|true|none|none|
|»»»»» address|string|true|none|none|
|»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»» title|string|true|none|none|
|»»»»» type|string|true|none|none|
|»»»»» externalId|string|true|none|none|
|»»»»» year|string|false|none|none|
|»»»»» imageUrl|string|false|none|none|
|»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»» row|number|true|none|none|
|»»»» col|number|true|none|none|
|»»»» span|number|true|none|none|
|» meta|object|true|none|none|
|»» warnings|[object]|false|none|none|
|»» feedLength|number|false|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|ME|
|scope|GROUP|
|emotion|행복|
|emotion|좋음|
|emotion|만족|
|emotion|재미|
|emotion|보통|
|emotion|피곤|
|emotion|놀람|
|emotion|화남|
|emotion|슬픔|
|emotion|아픔|
|emotion|짜증|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## FeedController_getPersonalFeed_v1

<a id="opIdFeedController_getPersonalFeed_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/feed/personal?date=2026-01-28 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/feed/personal?date=2026-01-28 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/feed/personal?date=2026-01-28',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/feed/personal',
  params: {
  'date' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/feed/personal', params={
  'date': '2026-01-28'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/feed/personal', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/feed/personal?date=2026-01-28");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/feed/personal", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/feed/personal`

*개인 피드 조회*

나의 개인 기록들만 피드 형태로 조회합니다.

<h3 id="feedcontroller_getpersonalfeed_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|date|query|string|true|YYYY-MM-DD 형식의 날짜|
|tz|query|string|false|타임존 (예: Asia/Seoul). 미지정 시 서버 기본 타임존 사용 (KST)|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "postId": "1d33c5d7-f0cb-41cc-a647-907f16832fc3",
      "scope": "ME",
      "groupId": {},
      "title": "부스트캠프 회식",
      "eventAt": "2026-01-28T18:59:34.000Z",
      "createdAt": "2019-08-24T14:15:22Z",
      "updatedAt": "2019-08-24T14:15:22Z",
      "location": {
        "lat": 37.5665,
        "lng": 126.978,
        "address": "서울특별시 강남구"
      },
      "tags": [
        "회식",
        "강남"
      ],
      "emotion": [
        "행복"
      ],
      "rating": 4.5,
      "blocks": [
        {
          "type": "DATE",
          "value": {},
          "layout": {
            "row": 0,
            "col": 0,
            "span": 0
          }
        }
      ]
    }
  ],
  "meta": {
    "warnings": [],
    "feedLength": 3
  },
  "error": null
}
```

<h3 id="feedcontroller_getpersonalfeed_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="feedcontroller_getpersonalfeed_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[FeedCardResponseDto](#schemafeedcardresponsedto)]|true|none|none|
|»» postId|string(uuid)|true|none|none|
|»» scope|string|true|none|none|
|»» groupId|object(uuid)|false|none|none|
|»» title|string|true|none|none|
|»» eventAt|string(date-time)|true|none|none|
|»» createdAt|string(date-time)|true|none|none|
|»» updatedAt|string(date-time)|true|none|none|
|»» location|object|false|none|위치 정보|
|»» tags|object|false|none|none|
|»» emotion|string|false|none|none|
|»» rating|object|false|none|none|
|»» blocks|[[FeedBlockDto](#schemafeedblockdto)]|true|none|none|
|»»» type|string|true|none|none|
|»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»» lat|number|true|none|none|
|»»»»» lng|number|true|none|none|
|»»»»» address|string|true|none|none|
|»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»» title|string|true|none|none|
|»»»»» type|string|true|none|none|
|»»»»» externalId|string|true|none|none|
|»»»»» year|string|false|none|none|
|»»»»» imageUrl|string|false|none|none|
|»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»» row|number|true|none|none|
|»»»» col|number|true|none|none|
|»»»» span|number|true|none|none|
|» meta|object|true|none|none|
|»» warnings|[object]|false|none|none|
|»» feedLength|number|false|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|ME|
|scope|GROUP|
|emotion|행복|
|emotion|좋음|
|emotion|만족|
|emotion|재미|
|emotion|보통|
|emotion|피곤|
|emotion|놀람|
|emotion|화남|
|emotion|슬픔|
|emotion|아픔|
|emotion|짜증|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## FeedController_getGroupFeed_v1

<a id="opIdFeedController_getGroupFeed_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/feed/groups/{groupId}?date=2026-01-28 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/feed/groups/{groupId}?date=2026-01-28 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/feed/groups/{groupId}?date=2026-01-28',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/feed/groups/{groupId}',
  params: {
  'date' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/feed/groups/{groupId}', params={
  'date': '2026-01-28'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/feed/groups/{groupId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/feed/groups/{groupId}?date=2026-01-28");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/feed/groups/{groupId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/feed/groups/{groupId}`

*그룹 피드 조회*

특정 그룹의 멤버들이 작성한 기록들을 피드로 조회합니다.

<h3 id="feedcontroller_getgroupfeed_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|groupId|path|string|true|그룹 ID|
|date|query|string|true|YYYY-MM-DD 형식의 날짜|
|tz|query|string|false|타임존 (예: Asia/Seoul). 미지정 시 서버 기본 타임존 사용 (KST)|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "postId": "1d33c5d7-f0cb-41cc-a647-907f16832fc3",
      "scope": "ME",
      "groupId": {},
      "title": "부스트캠프 회식",
      "eventAt": "2026-01-28T18:59:34.000Z",
      "createdAt": "2019-08-24T14:15:22Z",
      "updatedAt": "2019-08-24T14:15:22Z",
      "location": {
        "lat": 37.5665,
        "lng": 126.978,
        "address": "서울특별시 강남구"
      },
      "tags": [
        "회식",
        "강남"
      ],
      "emotion": [
        "행복"
      ],
      "rating": 4.5,
      "blocks": [
        {
          "type": "DATE",
          "value": {},
          "layout": {
            "row": 0,
            "col": 0,
            "span": 0
          }
        }
      ]
    }
  ],
  "meta": {
    "warnings": [],
    "feedLength": 3
  },
  "error": null
}
```

<h3 id="feedcontroller_getgroupfeed_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="feedcontroller_getgroupfeed_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[FeedCardResponseDto](#schemafeedcardresponsedto)]|true|none|none|
|»» postId|string(uuid)|true|none|none|
|»» scope|string|true|none|none|
|»» groupId|object(uuid)|false|none|none|
|»» title|string|true|none|none|
|»» eventAt|string(date-time)|true|none|none|
|»» createdAt|string(date-time)|true|none|none|
|»» updatedAt|string(date-time)|true|none|none|
|»» location|object|false|none|위치 정보|
|»» tags|object|false|none|none|
|»» emotion|string|false|none|none|
|»» rating|object|false|none|none|
|»» blocks|[[FeedBlockDto](#schemafeedblockdto)]|true|none|none|
|»»» type|string|true|none|none|
|»»» value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

*oneOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|object|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|
|»»»»» mood|string|true|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|
|»»»»» lat|number|true|none|none|
|»»»»» lng|number|true|none|none|
|»»»»» address|string|true|none|none|
|»»»»» placeName|string|false|none|none|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|
|»»»»» rating|number|true|none|Allows one decimal place.|

*xor*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»»» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|
|»»»»» title|string|true|none|none|
|»»»»» type|string|true|none|none|
|»»»»» externalId|string|true|none|none|
|»»»»» year|string|false|none|none|
|»»»»» imageUrl|string|false|none|none|
|»»»»» originalTitle|object¦null|false|none|none|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|
|»»»» row|number|true|none|none|
|»»»» col|number|true|none|none|
|»»»» span|number|true|none|none|
|» meta|object|true|none|none|
|»» warnings|[object]|false|none|none|
|»» feedLength|number|false|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|ME|
|scope|GROUP|
|emotion|행복|
|emotion|좋음|
|emotion|만족|
|emotion|재미|
|emotion|보통|
|emotion|피곤|
|emotion|놀람|
|emotion|화남|
|emotion|슬픔|
|emotion|아픔|
|emotion|짜증|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-mypage">mypage</h1>

## MyPageController_getMyProfile_v1

<a id="opIdMyPageController_getMyProfile_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/me \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/me HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/me',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/me',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/me', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/me', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/me");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/me", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/me`

*내 프로필 및 통계 조회*

로그인한 사용자의 프로필 정보와 요약 통계를 조회합니다.

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "stats": {
      "recentTags": [
        "공부",
        "운동"
      ],
      "frequentTags": [
        "술",
        "작업"
      ],
      "recentEmotions": [
        "행복",
        "슬픔"
      ],
      "frequentEmotions": [
        "행복",
        "피곤"
      ],
      "totalPosts": 150,
      "totalImages": 420,
      "frequentLocations": [
        {
          "placeName": "관악산",
          "count": 3
        }
      ],
      "monthlyCounts": [
        {
          "month": "2026-01",
          "count": 11
        }
      ]
    }
  },
  "meta": {},
  "error": null
}
```

<h3 id="mypagecontroller_getmyprofile_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="mypagecontroller_getmyprofile_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[UserSummaryResponseDto](#schemausersummaryresponsedto)|true|none|none|
|»» stats|[UserStatsDto](#schemauserstatsdto)|true|none|유저 통계 정보|
|»»» recentTags|[string]|true|none|최근 사용한 태그 명단|
|»»» frequentTags|[string]|true|none|자주 사용한 태그 명단|
|»»» recentEmotions|[string]|true|none|최근 느낀 감정 명단|
|»»» frequentEmotions|[string]|true|none|자주 느낀 감정 명단|
|»»» totalPosts|number|true|none|총 기록(게시글) 수|
|»»» totalImages|number|true|none|총 이미지 수|
|»»» frequentLocations|[[LocationStatDto](#schemalocationstatdto)]|true|none|자주 방문한 장소 TOP 5|
|»»»» placeName|string|true|none|장소명|
|»»»» count|number|true|none|방문 횟수|
|»»» monthlyCounts|[[MonthlyCountDto](#schemamonthlycountdto)]|true|none|최근 12개월 기록 수|
|»»»» month|string|true|none|월 (YYYY-MM)|
|»»»» count|number|true|none|해당 월 기록 수|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## MyPageController_updateProfile_v1

<a id="opIdMyPageController_updateProfile_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/me \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/me HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "nickname": "길동이",
  "profileImageId": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/me',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/me',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/me', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/me', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/me");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/me", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/me`

*프로필 수정*

닉네임 또는 프로필 이미지를 수정합니다.

> Body parameter

```json
{
  "nickname": "길동이",
  "profileImageId": "string"
}
```

<h3 id="mypagecontroller_updateprofile_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[UpdateMeDto](#schemaupdatemedto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "stats": {
      "recentTags": [
        "공부",
        "운동"
      ],
      "frequentTags": [
        "술",
        "작업"
      ],
      "recentEmotions": [
        "행복",
        "슬픔"
      ],
      "frequentEmotions": [
        "행복",
        "피곤"
      ],
      "totalPosts": 150,
      "totalImages": 420,
      "frequentLocations": [
        {
          "placeName": "관악산",
          "count": 3
        }
      ],
      "monthlyCounts": [
        {
          "month": "2026-01",
          "count": 11
        }
      ]
    }
  },
  "meta": {},
  "error": null
}
```

<h3 id="mypagecontroller_updateprofile_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="mypagecontroller_updateprofile_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[UserSummaryResponseDto](#schemausersummaryresponsedto)|true|none|none|
|»» stats|[UserStatsDto](#schemauserstatsdto)|true|none|유저 통계 정보|
|»»» recentTags|[string]|true|none|최근 사용한 태그 명단|
|»»» frequentTags|[string]|true|none|자주 사용한 태그 명단|
|»»» recentEmotions|[string]|true|none|최근 느낀 감정 명단|
|»»» frequentEmotions|[string]|true|none|자주 느낀 감정 명단|
|»»» totalPosts|number|true|none|총 기록(게시글) 수|
|»»» totalImages|number|true|none|총 이미지 수|
|»»» frequentLocations|[[LocationStatDto](#schemalocationstatdto)]|true|none|자주 방문한 장소 TOP 5|
|»»»» placeName|string|true|none|장소명|
|»»»» count|number|true|none|방문 횟수|
|»»» monthlyCounts|[[MonthlyCountDto](#schemamonthlycountdto)]|true|none|최근 12개월 기록 수|
|»»»» month|string|true|none|월 (YYYY-MM)|
|»»»» count|number|true|none|해당 월 기록 수|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## MyPageController_withdraw_v1

<a id="opIdMyPageController_withdraw_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /v1/me \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /v1/me HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/me',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/v1/me',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/v1/me', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/v1/me', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/me");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/v1/me", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /v1/me`

*회원 탈퇴*

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="mypagecontroller_withdraw_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="mypagecontroller_withdraw_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## MyPageController_getMySettings_v1

<a id="opIdMyPageController_getMySettings_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/me/settings \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/me/settings HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/me/settings',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/me/settings',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/me/settings', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/me/settings', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/me/settings");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/me/settings", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/me/settings`

*설정 정보 조회*

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="mypagecontroller_getmysettings_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="mypagecontroller_getmysettings_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## MyPageController_updateSettings_v1

<a id="opIdMyPageController_updateSettings_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/me/settings \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/me/settings HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "settings": {
    "theme": "dark"
  }
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/me/settings',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/me/settings',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/me/settings', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/me/settings', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/me/settings");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/me/settings", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/me/settings`

*설정 정보 수정*

> Body parameter

```json
{
  "settings": {
    "theme": "dark"
  }
}
```

<h3 id="mypagecontroller_updatesettings_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[UpdateSettingsDto](#schemaupdatesettingsdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="mypagecontroller_updatesettings_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="mypagecontroller_updatesettings_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Object](#schemaobject)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-stats">stats</h1>

## StatsController_getTagStats_v1

<a id="opIdStatsController_getTagStats_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/stats/tags \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/stats/tags HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/stats/tags',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/stats/tags',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/stats/tags', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/stats/tags', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/stats/tags");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/stats/tags", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/stats/tags`

*태그 통계*

<h3 id="statscontroller_gettagstats_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|limit|query|number|false|가져올 태그의 개수 (미지정 시 전체 반환)|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "recentTags": [
      {
        "tag": "공부",
        "count": 10
      }
    ],
    "frequentTags": [
      {
        "tag": "공부",
        "count": 10
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="statscontroller_gettagstats_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="statscontroller_gettagstats_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[TagStatsResponseDto](#schematagstatsresponsedto)|true|none|none|
|»» recentTags|[[TagCountDto](#schematagcountdto)]|true|none|최근 많이 사용한 태그 목록|
|»»» tag|string|true|none|태그 이름|
|»»» count|number|true|none|사용 횟수|
|»» frequentTags|[[TagCountDto](#schematagcountdto)]|true|none|누적 가장 많이 사용한 태그 목록|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## StatsController_getMyEmotions_v1

<a id="opIdStatsController_getMyEmotions_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/stats/emotions \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/stats/emotions HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/stats/emotions',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/stats/emotions',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/stats/emotions', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/stats/emotions', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/stats/emotions");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/stats/emotions", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/stats/emotions`

*감정 사용 통계 조회*

<h3 id="statscontroller_getmyemotions_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|limit|query|number|false|가져올 감정의 개수 (미지정 시 전체 반환)|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "emotion": "행복",
      "count": 5
    }
  ],
  "meta": {
    "totalCount": 5
  },
  "error": null
}
```

<h3 id="statscontroller_getmyemotions_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="statscontroller_getmyemotions_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[EmotionSummaryResponseDto](#schemaemotionsummaryresponsedto)]|true|none|none|
|»» emotion|string|true|none|감정 종류|
|»» count|number|true|none|해당 감정 기록 횟수|
|» meta|object|true|none|none|
|»» totalCount|number|false|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## StatsController_getStatsSummary_v1

<a id="opIdStatsController_getStatsSummary_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/stats/summary \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/stats/summary HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/stats/summary',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/stats/summary',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/stats/summary', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/stats/summary', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/stats/summary");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/stats/summary", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/stats/summary`

*유저 기록 요약*

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "streak": 5,
    "monthlyRecordingDays": 12
  },
  "meta": {},
  "error": null
}
```

<h3 id="statscontroller_getstatssummary_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="statscontroller_getstatssummary_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[StatsSummaryResponseDto](#schemastatssummaryresponsedto)|true|none|none|
|»» streak|number|true|none|연속 작성 일수|
|»» monthlyRecordingDays|number|true|none|이번달 기록한 날짜 수|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-search">search</h1>

## SearchController_search_v1

<a id="opIdSearchController_search_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/search \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/search HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "keyword": "string",
  "startDate": "2024-01-01",
  "endDate": "2024-12-31",
  "tags": [
    "string"
  ],
  "emotions": [
    "행복",
    "슬픔"
  ],
  "latitude": 0,
  "longitude": 0,
  "radius": 5
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/search',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/search',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/search', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/search', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/search");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/search", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/search`

*통합 검색*

제목, 본문, 기간, 태그, 좌표 범위 등을 기준으로 게시글을 통합 검색합니다.

> Body parameter

```json
{
  "keyword": "string",
  "startDate": "2024-01-01",
  "endDate": "2024-12-31",
  "tags": [
    "string"
  ],
  "emotions": [
    "행복",
    "슬픔"
  ],
  "latitude": 0,
  "longitude": 0,
  "radius": 5
}
```

<h3 id="searchcontroller_search_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|cursor|query|string|false|페이지네이션용 커서 (Base64 인코딩)|
|limit|query|number|false|한 번에 조회할 게시글 수 (기본: 20)|
|body|body|[SearchPostsDto](#schemasearchpostsdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "string",
        "thumbnailUrl": "string",
        "title": "string",
        "eventAt": "2019-08-24T14:15:22Z",
        "location": {},
        "snippet": "string"
      }
    ],
    "nextCursor": "string"
  },
  "meta": {},
  "error": null
}
```

<h3 id="searchcontroller_search_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="searchcontroller_search_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[PaginatedSearchResponseDto](#schemapaginatedsearchresponsedto)|true|none|none|
|»» items|[[SearchResultItemDto](#schemasearchresultitemdto)]|true|none|none|
|»»» id|string|true|none|게시글 ID|
|»»» thumbnailUrl|string|false|none|썸네일 URL|
|»»» title|string|true|none|제목|
|»»» eventAt|string(date-time)|true|none|날짜|
|»»» location|object|false|none|위치 정보|
|»»» snippet|string|false|none|내용 요약 (snippet)|
|»» nextCursor|string|false|none|다음 페이지용 커서|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## SearchController_getRecentSearches_v1

<a id="opIdSearchController_getRecentSearches_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/search/recent \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/search/recent HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/search/recent',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/search/recent',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/search/recent', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/search/recent', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/search/recent");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/search/recent", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/search/recent`

*최근 검색어*

로그인한 사용자의 최근 검색 키워드 목록을 가져옵니다.

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "keywords": [
      "string"
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="searchcontroller_getrecentsearches_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="searchcontroller_getrecentsearches_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[RecentSearchKeywordsResponseDto](#schemarecentsearchkeywordsresponsedto)|true|none|none|
|»» keywords|[string]|true|none|최근 검색어 목록|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## SearchController_getFrequentTags_v1

<a id="opIdSearchController_getFrequentTags_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/search/tags/stats \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/search/tags/stats HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/search/tags/stats',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/search/tags/stats',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/search/tags/stats', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/search/tags/stats', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/search/tags/stats");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/search/tags/stats", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/search/tags/stats`

*인기 태그 통계*

사용자가 본인 게시글에서 가장 자주 사용한 태그 통계를 조회합니다.

<h3 id="searchcontroller_getfrequenttags_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|limit|query|number|false|조회할 태그 개수 (기본: 10)|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "tags": [
      "string"
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="searchcontroller_getfrequenttags_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="searchcontroller_getfrequenttags_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[FrequentTagsResponseDto](#schemafrequenttagsresponsedto)|true|none|none|
|»» tags|[string]|true|none|자주 쓰는 태그 목록|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-map">map</h1>

## MapController_getPosts_v1

<a id="opIdMapController_getPosts_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/map/posts?scope=personal&minLat=0&minLng=0&maxLat=0&maxLng=0 \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/map/posts?scope=personal&minLat=0&minLng=0&maxLat=0&maxLng=0 HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/map/posts?scope=personal&minLat=0&minLng=0&maxLat=0&maxLng=0',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/map/posts',
  params: {
  'scope' => 'string',
'minLat' => 'number',
'minLng' => 'number',
'maxLat' => 'number',
'maxLng' => 'number'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/map/posts', params={
  'scope': 'personal',  'minLat': '0',  'minLng': '0',  'maxLat': '0',  'maxLng': '0'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/map/posts', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/map/posts?scope=personal&minLat=0&minLng=0&maxLat=0&maxLng=0");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/map/posts", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/map/posts`

*지도 기반 게시글 조회*

좌표(latitude, longitude)와 반경(radius)을 기준으로 현재 위치 주변의 게시글 목록을 조회합니다. scope에 따라 본인, 그룹, 전체 공개 글을 필터링할 수 있습니다.

<h3 id="mapcontroller_getposts_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|scope|query|string|true|조회 범위 (personal: 내 기록, group: 그룹 기록)|
|groupId|query|string|false|그룹 ID (scope이 group인 경우 필수)|
|minLat|query|number|true|bbox 최소 위도|
|minLng|query|number|true|bbox 최소 경도|
|maxLat|query|number|true|bbox 최대 위도|
|maxLng|query|number|true|bbox 최대 경도|
|from|query|string|false|시작 날짜 (YYYY-MM-DD)|
|to|query|string|false|종료 날짜 (YYYY-MM-DD)|
|tags|query|string|false|태그 목록 (쉼표 구분)|
|emotions|query|string|false|감정 목록 (쉼표 구분)|
|cursor|query|string|false|페이지네이션 커서|
|limit|query|number|false|페이지당 개수|

#### Enumerated Values

|Parameter|Value|
|---|---|
|scope|personal|
|scope|group|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "string",
        "lat": 0,
        "lng": 0,
        "title": "string",
        "thumbnailMediaId": {},
        "createdAt": "2019-08-24T14:15:22Z",
        "tags": [
          "string"
        ],
        "emotion": [
          "string"
        ],
        "placeName": {}
      }
    ],
    "hasNextPage": true,
    "nextCursor": {}
  },
  "meta": {},
  "error": null
}
```

<h3 id="mapcontroller_getposts_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="mapcontroller_getposts_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[PaginatedMapPostsResponseDto](#schemapaginatedmappostsresponsedto)|true|none|none|
|»» items|[[MapPostItemDto](#schemamappostitemdto)]|true|none|none|
|»»» id|string|true|none|게시글 ID|
|»»» lat|number|true|none|위도|
|»»» lng|number|true|none|경도|
|»»» title|string|true|none|제목|
|»»» thumbnailMediaId|object|false|none|썸네일 미디어 ID|
|»»» createdAt|string(date-time)|true|none|생성일/이벤트일|
|»»» tags|[string]|true|none|태그 목록|
|»»» emotion|[string]|false|none|감정 목록|
|»»» placeName|object¦null|false|none|장소명|
|»» hasNextPage|boolean|true|none|다음 페이지 여부|
|»» nextCursor|object¦null|true|none|다음 페이지용 커서|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-templates">templates</h1>

## TemplateController_findAll_v1

<a id="opIdTemplateController_findAll_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/templates?scope=SYSTEM \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/templates?scope=SYSTEM HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/templates?scope=SYSTEM',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/templates',
  params: {
  'scope' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/templates', params={
  'scope': 'SYSTEM'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/templates', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/templates?scope=SYSTEM");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/templates", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/templates`

*템플릿 목록 조회*

scope에 따라 시스템, 개인, 또는 그룹 템플릿 목록을 조회합니다.

<h3 id="templatecontroller_findall_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|scope|query|string|true|조회할 범위|
|groupId|query|string|false|그룹 ID (scope이 GROUP인 경우 필수)|

#### Enumerated Values

|Parameter|Value|
|---|---|
|scope|SYSTEM|
|scope|ME|
|scope|GROUP|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "title": "기본 일상",
      "description": "가장 표준적인 기록 구성",
      "scope": "ME",
      "ownerUserId": "uuid",
      "groupId": "uuid",
      "blocks": [
        {
          "type": "DATE",
          "layout": {
            "row": 1,
            "col": 1,
            "span": 2
          }
        }
      ],
      "createdAt": "2019-08-24T14:15:22Z",
      "updatedAt": "2019-08-24T14:15:22Z"
    }
  ],
  "meta": {},
  "error": null
}
```

<h3 id="templatecontroller_findall_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="templatecontroller_findall_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[TemplateResponseDto](#schematemplateresponsedto)]|true|none|none|
|»» id|string|true|none|템플릿 ID|
|»» title|string|true|none|템플릿 제목|
|»» description|string|false|none|템플릿 설명|
|»» scope|string|true|none|템플릿 범위|
|»» ownerUserId|string|false|none|소유자 ID|
|»» groupId|string|false|none|그룹 ID|
|»» blocks|[[TemplateBlockDto](#schematemplateblockdto)]|true|none|구성 블록 목록|
|»»» type|string|true|none|블록 타입|
|»»» layout|[TemplateBlockLayoutDto](#schematemplateblocklayoutdto)|true|none|레이아웃 정보|
|»»»» row|number|true|none|시작 행 (1부터 시작)|
|»»»» col|number|true|none|시작 열 (1부터 시작)|
|»»»» span|number|true|none|가로 너비 (칸 수)|
|»» createdAt|string(date-time)|true|none|생성일|
|»» updatedAt|string(date-time)|true|none|수정일|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|SYSTEM|
|scope|ME|
|scope|GROUP|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## TemplateController_create_v1

<a id="opIdTemplateController_create_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/templates \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/templates HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "title": "기본 일상",
  "description": "가장 표준적인 기록 구성",
  "scope": "ME",
  "groupId": "uuid",
  "blocks": [
    {
      "type": "DATE",
      "layout": {
        "row": 1,
        "col": 1,
        "span": 2
      }
    }
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/templates',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/templates',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/templates', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/templates', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/templates");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/templates", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/templates`

*템플릿 생성*

> Body parameter

```json
{
  "title": "기본 일상",
  "description": "가장 표준적인 기록 구성",
  "scope": "ME",
  "groupId": "uuid",
  "blocks": [
    {
      "type": "DATE",
      "layout": {
        "row": 1,
        "col": 1,
        "span": 2
      }
    }
  ]
}
```

<h3 id="templatecontroller_create_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CreateTemplateDto](#schemacreatetemplatedto)|true|none|

> Example responses

> 201 Response

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "title": "기본 일상",
    "description": "가장 표준적인 기록 구성",
    "scope": "ME",
    "ownerUserId": "uuid",
    "groupId": "uuid",
    "blocks": [
      {
        "type": "DATE",
        "layout": {
          "row": 1,
          "col": 1,
          "span": 2
        }
      }
    ],
    "createdAt": "2019-08-24T14:15:22Z",
    "updatedAt": "2019-08-24T14:15:22Z"
  },
  "meta": {},
  "error": null
}
```

<h3 id="templatecontroller_create_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|Inline|

<h3 id="templatecontroller_create_v1-responseschema">Response Schema</h3>

Status Code **201**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[TemplateResponseDto](#schematemplateresponsedto)|true|none|none|
|»» id|string|true|none|템플릿 ID|
|»» title|string|true|none|템플릿 제목|
|»» description|string|false|none|템플릿 설명|
|»» scope|string|true|none|템플릿 범위|
|»» ownerUserId|string|false|none|소유자 ID|
|»» groupId|string|false|none|그룹 ID|
|»» blocks|[[TemplateBlockDto](#schematemplateblockdto)]|true|none|구성 블록 목록|
|»»» type|string|true|none|블록 타입|
|»»» layout|[TemplateBlockLayoutDto](#schematemplateblocklayoutdto)|true|none|레이아웃 정보|
|»»»» row|number|true|none|시작 행 (1부터 시작)|
|»»»» col|number|true|none|시작 열 (1부터 시작)|
|»»»» span|number|true|none|가로 너비 (칸 수)|
|»» createdAt|string(date-time)|true|none|생성일|
|»» updatedAt|string(date-time)|true|none|수정일|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|SYSTEM|
|scope|ME|
|scope|GROUP|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## TemplateController_update_v1

<a id="opIdTemplateController_update_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /v1/templates/{templateId} \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PATCH /v1/templates/{templateId} HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "title": "수정된 템플릿",
  "description": "수정된 설명",
  "blocks": [
    {
      "type": "DATE",
      "layout": {
        "row": 1,
        "col": 1,
        "span": 2
      }
    }
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/templates/{templateId}',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.patch '/v1/templates/{templateId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.patch('/v1/templates/{templateId}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/v1/templates/{templateId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/templates/{templateId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/v1/templates/{templateId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /v1/templates/{templateId}`

*템플릿 수정*

> Body parameter

```json
{
  "title": "수정된 템플릿",
  "description": "수정된 설명",
  "blocks": [
    {
      "type": "DATE",
      "layout": {
        "row": 1,
        "col": 1,
        "span": 2
      }
    }
  ]
}
```

<h3 id="templatecontroller_update_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|templateId|path|string|true|none|
|body|body|[UpdateTemplateDto](#schemaupdatetemplatedto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "title": "기본 일상",
    "description": "가장 표준적인 기록 구성",
    "scope": "ME",
    "ownerUserId": "uuid",
    "groupId": "uuid",
    "blocks": [
      {
        "type": "DATE",
        "layout": {
          "row": 1,
          "col": 1,
          "span": 2
        }
      }
    ],
    "createdAt": "2019-08-24T14:15:22Z",
    "updatedAt": "2019-08-24T14:15:22Z"
  },
  "meta": {},
  "error": null
}
```

<h3 id="templatecontroller_update_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="templatecontroller_update_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[TemplateResponseDto](#schematemplateresponsedto)|true|none|none|
|»» id|string|true|none|템플릿 ID|
|»» title|string|true|none|템플릿 제목|
|»» description|string|false|none|템플릿 설명|
|»» scope|string|true|none|템플릿 범위|
|»» ownerUserId|string|false|none|소유자 ID|
|»» groupId|string|false|none|그룹 ID|
|»» blocks|[[TemplateBlockDto](#schematemplateblockdto)]|true|none|구성 블록 목록|
|»»» type|string|true|none|블록 타입|
|»»» layout|[TemplateBlockLayoutDto](#schematemplateblocklayoutdto)|true|none|레이아웃 정보|
|»»»» row|number|true|none|시작 행 (1부터 시작)|
|»»»» col|number|true|none|시작 열 (1부터 시작)|
|»»»» span|number|true|none|가로 너비 (칸 수)|
|»» createdAt|string(date-time)|true|none|생성일|
|»» updatedAt|string(date-time)|true|none|수정일|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|SYSTEM|
|scope|ME|
|scope|GROUP|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## TemplateController_remove_v1

<a id="opIdTemplateController_remove_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /v1/templates/{templateId} \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /v1/templates/{templateId} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/templates/{templateId}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/v1/templates/{templateId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/v1/templates/{templateId}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/v1/templates/{templateId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/templates/{templateId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/v1/templates/{templateId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /v1/templates/{templateId}`

*템플릿 삭제*

<h3 id="templatecontroller_remove_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|templateId|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

<h3 id="templatecontroller_remove_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="templatecontroller_remove_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[Boolean](#schemaboolean)|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-media">media</h1>

## MediaController_presign_v1

<a id="opIdMediaController_presign_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/media/presign \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/media/presign HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "files": [
    {
      "contentType": "image/png",
      "size": 1024,
      "width": 1200,
      "height": 800
    }
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/media/presign',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/media/presign',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/media/presign', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/media/presign', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/media/presign");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/media/presign", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/media/presign`

> Body parameter

```json
{
  "files": [
    {
      "contentType": "image/png",
      "size": 1024,
      "width": 1200,
      "height": 800
    }
  ]
}
```

<h3 id="mediacontroller_presign_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[MediaPresignRequestDto](#schemamediapresignrequestdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
        "method": "PUT",
        "uploadUrl": "string",
        "expiresAt": "2026-01-27T12:34:56.000Z"
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="mediacontroller_presign_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Returns presigned upload URLs for media assets.|Inline|

<h3 id="mediacontroller_presign_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[MediaPresignResponseDto](#schemamediapresignresponsedto)|true|none|none|
|»» items|[[MediaPresignItemDto](#schemamediapresignitemdto)]|true|none|none|
|»»» mediaId|string(uuid)|true|none|none|
|»»» method|string|true|none|none|
|»»» uploadUrl|string|true|none|none|
|»»» expiresAt|string|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## MediaController_complete_v1

<a id="opIdMediaController_complete_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/media/complete \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/media/complete HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "mediaIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/media/complete',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/media/complete',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/media/complete', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/media/complete', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/media/complete");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/media/complete", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/media/complete`

> Body parameter

```json
{
  "mediaIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ]
}
```

<h3 id="mediacontroller_complete_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[MediaCompleteRequestDto](#schemamediacompleterequestdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "successIds": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "failed": [
      {
        "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
        "reason": "NOT_FOUND"
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="mediacontroller_complete_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Confirms uploads and records object metadata.|Inline|

<h3 id="mediacontroller_complete_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[MediaCompleteResponseDto](#schemamediacompleteresponsedto)|true|none|none|
|»» successIds|[string]|true|none|none|
|»» failed|[[MediaCompleteFailureDto](#schemamediacompletefailuredto)]|true|none|none|
|»»» mediaId|string(uuid)|true|none|none|
|»»» reason|string|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|reason|NOT_FOUND|
|reason|FORBIDDEN|
|reason|NOT_FOUND_IN_STORAGE|
|reason|HEAD_FAILED|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## MediaController_resolveBatch_v1

<a id="opIdMediaController_resolveBatch_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/media/resolve \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/media/resolve HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "mediaIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "draftId": "dfb8a430-52c9-4ba8-8878-6bd070da9488"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/media/resolve',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/media/resolve',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/media/resolve', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/media/resolve', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/media/resolve");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/media/resolve", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/media/resolve`

> Body parameter

```json
{
  "mediaIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "draftId": "dfb8a430-52c9-4ba8-8878-6bd070da9488"
}
```

<h3 id="mediacontroller_resolvebatch_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[MediaResolveRequestDto](#schemamediaresolverequestdto)|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
        "url": "string",
        "expiresAt": "2026-01-27T12:34:56.000Z"
      }
    ],
    "failed": [
      {
        "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
        "reason": "NOT_FOUND"
      }
    ]
  },
  "meta": {},
  "error": null
}
```

<h3 id="mediacontroller_resolvebatch_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Returns presigned GET URLs for media assets.|Inline|

<h3 id="mediacontroller_resolvebatch_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[MediaResolveResponseDto](#schemamediaresolveresponsedto)|true|none|none|
|»» items|[[MediaResolveItemDto](#schemamediaresolveitemdto)]|true|none|none|
|»»» mediaId|string(uuid)|true|none|none|
|»»» url|string|true|none|none|
|»»» expiresAt|string|true|none|none|
|»» failed|[[MediaResolveFailureDto](#schemamediaresolvefailuredto)]|true|none|none|
|»»» mediaId|string(uuid)|true|none|none|
|»»» reason|string|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|reason|NOT_FOUND|
|reason|FORBIDDEN|
|reason|NOT_READY|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## MediaController_resolveSingle_v1

<a id="opIdMediaController_resolveSingle_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/media/{mediaId}/url?draftId=string \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/media/{mediaId}/url?draftId=string HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/media/{mediaId}/url?draftId=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/media/{mediaId}/url',
  params: {
  'draftId' => 'string'
}, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/media/{mediaId}/url', params={
  'draftId': 'string'
}, headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/media/{mediaId}/url', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/media/{mediaId}/url?draftId=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/media/{mediaId}/url", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/media/{mediaId}/url`

<h3 id="mediacontroller_resolvesingle_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|mediaId|path|string|true|none|
|draftId|query|string|true|none|

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": {
    "url": "string",
    "expiresAt": "2026-01-27T12:34:56.000Z"
  },
  "meta": {},
  "error": null
}
```

<h3 id="mediacontroller_resolvesingle_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Returns a presigned GET URL for a media asset.|Inline|

<h3 id="mediacontroller_resolvesingle_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[MediaResolveSingleResponseDto](#schemamediaresolvesingleresponsedto)|true|none|none|
|»» url|string|true|none|none|
|»» expiresAt|string|true|none|none|
|» meta|object|true|none|none|
|» error|null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

<h1 id="ittda-api-trash">trash</h1>

## TrashController_getTrashPosts_v1

<a id="opIdTrashController_getTrashPosts_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /v1/trash/posts \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET /v1/trash/posts HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/trash/posts',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json',
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.get '/v1/trash/posts',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {access-token}'
}

r = requests.get('/v1/trash/posts', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/v1/trash/posts', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/trash/posts");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/v1/trash/posts", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /v1/trash/posts`

*휴지통 목록 조회*

현재 사용자가 삭제한 게시글 목록을 조회합니다.

> Example responses

> 200 Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "title": "string",
      "scope": "PERSONAL",
      "deletedAt": "2019-08-24T14:15:22Z",
      "groupId": {},
      "thumbnailUrl": {}
    }
  ],
  "meta": {},
  "error": null
}
```

<h3 id="trashcontroller_gettrashposts_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="trashcontroller_gettrashposts_v1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» data|[[TrashPostResponseDto](#schematrashpostresponsedto)]|true|none|none|
|»» id|string|true|none|게시글 ID|
|»» title|string|true|none|제목|
|»» scope|string|true|none|공개 범위|
|»» deletedAt|string(date-time)|true|none|삭제된 일시|
|»» groupId|object¦null|true|none|그룹 ID|
|»» thumbnailUrl|object¦null|true|none|썸네일 URL|
|» meta|object|true|none|none|
|» error|null|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## TrashController_restorePost_v1

<a id="opIdTrashController_restorePost_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /v1/trash/posts/{postId}/restore \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST /v1/trash/posts/{postId}/restore HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/trash/posts/{postId}/restore',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.post '/v1/trash/posts/{postId}/restore',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.post('/v1/trash/posts/{postId}/restore', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/v1/trash/posts/{postId}/restore', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/trash/posts/{postId}/restore");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/v1/trash/posts/{postId}/restore", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /v1/trash/posts/{postId}/restore`

*게시글 복구*

휴지통에 있는 특정 게시글을 복구합니다.

<h3 id="trashcontroller_restorepost_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|postId|path|string|true|복구할 게시글 ID|

<h3 id="trashcontroller_restorepost_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|복구 성공|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## TrashController_hardDeletePost_v1

<a id="opIdTrashController_hardDeletePost_v1"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /v1/trash/posts/{postId} \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE /v1/trash/posts/{postId} HTTP/1.1

```

```javascript

const headers = {
  'Authorization':'Bearer {access-token}'
};

fetch('/v1/trash/posts/{postId}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Authorization' => 'Bearer {access-token}'
}

result = RestClient.delete '/v1/trash/posts/{postId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Authorization': 'Bearer {access-token}'
}

r = requests.delete('/v1/trash/posts/{postId}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Authorization' => 'Bearer {access-token}',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/v1/trash/posts/{postId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/v1/trash/posts/{postId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Authorization": []string{"Bearer {access-token}"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/v1/trash/posts/{postId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /v1/trash/posts/{postId}`

*게시글 완전 삭제*

휴지통에 있는 게시글을 영구적으로 삭제합니다. 복구가 불가능합니다.

<h3 id="trashcontroller_harddeletepost_v1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|postId|path|string|true|영구 삭제할 게시글 ID|

<h3 id="trashcontroller_harddeletepost_v1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|삭제 성공|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

# Schemas

<h2 id="tocS_MoodValueDto">MoodValueDto</h2>
<!-- backwards compatibility -->
<a id="schemamoodvaluedto"></a>
<a id="schema_MoodValueDto"></a>
<a id="tocSmoodvaluedto"></a>
<a id="tocsmoodvaluedto"></a>

```json
{
  "mood": "행복"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mood|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|mood|행복|
|mood|좋음|
|mood|만족|
|mood|재미|
|mood|보통|
|mood|피곤|
|mood|놀람|
|mood|화남|
|mood|슬픔|
|mood|아픔|
|mood|짜증|

<h2 id="tocS_LocationValueDto">LocationValueDto</h2>
<!-- backwards compatibility -->
<a id="schemalocationvaluedto"></a>
<a id="schema_LocationValueDto"></a>
<a id="tocSlocationvaluedto"></a>
<a id="tocslocationvaluedto"></a>

```json
{
  "lat": 0,
  "lng": 0,
  "address": "string",
  "placeName": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|lat|number|true|none|none|
|lng|number|true|none|none|
|address|string|true|none|none|
|placeName|string|false|none|none|

<h2 id="tocS_RatingValueDto">RatingValueDto</h2>
<!-- backwards compatibility -->
<a id="schemaratingvaluedto"></a>
<a id="schema_RatingValueDto"></a>
<a id="tocSratingvaluedto"></a>
<a id="tocsratingvaluedto"></a>

```json
{
  "rating": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|rating|number|true|none|Allows one decimal place.|

<h2 id="tocS_MediaValueDto">MediaValueDto</h2>
<!-- backwards compatibility -->
<a id="schemamediavaluedto"></a>
<a id="schema_MediaValueDto"></a>
<a id="tocSmediavaluedto"></a>
<a id="tocsmediavaluedto"></a>

```json
{
  "title": "string",
  "type": "string",
  "externalId": "string",
  "year": "string",
  "imageUrl": "string",
  "originalTitle": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|title|string|true|none|none|
|type|string|true|none|none|
|externalId|string|true|none|none|
|year|string|false|none|none|
|imageUrl|string|false|none|none|
|originalTitle|object¦null|false|none|none|

<h2 id="tocS_BlockLayoutDto">BlockLayoutDto</h2>
<!-- backwards compatibility -->
<a id="schemablocklayoutdto"></a>
<a id="schema_BlockLayoutDto"></a>
<a id="tocSblocklayoutdto"></a>
<a id="tocsblocklayoutdto"></a>

```json
{
  "row": 0,
  "col": 0,
  "span": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|row|number|true|none|none|
|col|number|true|none|none|
|span|number|true|none|none|

<h2 id="tocS_PostBlockDto">PostBlockDto</h2>
<!-- backwards compatibility -->
<a id="schemapostblockdto"></a>
<a id="schema_PostBlockDto"></a>
<a id="tocSpostblockdto"></a>
<a id="tocspostblockdto"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "type": "DATE",
  "value": {},
  "layout": {
    "row": 0,
    "col": 0,
    "span": 0
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|false|none|none|
|type|string|true|none|none|
|value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

oneOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|

<h2 id="tocS_PostContributorDto">PostContributorDto</h2>
<!-- backwards compatibility -->
<a id="schemapostcontributordto"></a>
<a id="schema_PostContributorDto"></a>
<a id="tocSpostcontributordto"></a>
<a id="tocspostcontributordto"></a>

```json
{
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "role": "AUTHOR",
  "nickname": "string",
  "groupNickname": {},
  "profileImageId": {},
  "groupProfileImageId": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|userId|string(uuid)|true|none|none|
|role|string|true|none|none|
|nickname|string|false|none|none|
|groupNickname|object|false|none|none|
|profileImageId|object(uuid)|false|none|none|
|groupProfileImageId|object(uuid)|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|role|AUTHOR|
|role|EDITOR|
|role|VIEWER|

<h2 id="tocS_PostDetailDto">PostDetailDto</h2>
<!-- backwards compatibility -->
<a id="schemapostdetaildto"></a>
<a id="schema_PostDetailDto"></a>
<a id="tocSpostdetaildto"></a>
<a id="tocspostdetaildto"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "scope": "PERSONAL",
  "ownerUserId": "283eeac5-beea-465a-80a5-763009480d0f",
  "groupId": {},
  "title": "string",
  "createdAt": "2019-08-24T14:15:22Z",
  "updatedAt": "2019-08-24T14:15:22Z",
  "blocks": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "type": "DATE",
      "value": {},
      "layout": {
        "row": 0,
        "col": 0,
        "span": 0
      }
    }
  ],
  "contributors": [
    {
      "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
      "role": "AUTHOR",
      "nickname": "string",
      "groupNickname": {},
      "profileImageId": {},
      "groupProfileImageId": {}
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|none|none|
|scope|string|true|none|none|
|ownerUserId|string(uuid)|true|none|none|
|groupId|object(uuid)|false|none|none|
|title|string|true|none|none|
|createdAt|string(date-time)|true|none|none|
|updatedAt|string(date-time)|true|none|none|
|blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|
|contributors|[[PostContributorDto](#schemapostcontributordto)]|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|

<h2 id="tocS_EditPostDto">EditPostDto</h2>
<!-- backwards compatibility -->
<a id="schemaeditpostdto"></a>
<a id="schema_EditPostDto"></a>
<a id="tocSeditpostdto"></a>
<a id="tocseditpostdto"></a>

```json
{
  "title": "string",
  "thumbnailMediaId": "f5483741-a716-4c51-87f4-b383a79237c8",
  "blocks": [
    {
      "type": "DATE",
      "value": {
        "date": "2025-01-14"
      },
      "layout": {
        "row": 1,
        "col": 1,
        "span": 1
      }
    },
    {
      "type": "TIME",
      "value": {
        "time": "13:30"
      },
      "layout": {
        "row": 1,
        "col": 2,
        "span": 1
      }
    },
    {
      "type": "TEXT",
      "value": {
        "text": "본문"
      },
      "layout": {
        "row": 2,
        "col": 1,
        "span": 2
      }
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|title|string|true|none|none|
|thumbnailMediaId|string(uuid)|false|none|none|
|blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|

<h2 id="tocS_CreatePostDto">CreatePostDto</h2>
<!-- backwards compatibility -->
<a id="schemacreatepostdto"></a>
<a id="schema_CreatePostDto"></a>
<a id="tocScreatepostdto"></a>
<a id="tocscreatepostdto"></a>

```json
{
  "scope": "PERSONAL",
  "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",
  "title": "string",
  "thumbnailMediaId": "f5483741-a716-4c51-87f4-b383a79237c8",
  "blocks": [
    {
      "type": "DATE",
      "value": {
        "date": "2025-01-14"
      },
      "layout": {
        "row": 1,
        "col": 1,
        "span": 1
      }
    },
    {
      "type": "TIME",
      "value": {
        "time": "13:30"
      },
      "layout": {
        "row": 1,
        "col": 2,
        "span": 1
      }
    },
    {
      "type": "TEXT",
      "value": {
        "text": "본문"
      },
      "layout": {
        "row": 2,
        "col": 1,
        "span": 2
      }
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|scope|string|true|none|none|
|groupId|string(uuid)|false|none|none|
|title|string|true|none|none|
|thumbnailMediaId|string(uuid)|false|none|none|
|blocks|[[PostBlockDto](#schemapostblockdto)]|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|

<h2 id="tocS_DraftEntryResponseDto">DraftEntryResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemadraftentryresponsedto"></a>
<a id="schema_DraftEntryResponseDto"></a>
<a id="tocSdraftentryresponsedto"></a>
<a id="tocsdraftentryresponsedto"></a>

```json
{
  "url": "/groups/{groupId}/posts/{draftId}/edit"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|url|string|true|none|none|

<h2 id="tocS_DraftSnapshotResponseDto">DraftSnapshotResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemadraftsnapshotresponsedto"></a>
<a id="schema_DraftSnapshotResponseDto"></a>
<a id="tocSdraftsnapshotresponsedto"></a>
<a id="tocsdraftsnapshotresponsedto"></a>

```json
{
  "snapshot": {
    "scope": "PERSONAL",
    "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",
    "title": "string",
    "thumbnailMediaId": "f5483741-a716-4c51-87f4-b383a79237c8",
    "blocks": [
      {
        "type": "DATE",
        "value": {
          "date": "2025-01-14"
        },
        "layout": {
          "row": 1,
          "col": 1,
          "span": 1
        }
      },
      {
        "type": "TIME",
        "value": {
          "time": "13:30"
        },
        "layout": {
          "row": 1,
          "col": 2,
          "span": 1
        }
      },
      {
        "type": "TEXT",
        "value": {
          "text": "본문"
        },
        "layout": {
          "row": 2,
          "col": 1,
          "span": 2
        }
      }
    ]
  },
  "version": 0,
  "ownerActorId": "7489ec5e-dd90-4fe5-bb3a-4656813837ab"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|snapshot|[CreatePostDto](#schemacreatepostdto)|true|none|none|
|version|number|true|none|none|
|ownerActorId|string(uuid)|true|none|none|

<h2 id="tocS_PublishDraftDto">PublishDraftDto</h2>
<!-- backwards compatibility -->
<a id="schemapublishdraftdto"></a>
<a id="schema_PublishDraftDto"></a>
<a id="tocSpublishdraftdto"></a>
<a id="tocspublishdraftdto"></a>

```json
{
  "draftId": "dfb8a430-52c9-4ba8-8878-6bd070da9488",
  "draftVersion": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|draftId|string(uuid)|true|none|none|
|draftVersion|number|true|none|none|

<h2 id="tocS_Object">Object</h2>
<!-- backwards compatibility -->
<a id="schemaobject"></a>
<a id="schema_Object"></a>
<a id="tocSobject"></a>
<a id="tocsobject"></a>

```json
{}

```

### Properties

*None*

<h2 id="tocS_DevTokenRequestDto">DevTokenRequestDto</h2>
<!-- backwards compatibility -->
<a id="schemadevtokenrequestdto"></a>
<a id="schema_DevTokenRequestDto"></a>
<a id="tocSdevtokenrequestdto"></a>
<a id="tocsdevtokenrequestdto"></a>

```json
{
  "provider": "kakao",
  "providerId": "dev-user-001",
  "nickname": "dev-user",
  "email": "dev@example.com"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|provider|string|false|none|none|
|providerId|string|false|none|none|
|nickname|string|false|none|none|
|email|string|false|none|none|

<h2 id="tocS_MonthRecordResponseDto">MonthRecordResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemamonthrecordresponsedto"></a>
<a id="schema_MonthRecordResponseDto"></a>
<a id="tocSmonthrecordresponsedto"></a>
<a id="tocsmonthrecordresponsedto"></a>

```json
{
  "month": "2026-01",
  "count": 10,
  "coverAssetId": "123e4567-e89b-12d3-a456-426614174000",
  "latestTitle": "오늘의 일기",
  "latestLocation": "관악산"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|month|string|true|none|월 (YYYY-MM 형식)|
|count|number|true|none|해당 월의 전체 기록 수|
|coverAssetId|object¦null|true|none|커버 이미지 Asset ID|
|latestTitle|string|true|none|최신 기록 제목|
|latestLocation|object¦null|true|none|최신 기록 위치 (장소명)|

<h2 id="tocS_UpdateMonthCoverBodyDto">UpdateMonthCoverBodyDto</h2>
<!-- backwards compatibility -->
<a id="schemaupdatemonthcoverbodydto"></a>
<a id="schema_UpdateMonthCoverBodyDto"></a>
<a id="tocSupdatemonthcoverbodydto"></a>
<a id="tocsupdatemonthcoverbodydto"></a>

```json
{
  "coverAssetId": "123e4567-e89b-12d3-a456-426614174000",
  "sourcePostId": "123e4567-e89b-12d3-a456-426614174000"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|coverAssetId|string|true|none|변경할 커버 이미지 Asset ID|
|sourcePostId|string|true|none|커버 이미지의 원본 게시글 ID|

<h2 id="tocS_DayRecordResponseDto">DayRecordResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemadayrecordresponsedto"></a>
<a id="schema_DayRecordResponseDto"></a>
<a id="tocSdayrecordresponsedto"></a>
<a id="tocsdayrecordresponsedto"></a>

```json
{
  "date": "2026-01-15",
  "postCount": 2,
  "coverAssetId": "888e4567-e89b-12d3-a456-426614174000",
  "latestPostTitle": "맛있는 점심",
  "latestPlaceName": "마루아라"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|date|string|true|none|날짜 (YYYY-MM-DD 형식)|
|postCount|number|true|none|해당 일의 전체 기록 수|
|coverAssetId|object¦null|true|none|커버 이미지 Asset ID|
|latestPostTitle|string|true|none|최신 기록 제목|
|latestPlaceName|object¦null|true|none|최신 기록 위치 (장소명)|

<h2 id="tocS_String">String</h2>
<!-- backwards compatibility -->
<a id="schemastring"></a>
<a id="schema_String"></a>
<a id="tocSstring"></a>
<a id="tocsstring"></a>

```json
{}

```

### Properties

*None*

<h2 id="tocS_UserCoverCandidateItemDto">UserCoverCandidateItemDto</h2>
<!-- backwards compatibility -->
<a id="schemausercovercandidateitemdto"></a>
<a id="schema_UserCoverCandidateItemDto"></a>
<a id="tocSusercovercandidateitemdto"></a>
<a id="tocsusercovercandidateitemdto"></a>

```json
{
  "mediaId": "uuid",
  "postId": "uuid",
  "postTitle": "부산 여행 1일차",
  "eventAt": "2026-01-14T18:30:00Z",
  "width": 1080,
  "height": 1350,
  "mimeType": "image/jpeg"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mediaId|string|true|none|Media Asset ID|
|postId|string|true|none|게시글 ID|
|postTitle|string|true|none|게시글 제목|
|eventAt|string(date-time)|true|none|기록 일시|
|width|number|false|none|이미지 너비|
|height|number|false|none|이미지 높이|
|mimeType|string|false|none|MIME 타입|

<h2 id="tocS_UserCoverCandidateSectionDto">UserCoverCandidateSectionDto</h2>
<!-- backwards compatibility -->
<a id="schemausercovercandidatesectiondto"></a>
<a id="schema_UserCoverCandidateSectionDto"></a>
<a id="tocSusercovercandidatesectiondto"></a>
<a id="tocsusercovercandidatesectiondto"></a>

```json
{
  "date": "2026-01-14",
  "items": [
    {
      "mediaId": "uuid",
      "postId": "uuid",
      "postTitle": "부산 여행 1일차",
      "eventAt": "2026-01-14T18:30:00Z",
      "width": 1080,
      "height": 1350,
      "mimeType": "image/jpeg"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|date|string|true|none|날짜|
|items|[[UserCoverCandidateItemDto](#schemausercovercandidateitemdto)]|true|none|none|

<h2 id="tocS_UserCoverPageInfoDto">UserCoverPageInfoDto</h2>
<!-- backwards compatibility -->
<a id="schemausercoverpageinfodto"></a>
<a id="schema_UserCoverPageInfoDto"></a>
<a id="tocSusercoverpageinfodto"></a>
<a id="tocsusercoverpageinfodto"></a>

```json
{
  "hasNext": false,
  "nextCursor": null
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|hasNext|boolean|true|none|다음 페이지 존재 여부|
|nextCursor|object¦null|true|none|다음 페이지 커서|

<h2 id="tocS_UserCoverCandidatesResponseDto">UserCoverCandidatesResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemausercovercandidatesresponsedto"></a>
<a id="schema_UserCoverCandidatesResponseDto"></a>
<a id="tocSusercovercandidatesresponsedto"></a>
<a id="tocsusercovercandidatesresponsedto"></a>

```json
{
  "userId": "user_123456",
  "sections": [
    {
      "date": "2026-01-14",
      "items": [
        {
          "mediaId": "uuid",
          "postId": "uuid",
          "postTitle": "부산 여행 1일차",
          "eventAt": "2026-01-14T18:30:00Z",
          "width": 1080,
          "height": 1350,
          "mimeType": "image/jpeg"
        }
      ]
    }
  ],
  "pageInfo": {
    "hasNext": false,
    "nextCursor": null
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|userId|string|true|none|사용자 ID|
|sections|[[UserCoverCandidateSectionDto](#schemausercovercandidatesectiondto)]|true|none|none|
|pageInfo|[UserCoverPageInfoDto](#schemausercoverpageinfodto)|true|none|none|

<h2 id="tocS_GuestResponseDto">GuestResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemaguestresponsedto"></a>
<a id="schema_GuestResponseDto"></a>
<a id="tocSguestresponsedto"></a>
<a id="tocsguestresponsedto"></a>

```json
{
  "guest": true,
  "guestSessionId": "string",
  "expiresAt": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|guest|boolean|true|none|게스트 유저인지 여부|
|guestSessionId|string|true|none|게스트 세션 ID|
|expiresAt|string(date-time)|true|none|세션 만료 일시|

<h2 id="tocS_GroupCoverDto">GroupCoverDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupcoverdto"></a>
<a id="schema_GroupCoverDto"></a>
<a id="tocSgroupcoverdto"></a>
<a id="tocsgroupcoverdto"></a>

```json
{
  "assetId": "string",
  "width": 0,
  "height": 0,
  "mimeType": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|assetId|string|true|none|커버 이미지 Asset ID|
|width|number|true|none|이미지 너비|
|height|number|true|none|이미지 높이|
|mimeType|string|true|none|MIME 타입|

<h2 id="tocS_GroupLatestPostDto">GroupLatestPostDto</h2>
<!-- backwards compatibility -->
<a id="schemagrouplatestpostdto"></a>
<a id="schema_GroupLatestPostDto"></a>
<a id="tocSgrouplatestpostdto"></a>
<a id="tocsgrouplatestpostdto"></a>

```json
{
  "postId": "string",
  "title": "string",
  "eventAt": "2019-08-24T14:15:22Z",
  "placeName": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|postId|string|true|none|게시글 ID|
|title|string|true|none|게시글 제목|
|eventAt|string(date-time)|true|none|이벤트 시간|
|placeName|object¦null|true|none|장소명|

<h2 id="tocS_GroupItemDto">GroupItemDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupitemdto"></a>
<a id="schema_GroupItemDto"></a>
<a id="tocSgroupitemdto"></a>
<a id="tocsgroupitemdto"></a>

```json
{
  "groupId": "string",
  "name": "string",
  "cover": {
    "assetId": "string",
    "width": 0,
    "height": 0,
    "mimeType": "string"
  },
  "memberCount": 0,
  "recordCount": 0,
  "createdAt": "2019-08-24T14:15:22Z",
  "lastActivityAt": {},
  "latestPost": {
    "postId": "string",
    "title": "string",
    "eventAt": "2019-08-24T14:15:22Z",
    "placeName": {}
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|groupId|string|true|none|그룹 ID|
|name|string|true|none|그룹 이름|
|cover|[GroupCoverDto](#schemagroupcoverdto)¦null|true|none|그룹 커버 이미지|
|memberCount|number|true|none|멤버 수|
|recordCount|number|true|none|기록 수|
|createdAt|string(date-time)|true|none|생성 일시|
|lastActivityAt|object¦null|true|none|최근 활동 일시|
|latestPost|[GroupLatestPostDto](#schemagrouplatestpostdto)¦null|true|none|최근 게시글 정보|

<h2 id="tocS_GetGroupsResponseDto">GetGroupsResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemagetgroupsresponsedto"></a>
<a id="schema_GetGroupsResponseDto"></a>
<a id="tocSgetgroupsresponsedto"></a>
<a id="tocsgetgroupsresponsedto"></a>

```json
{
  "items": [
    {
      "groupId": "string",
      "name": "string",
      "cover": {
        "assetId": "string",
        "width": 0,
        "height": 0,
        "mimeType": "string"
      },
      "memberCount": 0,
      "recordCount": 0,
      "createdAt": "2019-08-24T14:15:22Z",
      "lastActivityAt": {},
      "latestPost": {
        "postId": "string",
        "title": "string",
        "eventAt": "2019-08-24T14:15:22Z",
        "placeName": {}
      }
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|items|[[GroupItemDto](#schemagroupitemdto)]|true|none|그룹 목록|

<h2 id="tocS_UpdateGroupDto">UpdateGroupDto</h2>
<!-- backwards compatibility -->
<a id="schemaupdategroupdto"></a>
<a id="schema_UpdateGroupDto"></a>
<a id="tocSupdategroupdto"></a>
<a id="tocsupdategroupdto"></a>

```json
{
  "name": "새로운그룹명"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|새로운 그룹 이름 (2~10자, 특수문자 제외)|

<h2 id="tocS_UpdateGroupMonthCoverDto">UpdateGroupMonthCoverDto</h2>
<!-- backwards compatibility -->
<a id="schemaupdategroupmonthcoverdto"></a>
<a id="schema_UpdateGroupMonthCoverDto"></a>
<a id="tocSupdategroupmonthcoverdto"></a>
<a id="tocsupdategroupmonthcoverdto"></a>

```json
{
  "assetId": "123e4567-e89b-12d3-a456-426614174000",
  "sourcePostId": "123e4567-e89b-12d3-a456-426614174001"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|assetId|string|true|none|변경할 커버 이미지 Asset ID|
|sourcePostId|string|true|none|해당 Asset이 포함된 게시글 ID|

<h2 id="tocS_GroupMonthRecordResponseDto">GroupMonthRecordResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupmonthrecordresponsedto"></a>
<a id="schema_GroupMonthRecordResponseDto"></a>
<a id="tocSgroupmonthrecordresponsedto"></a>
<a id="tocsgroupmonthrecordresponsedto"></a>

```json
{
  "month": "2026-01",
  "coverAssetId": "123e4567-e89b-12d3-a456-426614174000",
  "sourcePostId": "123e4567-e89b-12d3-a456-426614174001",
  "count": 15,
  "latestTitle": "제주도 여행 첫째 날",
  "latestLocation": "제주 국제공항"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|month|string|true|none|월 (YYYY-MM 형식)|
|coverAssetId|object¦null|true|none|커버 이미지 Asset ID|
|sourcePostId|object¦null|true|none|커버 이미지 소스 게시글 ID|
|count|number|true|none|해당 월의 전체 기록 수|
|latestTitle|string|true|none|최신 기록 제목|
|latestLocation|object¦null|true|none|최신 기록 위치 (장소명)|

<h2 id="tocS_GroupDayRecordResponseDto">GroupDayRecordResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupdayrecordresponsedto"></a>
<a id="schema_GroupDayRecordResponseDto"></a>
<a id="tocSgroupdayrecordresponsedto"></a>
<a id="tocsgroupdayrecordresponsedto"></a>

```json
{
  "date": "2026-01-15",
  "postCount": 3,
  "coverAssetId": "123e4567-e89b-12d3-a456-426614174000",
  "latestPostTitle": "제주도 여행 첫째 날",
  "latestPlaceName": "제주 국제공항"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|date|string|true|none|날짜 (YYYY-MM-DD 형식)|
|postCount|number|true|none|해당 일의 전체 기록 수|
|coverAssetId|object¦null|true|none|커버 에셋 이미지 ID|
|latestPostTitle|string|true|none|최신 기록 제목|
|latestPlaceName|object¦null|true|none|최신 기록 위치 (장소명)|

<h2 id="tocS_GroupCoverCandidateItemDto">GroupCoverCandidateItemDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupcovercandidateitemdto"></a>
<a id="schema_GroupCoverCandidateItemDto"></a>
<a id="tocSgroupcovercandidateitemdto"></a>
<a id="tocsgroupcovercandidateitemdto"></a>

```json
{
  "mediaId": "uuid",
  "postId": "uuid",
  "postTitle": "부산 여행 1일차",
  "eventAt": "2026-01-14T18:30:00Z",
  "width": 1080,
  "height": 1350,
  "mimeType": "image/jpeg"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mediaId|string|true|none|Media Asset ID|
|postId|string|true|none|게시글 ID|
|postTitle|string|true|none|게시글 제목|
|eventAt|string(date-time)|true|none|기록 일시|
|width|number|false|none|이미지 너비|
|height|number|false|none|이미지 높이|
|mimeType|string|false|none|MIME 타입|

<h2 id="tocS_GroupCoverCandidateSectionDto">GroupCoverCandidateSectionDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupcovercandidatesectiondto"></a>
<a id="schema_GroupCoverCandidateSectionDto"></a>
<a id="tocSgroupcovercandidatesectiondto"></a>
<a id="tocsgroupcovercandidatesectiondto"></a>

```json
{
  "date": "2026-01-14",
  "items": [
    {
      "mediaId": "uuid",
      "postId": "uuid",
      "postTitle": "부산 여행 1일차",
      "eventAt": "2026-01-14T18:30:00Z",
      "width": 1080,
      "height": 1350,
      "mimeType": "image/jpeg"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|date|string|true|none|날짜|
|items|[[GroupCoverCandidateItemDto](#schemagroupcovercandidateitemdto)]|true|none|none|

<h2 id="tocS_PageInfoDto">PageInfoDto</h2>
<!-- backwards compatibility -->
<a id="schemapageinfodto"></a>
<a id="schema_PageInfoDto"></a>
<a id="tocSpageinfodto"></a>
<a id="tocspageinfodto"></a>

```json
{
  "hasNext": false,
  "nextCursor": null
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|hasNext|boolean|true|none|다음 페이지 존재 여부|
|nextCursor|object¦null|true|none|다음 페이지 커서|

<h2 id="tocS_GroupCoverCandidatesResponseDto">GroupCoverCandidatesResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupcovercandidatesresponsedto"></a>
<a id="schema_GroupCoverCandidatesResponseDto"></a>
<a id="tocSgroupcovercandidatesresponsedto"></a>
<a id="tocsgroupcovercandidatesresponsedto"></a>

```json
{
  "groupId": "grp_123456",
  "sections": [
    {
      "date": "2026-01-14",
      "items": [
        {
          "mediaId": "uuid",
          "postId": "uuid",
          "postTitle": "부산 여행 1일차",
          "eventAt": "2026-01-14T18:30:00Z",
          "width": 1080,
          "height": 1350,
          "mimeType": "image/jpeg"
        }
      ]
    }
  ],
  "pageInfo": {
    "hasNext": false,
    "nextCursor": null
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|groupId|string|true|none|그룹 ID|
|sections|[[GroupCoverCandidateSectionDto](#schemagroupcovercandidatesectiondto)]|true|none|none|
|pageInfo|[PageInfoDto](#schemapageinfodto)|true|none|none|

<h2 id="tocS_AddMemberDto">AddMemberDto</h2>
<!-- backwards compatibility -->
<a id="schemaaddmemberdto"></a>
<a id="schema_AddMemberDto"></a>
<a id="tocSaddmemberdto"></a>
<a id="tocsaddmemberdto"></a>

```json
{
  "userId": "123e4567-e89b-12d3-a456-426614174000",
  "role": "EDITOR"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|userId|string|true|none|초대할 유저의 ID|
|role|string|true|none|부여할 권한 (ADMIN 또는 EDITOR)|

#### Enumerated Values

|Property|Value|
|---|---|
|role|ADMIN|
|role|EDITOR|

<h2 id="tocS_UpdateGroupCoverResponseDto">UpdateGroupCoverResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemaupdategroupcoverresponsedto"></a>
<a id="schema_UpdateGroupCoverResponseDto"></a>
<a id="tocSupdategroupcoverresponsedto"></a>
<a id="tocsupdategroupcoverresponsedto"></a>

```json
{
  "groupId": "string",
  "cover": {
    "assetId": "string",
    "width": 0,
    "height": 0,
    "mimeType": "string"
  },
  "updatedAt": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|groupId|string|true|none|그룹 ID|
|cover|[GroupCoverDto](#schemagroupcoverdto)|true|none|업데이트된 커버 정보|
|updatedAt|string(date-time)|true|none|업데이트 일시|

<h2 id="tocS_UpdateGroupCoverDto">UpdateGroupCoverDto</h2>
<!-- backwards compatibility -->
<a id="schemaupdategroupcoverdto"></a>
<a id="schema_UpdateGroupCoverDto"></a>
<a id="tocSupdategroupcoverdto"></a>
<a id="tocsupdategroupcoverdto"></a>

```json
{
  "assetId": "string",
  "sourcePostId": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|assetId|string|true|none|커버로 사용할 Asset ID|
|sourcePostId|string|true|none|해당 Asset이 포함된 게시글 ID|

<h2 id="tocS_GroupSettingCoverDto">GroupSettingCoverDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupsettingcoverdto"></a>
<a id="schema_GroupSettingCoverDto"></a>
<a id="tocSgroupsettingcoverdto"></a>
<a id="tocsgroupsettingcoverdto"></a>

```json
{
  "assetId": "string",
  "sourcePostId": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|assetId|string|true|none|Asset ID|
|sourcePostId|string|true|none|Source Post ID|

<h2 id="tocS_GroupSettingInfoDto">GroupSettingInfoDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupsettinginfodto"></a>
<a id="schema_GroupSettingInfoDto"></a>
<a id="tocSgroupsettinginfodto"></a>
<a id="tocsgroupsettinginfodto"></a>

```json
{
  "groupId": "string",
  "name": "string",
  "createdAt": "2019-08-24T14:15:22Z",
  "ownerUserId": "string",
  "cover": {
    "assetId": "string",
    "sourcePostId": "string"
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|groupId|string|true|none|그룹 ID|
|name|string|true|none|그룹 이름|
|createdAt|string(date-time)|true|none|생성 일시|
|ownerUserId|string|true|none|방장 유저 ID|
|cover|[GroupSettingCoverDto](#schemagroupsettingcoverdto)¦null|true|none|커버 이미지 정보|

<h2 id="tocS_GroupProfileImageDto">GroupProfileImageDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupprofileimagedto"></a>
<a id="schema_GroupProfileImageDto"></a>
<a id="tocSgroupprofileimagedto"></a>
<a id="tocsgroupprofileimagedto"></a>

```json
{
  "assetId": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|assetId|string|true|none|프로필 이미지 Asset ID|

<h2 id="tocS_GroupSettingMemberDto">GroupSettingMemberDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupsettingmemberdto"></a>
<a id="schema_GroupSettingMemberDto"></a>
<a id="tocSgroupsettingmemberdto"></a>
<a id="tocsgroupsettingmemberdto"></a>

```json
{
  "userId": "string",
  "name": "string",
  "profileImage": {
    "assetId": "string"
  },
  "role": "ADMIN",
  "nicknameInGroup": {},
  "joinedAt": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|userId|string|true|none|유저 ID|
|name|string|true|none|닉네임|
|profileImage|[GroupProfileImageDto](#schemagroupprofileimagedto)¦null|true|none|프로필 이미지|
|role|string|true|none|그룹 내 역할|
|nicknameInGroup|object|true|none|그룹 내 닉네임|
|joinedAt|string(date-time)|true|none|가입 일시|

#### Enumerated Values

|Property|Value|
|---|---|
|role|ADMIN|
|role|EDITOR|
|role|VIEWER|

<h2 id="tocS_GetGroupSettingsResponseDto">GetGroupSettingsResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemagetgroupsettingsresponsedto"></a>
<a id="schema_GetGroupSettingsResponseDto"></a>
<a id="tocSgetgroupsettingsresponsedto"></a>
<a id="tocsgetgroupsettingsresponsedto"></a>

```json
{
  "group": {
    "groupId": "string",
    "name": "string",
    "createdAt": "2019-08-24T14:15:22Z",
    "ownerUserId": "string",
    "cover": {
      "assetId": "string",
      "sourcePostId": "string"
    }
  },
  "me": {
    "userId": "string",
    "name": "string",
    "profileImage": {
      "assetId": "string"
    },
    "role": "ADMIN",
    "nicknameInGroup": {},
    "joinedAt": "2019-08-24T14:15:22Z"
  },
  "members": [
    {
      "userId": "string",
      "name": "string",
      "profileImage": {
        "assetId": "string"
      },
      "role": "ADMIN",
      "nicknameInGroup": {},
      "joinedAt": "2019-08-24T14:15:22Z"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|group|[GroupSettingInfoDto](#schemagroupsettinginfodto)|true|none|그룹 정보|
|me|[GroupSettingMemberDto](#schemagroupsettingmemberdto)|true|none|내 정보|
|members|[[GroupSettingMemberDto](#schemagroupsettingmemberdto)]|true|none|전체 멤버 목록 (나 포함)|

<h2 id="tocS_GroupMemberCoverDto">GroupMemberCoverDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupmembercoverdto"></a>
<a id="schema_GroupMemberCoverDto"></a>
<a id="tocSgroupmembercoverdto"></a>
<a id="tocsgroupmembercoverdto"></a>

```json
{
  "assetId": "asset_cover_001"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|assetId|string|true|none|에셋 ID|

<h2 id="tocS_GetGroupMemberMeResponseDto">GetGroupMemberMeResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemagetgroupmembermeresponsedto"></a>
<a id="schema_GetGroupMemberMeResponseDto"></a>
<a id="tocSgetgroupmembermeresponsedto"></a>
<a id="tocsgetgroupmembermeresponsedto"></a>

```json
{
  "groupId": "string",
  "userId": "string",
  "name": "string",
  "nicknameInGroup": "string",
  "cover": {
    "assetId": "asset_cover_001"
  },
  "role": "ADMIN",
  "updatedAt": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|groupId|string|true|none|그룹 ID|
|userId|string|true|none|유저 ID|
|name|string|true|none|유저 글로벌 닉네임|
|nicknameInGroup|string|true|none|그룹 내 닉네임|
|cover|[GroupMemberCoverDto](#schemagroupmembercoverdto)¦null|true|none|커버 이미지 정보 (프로필 이미지)|
|role|string|true|none|그룹 내 역할|
|updatedAt|string(date-time)|true|none|수정 일시|

#### Enumerated Values

|Property|Value|
|---|---|
|role|ADMIN|
|role|EDITOR|
|role|VIEWER|

<h2 id="tocS_UpdateGroupMemberMeDto">UpdateGroupMemberMeDto</h2>
<!-- backwards compatibility -->
<a id="schemaupdategroupmembermedto"></a>
<a id="schema_UpdateGroupMemberMeDto"></a>
<a id="tocSupdategroupmembermedto"></a>
<a id="tocsupdategroupmembermedto"></a>

```json
{
  "nicknameInGroup": "멋진별명",
  "profileMediaId": "uuid"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|nicknameInGroup|string|false|none|그룹 내 닉네임|
|profileMediaId|string|false|none|프로필 이미지 Asset ID|

<h2 id="tocS_GroupMemberResponseDto">GroupMemberResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemagroupmemberresponsedto"></a>
<a id="schema_GroupMemberResponseDto"></a>
<a id="tocSgroupmemberresponsedto"></a>
<a id="tocsgroupmemberresponsedto"></a>

```json
{
  "memberId": "123e4567-e89b-12d3-a456-426614174000",
  "profileImageId": "888e4567-e89b-12d3-a456-426614174000"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|memberId|string|true|none|멤버 ID|
|profileImageId|object¦null|true|none|멤버 프로필 이미지 ID|

<h2 id="tocS_GetGroupMembersResponseDto">GetGroupMembersResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemagetgroupmembersresponsedto"></a>
<a id="schema_GetGroupMembersResponseDto"></a>
<a id="tocSgetgroupmembersresponsedto"></a>
<a id="tocsgetgroupmembersresponsedto"></a>

```json
{
  "groupName": "부스트캠프 25조",
  "groupMemberCount": 5,
  "members": [
    {
      "memberId": "123e4567-e89b-12d3-a456-426614174000",
      "profileImageId": "888e4567-e89b-12d3-a456-426614174000"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|groupName|string|true|none|그룹 이름|
|groupMemberCount|number|true|none|그룹 총 멤버 수|
|members|[[GroupMemberResponseDto](#schemagroupmemberresponsedto)]|true|none|그룹 멤버 목록|

<h2 id="tocS_CreateInviteDto">CreateInviteDto</h2>
<!-- backwards compatibility -->
<a id="schemacreateinvitedto"></a>
<a id="schema_CreateInviteDto"></a>
<a id="tocScreateinvitedto"></a>
<a id="tocscreateinvitedto"></a>

```json
{
  "permission": "EDITOR",
  "expiresInSeconds": 3600
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|permission|string|true|none|초대 링크로 가입 시 부여될 권한|
|expiresInSeconds|number|true|none|초대 링크 유효 시간 (초 단위, 최소 60초)|

#### Enumerated Values

|Property|Value|
|---|---|
|permission|ADMIN|
|permission|EDITOR|
|permission|VIEWER|

<h2 id="tocS_FeedBlockDto">FeedBlockDto</h2>
<!-- backwards compatibility -->
<a id="schemafeedblockdto"></a>
<a id="schema_FeedBlockDto"></a>
<a id="tocSfeedblockdto"></a>
<a id="tocsfeedblockdto"></a>

```json
{
  "type": "DATE",
  "value": {},
  "layout": {
    "row": 0,
    "col": 0,
    "span": 0
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|type|string|true|none|none|
|value|any|true|none|Block value. When type=MOOD, LOCATION, RATING, or MEDIA, value shape is enforced.|

oneOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[MoodValueDto](#schemamoodvaluedto)|false|none|none|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[LocationValueDto](#schemalocationvaluedto)|false|none|none|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[RatingValueDto](#schemaratingvaluedto)|false|none|none|

xor

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[MediaValueDto](#schemamediavaluedto)|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|layout|[BlockLayoutDto](#schemablocklayoutdto)|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|

<h2 id="tocS_FeedCardResponseDto">FeedCardResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemafeedcardresponsedto"></a>
<a id="schema_FeedCardResponseDto"></a>
<a id="tocSfeedcardresponsedto"></a>
<a id="tocsfeedcardresponsedto"></a>

```json
{
  "postId": "1d33c5d7-f0cb-41cc-a647-907f16832fc3",
  "scope": "ME",
  "groupId": {},
  "title": "부스트캠프 회식",
  "eventAt": "2026-01-28T18:59:34.000Z",
  "createdAt": "2019-08-24T14:15:22Z",
  "updatedAt": "2019-08-24T14:15:22Z",
  "location": {
    "lat": 37.5665,
    "lng": 126.978,
    "address": "서울특별시 강남구"
  },
  "tags": [
    "회식",
    "강남"
  ],
  "emotion": [
    "행복"
  ],
  "rating": 4.5,
  "blocks": [
    {
      "type": "DATE",
      "value": {},
      "layout": {
        "row": 0,
        "col": 0,
        "span": 0
      }
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|postId|string(uuid)|true|none|none|
|scope|string|true|none|none|
|groupId|object(uuid)|false|none|none|
|title|string|true|none|none|
|eventAt|string(date-time)|true|none|none|
|createdAt|string(date-time)|true|none|none|
|updatedAt|string(date-time)|true|none|none|
|location|object|false|none|위치 정보|
|tags|object|false|none|none|
|emotion|string|false|none|none|
|rating|object|false|none|none|
|blocks|[[FeedBlockDto](#schemafeedblockdto)]|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|ME|
|scope|GROUP|
|emotion|행복|
|emotion|좋음|
|emotion|만족|
|emotion|재미|
|emotion|보통|
|emotion|피곤|
|emotion|놀람|
|emotion|화남|
|emotion|슬픔|
|emotion|아픔|
|emotion|짜증|

<h2 id="tocS_LocationStatDto">LocationStatDto</h2>
<!-- backwards compatibility -->
<a id="schemalocationstatdto"></a>
<a id="schema_LocationStatDto"></a>
<a id="tocSlocationstatdto"></a>
<a id="tocslocationstatdto"></a>

```json
{
  "placeName": "관악산",
  "count": 3
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|placeName|string|true|none|장소명|
|count|number|true|none|방문 횟수|

<h2 id="tocS_MonthlyCountDto">MonthlyCountDto</h2>
<!-- backwards compatibility -->
<a id="schemamonthlycountdto"></a>
<a id="schema_MonthlyCountDto"></a>
<a id="tocSmonthlycountdto"></a>
<a id="tocsmonthlycountdto"></a>

```json
{
  "month": "2026-01",
  "count": 11
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|month|string|true|none|월 (YYYY-MM)|
|count|number|true|none|해당 월 기록 수|

<h2 id="tocS_UserStatsDto">UserStatsDto</h2>
<!-- backwards compatibility -->
<a id="schemauserstatsdto"></a>
<a id="schema_UserStatsDto"></a>
<a id="tocSuserstatsdto"></a>
<a id="tocsuserstatsdto"></a>

```json
{
  "recentTags": [
    "공부",
    "운동"
  ],
  "frequentTags": [
    "술",
    "작업"
  ],
  "recentEmotions": [
    "행복",
    "슬픔"
  ],
  "frequentEmotions": [
    "행복",
    "피곤"
  ],
  "totalPosts": 150,
  "totalImages": 420,
  "frequentLocations": [
    {
      "placeName": "관악산",
      "count": 3
    }
  ],
  "monthlyCounts": [
    {
      "month": "2026-01",
      "count": 11
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|recentTags|[string]|true|none|최근 사용한 태그 명단|
|frequentTags|[string]|true|none|자주 사용한 태그 명단|
|recentEmotions|[string]|true|none|최근 느낀 감정 명단|
|frequentEmotions|[string]|true|none|자주 느낀 감정 명단|
|totalPosts|number|true|none|총 기록(게시글) 수|
|totalImages|number|true|none|총 이미지 수|
|frequentLocations|[[LocationStatDto](#schemalocationstatdto)]|true|none|자주 방문한 장소 TOP 5|
|monthlyCounts|[[MonthlyCountDto](#schemamonthlycountdto)]|true|none|최근 12개월 기록 수|

<h2 id="tocS_UserSummaryResponseDto">UserSummaryResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemausersummaryresponsedto"></a>
<a id="schema_UserSummaryResponseDto"></a>
<a id="tocSusersummaryresponsedto"></a>
<a id="tocsusersummaryresponsedto"></a>

```json
{
  "stats": {
    "recentTags": [
      "공부",
      "운동"
    ],
    "frequentTags": [
      "술",
      "작업"
    ],
    "recentEmotions": [
      "행복",
      "슬픔"
    ],
    "frequentEmotions": [
      "행복",
      "피곤"
    ],
    "totalPosts": 150,
    "totalImages": 420,
    "frequentLocations": [
      {
        "placeName": "관악산",
        "count": 3
      }
    ],
    "monthlyCounts": [
      {
        "month": "2026-01",
        "count": 11
      }
    ]
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|stats|[UserStatsDto](#schemauserstatsdto)|true|none|유저 통계 정보|

<h2 id="tocS_UpdateMeDto">UpdateMeDto</h2>
<!-- backwards compatibility -->
<a id="schemaupdatemedto"></a>
<a id="schema_UpdateMeDto"></a>
<a id="tocSupdatemedto"></a>
<a id="tocsupdatemedto"></a>

```json
{
  "nickname": "길동이",
  "profileImageId": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|nickname|string|false|none|닉네임 (2~50자)|
|profileImageId|string|false|none|프로필 이미지 URL (deprecated, imageId 권장)|

<h2 id="tocS_UpdateSettingsDto">UpdateSettingsDto</h2>
<!-- backwards compatibility -->
<a id="schemaupdatesettingsdto"></a>
<a id="schema_UpdateSettingsDto"></a>
<a id="tocSupdatesettingsdto"></a>
<a id="tocsupdatesettingsdto"></a>

```json
{
  "settings": {
    "theme": "dark"
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|settings|object|true|none|설정 정보 JSON 객체|

<h2 id="tocS_TagCountDto">TagCountDto</h2>
<!-- backwards compatibility -->
<a id="schematagcountdto"></a>
<a id="schema_TagCountDto"></a>
<a id="tocStagcountdto"></a>
<a id="tocstagcountdto"></a>

```json
{
  "tag": "공부",
  "count": 10
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|tag|string|true|none|태그 이름|
|count|number|true|none|사용 횟수|

<h2 id="tocS_TagStatsResponseDto">TagStatsResponseDto</h2>
<!-- backwards compatibility -->
<a id="schematagstatsresponsedto"></a>
<a id="schema_TagStatsResponseDto"></a>
<a id="tocStagstatsresponsedto"></a>
<a id="tocstagstatsresponsedto"></a>

```json
{
  "recentTags": [
    {
      "tag": "공부",
      "count": 10
    }
  ],
  "frequentTags": [
    {
      "tag": "공부",
      "count": 10
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|recentTags|[[TagCountDto](#schematagcountdto)]|true|none|최근 많이 사용한 태그 목록|
|frequentTags|[[TagCountDto](#schematagcountdto)]|true|none|누적 가장 많이 사용한 태그 목록|

<h2 id="tocS_EmotionSummaryResponseDto">EmotionSummaryResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemaemotionsummaryresponsedto"></a>
<a id="schema_EmotionSummaryResponseDto"></a>
<a id="tocSemotionsummaryresponsedto"></a>
<a id="tocsemotionsummaryresponsedto"></a>

```json
{
  "emotion": "행복",
  "count": 5
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|emotion|string|true|none|감정 종류|
|count|number|true|none|해당 감정 기록 횟수|

<h2 id="tocS_StatsSummaryResponseDto">StatsSummaryResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemastatssummaryresponsedto"></a>
<a id="schema_StatsSummaryResponseDto"></a>
<a id="tocSstatssummaryresponsedto"></a>
<a id="tocsstatssummaryresponsedto"></a>

```json
{
  "streak": 5,
  "monthlyRecordingDays": 12
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|streak|number|true|none|연속 작성 일수|
|monthlyRecordingDays|number|true|none|이번달 기록한 날짜 수|

<h2 id="tocS_SearchResultItemDto">SearchResultItemDto</h2>
<!-- backwards compatibility -->
<a id="schemasearchresultitemdto"></a>
<a id="schema_SearchResultItemDto"></a>
<a id="tocSsearchresultitemdto"></a>
<a id="tocssearchresultitemdto"></a>

```json
{
  "id": "string",
  "thumbnailUrl": "string",
  "title": "string",
  "eventAt": "2019-08-24T14:15:22Z",
  "location": {},
  "snippet": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|게시글 ID|
|thumbnailUrl|string|false|none|썸네일 URL|
|title|string|true|none|제목|
|eventAt|string(date-time)|true|none|날짜|
|location|object|false|none|위치 정보|
|snippet|string|false|none|내용 요약 (snippet)|

<h2 id="tocS_PaginatedSearchResponseDto">PaginatedSearchResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemapaginatedsearchresponsedto"></a>
<a id="schema_PaginatedSearchResponseDto"></a>
<a id="tocSpaginatedsearchresponsedto"></a>
<a id="tocspaginatedsearchresponsedto"></a>

```json
{
  "items": [
    {
      "id": "string",
      "thumbnailUrl": "string",
      "title": "string",
      "eventAt": "2019-08-24T14:15:22Z",
      "location": {},
      "snippet": "string"
    }
  ],
  "nextCursor": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|items|[[SearchResultItemDto](#schemasearchresultitemdto)]|true|none|none|
|nextCursor|string|false|none|다음 페이지용 커서|

<h2 id="tocS_SearchPostsDto">SearchPostsDto</h2>
<!-- backwards compatibility -->
<a id="schemasearchpostsdto"></a>
<a id="schema_SearchPostsDto"></a>
<a id="tocSsearchpostsdto"></a>
<a id="tocssearchpostsdto"></a>

```json
{
  "keyword": "string",
  "startDate": "2024-01-01",
  "endDate": "2024-12-31",
  "tags": [
    "string"
  ],
  "emotions": [
    "행복",
    "슬픔"
  ],
  "latitude": 0,
  "longitude": 0,
  "radius": 5
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|keyword|string|false|none|검색 키워드 (제목 및 내용)|
|startDate|string|false|none|시작 날짜|
|endDate|string|false|none|종료 날짜|
|tags|[string]|false|none|태그 목록|
|emotions|[string]|false|none|감정 목록|
|latitude|number|false|none|위도|
|longitude|number|false|none|경도|
|radius|number|false|none|반경 (km)|

<h2 id="tocS_RecentSearchKeywordsResponseDto">RecentSearchKeywordsResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemarecentsearchkeywordsresponsedto"></a>
<a id="schema_RecentSearchKeywordsResponseDto"></a>
<a id="tocSrecentsearchkeywordsresponsedto"></a>
<a id="tocsrecentsearchkeywordsresponsedto"></a>

```json
{
  "keywords": [
    "string"
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|keywords|[string]|true|none|최근 검색어 목록|

<h2 id="tocS_FrequentTagsResponseDto">FrequentTagsResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemafrequenttagsresponsedto"></a>
<a id="schema_FrequentTagsResponseDto"></a>
<a id="tocSfrequenttagsresponsedto"></a>
<a id="tocsfrequenttagsresponsedto"></a>

```json
{
  "tags": [
    "string"
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|tags|[string]|true|none|자주 쓰는 태그 목록|

<h2 id="tocS_MapPostItemDto">MapPostItemDto</h2>
<!-- backwards compatibility -->
<a id="schemamappostitemdto"></a>
<a id="schema_MapPostItemDto"></a>
<a id="tocSmappostitemdto"></a>
<a id="tocsmappostitemdto"></a>

```json
{
  "id": "string",
  "lat": 0,
  "lng": 0,
  "title": "string",
  "thumbnailMediaId": {},
  "createdAt": "2019-08-24T14:15:22Z",
  "tags": [
    "string"
  ],
  "emotion": [
    "string"
  ],
  "placeName": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|게시글 ID|
|lat|number|true|none|위도|
|lng|number|true|none|경도|
|title|string|true|none|제목|
|thumbnailMediaId|object|false|none|썸네일 미디어 ID|
|createdAt|string(date-time)|true|none|생성일/이벤트일|
|tags|[string]|true|none|태그 목록|
|emotion|[string]|false|none|감정 목록|
|placeName|object¦null|false|none|장소명|

<h2 id="tocS_PaginatedMapPostsResponseDto">PaginatedMapPostsResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemapaginatedmappostsresponsedto"></a>
<a id="schema_PaginatedMapPostsResponseDto"></a>
<a id="tocSpaginatedmappostsresponsedto"></a>
<a id="tocspaginatedmappostsresponsedto"></a>

```json
{
  "items": [
    {
      "id": "string",
      "lat": 0,
      "lng": 0,
      "title": "string",
      "thumbnailMediaId": {},
      "createdAt": "2019-08-24T14:15:22Z",
      "tags": [
        "string"
      ],
      "emotion": [
        "string"
      ],
      "placeName": {}
    }
  ],
  "hasNextPage": true,
  "nextCursor": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|items|[[MapPostItemDto](#schemamappostitemdto)]|true|none|none|
|hasNextPage|boolean|true|none|다음 페이지 여부|
|nextCursor|object¦null|true|none|다음 페이지용 커서|

<h2 id="tocS_TemplateBlockLayoutDto">TemplateBlockLayoutDto</h2>
<!-- backwards compatibility -->
<a id="schematemplateblocklayoutdto"></a>
<a id="schema_TemplateBlockLayoutDto"></a>
<a id="tocStemplateblocklayoutdto"></a>
<a id="tocstemplateblocklayoutdto"></a>

```json
{
  "row": 1,
  "col": 1,
  "span": 2
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|row|number|true|none|시작 행 (1부터 시작)|
|col|number|true|none|시작 열 (1부터 시작)|
|span|number|true|none|가로 너비 (칸 수)|

<h2 id="tocS_TemplateBlockDto">TemplateBlockDto</h2>
<!-- backwards compatibility -->
<a id="schematemplateblockdto"></a>
<a id="schema_TemplateBlockDto"></a>
<a id="tocStemplateblockdto"></a>
<a id="tocstemplateblockdto"></a>

```json
{
  "type": "DATE",
  "layout": {
    "row": 1,
    "col": 1,
    "span": 2
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|type|string|true|none|블록 타입|
|layout|[TemplateBlockLayoutDto](#schematemplateblocklayoutdto)|true|none|레이아웃 정보|

#### Enumerated Values

|Property|Value|
|---|---|
|type|DATE|
|type|TIME|
|type|TEXT|
|type|MOOD|
|type|TAG|
|type|RATING|
|type|LOCATION|
|type|IMAGE|
|type|TABLE|
|type|MEDIA|

<h2 id="tocS_TemplateResponseDto">TemplateResponseDto</h2>
<!-- backwards compatibility -->
<a id="schematemplateresponsedto"></a>
<a id="schema_TemplateResponseDto"></a>
<a id="tocStemplateresponsedto"></a>
<a id="tocstemplateresponsedto"></a>

```json
{
  "id": "uuid",
  "title": "기본 일상",
  "description": "가장 표준적인 기록 구성",
  "scope": "ME",
  "ownerUserId": "uuid",
  "groupId": "uuid",
  "blocks": [
    {
      "type": "DATE",
      "layout": {
        "row": 1,
        "col": 1,
        "span": 2
      }
    }
  ],
  "createdAt": "2019-08-24T14:15:22Z",
  "updatedAt": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|템플릿 ID|
|title|string|true|none|템플릿 제목|
|description|string|false|none|템플릿 설명|
|scope|string|true|none|템플릿 범위|
|ownerUserId|string|false|none|소유자 ID|
|groupId|string|false|none|그룹 ID|
|blocks|[[TemplateBlockDto](#schematemplateblockdto)]|true|none|구성 블록 목록|
|createdAt|string(date-time)|true|none|생성일|
|updatedAt|string(date-time)|true|none|수정일|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|SYSTEM|
|scope|ME|
|scope|GROUP|

<h2 id="tocS_CreateTemplateDto">CreateTemplateDto</h2>
<!-- backwards compatibility -->
<a id="schemacreatetemplatedto"></a>
<a id="schema_CreateTemplateDto"></a>
<a id="tocScreatetemplatedto"></a>
<a id="tocscreatetemplatedto"></a>

```json
{
  "title": "기본 일상",
  "description": "가장 표준적인 기록 구성",
  "scope": "ME",
  "groupId": "uuid",
  "blocks": [
    {
      "type": "DATE",
      "layout": {
        "row": 1,
        "col": 1,
        "span": 2
      }
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|title|string|true|none|템플릿 제목|
|description|string|false|none|템플릿 설명|
|scope|string|true|none|템플릿 범위|
|groupId|string|false|none|그룹 ID (scope이 GROUP인 경우 필수)|
|blocks|[[TemplateBlockDto](#schematemplateblockdto)]|true|none|구성 블록 목록|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|SYSTEM|
|scope|ME|
|scope|GROUP|

<h2 id="tocS_UpdateTemplateDto">UpdateTemplateDto</h2>
<!-- backwards compatibility -->
<a id="schemaupdatetemplatedto"></a>
<a id="schema_UpdateTemplateDto"></a>
<a id="tocSupdatetemplatedto"></a>
<a id="tocsupdatetemplatedto"></a>

```json
{
  "title": "수정된 템플릿",
  "description": "수정된 설명",
  "blocks": [
    {
      "type": "DATE",
      "layout": {
        "row": 1,
        "col": 1,
        "span": 2
      }
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|title|string|false|none|템플릿 제목|
|description|string|false|none|템플릿 설명|
|blocks|[[TemplateBlockDto](#schematemplateblockdto)]|false|none|구성 블록 목록|

<h2 id="tocS_Boolean">Boolean</h2>
<!-- backwards compatibility -->
<a id="schemaboolean"></a>
<a id="schema_Boolean"></a>
<a id="tocSboolean"></a>
<a id="tocsboolean"></a>

```json
{}

```

### Properties

*None*

<h2 id="tocS_MediaPresignItemDto">MediaPresignItemDto</h2>
<!-- backwards compatibility -->
<a id="schemamediapresignitemdto"></a>
<a id="schema_MediaPresignItemDto"></a>
<a id="tocSmediapresignitemdto"></a>
<a id="tocsmediapresignitemdto"></a>

```json
{
  "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
  "method": "PUT",
  "uploadUrl": "string",
  "expiresAt": "2026-01-27T12:34:56.000Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mediaId|string(uuid)|true|none|none|
|method|string|true|none|none|
|uploadUrl|string|true|none|none|
|expiresAt|string|true|none|none|

<h2 id="tocS_MediaPresignResponseDto">MediaPresignResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemamediapresignresponsedto"></a>
<a id="schema_MediaPresignResponseDto"></a>
<a id="tocSmediapresignresponsedto"></a>
<a id="tocsmediapresignresponsedto"></a>

```json
{
  "items": [
    {
      "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
      "method": "PUT",
      "uploadUrl": "string",
      "expiresAt": "2026-01-27T12:34:56.000Z"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|items|[[MediaPresignItemDto](#schemamediapresignitemdto)]|true|none|none|

<h2 id="tocS_PresignFileRequestDto">PresignFileRequestDto</h2>
<!-- backwards compatibility -->
<a id="schemapresignfilerequestdto"></a>
<a id="schema_PresignFileRequestDto"></a>
<a id="tocSpresignfilerequestdto"></a>
<a id="tocspresignfilerequestdto"></a>

```json
{
  "contentType": "image/png",
  "size": 1024,
  "width": 1200,
  "height": 800
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|contentType|string|true|none|none|
|size|number|false|none|none|
|width|number|false|none|none|
|height|number|false|none|none|

<h2 id="tocS_MediaPresignRequestDto">MediaPresignRequestDto</h2>
<!-- backwards compatibility -->
<a id="schemamediapresignrequestdto"></a>
<a id="schema_MediaPresignRequestDto"></a>
<a id="tocSmediapresignrequestdto"></a>
<a id="tocsmediapresignrequestdto"></a>

```json
{
  "files": [
    {
      "contentType": "image/png",
      "size": 1024,
      "width": 1200,
      "height": 800
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|files|[[PresignFileRequestDto](#schemapresignfilerequestdto)]|true|none|none|

<h2 id="tocS_MediaCompleteFailureDto">MediaCompleteFailureDto</h2>
<!-- backwards compatibility -->
<a id="schemamediacompletefailuredto"></a>
<a id="schema_MediaCompleteFailureDto"></a>
<a id="tocSmediacompletefailuredto"></a>
<a id="tocsmediacompletefailuredto"></a>

```json
{
  "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
  "reason": "NOT_FOUND"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mediaId|string(uuid)|true|none|none|
|reason|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|reason|NOT_FOUND|
|reason|FORBIDDEN|
|reason|NOT_FOUND_IN_STORAGE|
|reason|HEAD_FAILED|

<h2 id="tocS_MediaCompleteResponseDto">MediaCompleteResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemamediacompleteresponsedto"></a>
<a id="schema_MediaCompleteResponseDto"></a>
<a id="tocSmediacompleteresponsedto"></a>
<a id="tocsmediacompleteresponsedto"></a>

```json
{
  "successIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "failed": [
    {
      "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
      "reason": "NOT_FOUND"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|successIds|[string]|true|none|none|
|failed|[[MediaCompleteFailureDto](#schemamediacompletefailuredto)]|true|none|none|

<h2 id="tocS_MediaCompleteRequestDto">MediaCompleteRequestDto</h2>
<!-- backwards compatibility -->
<a id="schemamediacompleterequestdto"></a>
<a id="schema_MediaCompleteRequestDto"></a>
<a id="tocSmediacompleterequestdto"></a>
<a id="tocsmediacompleterequestdto"></a>

```json
{
  "mediaIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mediaIds|[string]|true|none|none|

<h2 id="tocS_MediaResolveItemDto">MediaResolveItemDto</h2>
<!-- backwards compatibility -->
<a id="schemamediaresolveitemdto"></a>
<a id="schema_MediaResolveItemDto"></a>
<a id="tocSmediaresolveitemdto"></a>
<a id="tocsmediaresolveitemdto"></a>

```json
{
  "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
  "url": "string",
  "expiresAt": "2026-01-27T12:34:56.000Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mediaId|string(uuid)|true|none|none|
|url|string|true|none|none|
|expiresAt|string|true|none|none|

<h2 id="tocS_MediaResolveFailureDto">MediaResolveFailureDto</h2>
<!-- backwards compatibility -->
<a id="schemamediaresolvefailuredto"></a>
<a id="schema_MediaResolveFailureDto"></a>
<a id="tocSmediaresolvefailuredto"></a>
<a id="tocsmediaresolvefailuredto"></a>

```json
{
  "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
  "reason": "NOT_FOUND"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mediaId|string(uuid)|true|none|none|
|reason|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|reason|NOT_FOUND|
|reason|FORBIDDEN|
|reason|NOT_READY|

<h2 id="tocS_MediaResolveResponseDto">MediaResolveResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemamediaresolveresponsedto"></a>
<a id="schema_MediaResolveResponseDto"></a>
<a id="tocSmediaresolveresponsedto"></a>
<a id="tocsmediaresolveresponsedto"></a>

```json
{
  "items": [
    {
      "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
      "url": "string",
      "expiresAt": "2026-01-27T12:34:56.000Z"
    }
  ],
  "failed": [
    {
      "mediaId": "5a8ffac5-2288-485d-b463-90c3cd9941ad",
      "reason": "NOT_FOUND"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|items|[[MediaResolveItemDto](#schemamediaresolveitemdto)]|true|none|none|
|failed|[[MediaResolveFailureDto](#schemamediaresolvefailuredto)]|true|none|none|

<h2 id="tocS_MediaResolveRequestDto">MediaResolveRequestDto</h2>
<!-- backwards compatibility -->
<a id="schemamediaresolverequestdto"></a>
<a id="schema_MediaResolveRequestDto"></a>
<a id="tocSmediaresolverequestdto"></a>
<a id="tocsmediaresolverequestdto"></a>

```json
{
  "mediaIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "draftId": "dfb8a430-52c9-4ba8-8878-6bd070da9488"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|mediaIds|[string]|true|none|none|
|draftId|string(uuid)|false|none|none|

<h2 id="tocS_MediaResolveSingleResponseDto">MediaResolveSingleResponseDto</h2>
<!-- backwards compatibility -->
<a id="schemamediaresolvesingleresponsedto"></a>
<a id="schema_MediaResolveSingleResponseDto"></a>
<a id="tocSmediaresolvesingleresponsedto"></a>
<a id="tocsmediaresolvesingleresponsedto"></a>

```json
{
  "url": "string",
  "expiresAt": "2026-01-27T12:34:56.000Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|url|string|true|none|none|
|expiresAt|string|true|none|none|

<h2 id="tocS_TrashPostResponseDto">TrashPostResponseDto</h2>
<!-- backwards compatibility -->
<a id="schematrashpostresponsedto"></a>
<a id="schema_TrashPostResponseDto"></a>
<a id="tocStrashpostresponsedto"></a>
<a id="tocstrashpostresponsedto"></a>

```json
{
  "id": "string",
  "title": "string",
  "scope": "PERSONAL",
  "deletedAt": "2019-08-24T14:15:22Z",
  "groupId": {},
  "thumbnailUrl": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|게시글 ID|
|title|string|true|none|제목|
|scope|string|true|none|공개 범위|
|deletedAt|string(date-time)|true|none|삭제된 일시|
|groupId|object¦null|true|none|그룹 ID|
|thumbnailUrl|object¦null|true|none|썸네일 URL|

#### Enumerated Values

|Property|Value|
|---|---|
|scope|PERSONAL|
|scope|GROUP|

