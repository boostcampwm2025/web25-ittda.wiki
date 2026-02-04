<h1>PATCH /v1/me</h1>
<p>로그인된 사용자 본인의 <strong>프로필 정보(닉네임, 프로필 이미지)</strong> 를 수정한다.</p>
<hr>
<h2>Request</h2>
<h3>Endpoint</h3>
<pre><code>PATCH /v1/me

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
<h3>Request Body</h3>
<pre><code class="language-json">{
	&quot;nickname&quot;:&quot;string&quot;,
	&quot;profileImageId&quot;:&quot;string&quot;
}

</code></pre>

필드 | 타입 | 필수 | 설명
-- | -- | -- | --
nickname | string | ⭕️ | 사용자 닉네임
profileImageId | string | ⭕️ | 프로필 이미지 ID

---

<h2>Response</h2>
<h3>성공 응답 (200)</h3>
<pre><code class="language-json">{
  success: true,
  data: {
    userId: string,
    user: {
      id: string,
      email: string,
      nickname: string,
      provider: 'google' | 'kakao'
      providerId: string,
      profileImageId: string | null,
      profileImage: undefined | { url: string },
      settings: Record&lt;string, any&gt;,
      createdAt: string,
    },
    stat: {
      recentTags: [&quot;맛집&quot;, &quot;여행&quot;],
      frequentTags: [&quot;산책&quot;, &quot;코딩&quot;],
      recentEmotions: [&quot;기쁨&quot;, &quot;설렘&quot;],
      frequentEmotions: [&quot;평온&quot;]
    }
  },
  error: null
}
</code></pre>
<blockquote>
<p><code>profileImage</code>는 <code>profileImageId</code>가 유효한 경우에만 반환되며,</p>
<p>이미지 정보가 없는 경우 <code>undefined</code>일 수 있다.</p>
</blockquote>
<hr>
<h2>Error</h2>
<p>아래 경우를 제외하면 대부분 <code>400</code>, <code>500 (Internal Server)</code> 에러를 반환한다.</p>

오류 상황 | Status Code | Message
-- | -- | --
Access Token / userId 인가 오류 | 401 UNAUTHORIZED | Access token is required.
인증 실패 | 401 UNAUTHORIZED | Unauthorized (UserGuard 기본 메시지)
닉네임 길이 오류 | 400 BAD_REQUEST | 닉네임은 최소 2자 이상, 최대 50자까지 가능합니다.
닉네임 형식 오류 | 400 BAD_REQUEST | 닉네임은 한글, 영어, 숫자만 입력 가능합니다.


<!-- notionvc: 78b316af-ba0e-4084-ae58-6dc12764ebaa -->

<hr>
<h2>Notes</h2>
<ul>
<li>본 API는 <code>/me</code> 기반(Self-service) API로, <strong>본인 정보만 수정 가능</strong>하다.</li>
<li>닉네임 유효성 검사는 서버에서 수행된다.</li>
<li>프로필 이미지 변경은 <code>profileImageId</code> 기준으로 처리된다.</li>
</ul>
<!-- notionvc: 74d15dab-18b1-4caf-837e-a2559e632cbd -->