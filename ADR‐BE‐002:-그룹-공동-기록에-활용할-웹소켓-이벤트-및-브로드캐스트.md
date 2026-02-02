# 제목 : ADR-002: 그룹 공동 기록에 활용할 웹소켓 이벤트 및 브로드캐스트

## 상태

**작성일:** 2026-02-02

**작성자:** {두리/앤프}

**상태:** Accepted

## 컨텍스트

### 공동기록 구현 고민

1. owner(User or Guest)가 게시글 작성을 시작한다.
2. 같은 게시글에 EDITOR 권한이 있는 그룹원들이 접속한다.
3. 다같이 작성한다.
4. 이 때 타이틀, 블록 내용 수정, 블록 위치 변경 등이 실시간으로 서로에게 공유된다.
5. 어떤 블록을 누가 수정하고 있는지 뜨게 된다. (기본적으로 누군가 수정 중이면 점유가 불가능하도록 하자.)
    - 이 때 점유는 어떻게 판단하지?
    - 날짜, 시간, 지도, 별점, 위치 등은 한 번 클릭에 다 변하기 때문에 클릭을 하면(수정을 시작) 값을 입력 완료하기 전까지 바로 점유가 불가능하도록
    - 텍스트, 이미지 또한 같이 작성가능하면 혼란이 생기기 때문에 점유 불가 (당연히 블록별로)
    - 테이블은 동시 작업 가능하도록 하고, 셀 별로 누가 수정 중인지 뜨면 좋을텐데 안 떠도 됨. 테이블 단위인게 더 쉬우면 일단 이렇게
    - 태그, 기분은 여러 리스트들이 추가되고 삭제되는 것이기 때문에 동시 작업 가능
6. 게시글 작성을 완료하면 owner는 ownerUser와 나머지 그룹원들과 함께 contributor에 author로 저장된다.
- 이걸 도입하려면 웹소켓을 도입해야겠지. 어떻게 구조를 짜면 좋을까?
- 태그, 기분은 set 연산으로 충분하다.

## 결정

### 고려한 옵션

1.Lock + Patch

- Lock을 걸고 변경 결과를 서버를 통해 공유하며 블록 내 동시 편집을 원천 차단
- 서버가 질서 관리자 역할을 함

```txt
1. A가 블록 클릭 → `LOCK_ACQUIRE(blockId)`
2. 서버: “A가 이 블록 점유 중”
3. B, C 화면에
→ “A가 수정 중입니다” (읽기 전용) ( 작성 중이라는걸 알려주는 로더 띄워줌)
4. A가 수정 → `BLOCK_UPDATE_VALUE`
5. 서버 → 모든 사람에게 변경 브로드캐스트
6. A가 완료 → `LOCK_RELEASE`
- 락이 없으면 수정 자체가 거절됨
- 편집 대기 상황이 생김
- 추후에 테이블 셀 마다 CRDT를 도입하는 등의 확장 가능
```

    - 장점: 간단함
    - 단점: 상대적 성능

2. 구글 독스, 노션 같은 완전한 CRDT 방식

- 모든 참여자가 동시 수정 가능
- 충돌을 데이터 구조(CRDT)가 자동 해결

```
1. A, B, C 모두 같은 텍스트를 동시에 수정
2. 각자 로컬에서 바로 반영 (즉시성 👍)
3. 변경 내용을 operation 단위로 서로 교환
4. CRDT 알고리즘이 순서, 삽입 위치, 삭제 충돌을 자동 정렬
```

결과적으로 **모두 같은 상태로 수렴**

서버는 “중계자”일 뿐


**질서 판단은 알고리즘이 함**

관점 | Lock + Patch | CRDT
-- | -- | --
동시 타이핑 | ❌ | ✅
충돌 처리 | 사전 차단 | 사후 해결
서버 역할 | 권위자 | 중계자
구현 난이도 | 낮음 | 높음
디버깅 | 쉬움 | 어려움
DB 저장 | 자연스러움 | 별도 변환 필요
블록/레이아웃 | 매우 적합 | 부적합
MVP 속도 | 빠름 | 느림

