<h1>DELETE /v1/me</h1>
<p>로그인된 사용자 본인의 <strong>회원 탈퇴</strong>를 처리한다.</p>
<ul>
<li>
<p>사용자는 즉시 시스템에서 제거되지 않으며,</p>
<p><strong>Soft Delete 방식</strong>으로 처리된다.</p>
</li>
</ul>
<hr>
<h2>Request</h2>
<h3>Endpoint</h3>
<pre><code>DELETE /v1/me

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
<h3>성공 응답 (204 No Content)</h3>
<ul>
<li>Response Body는 존재하지 않는다.</li>
<li>서버는 사용자 계정을 <strong>탈퇴 상태로 처리</strong>한다.</li>
</ul>
<hr>
<h2>서버 동작</h2>
<pre><code>1. Access Token 검증 (JwtAuthGuard)
2. userId 추출
3. 사용자 존재 여부 확인
4. deletedAt 컬럼에 탈퇴 시각 기록 (Soft Delete)

</code></pre>
<hr>
<h2>참고 사항</h2>
<ul>
<li>
<p>사용자는 DB에서 즉시 삭제되지 않으며,</p>
<p><code>deletedAt</code> 컬럼에 탈퇴 시각을 기록하는 <strong>Soft Delete 방식</strong>으로 처리된다.</p>
</li>
</ul>
<hr>
<h2>💡 기술적 참고 사항 (Implementation Detail)</h2>
<ol>
<li><strong>데이터 무결성</strong>
<ul>
<li>모든 API는 <code>JwtAuthGuard</code>를 통해 검증된 <code>userId</code>를 기준으로 동작한다.</li>
<li>타인의 정보를 열람하거나 수정하는 것은 불가능하다.</li>
</ul>
</li>
<li><strong>Soft Delete 처리</strong>
<ul>
<li><code>Post</code> 엔티티 조회 시 <code>deleted_at IS NULL</code> 조건이 자동으로 반영된다.</li>
<li>탈퇴 사용자가 작성한 게시물은 조회 및 통계에서 제외된다.</li>
<li>이에 따라 삭제된 게시물의 <strong>태그 / 감정 데이터 또한 통계 집계 대상에서 제외</strong>된다.</li>
</ul>
</li>
</ol>
<hr>
<h2>Error</h2>
<p>아래 경우를 제외하면 대부분 <code>400</code>, <code>500 (Internal Server)</code> 에러를 반환한다.</p>

오류 상황 | Status Code | Message
-- | -- | --
Access Token / userId 인가 오류 | 401 UNAUTHORIZED | Access token is required.
인증 실패 | 401 UNAUTHORIZED | Unauthorized (UserGuard 기본 메시지)
이미 탈퇴한 회원 | 404 BAD_REQUEST | 존재하지 않는 사용자이거나 이미 탈퇴 처리되었습니다.


<hr>
<h2>Notes</h2>
<ul>
<li>탈퇴 처리 이후에는 모든 인증 관련 API 접근이 차단된다.</li>
<li>Soft Delete 정책은 <strong>데이터 추적 및 통계 일관성 유지</strong>를 위한 설계이다.</li>
</ul>
<!-- notionvc: b9949605-fad4-4bac-ab4f-4d7946c785c8 -->