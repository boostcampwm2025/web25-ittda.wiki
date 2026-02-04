# 🔌 WebSocket – 공동작성 협업

## 1. 개념 (Why)
이 문서는 Draft 공동작성을 위한 WebSocket 협업 시스템의 **동작 모델과 규칙**을 설명한다.

공동작성 WebSocket 협업 시스템은 **여러 사용자가 하나의 Draft를 동시에 편집**할 수 있도록 지원한다. 
이 협업 시스템은 **충돌을 완전히 제거하지 않는다**.  
대신, **충돌을 감지하고 되돌릴 수 있도록** 설계되었다.

### 핵심 설계 원칙
* 충돌은 서버에서 감지된다
* 충돌이 발생해도 Draft 상태는 깨지지 않는다
* 클라이언트는 항상 복구 가능한 상태로 되돌아갈 수 있다   

이를 위해 시스템은 다음 세 가지 개념을 분리한다.  
* **Lock**: 누가 편집 권한을 가지는가
* **Stream**: 편집 확정 전, 임시로 공유되는 입력
* **Patch**: Draft version을 변경하는 유일한 수단  

Draft의 단일 진실(source of truth)은 항상 서버에 있다.

---

## 2. 세션 & 식별 모델
### 인증 / 식별

- 인증은 **access token 기반**
- 클라이언트는 **userId를 알 수 없음**
- 모든 실시간 식별은 **sessionId 기준**

```
user (actor)
 ├─ sessionId A (탭1)
 └─ sessionId B (탭2) → 기존 세션 교체 가능
```

### 세션 교체

- 동일 actor가 새 세션으로 접속하면 기존 세션은 교체된다
- 서버 동작
    - 기존 세션 → `SESSION_REPLACED`
    - 룸 전체 → `PRESENCE_REPLACED`

이 모델을 통해 다음을 보장한다.  
- 중복 편집 세션 방지
- 오래된 세션으로 인한 Ghost Lock 방지

---

## 3. 전체 협업 흐름 (Lifecycle)
> **클라이언트가 언제 뭘 할 수 있는지 한 번에 이해**

```
WebSocket CONNECT
  ↓
JOIN_DRAFT
  ↓
PRESENCE_SNAPSHOT  ← 세션 준비 완료 기준
  ↓
LOCK / STREAM / PATCH
  ↓
LEAVE_DRAFT or disconnect

```

### 세션 준비 완료 기준

- `PRESENCE_SNAPSHOT` 수신 시점
- 이 시점 이후에만 LOCK / PATCH 요청 권장

---

## 4. Lock 모델

Lock은 **확정 변경(Patch)에 대한 권한 제어 장치**이다.

### Lock 기본 규칙

- lockKey 형식만 허용
    - `block:{uuid}`
    - `table:{uuid}`
    - `block:title`
    - 형식이 맞지 않으면 `LOCK_DENIED`
### TTL 정책

- lock TTL: 30초
- heartbeat 권장 주기: 10초
- heartbeat가 끊기면 서버가 자동 해제
### Lock의 역할

- **Patch 권한 제어**
- Stream 전송 가능 여부 결정
- Lock은 UI “편집 중 표시”의 기준

Lock은 **저장 권한만 제어**하며,  
표시(Stream 수신)는 제한하지 않는다.

---

## 5. Presence 모델
Presence는 **“누가 Draft에 참여 중인가”**를 관리한다.
### Presence 특징
- presence TTL: 60초
- heartbeat으로 `lastSeenAt` 갱신
- TTL 만료 시 서버가 세션 제거
### Presence가 책임지는 것
- 실시간 접속자 목록
- 세션 교체 감지
- 유령(disconnect) 세션 제거

Presence와 Lock은 **완전히 독립적인 모델**이다.

---

## 6. Stream vs Patch (임시값 vs 확정값)

이 시스템의 핵심 개념이다.

### 역할 분리

