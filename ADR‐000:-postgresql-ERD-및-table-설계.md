# 제목: ADR-000: postgresql ERD 및 table 설계

## 상태

**작성일:** 2026-01-0x

**작성자:** 두리/앤프

**상태:** Accepted

## 컨텍스트

DB를 고르고, DB 트랜잭션 및 동시성을 설계하며, 위치 데이터 기반을 연산을 지원한다. 

## 결정

### 고려한 옵션

MySQL vs Postgresql (+PostGIS)

### 결정 근거

1. 위치 기반 데이터 연산의 사실상 표준 (PostGIS) 

압도적인 기능: PostGIS는 위치 데이터(지오메트리, 라스터)를 처리하는 가장 기능이 풍부한 오픈소스 공간 데이터베이스 확장입니다.

복잡한 공간 쿼리: 지오펜싱, 경로 계획, 버퍼링, 교차, 공간 조인 등 복잡한 위치 기반 연산을 처리하는 함수가 훨씬 많고 강력합니다.

고속 공간 인덱싱: GiST(Generalized Search Tree)를 통한 효율적인 공간 인덱싱을 지원하여 대규모 데이터에서도 빠른 쿼리 성능을 제공합니다. 

2. 고동시성(High-Concurrency) 환경에서의 트랜잭션 성능

MVCC 구현 방식: PostgreSQL은 멀티버전 동시성 제어(MVCC)를 사용하여, 읽기 작업이 쓰기 작업을 차단하지 않도록 하여 동시성이 높은 환경에서 더 나은 성능을 냅니다.

