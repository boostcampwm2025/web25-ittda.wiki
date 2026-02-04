<h1>POST /v1/auth/logout</h1>
<p>현재 로그인된 사용자의 <strong>로그아웃을 처리</strong>하는 API이다.</p>
<ul>
<li>Refresh Token을 무효화하여 세션을 종료한다.</li>
<li>클라이언트에 저장된 인증 Cookie를 삭제한다.</li>
</ul>
<hr>
<h2>Request</h2>
<h3>Endpoint</h3>
<pre><code>POST /v1/auth/logout

</code></pre>
<h3>인증 정보</h3>
<ul>
<li>Access Token: ⭕️ 필요</li>
<li>Refresh Token: ⭕️ Cookie로 자동 전송</li>
</ul>
<blockquote>
<p>로그아웃 요청은 <strong>인증된 사용자만</strong> 호출할 수 있다.</p>
</blockquote>
<hr>
<h2>Response</h2>
<h3>성공 응답</h3>
<ul>
<li>Response Body는 존재하지 않는다.</li>
<li>서버는 다음 처리를 수행한다.
<ul>
<li>Refresh Token 무효화</li>
<li>인증 관련 Cookie 삭제</li>
</ul>
</li>
</ul>
<hr>
<h2>서버 동작</h2>
<pre><code>1. Access Token 검증 (JwtAuthGuard)
2. userId 추출
3. Refresh Token 무효화 (Redis 또는 DB)
4. 인증 Cookie 삭제

</code></pre>
<hr>
<h2>Error</h2>
<p>아래 경우를 제외하면 대부분 <code>400</code>, <code>500 (Internal Server)</code> 에러를 반환한다.</p>

오류 상황 | Status Code | Message
-- | -- | --
인증 실패 | 401 UNAUTHORIZED | 이미 로그아웃되었거나 유효하지 않은 세션입니다.
인증 실패 | 401 UNAUTHORIZED | Unauthorized (UserGuard 기본 메시지)
사용자 조회 실패 | 404 NOT_FOUND | 해당 사용자를 찾을 수 없습니다.


<hr>
<h2>Notes</h2>
<ul>
<li>이미 로그아웃된 상태에서 다시 호출한 경우에도 <code>401 UNAUTHORIZED</code>를 반환한다.</li>
<li>로그아웃은 <strong>Refresh Token 기준으로 세션을 종료</strong>한다.</li>
<li>Access Token은 Stateless 하므로 서버에서 별도 폐기하지 않는다.</li>
</ul>
<!-- notionvc: 52aac283-a316-47de-9103-ad8037368145 -->