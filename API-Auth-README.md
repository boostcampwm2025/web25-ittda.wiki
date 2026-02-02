<h1>인증 / 세션 모델 설계</h1>
<p>본 문서는 ittda 서비스의 인증 및 세션 모델을 설명한다.</p>
<h2>설계 목표</h2>
<p>본 시스템은 다음 요구사항을 동시에 만족해야 한다.</p>
<ol>
<li>로그인 이전에도 사용자 활동 허용</li>
<li>OAuth 기반 소셜 로그인 (Google / Kakao)</li>
<li>게스트 활동 데이터의 안전한 유저 이관</li>
<li>JWT 기반 API 인증 + RBAC</li>
<li>웹 / 앱 공통 세션 모델</li>
<li>Access Token 탈취 위험 최소화</li>
</ol>
<p>이를 위해 <strong>게스트 세션(Guest Session)을 1급 엔티티로 취급</strong>하며,</p>
<p>OAuth 로그인 이후 <strong>명시적 병합(Merge)</strong> 단계를 둔다.</p>
<hr>
<h2>Principal 정의</h2>

구분 | 설명
-- | --
Guest Principal | 로그인 전 익명 사용자
User Principal | OAuth 로그인 완료 사용자


<hr>
<h2>토큰 전략</h2>
<h3>Access Token</h3>
<ul>
<li>용도: API 인증</li>
<li>전달: <code>Authorization: Bearer</code></li>
<li>저장: 메모리 / 앱 상태</li>
<li>만료: 15분</li>
<li>Stateless</li>
</ul>
<h3>Refresh Token</h3>
<ul>
<li>용도: Access Token 재발급</li>
<li>저장: httpOnly Cookie</li>
<li>만료: 14일</li>
<li>서버 저장 (Redis 또는 DB)</li>
<li>Rotation 권장</li>
</ul>
<h3>Guest Session Token</h3>
<ul>
<li>용도: 로그인 전 사용자 식별</li>
<li>저장:
<ul>
<li>Web: httpOnly Cookie 또는 localStorage</li>
<li>App: Secure Storage</li>
</ul>
</li>
<li>만료: 1~7일</li>
<li>서버 발급 식별자 필수</li>
</ul>
<hr>
<h2>전체 로그인 흐름</h2>
<pre><code>POST /v1/auth/guest
 → guestSessionId 발급

GET /v1/auth/google
 → OAuth Redirect

GET /v1/auth/google/callback
 + X-Guest-Session-Id
 → 유저 생성 또는 로그인
 → 게스트 데이터 병합
 → accessToken 반환
 → refreshToken 쿠키 저장

POST /v1/auth/refresh
 → accessToken 재발급

</code></pre>
<!-- notionvc: 6f898c04-a711-49e2-995b-6f3a9694f596 -->