### 그외 동시 편집 기술

### **OT (Operational Transformation)**

- **원리**: 모든 수정 사항을 '작업(Operation)' 단위로 서버에 보냅니다. 서버는 이 작업들이 도착한 순서에 따라 다른 사용자들의 작업 위치(인덱스)를 계산하여 변환(Transform)한 뒤 다시 전송합니다.
- **특징**: 구글 독스에서 사용합니다. 서버가 **중앙 집중식**으로 모든 순서를 결정해야 하므로 구현 복잡도가 매우 높지만, 성능이 효율적입니다.
- **Nest.js 적용**: 서버가 모든 상태의 중심이 되어야 하므로 Nest.js 서버에 강력한 로직이 필요합니다.

### Y.js 라이브러리 활용(CRDT)

직접 알고리즘을 구현하는 것은 매우 난도가 높으므로, 실무에서는 **Y.js**와 같은 검증된 CRDT 라이브러리를 Nest.js와 결합하는 방식을 가장 권장합니다.

1. **Frontend**: `Y.js`를 사용하여 사용자의 입력을 관리하고 변경 사항(Update)을 생성합니다.
2. **WebSocket**: Nest.js 서버는 클라이언트로부터 받은 `Update` 패킷을 Redis Pub/Sub을 통해 다른 서버 인스턴스들과 공유하고 접속자들에게 뿌려줍니다.
3. **Persistence**: 서버는 이 변경 사항을 가끔씩 병합하여 PostgreSQL에 JSONB 형태나 Binary 형태로 저장합니다.

### 결정 근거

CRDT는 동시 타이핑이 핵심 가치일 때 도입하는 것이 맞다
우리 서비스는 누가 어디를 고치고 있는지 보이는 협업이 핵심이라고 생각하고
일단 Lock+Patch 방식을 도입한 뒤 필드별 필요에 따라 하이브리드 방식으로 발전해나가면 된다.

**한 명이 점유한 상태에서 그 사람이 타이핑/조작하는 중간 결과를 다른 사람에게 스트리밍**하는 형태
post에 status (DRAFT/PUBLISHED) 추가
게시글 작성 시에 그 페이지의 링크를 공유해서 들어오도록 해야하나?

sessionId로 그룹 기록 작성 -> `/posts/drafts` -> 서버가 /postsId 발급 -> WS join `post:{postId}`
-> 편집/락/패치 -> POST `posts/:id/publish` (or `PATCH`)

# 자세한 참조사항: 공동작성 WS 협업 (Draft) 설계

## 개요

- 인증은 access token 기반이며, 클라이언트는 userId를 직접 알 수 없음
- 클라이언트 식별은 sessionId 기준으로 동작
- 락 키는 `block:{uuid}` 형식만 허용 (table은 `table:{uuid}`, 제목은 `block:title`)
  - 현재는 실제 id가 아니더라도 lock 동작을 확인 가능하도록 구현
- lock TTL: 30초, heartbeat 권장 주기: 10초
- presence TTL: 60초, heartbeat 권장 주기: 10초
- 초기 스냅샷으로 전체 동기화 후, 이후에는 delta 이벤트로 상태 갱신
- 드래프트 최초 생성 시 기본 블록 3개(DATE/TIME/TEXT)가 포함됨 (서버에서 UUID 생성, DATE/TIME은 UTC 기준)

## 이벤트 목록

입장/Presence

- `JOIN_DRAFT { draftId }`
- `LEAVE_DRAFT { draftId? }`
- `PRESENCE_SNAPSHOT { sessionId, members, locks, version }`
- `PRESENCE_JOINED { member }`
- `PRESENCE_LEFT { sessionId }`
- `PRESENCE_HEARTBEAT { draftId? }`
- `PRESENCE_REPLACED { previousSessionId, sessionId, displayName }`
- `SESSION_REPLACED {}` (기존 세션에만 전송)

