HTML
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>wkddudwnsinbhs</title>
  <link rel="preconnect" href="https://cdn.jsdelivr.net" />
  <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
  <style>
    :root {
      --bg-page: #f8fafc;
      --bg-card: #ffffff;
      --text-main: #0f172a;
      --text-sub: #64748b;
      --border-color: #e2e8f0;
      --accent: #2563eb;
      --accent-soft: #eff6ff;
      --accent-hover: #1d4ed8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 24px 16px;
      line-height: 1.5;
    }

    .container {
      width: 100%;
      max-width: 440px;
      background-color: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 24px;
      padding: 40px 28px;
      box-shadow: 0 4px 24px rgba(15, 23, 42, 0.04);
      text-align: center;
    }

    /* 프로필 영역 */
    .avatar {
      width: 88px;
      height: 88px;
      margin: 0 auto 18px;
      border-radius: 50%;
      background: linear-gradient(135deg, #eff6ff 0%, #dbeafe 100%);
      border: 2px solid #bfdbfe;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--accent);
      font-size: 32px;
      font-weight: 700;
      overflow: hidden;
    }

    .avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .nickname {
      font-size: 1.35rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--text-main);
    }

    .bio {
      margin-top: 6px;
      font-size: 0.95rem;
      color: var(--text-sub);
      font-weight: 400;
    }

    /* 구분선 */
    .divider {
      height: 1px;
      background-color: var(--border-color);
      margin: 26px 0;
    }

    /* 섹션 공통 */
    .section {
      text-align: left;
    }

    .section + .section {
      margin-top: 26px;
    }

    .section-title {
      font-size: 0.78rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-sub);
      margin-bottom: 12px;
    }

    /* 스킬 칩 영역 */
    .skills-wrap {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .skill-chip {
      display: inline-flex;
      align-items: center;
      padding: 6px 13px;
      font-size: 0.85rem;
      font-weight: 500;
      color: var(--accent);
      background-color: var(--accent-soft);
      border: 1px solid #dbeafe;
      border-radius: 999px;
      transition: transform 0.15s ease, background-color 0.15s ease;
    }

    .skill-chip:hover {
      transform: translateY(-1px);
      background-color: #dbeafe;
    }

    /* 링크 버튼 영역 */
    .links-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .link-btn {
      display: flex;
      align-items: center;
      justify-content: space-between;
      width: 100%;
      padding: 14px 18px;
      background-color: #ffffff;
      border: 1.5px solid var(--border-color);
      border-radius: 14px;
      text-decoration: none;
      color: var(--text-main);
      font-weight: 600;
      font-size: 0.95rem;
      transition: all 0.18s ease;
    }

    .link-btn-left {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .link-btn svg.icon {
      width: 20px;
      height: 20px;
      fill: currentColor;
    }

    .link-btn svg.arrow {
      width: 16px;
      height: 16px;
      stroke: var(--text-sub);
      transition: transform 0.18s ease, stroke 0.18s ease;
    }

    .link-btn:hover {
      border-color: var(--accent);
      background-color: var(--accent-soft);
      color: var(--accent);
      transform: translateY(-2px);
      box-shadow: 0 6px 16px rgba(37, 99, 235, 0.1);
    }

    .link-btn:hover svg.arrow {
      stroke: var(--accent);
      transform: translateX(3px);
    }

    footer {
      margin-top: 32px;
      font-size: 0.78rem;
      color: #94a3b8;
    }
  </style>
</head>
<body>
  <main class="container">
    <!-- 프로필 섹션 -->
    <header>
      <div class="avatar">
        <!-- 프로필 이미지를 넣으려면 아래 주석을 풀고 src에 이미지 경로를 넣으세요 -->
        <!-- <img src="profile.jpg" alt="프로필 사진" /> -->
        W
      </div>
      <h1 class="nickname">wkddudwnsinbhs</h1>
      <p class="bio">곧 있으면 고2될 놈</p>
    </header>

    <div class="divider"></div>

    <!-- 스킬 섹션 -->
    <section class="section" aria-label="스킬">
      <h2 class="section-title">Skills</h2>
      <div class="skills-wrap">
        <!-- 본인의 스킬에 맞게 수정/추가하세요 -->
        <span class="skill-chip">HTML</span>
        <span class="skill-chip">CSS</span>
        <span class="skill-chip">JavaScript</span>
        <span class="skill-chip">Python</span>
        <span class="skill-chip">Git &amp; GitHub</span>
      </div>
    </section>

    <!-- 링크 섹션 -->
    <section class="section" aria-label="링크">
      <h2 class="section-title">Links</h2>
      <div class="links-list">
        <!-- href에 본인의 실제 GitHub 주소를 입력하세요 -->
        <a class="link-btn" href="https://github.com/wkddudwnsinbhs" target="_blank" rel="noopener noreferrer">
          <span class="link-btn-left">
            <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
              <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
            </svg>
            <span>GitHub</span>
          </span>
          <svg class="arrow" viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M5 12h14M12 5l7 7-7 7" />
          </svg>
        </a>
      </div>
    </section>

    <footer>
      © 2026 wkddudwnsinbhs
    </footer>
  </main>
</body>
</html>