| 구분       | Stream   | Patch   |
| -------- | -------- | ------- |
| 목적       | 실시간 미리보기 | 확정 변경   |
| Draft 반영 | ❌        | ✅       |
| 버전 증가    | ❌        | ✅       |
| 전송 주기    | 빈번       | 최소      |
| 권한       | lock 필요  | lock 필요 |
| 실패 시     | 롤백       | 재시도     |

> **Stream은 저장이 아니다**  
> **Patch만이 Draft의 진실을 변경한다**

### 설계 의도
- 입력 중에는 Stream으로 부담 없이 공유
- 최종 확정 시에만 Patch로 서버 상태 변경
- 네트워크 지연/중복 이벤트에도 Draft 무결성 유지

---

## 7. 이벤트 목록 (Spec)

> 기본적으로 전체적인 흐름은 `ws-flow-test.js` 파일로 확인 가능함   
> `ws-presence-test.js`로는 자잘한 이벤트 전송 가능  
> 
> 사용법은 `ACCESS_TOKEN={ACCESS_TOKEN} LOCK_KEY=block:{block_id} node backend/scripts/ws-presence-test.js {draft_id}`

### 개요

- 인증은 access token 기반이며, 클라이언트는 userId를 직접 알 수 없음
- 클라이언트 식별은 sessionId 기준으로 동작
- 락 키는 `block:{uuid}` 형식만 허용 (table은 `table:{uuid}`, 제목은 `block:title`)
  - 현재는 실제 id가 아니더라도 lock 동작을 확인 가능하도록 구현
- lock TTL: 30초, heartbeat 권장 주기: 10초
- presence TTL: 60초, heartbeat 권장 주기: 10초
- 초기 스냅샷으로 전체 동기화 후, 이후에는 delta 이벤트로 상태 갱신
- 드래프트 최초 생성 시 기본 블록 3개(DATE/TIME/TEXT)가 포함됨 (서버에서 UUID 생성, DATE/TIME은 UTC 기준)

### 이벤트 목록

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
- `DRAFT_PUBLISH_FAILED { draftId, message }`
- `DRAFT_PUBLISHED { postId }`

### 이벤트 상세 설명

#### JOIN_DRAFT

- 클라이언트 → 서버 입장 요청 이벤트
- 서버는 세션 정보 생성 후 `PRESENCE_SNAPSHOT`으로 응답
- 정상 흐름에서는 이 이벤트 이후에만 LOCK 이벤트를 보내는 것을 권장

#### PRESENCE_SNAPSHOT

- 서버 → 클라이언트, 초기 동기화 이벤트
- 현재 접속 중인 멤버와 락 상태를 모두 포함
- 이 이벤트 수신 시점이 “세션 준비 완료” 기준

#### PRESENCE_JOINED

- 누군가 방에 새로 들어왔을 때 브로드캐스트
- UI에서 접속자 목록에 추가 처리

#### LEAVE_DRAFT

- 클라이언트 → 서버, 명시적인 퇴장 요청
- 서버는 방에서 세션을 제거하고 `PRESENCE_LEFT` 브로드캐스트
- 퇴장한 본인 소켓은 룸을 떠났기 때문에 `PRESENCE_LEFT`를 수신하지 않음

#### PRESENCE_LEFT

- 누군가 정상적으로 나갔을 때 브로드캐스트
- `PRESENCE_REPLACED`로 교체된 세션은 별도 처리됨

#### PRESENCE_HEARTBEAT

- 클라이언트 → 서버, 세션 생존 신호
- 서버는 `lastSeenAt`만 갱신하며 별도 이벤트는 보내지 않음
- presence TTL(60초) 초과 시 세션을 정리하고 `PRESENCE_LEFT`를 브로드캐스트

#### PRESENCE_REPLACED

- 동일 사용자(actor)가 새 세션으로 교체될 때 브로드캐스트
- `previousSessionId`는 끊길 세션, `sessionId`는 새 세션
- 프론트는 교체된 세션에 안내 표시(읽기 전용/재접속 유도) 가능