Lock

- `LOCK_ACQUIRE { lockKey }`
- `LOCK_GRANTED { lockKey, ownerSessionId }`
- `LOCK_DENIED { lockKey, ownerSessionId | null }`
- `LOCK_RELEASE { lockKey }`
- `LOCK_CHANGED { lockKey, ownerSessionId | null }`
- `LOCK_HEARTBEAT { lockKey }`
- `LOCK_EXPIRED { lockKey, ownerSessionId }`

Stream/Patch/Publish

- `BLOCK_VALUE_STREAM { blockId, partialValue }`
- `STREAM_ABORTED { blockId, sessionId }`
- `PATCH_APPLY { draftId, baseVersion, patch }`
- `PATCH_COMMITTED { version, patch, authorSessionId }`
- `PATCH_REJECTED_STALE { currentVersion }`
- `DRAFT_PUBLISH_STARTED { draftId }`
- `DRAFT_PUBLISHED { postId }`

## 이벤트 상세 설명

### JOIN_DRAFT

- 클라이언트 → 서버 입장 요청 이벤트
- 서버는 세션 정보 생성 후 `PRESENCE_SNAPSHOT`으로 응답
- 정상 흐름에서는 이 이벤트 이후에만 LOCK 이벤트를 보내는 것을 권장

### PRESENCE_SNAPSHOT

- 서버 → 클라이언트, 초기 동기화 이벤트
- 현재 접속 중인 멤버와 락 상태를 모두 포함
- 이 이벤트 수신 시점이 “세션 준비 완료” 기준

### PRESENCE_JOINED

- 누군가 방에 새로 들어왔을 때 브로드캐스트
- UI에서 접속자 목록에 추가 처리

### LEAVE_DRAFT

- 클라이언트 → 서버, 명시적인 퇴장 요청
- 서버는 방에서 세션을 제거하고 `PRESENCE_LEFT` 브로드캐스트
- 퇴장한 본인 소켓은 룸을 떠났기 때문에 `PRESENCE_LEFT`를 수신하지 않음

### PRESENCE_LEFT

- 누군가 정상적으로 나갔을 때 브로드캐스트
- `PRESENCE_REPLACED`로 교체된 세션은 별도 처리됨

### PRESENCE_HEARTBEAT

- 클라이언트 → 서버, 세션 생존 신호
- 서버는 `lastSeenAt`만 갱신하며 별도 이벤트는 보내지 않음
- presence TTL(60초) 초과 시 세션을 정리하고 `PRESENCE_LEFT`를 브로드캐스트

### PRESENCE_REPLACED

- 동일 사용자(actor)가 새 세션으로 교체될 때 브로드캐스트
- `previousSessionId`는 끊길 세션, `sessionId`는 새 세션
- 프론트는 교체된 세션에 안내 표시(읽기 전용/재접속 유도) 가능

### SESSION_REPLACED

- 서버가 이전 세션에 직접 보내는 이벤트
- 수신한 클라이언트는 “다른 기기/탭에서 접속” 안내 후 재접속 유도

### LOCK_ACQUIRE

- 클라이언트 → 서버 락 획득 요청
- `lockKey`가 유효하지 않으면 `LOCK_DENIED`
- 이미 점유 중이면 `LOCK_DENIED`
- 제목은 `block:title` 락을 사용

### LOCK_GRANTED

- 서버 → 요청한 클라이언트에 락 획득 성공 응답
- UI에서 “편집 가능” 상태로 전환

### LOCK_DENIED

- 서버 → 요청한 클라이언트에 락 획득 실패 응답
- UI에서 “읽기 전용 + 누가 편집 중인지 표시” 처리

### LOCK_RELEASE

- 클라이언트 → 서버 락 해제 요청
- 해제 성공 시 룸에 `LOCK_CHANGED` 브로드캐스트

### LOCK_CHANGED

