<h1>GET /v1/groups</h1>
<p><strong>Required Role</strong>: 🟢 <strong>Authenticated User</strong></p>
<p>로그인된 사용자가 <strong>자신이 속한 그룹 목록</strong>을 조회한다.</p>
<p>각 그룹은 요약 카드 형태로 반환되며, 멤버 수, 기록 수, 최근 활동 정보 등을 포함한다.</p>
<hr>
<h2>Request</h2>
<h3>Endpoint</h3>
<pre><code>GET /v1/groups
</code></pre>
<h3>인증</h3>
<ul>
<li>Access Token: ⭕️ 필요
<ul>
<li><code>Authorization: Bearer &lt;accessToken&gt;</code></li>
</ul>
</li>
</ul>
<hr>
<h2>Response</h2>
<h3>응답 필드 설명</h3>

필드 | 타입 | 객체 / 객체 필드 타입
-- | -- | --
groupId | string |  
name | string |  
cover | nullable | 그룹 커버 이미지
  | assetId | string
  | width | number
  | height | number
  | mimeType | string
memberCount | number | 그룹 멤버 수
recordCount | number | 그룹 내 기록 수
createdAt | string | 그룹 생성 시각
lastActivityAt | string | 마지막 활동 시각
latestPost | nullable | 최근 게시글 요약
  | postId | string
  | title | string
  | eventAt | string
  | placeName | string
permission | string | 그룹 내 내 권한
unread | nullable | 읽지 않은 기록 정보 (선택)
  | hasUnread | boolean
  | unreadCount | number
  | lastReadAt | string


<hr>

<h3>성공 응답 예시 (200)</h3>
<pre><code class="language-json">{
	&quot;items&quot;:[
		{
			&quot;groupId&quot;:&quot;uuid&quot;,
			&quot;name&quot;:&quot;우리들의 기록&quot;,
			&quot;cover&quot;:{
				&quot;assetId&quot;:&quot;uuid&quot;,
				&quot;width&quot;:1080,
				&quot;height&quot;:1350,
				&quot;mimeType&quot;:&quot;image/jpeg&quot;
			},
			&quot;memberCount&quot;:7,
			&quot;recordCount&quot;:124,
			&quot;createdAt&quot;:&quot;2025-12-01T03:12:00Z&quot;,
			&quot;lastActivityAt&quot;:&quot;2026-01-14T18:30:00Z&quot;,
			&quot;latestPost&quot;:{
			&quot;postId&quot;:&quot;uuid&quot;,
				&quot;title&quot;:&quot;카페 투어&quot;,
				&quot;eventAt&quot;:&quot;2026-01-14T18:30:00Z&quot;,
				&quot;placeName&quot;:&quot;성수동&quot;
			},
			&quot;permission&quot;:&quot;ADMIN&quot;,
				&quot;unread&quot;:{
				&quot;hasUnread&quot;:true,
				&quot;unreadCount&quot;:3,
				&quot;lastReadAt&quot;:&quot;2026-01-12T09:00:00Z&quot;
			}
		}
	]
}

</code></pre>
<blockquote>
<p><code>permission</code>, <code>unread</code> 필드는 <strong>선택적으로 제공</strong>될 수 있으며,</p>
<p><code>unread</code>는 추후 “새 글 표시(🔴 빨간불)” 기능을 위해 도입될 수 있다.</p>
</blockquote>
<hr>
<h2>Error</h2>
<p>아래 경우를 제외하면 대부분 <code>400</code>, <code>500 (Internal Server)</code> 에러를 반환한다.</p>

오류 상황 | Status Code | Message
-- | -- | --
Access Token / userId 인가 오류 | 401 UNAUTHORIZED | Access token is required.
인증 실패 | 401 UNAUTHORIZED | Unauthorized (UserGuard 기본 메시지)


<hr>
<!-- notionvc: 49ebfc98-6ffe-4e8e-b1a1-5e1cc5204cf0 -->

<h2>Notes</h2>
<ul>
<li>본 API는 <strong>그룹 목록 화면(요약 카드)</strong> 을 위한 API이다.</li>
<li>그룹별 상세 정보, 멤버 관리, 기록 목록 조회는 별도의 Group API를 사용한다.</li>
<li><code>lastActivityAt</code> 기준으로 클라이언트에서 정렬이 가능하다.</li>
</ul>
<hr>
<!-- notionvc: 4ab31813-05b3-401c-a99e-46858fff9716 -->