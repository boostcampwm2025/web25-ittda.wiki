<h1>GET /v1/me</h1>
<p>로그인된 사용자 본인의 <strong>프로필 정보 + 마이페이지 통계(stats)</strong> 를 조회한다.</p>
<hr>
<h2>Request</h2>
<h3>Endpoint</h3>
<pre><code>GET /v1/me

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
<ul>
<li><code>monthlyCounts</code>는 <strong>최근 12달 통계</strong>를 반환한다.</li>
</ul>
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
      settings: Record&lt;string, any&gt;,
      createdAt: string,
      deletedAt: string | null
    },
    stats: {
      recentTags: [&quot;맛집&quot;, &quot;여행&quot;],
      frequentTags: [&quot;산책&quot;, &quot;코딩&quot;],
      recentEmotions: [&quot;기쁨&quot;, &quot;설렘&quot;],
      frequentEmotions: [&quot;평온&quot;],
      totalPosts: number,
      totalImages: number,
      frequentLocations: [
		    {
			    placeName: string,
			    count: number,
		    }  
      ],
      monthlyCounts: [
		    {
			    month: &quot;YYYY-MM&quot;,
			    count: number,
		    }
      ]
    }
  },
  meta: {}
  error: null
}
</code></pre>
<hr>
<h2>Error</h2>
<p>아래 경우를 제외하면 대부분 <code>400</code>, <code>500 (Internal Server)</code> 에러를 반환한다.</p>

오류 상황 | Status Code | Message
-- | -- | --
Access Token / userId 인가 오류 | 401 UNAUTHORIZED | Access token is required.
인증 실패 | 401 UNAUTHORIZED | Unauthorized (UserGuard 기본 메시지)


<hr>
<h2>Notes</h2>
<ul>
<li><code>monthlyCounts</code>는 <code>&quot;YYYY-MM&quot;</code> 포맷으로 월 단위를 표현하며, <strong>최근 12개월</strong> 데이터를 반환한다.</li>
<li>본 API는 <code>/me</code> 기반(Self-service) API로, userId를 직접 입력받지 않고 <strong>JWT 기반으로 사용자 식별</strong>을 수행한다.</li>
</ul>
<hr>
<!-- notionvc: c7903ba0-485c-4b8e-adbc-0461bf0a516a -->