- 서버 → 룸 전체에 락 상태 변경 브로드캐스트
- `ownerSessionId=null`이면 해제 상태
- 프론트는 이 이벤트만으로 락 UI 상태를 갱신할 수 있음

### LOCK_HEARTBEAT

- 클라이언트 → 서버 락 유지 요청
- TTL 연장을 위한 신호, 서버는 응답 이벤트를 보내지 않음

### LOCK_EXPIRED

- TTL 만료로 락이 자동 해제될 때 브로드캐스트
- 이후 `LOCK_CHANGED(ownerSessionId=null)`이 뒤따름

### BLOCK_VALUE_STREAM

- 락 소유자만 전송 가능 (block/table lock)
- 룸에 브로드캐스트되어 다른 클라이언트가 임시 값을 표시
- payload: `{ blockId, partialValue, sessionId }`
- 권장 전송 주기: 2~3초

### STREAM_ABORTED

- 세션 disconnect 시 서버가 스트림 중단 브로드캐스트
- payload: `{ blockId, sessionId }`
- 클라이언트는 임시 표시 제거 및 마지막 커밋 상태로 롤백

### PATCH_APPLY

- 클라이언트 → 서버 커밋 요청
- payload: `{ draftId, baseVersion, patch }`
- patch는 단일 명령 또는 배열 형태
- 락 소유자만 PATCH 가능
  - `BLOCK_SET_TITLE`은 `block:title` 락 필요
- `BLOCK_INSERT` 성공 시 서버가 `block:{id}` 락을 자동 획득하고 `LOCK_GRANTED/LOCK_CHANGED` 브로드캐스트
- 지원 명령
  - `BLOCK_INSERT { block }`
  - `BLOCK_DELETE { blockId }`
  - `BLOCK_MOVE { blockId, layout }` (lock 없이 가능)
  - `BLOCK_MOVE { moves: [{ blockId, layout }] }` (lock 없이 가능, 전체 레이아웃 동기화용 권장)
  - `BLOCK_SET_VALUE { blockId, value }`
  - `BLOCK_SET_TITLE { title }`

### PATCH_COMMITTED

- 서버 → 룸 전체 브로드캐스트
- payload: `{ version, patch, authorSessionId }`
- 클라이언트는 이 이벤트를 기준으로 “확정됨” UI 처리

### PATCH_REJECTED_STALE

- baseVersion 불일치 시 요청자에게 전송
- payload: `{ currentVersion }`
- 클라이언트는 스냅샷 재요청 후 재시도

### DRAFT_PUBLISHED

- publish 완료 시 룸 전체 브로드캐스트
- payload: `{ postId }`
- 클라이언트는 편집 화면 종료/상세 페이지 이동

### DRAFT_PUBLISH_STARTED

- publish 시작 시 룸 전체 브로드캐스트
- payload: `{ draftId }`
- 클라이언트는 로딩 UI 표시

## Payload 요약

presence member

- `sessionId`, `displayName`, `profileImageId`, `permissionRole`, `lastSeenAt`

locks

- `lockKey`, `ownerSessionId`

stream

- `blockId`, `partialValue`, `sessionId`

patch

- `draftId`, `baseVersion`, `patch`

## 클라이언트 동작 가이드

- `PRESENCE_SNAPSHOT` 수신 후 세션 준비 완료로 판단
- 락 상태는 `PRESENCE_SNAPSHOT.locks`로 초기화하고, 이후 `LOCK_CHANGED/LOCK_EXPIRED`로 갱신
- `LOCK_RELEASE` 직전에 `PATCH_APPLY`를 호출해서 최종 저장
- 세션 교체 시 `SESSION_REPLACED`를 받으면 모달로 재접속 안내
- publish 중에는 PATCH/LOCK 요청이 거절될 수 있음 (서버가 임시 freeze)
- `PATCH_REJECTED_STALE` 또는 `exception` 수신 시 로컬 레이아웃 변경은 롤백 처리
- `BLOCK_MOVE`는 수신한 레이아웃 전체를 덮어쓴다고 가정하고 UI를 재배치
