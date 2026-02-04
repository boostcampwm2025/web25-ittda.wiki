# 👥 Group 도메인 개요

본 문서는 ittda 서비스의 **Group 도메인 API 설계 개요**를 설명한다.  
Group 도메인은 사용자가 **그룹을 생성/관리**하고, 그룹 단위로 **권한(RBAC)** 과 **그룹 컨텍스트(그룹별 닉네임/프로필, 커버 이미지 등)** 를 적용해 기록을 협업/공유할 수 있도록 한다.

---

## 1. 도메인 책임

Group 도메인은 다음 기능을 책임진다.

- 그룹 목록 조회 및 그룹 생성
- 그룹 단위 기록(Records) 접근의 기준 제공
- 그룹 멤버십 및 권한 관리(RBAC)
- 그룹 컨텍스트 설정
  - 그룹 커버 이미지 관리
  - 그룹 내 내 설정(그룹별 닉네임/프로필 등)

> ❗ 모든 Group API는 인증된 사용자만 접근 가능하며,  
> 그룹 권한은 **DB 기반 Role(ADMIN/EDITOR/VIEWER 등) 조회**를 통해 결정된다.

---

## 2. 설계 원칙

### 2.1 그룹 컨텍스트는 `:groupId`로 고정한다

Group 관련 리소스는 모두 `/v1/groups/:groupId/...` 형태로 구성된다.

- 그룹이라는 “컨텍스트”를 먼저 확정하고
- 그 안에서 records, members, settings 등을 분기한다.

---

### 2.2 RBAC는 Group 단위로 적용된다

그룹 리소스 접근은 다음 순서로 통제된다.

1. `JwtAuthGuard`로 userId 식별
2. `groupId + userId` 기반으로 그룹 멤버 여부/Role 조회
3. API별 요구 Role을 만족하는지 검증

> 예: 그룹 정보 수정/삭제, 멤버 추방/권한 변경은 관리자 권한이 필요할 수 있다.

---

### 2.3 “내 그룹 설정”은 별도 엔드포인트로 분리한다

그룹에는 **그룹 자체의 설정**과 **그룹 내에서의 나의 설정**이 공존한다.

- 그룹 설정: `GET /v1/groups/:groupId/settings` (그룹 전체 설정)
- 내 설정: `GET /v1/groups/:groupId/members/me` (그룹 내 내 설정)

이 분리를 통해 “개인 프로필(User)”과 “그룹 내 프로필(Group Member)”의 책임 경계를 명확히 한다.

---

## 3. Group APIs

### 3-1. 그룹 목록 / 생성 / 기본 정보

- [GET /v1/groups](API-Group-List)  
  내가 속한 그룹 목록 조회

- [POST /v1/groups](API-Group-Create)  
  새 그룹 생성

- [GET /v1/groups/:groupId](API-Group-Get)  
  그룹 상세 정보 조회

- [PATCH /v1/groups/:groupId](API-Group-Update)  
  그룹 정보 수정

- [DELETE /v1/groups/:groupId](API-Group-Delete)  
  그룹 삭제

---

### 3-2. 그룹 커버 이미지 관리

- [GET /v1/groups/:groupId/cover-candidates](API-Group-Cover-Candidates)  
  그룹 커버 이미지 후보 조회 (월 단위, cursor 기반)

- [PATCH /v1/groups/:groupId/cover](API-Group-Cover-Update)  
  그룹 커버 이미지 변경

---

### 3-3. 그룹 멤버 관리

- [GET /v1/groups/:groupId/settings](API-Group-Settings)  
  그룹 설정 및 멤버 리스트 조회

- [DELETE /v1/groups/:groupId/members/:memberId](API-Group-Member-Kick)  
  그룹 멤버 추방

- [PATCH /v1/groups/:groupId/members/:userId/role](API-Group-Member-Role-Update)  
  그룹 멤버 권한 변경

---

### 3-4. 그룹 내 나의 설정

- [GET /v1/groups/:groupId/members/me](API-Group-Me-Get)  
  그룹 내 내 설정 조회

- [PATCH /v1/groups/:groupId/members/me](API-Group-Me-Update)  
  그룹 내 닉네임 / 프로필 사진 수정

- [GET /v1/groups/:groupId/members/me/role](API-Group-Me-Role)  
  그룹 내 내 권한 조회

---

### 3-5. 그룹 기록

- [GET /v1/groups/:groupId/records](API-Group-Records)  
  그룹 기록 목록 조회 (RBAC 적용)

---

## 4. 관련 문서

- [Auth 도메인 개요](API-Auth-README)
- [User 도메인 개요](API-Users-README)
- [GET /v1/me](API-User-Me)
