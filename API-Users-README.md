# 👤 User 도메인 개요

본 문서는 ittda 서비스의 **User 도메인 API 설계 개요**를 설명한다.  
User 도메인은 **로그인된 사용자 본인(Me)** 을 기준으로 한 정보 조회 및 설정 관리를 담당한다.

---

## 1. 도메인 책임

User 도메인은 다음 기능을 책임진다.

- 로그인된 사용자의 **프로필 정보 조회 및 수정**
- 개인 설정(Settings) 조회 및 수정
- 사용자 탈퇴 처리

> ❗ User 도메인은 **항상 인증된 사용자만 접근 가능**하며,  
> userId를 직접 전달받는 API는 제공하지 않는다.

---

## 2. 설계 원칙

### 2.1 `/me` 기반 API 설계

모든 User API는 `/v1/me` prefix를 사용한다.

```text
GET    /v1/me
PATCH  /v1/me
DELETE /v1/me
```

- 클라이언트는 userId를 직접 다루지 않는다.
- 서버는 Access Token(JWT)의 subject를 기준으로 사용자를 식별한다.
- userId 노출을 최소화하여 보안 및 설계 단순성을 확보한다.


### 2.2 인증 및 권한 모델

- 모든 API는 <code>JwtAuthGuard</code>를 적용한다.
- User 도메인에는 RBAC(Role-Based Access Control)를 적용하지 않는다.
  - 모든 API는 <strong>본인 정보(Self-service)</strong> 만 다룬다.
- 인증 실패 시 <code>401 Unauthorized</code>를 반환한다.

---

## 3. Profile 과 Settings 분리
User 도메인은 내부적으로 다음 두 개의 개념을 명확히 분리한다.

구분 | 설명
-- | --
Profile | 닉네임, 프로필 이미지 등 사용자 정체성 정보
Settings | 알림, UI 옵션 등 개인 설정 값

이에 따라 API도 명시적으로 분리되어 있다.
```
GET    /v1/me            // 프로필 및 통계 조회
PATCH  /v1/me            // 프로필 수정

GET    /v1/me/settings   // 개인 설정 조회
PATCH  /v1/me/settings   // 개인 설정 수정
```

> 이는 향후 Settings 도메인을 독립적으로 확장하거나
> 별도 저장소/서비스로 분리하기 위한 설계이다.

---

## 4. 사용자 탈퇴 정책
```
DELETE /v1/me
```
- 사용자 본인만 호출 가능하다.
- 탈퇴 시 사용자 계정은 비활성화 또는 소프트 삭제된다.
- 사용자가 소유한 리소스 처리 정책은 각 도메인의 규칙을 따른다.

---

## 5. API 목록

Method | Endpoint | 설명
--|--|--
GET | /v1/me | 내 프로필 및 통계 조회
PATCH | /v1/me | 내 프로필 수정
GET | /v1/me/settings | 개인 설정 조회
PATCH | /v1/me/settings | 개인 설정 수정
DELETE | /v1/me | 회원 탈퇴

> 각 API의 Request / Response / Error 상세는 개별 문서를 참고한다.

---