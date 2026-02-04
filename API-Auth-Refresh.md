<h1>POST /v1/auth/refresh</h1>
<p>Refresh Token을 이용해 <strong>새로운 Access Token을 재발급</strong>하는 API이다.</p>
<ul>
<li>Access Token이 만료된 경우 사용한다.</li>
<li>Refresh Token은 <strong>httpOnly Cookie</strong> 로 자동 전송된다.</li>
</ul>
<hr>
<h2>Request</h2>
<h3>Endpoint</h3>
<pre><code>POST /v1/auth/refresh

</code></pre>
<h3>인증 정보</h3>
<ul>
<li>Access Token: ❌ 필요 없음</li>
<li>Refresh Token: ⭕️ Cookie로 자동 전송</li>
</ul>
<blockquote>
<p>클라이언트는 Refresh Token을 직접 다루지 않는다.</p>
</blockquote>
<hr>
<h2>Response</h2>
<h3>성공 응답</h3>
<ul>
<li>Response Body는 존재하지 않는다.</li>
<li>서버는 아래 방식으로 토큰을 전달한다.</li>
</ul>
<pre><code>- Authorization Header: 새 Access Token
- Cookie: (필요 시) 갱신된 Refresh Token

</code></pre>
<blockquote>
<p>Refresh Token은 Rotation 정책에 따라 재발급될 수 있다.</p>
</blockquote>
<hr>
<h2>서버 동작 개요</h2>
<pre><code>1. Refresh Token 유효성 검증
2. Refresh Token 재사용/만료 여부 확인
3. userId 추출
4. 새로운 Access Token 발급
5. (필요 시) Refresh Token 재발급 및 Cookie 갱신

</code></pre>
<hr>
<h2>Error</h2>
<p>아래 경우를 제외하면 대부분 <code>400</code>, <code>500 (Internal Server)</code> 에러를 반환한다.</p>

오류 상황 | Status Code | Message
-- | -- | --
Refresh Token 없음 | 401 UNAUTHORIZED | No refresh token
Refresh Token 만료 | 401 UNAUTHORIZED | Refresh token expired
Refresh Token 재사용 | 401 UNAUTHORIZED | Refresh token reuse
인증 실패 | 401 UNAUTHORIZED | Unauthorized (UserGuard 기본 메시지)


<hr>
<h2>Notes</h2>
<ul>
<li>Refresh Token은 <strong>단독 인증 수단</strong>이며, Access Token은 필요하지 않다.</li>
<li>Refresh Token이 유효하지 않은 경우, 클라이언트는 <strong>재로그인 흐름으로 전환</strong>해야 한다.</li>
<li>본 API는 <strong>JWT Rotation 정책</strong>을 전제로 설계되었다.</li>
</ul>
<hr>
<!-- notionvc: a459a3a0-4b4c-4465-b095-7f6ab81362f2 -->