쓰기 작업 처리: MySQL(InnoDB)은 동시 쓰기 작업이 많을 때 성능이 저하될 수 있는 반면, [PostgreSQL](https://www.postgresql.org/)은 쓰기 중심의 워크로드에서 더 안정적인 성능을 유지합니다.

트랜잭션 격리: 데이터 무결성을 중요시하는 금융권 수준의 복잡한 트랜잭션 처리에 더 강력한 ACID 준수성을 제공합니다. 

3. 복잡한 쿼리 및 데이터 모델링 최적화

고급 쿼리 최적화: 복잡한 조인 및 분석 쿼리 처리에 있어 MySQL보다 더 고급 쿼리 최적화 기법을 사용합니다.

JSONB 지원: 구조가 유연한 JSON 데이터를 JSONB 형식으로 저장하여 인덱싱과 고속 조회가 가능하므로, 스키마리스 데이터를 다루기에 유리합니다. ex: 레코

## 결과

### 테이블 구조

post_contributors: 게시물 작성에 참여한 기여자 정보 저장

post_blocks: 게시물 내 블록(문단, 섹션 등) 구성 요소 관리

post_drafts: 작성 중인 게시물의 임시 저장본 관리

media_assets: 업로드된 이미지, 영상, 파일 등의 원본 자산 저장

post_media: 특정 게시물과 연결된 미디어(이미지, 영상 등) 매핑

shares: 게시물 공유 기록 및 공유 대상 관리

group: 그룹(커뮤니티, 모임 등) 기본 정보 저장

group_member: 그룹에 속한 멤버 정보 및 권한 관리

guest-session: 비회원 또는 게스트 사용자의 세션 정보 저장

user: 회원(사용자) 기본 계정 정보 저장

user-month-cover: 사용자의 월별 커버 이미지(프로필 배경 등) 관리

group-month-cover: 그룹의 월별 커버 이미지 관리

### ERD

```mermaid
erDiagram
    user ||--o{ post_contributors : contributes
    user ||--o{ post_drafts : writes
    user ||--o{ shares : shares
    user ||--o{ group_member : joins
    user ||--o{ guest-session : session

    post_drafts ||--o{ post_blocks : contains
    post_drafts ||--o{ post_media : has
    post_contributors ||--o{ post_drafts : contributes_to

    media_assets ||--o{ post_media : linked

    group ||--o{ group_member : has
    group ||--o{ group-month-cover : cover
    user ||--o{ user-month-cover : cover
```

posts의 관계도 

<img width="1788" height="1246" alt="image" src="https://github.com/user-attachments/assets/40cb96a8-032f-4db0-963f-d14e54770cfc" />

users의 관계도

<img width="1570" height="1718" alt="image" src="https://github.com/user-attachments/assets/dbd58b72-78f6-4aef-bf9d-33825287cc54" />

### posts 테이블

<html>
<body>
<!--StartFragment--><blockquote>
<p>게시글의 메타정보 테이블</p>
</blockquote>
<ul>
<li><code>id</code></li>
<li><code>title</code></li>
<li><code>scope</code> : <code>PERSONAL | GROUP</code></li>
<li><code>owner_user_id</code> (개인 작성자/게시글을 처음 생성한 사람 ≠ 동시 작성자와 다름)
<ul>
<li>contributors 목록에 <code>ownerUserId</code>가 반드시 포함되어야 함</li>
</ul>
</li>
<li><code>group_id</code> (nullable, scope=GROUP일 때만)</li>
<li><code>event_at</code>
<ul>
<li>디비 내에서 날짜/시간으로 컬럼을 분리하기엔 정렬/필터링에 비효율적</li>
<li><strong>posts.event_at은 파생 값이다.</strong></li>
<li><strong>클라이언트는 DATE/TIME 블록을 제출하며, 서버는 이를 조립해 event_at에 저장한다.</strong></li>
<li><strong>event_at은 검색/정렬/필터링을 위한 캐시이며, 원본은 blocks이다.</strong></li>
</ul>
</li>
<li><code>created_at</code>, <code>updated_at</code>, <code>deleted_at</code>(soft delete 권장)</li>
<li><code>location</code> (nullable)
<ul>
<li>블록에도 존재하고, 값은 동기화</li>
<li>지도 기반 탐색/핀을 고려해서 posts 테이블에 있는게 좋음</li>
</ul>
</li>
<li><code>tags</code> (nullable)
<ul>
<li>0~4</li>
<li>text[] (Postgres 배열)</li>
<li>location과 역할 비슷</li>
</ul>
</li>
<li><code>rating</code> (nullable)</li>
<li><code>emotion</code> (nullable)</li>
</ul>
<p><strong>제약</strong></p>
<ul>
<li><code>scope=PERSONAL</code>이면 <code>group_id IS NULL</code></li>
<li><code>scope=GROUP</code>이면 <code>group_id IS NOT NULL</code></li>
</ul>
<blockquote>
<p>ownerUserId or groupId를 컬럼 두 개로 두되, 위처럼 scope로 강제</p>
</blockquote>
<hr>
<h3>사용 가능한 필드 종류 및 제약</h3>

필드 | 허용 개수 | 비고
-- | -- | --
텍스트 | 0~4 | 여러 개 추가 가능
감정(이모지) | 0~4 | 다중 선택 가능
사진 | 0~15 | 다중 업로드
표(Table) | 0~4 | 행/열 각각 제한 4
태그 | 0~10 | 다중 선택
별점 | 0~1 | 단일
위치 | 0~1 | 위도/경도
날짜 | 1 | 필수
시간 | 1 | 필수
제목 | 1 | 필수


<ul>
<li>텍스트 / 감정 / 사진 / 표 / 태그는 <strong>중복 추가 가능</strong></li>
<li>별점 / 위치 / 날짜 / 시간 / 제목 은 <strong>단일 필드</strong></li>
</ul>
<hr>
<h2>블록 기반 필드 동기화 규칙 (Block → Posts Cache Sync)</h2>
<blockquote>
<p>posts 테이블의 일부 컬럼은 목록 조회/정렬/필터링/지도 탐색 성능을 위해 캐시(denormalized index) 로 유지한다.</p>
<p>실제 UI 표현과 편집 대상은 <code>post_blocks</code>이며, 서버는 저장 시 <code>post_blocks</code>의 값을 기준으로 <code>posts</code>의 캐시 컬럼을 <strong>재계산하여 동기화</strong>한다.</p>
</blockquote>
<h3>대상 캐시 컬럼</h3>
<ul>
<li><code>posts.event_at</code> ← <code>DATE</code> 블록 + <code>TIME</code> 블록</li>
<li><code>posts.location</code> ← <code>LOCATION</code> 블록 (lat/lng)</li>
<li><code>posts.tags</code> ← <code>TAG</code> 블록(다중 선택)</li>
</ul>
<h3>저장 시 동기화 처리 시점</h3>
<ul>
<li>
<p>게시글 생성/수정 API에서 <code>post_blocks</code> 변경이 발생하면, <strong>같은 트랜잭션 내에서</strong> <code>posts</code> 캐시 컬럼을 갱신한다.</p>
</li>
<li>
<p>갱신은 “부분 수정”이더라도 항상 <strong>최종 blocks 상태</strong>를 기준으로 계산한다.</p>
<p>(클라이언트가 날짜만 수정했는지 시간만 수정했는지 판단하지 않는다.)</p>
</li>
</ul>
<h3>동기화 규칙(정합성 규칙)</h3>
<ol>
<li><strong>DATE/TIME → event_at</strong>
<ul>
<li><code>DATE</code> 블록과 <code>TIME</code> 블록은 각각 정확히 1개 존재해야 한다(필수).</li>
<li>서버는 <code>DATE.value</code>와 <code>TIME.value</code>를 결합하여 <code>posts.event_at (timestamptz)</code>를 생성한다.</li>
<li>둘 중 하나라도 누락/형식 오류면 요청을 400으로 거절한다.</li>
</ul>
</li>
<li><strong>LOCATION → posts.location</strong>
<ul>
<li><code>LOCATION</code> 블록은 최대 1개(0~1) 존재 가능.</li>
<li>존재하면 서버는 <code>LOCATION.value</code>에서 <code>lat/lng</code>를 추출하여 <code>posts.location</code>에 저장한다.</li>
<li>존재하지 않으면 <code>posts.location = NULL</code>로 저장한다.</li>
</ul>
</li>
<li><strong>TAG → posts.tags</strong>
<ul>
<li><code>TAG</code> 블록은 최대 1개(0~1) 존재 가능하며, 블록 내부에 0~4개의 태그를 가진다.</li>
<li>서버는 <code>TAG.value</code>를 정규화(trim/중복 제거/최대 4개 제한)하여 <code>posts.tags (text[])</code>에 저장한다.</li>
<li>존재하지 않으면 <code>posts.tags = NULL</code> 또는 빈 배열 정책 중 하나로 통일한다(권장: NULL).</li>
</ul>
</li>
</ol>
<h3>우선순위(중복 존재 시)</h3>
<ul>
<li>
<p>원칙적으로 위 블록들은 개수 제약으로 중복을 허용하지 않는다.</p>
</li>
<li>
<p>만약 데이터 이상으로 중복이 들어오면 서버는 400으로 거절한다.</p>
<p>(자동 병합/선택 로직은 v1에서 금지)</p>
</li>
</ul>
<!-- notionvc: 2e6f9107-267d-40e3-8a1d-ec2fef2a6a66 --><!--EndFragment-->
</body>
</html>