#### SESSION_REPLACED

- 서버가 이전 세션에 직접 보내는 이벤트
- 수신한 클라이언트는 “다른 기기/탭에서 접속” 안내 후 재접속 유도

#### LOCK_ACQUIRE

- 클라이언트 → 서버 락 획득 요청
- `lockKey`가 유효하지 않으면 `LOCK_DENIED`
- 이미 점유 중이면 `LOCK_DENIED`
- 제목은 `block:title` 락을 사용

#### LOCK_GRANTED

- 서버 → 요청한 클라이언트에 락 획득 성공 응답
- UI에서 “편집 가능” 상태로 전환

#### LOCK_DENIED

- 서버 → 요청한 클라이언트에 락 획득 실패 응답
- UI에서 “읽기 전용 + 누가 편집 중인지 표시” 처리

#### LOCK_RELEASE

- 클라이언트 → 서버 락 해제 요청
- 해제 성공 시 룸에 `LOCK_CHANGED` 브로드캐스트

#### LOCK_CHANGED

- 서버 → 룸 전체에 락 상태 변경 브로드캐스트
- `ownerSessionId=null`이면 해제 상태
- 프론트는 이 이벤트만으로 락 UI 상태를 갱신할 수 있음

#### LOCK_HEARTBEAT

- 클라이언트 → 서버 락 유지 요청
- TTL 연장을 위한 신호, 서버는 응답 이벤트를 보내지 않음

#### LOCK_EXPIRED

- TTL 만료로 락이 자동 해제될 때 브로드캐스트
- 이후 `LOCK_CHANGED(ownerSessionId=null)`이 뒤따름

#### BLOCK_VALUE_STREAM

- 락 소유자만 전송 가능 (block/table lock)
- 룸에 브로드캐스트되어 다른 클라이언트가 임시 값을 표시
- payload: `{ blockId, partialValue, sessionId }`
- 권장 전송 주기: 2~3초

#### STREAM_ABORTED

- 세션 disconnect 시 서버가 스트림 중단 브로드캐스트
- payload: `{ blockId, sessionId }`
- 클라이언트는 임시 표시 제거 및 마지막 커밋 상태로 롤백

#### PATCH_APPLY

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

#### PATCH_COMMITTED

- 서버 → 룸 전체 브로드캐스트
- payload: `{ version, patch, authorSessionId }`
- 클라이언트는 이 이벤트를 기준으로 “확정됨” UI 처리

#### PATCH_REJECTED_STALE

- baseVersion 불일치 시 요청자에게 전송
- payload: `{ currentVersion }`
- 클라이언트는 스냅샷 재요청 후 재시도

#### DRAFT_PUBLISHED

- publish 완료 시 룸 전체 브로드캐스트
- payload: `{ postId }`
- 클라이언트는 편집 화면 종료/상세 페이지 이동

#### DRAFT_PUBLISH_STARTED

- publish 시작 시 룸 전체 브로드캐스트
- payload: `{ draftId }`
- 클라이언트는 로딩 UI 표시

#### DRAFT_PUBLISH_FAILED

- publish 실패 시 룸 전체 브로드캐스트
- payload: `{ draftId, message }`
- 클라이언트는 로딩 UI 해제 및 에러 메시지 표시

### Payload 요약

presence member

- `sessionId`, `displayName`, `profileImageId`, `permissionRole`, `lastSeenAt`

locks

- `lockKey`, `ownerSessionId`

stream

- `blockId`, `partialValue`, `sessionId`

patch

- `draftId`, `baseVersion`, `patch`

### 클라이언트 동작 가이드

- `PRESENCE_SNAPSHOT` 수신 후 세션 준비 완료로 판단
- 락 상태는 `PRESENCE_SNAPSHOT.locks`로 초기화하고, 이후 `LOCK_CHANGED/LOCK_EXPIRED`로 갱신
- `LOCK_RELEASE` 직전에 `PATCH_APPLY`를 호출해서 최종 저장
- 세션 교체 시 `SESSION_REPLACED`를 받으면 모달로 재접속 안내
- publish 중에는 PATCH/LOCK 요청이 거절될 수 있음 (서버가 임시 freeze)
- `PATCH_REJECTED_STALE` 또는 `exception` 수신 시 로컬 레이아웃 변경은 롤백 처리
- `BLOCK_MOVE`는 수신한 레이아웃 전체를 덮어쓴다고 가정하고 UI를 재배치

### TODO

- 추후 세션 교체 이벤트에 device info 확장 가능


## 8. 충돌 시나리오 & 해결 전략 ⭐
이 시스템에서의 “충돌”은 **데이터 파손이 아니라 경쟁 상태(race)**를 의미한다.

### 8.1 동일 블록 동시 편집 시도
- A가 `LOCK_GRANTED`
- B가 `LOCK_ACQUIRE`
- B → `LOCK_DENIED`

결과:
- 충돌 아님
- 의도된 배제
- UI는 읽기 전용 상태 유지

---

### 8.2 Stream 폭주 (다수 사용자 입력)
상황:
- 여러 사용자가 각자 다른 블록에서 Stream 전송
- 초당 수십 개 `BLOCK_VALUE_STREAM` 이벤트 발생

처리 전략:
- Stream은 서버 상태를 변경하지 않음
- 클라이언트는 **마지막 Stream만 렌더링**
- 이전 Stream은 덮어쓰기 방식으로 폐기

보장:
- 이벤트 유실 허용
- 순서 보장 불필요
- Draft 무결성 영향 없음

---

### 8.3 오래된 baseVersion으로 PATCH

상황:
- A, B 모두 version=10
- A → PATCH → version=11
- B → baseVersion=10으로 PATCH

결과:
- B → `PATCH_REJECTED_STALE`
- 서버 상태는 유지됨

클라이언트 처리:
- 스냅샷 재요청
- 로컬 변경 폐기
- 재시도 또는 사용자 안내

---

### 8.4 Lock 소유 중 세션 종료

상황:
- A가 Lock 보유
- 네트워크 단절 / 브라우저 종료

서버 처리:
- TTL 만료
- `LOCK_EXPIRED`
- `LOCK_CHANGED(ownerSessionId=null)`

보장:
- Lock 영구 점유 없음
- 다른 사용자가 편집 가능

---

### 8.5 대량 동시 접속 (10~20명 이상)

문제 유형:
- Presence 이벤트 폭주
- Stream 이벤트 누적
- PATCH 순서 경합

설계 대응:
- Presence는 TTL 기반 → 중복 이벤트 무시 가능
- Stream은 비신뢰 데이터 → 순서/유실 무관
- Patch는 version 기반 → 단일 직렬화 지점

결론:
- 실시간성 일부 손실 가능
- Draft 일관성은 유지됨
---

## 9. 클라이언트 구현 가이드
클라이언트는 상태를 반드시 분리해서 관리해야 한다.
### 상태 분리

- 확정 상태: `version + snapshot`
- 임시 상태: `stream`
- 권한 상태: `lock`

### 구현 규칙

- 편집 가능 여부는 **`LOCK_CHANGED`만 기준**
- PATCH는 항상` LOCK_RELEASE` 직전
- `BLOCK_MOVE`는 전체 레이아웃 덮어쓰기
- `PATCH_REJECTED_STALE` 수신 시 로컬 변경 전부 폐기

---

## 10.  설계 요약

이 협업 시스템은 다음을 목표로 한다.
- 실시간 입력의 부드러움
- Draft 상태의 강한 일관성
- 충돌 발생 시 **명확한 실패**
- 실패 후 **항상 복구 가능**

이 문서는 WebSocket 이벤트 나열이 아니라  
**공동작성 협업 시스템의 사고 모델**을 정의한다.

---

## 11. TODO / 확장포인트

* 세션 교체 시 device info 확장
* Stream payload 압축
* 모바일 저대역폭 대응
