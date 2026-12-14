<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>台灣消費者物價指數（CPI）經濟指標專題分析報告</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-page: #f1f5f9;
      --bg-card: #ffffff;
      --navy: #0f294a;
      --navy-light: #1e3a5f;
      --blue: #1d4ed8;
      --light-blue: #eff6ff;
      --red: #dc2626;
      --dark-red: #b91c1c;
      --light-red: #fef2f2;
      --teal: #0d9488;
      --light-teal: #f0fdfa;
      --text: #1e293b;
      --muted: #475569;
      --border: #cbd5e1;
      --shadow: 0 4px 20px rgba(15, 41, 74, 0.06);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background-color: var(--bg-page);
      font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: var(--text);
      line-height: 1.65;
    }

    /* Sticky Top Navigation Bar */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 1000;
      background: rgba(15, 41, 74, 0.96);
      backdrop-filter: blur(8px);
      color: #ffffff;
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
      padding: 0 24px;
    }

    .nav-inner {
      max-width: 1180px;
      margin: 0 auto;
      height: 64px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand {
      font-size: 18px;
      font-weight: 900;
      letter-spacing: 0.5px;
      display: flex;
      align-items: center;
      gap: 10px;
      white-space: nowrap;
    }

    .brand-badge {
      background: var(--red);
      color: #ffffff;
      font-size: 12px;
      padding: 3px 8px;
      border-radius: 4px;
      font-weight: 700;
    }

    .nav-links {
      display: flex;
      gap: 6px;
      overflow-x: auto;
    }

    .nav-links a {
      color: #cbd5e1;
      text-decoration: none;
      font-size: 14.5px;
      font-weight: 700;
      padding: 8px 12px;
      border-radius: 6px;
      transition: all 0.15s;
      white-space: nowrap;
    }

    .nav-links a:hover {
      background: rgba(255, 255, 255, 0.14);
      color: #ffffff;
    }

    /* Hero Header */
    .hero {
      background: linear-gradient(135deg, #0f294a 0%, #1e3a8a 100%);
      color: #ffffff;
      padding: 52px 24px 56px 24px;
    }

    .hero-inner {
      max-width: 1180px;
      margin: 0 auto;
    }

    .hero-tag {
      display: inline-block;
      background: rgba(255, 255, 255, 0.15);
      border: 1px solid rgba(255, 255, 255, 0.28);
      padding: 4px 14px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: 700;
      margin-bottom: 14px;
      color: #dbeafe;
    }

    .hero h1 {
      font-size: clamp(26px, 4vw, 38px);
      font-weight: 900;
      line-height: 1.3;
      margin-bottom: 12px;
    }

    .hero p {
      font-size: 17px;
      color: #e2e8f0;
      max-width: 820px;
    }

    .hero-meta {
      margin-top: 22px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .meta-pill {
      background: rgba(15, 23, 42, 0.45);
      padding: 6px 14px;
      border-radius: 6px;
      font-size: 14px;
      color: #cbd5e1;
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    /* Main Container */
    .container {
      max-width: 1180px;
      margin: 0 auto;
      padding: 36px 24px 72px 24px;
      display: flex;
      flex-direction: column;
      gap: 36px;
    }

    /* Section Card Wrapper */
    .report-section {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 14px;
      box-shadow: var(--shadow);
      padding: 30px 32px;
      scroll-margin-top: 84px;
    }

    .section-header {
      border-bottom: 2px solid #e2e8f0;
      padding-bottom: 14px;
      margin-bottom: 24px;
    }

    .section-kicker {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 14px;
      font-weight: 700;
      color: var(--blue);
      margin-bottom: 6px;
    }

    .time-badge {
      background: var(--light-blue);
      color: var(--blue);
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 13px;
    }

    .section-title {
      font-size: clamp(21px, 2.6vw, 26px);
      font-weight: 900;
      color: var(--navy);
      line-height: 1.35;
    }

    /* Grid Layouts */
    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1.15fr;
      gap: 24px;
      align-items: stretch;
    }

    .grid-equal {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
    }

    @media (max-width: 900px) {
      .grid-2, .grid-equal {
        grid-template-columns: 1fr;
      }
      .report-section {
        padding: 22px 18px;
      }
    }

    /* KPI Cards */
    .kpi-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 18px;
    }

    @media (max-width: 540px) {
      .kpi-row {
        grid-template-columns: 1fr;
      }
    }

    .kpi-box {
      background: #f8fafc;
      border: 1.5px solid var(--border);
      border-top: 5px solid var(--navy);
      border-radius: 10px;
      padding: 14px 10px;
      text-align: center;
    }

    .kpi-box.alert {
      background: var(--light-red);
      border-top-color: var(--red);
    }

    .kpi-box .lbl {
      font-size: 14px;
      font-weight: 700;
      color: var(--muted);
    }

    .kpi-box .num {
      font-size: 30px;
      font-weight: 900;
      color: var(--navy);
      margin: 4px 0;
    }

    .kpi-box.alert .num {
      color: var(--red);
    }

    .kpi-box .sub {
      font-size: 13.5px;
      font-weight: 700;
      color: var(--text);
    }

    /* Sub-panels */
    .sub-card {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 20px;
    }

    .sub-card h3 {
      font-size: 18.5px;
      font-weight: 700;
      color: var(--navy);
      margin-bottom: 12px;
    }

    .clean-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 12px;
      font-size: 16.5px;
    }

    .clean-list li strong {
      color: var(--navy);
    }

    /* Tables */
    .table-wrap {
      overflow-x: auto;
      margin-bottom: 22px;
    }

    table.web-table {
      width: 100%;
      border-collapse: collapse;
      border-radius: 8px;
      overflow: hidden;
      border: 1px solid var(--border);
    }

    table.web-table th {
      background: var(--navy);
      color: #ffffff;
      font-size: 16px;
      font-weight: 700;
      padding: 12px 14px;
      text-align: center;
    }

    table.web-table td {
      font-size: 16.5px;
      padding: 13px 14px;
      border-bottom: 1px solid var(--border);
      border-right: 1px solid var(--border);
    }

    /* AI vs My View Cards */
    .view-card {
      border-radius: 12px;
      overflow: hidden;
      border: 2px solid var(--blue);
      background: var(--light-blue);
    }

    .view-card.mine {
      border-color: var(--dark-red);
      background: var(--light-red);
    }

    .view-head {
      background: var(--blue);
      color: #ffffff;
      font-size: 19px;
      font-weight: 700;
      padding: 14px 20px;
    }

    .view-card.mine .view-head {
      background: var(--dark-red);
    }

    .view-body {
      padding: 20px 22px;
      display: flex;
      flex-direction: column;
      gap: 16px;
      font-size: 16.5px;
    }

    .view-item strong {
      display: block;
      font-size: 17.5px;
      color: var(--navy);
      margin-bottom: 3px;
    }

    .view-card.mine .view-item strong {
      color: var(--dark-red);
    }

    /* Method Steps */
    .method-callout {
      background: var(--light-blue);
      border-left: 5px solid var(--blue);
      padding: 16px 20px;
      border-radius: 8px;
      margin-bottom: 22px;
      font-size: 17px;
      color: var(--navy);
    }

    .steps-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
      margin-bottom: 22px;
    }

    @media (max-width: 820px) {
      .steps-grid {
        grid-template-columns: 1fr;
      }
    }

    .step-box {
      border: 1.5px solid var(--border);
      border-radius: 10px;
      overflow: hidden;
      background: #ffffff;
    }

    .step-top {
      background: var(--navy);
      color: #ffffff;
      padding: 12px 14px;
      text-align: center;
    }

    .step-box.b2 .step-top { background: var(--blue); }
    .step-box.b3 .step-top { background: var(--teal); }

    .step-top h4 {
      font-size: 18px;
      font-weight: 700;
    }

    .step-top span {
      font-size: 13.5px;
      opacity: 0.9;
    }

    .step-text {
      padding: 16px;
      font-size: 16px;
      color: var(--text);
    }

    .formula-banner {
      background: var(--navy);
      color: #ffffff;
      padding: 16px 20px;
      border-radius: 10px;
      text-align: center;
      font-size: 17.5px;
      font-weight: 700;
    }

    /* Conclusion & QA */
    .bottom-callouts {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
      margin-top: 20px;
    }

    @media (max-width: 820px) {
      .bottom-callouts {
        grid-template-columns: 1fr;
      }
    }

    .box-conclusion {
      background: var(--navy);
      color: #ffffff;
      padding: 18px 20px;
      border-radius: 10px;
      font-size: 16.5px;
      font-weight: 700;
    }

    .box-qa {
      background: var(--light-red);
      border: 2px solid var(--red);
      color: var(--dark-red);
      padding: 18px 20px;
      border-radius: 10px;
      font-size: 16.5px;
      font-weight: 700;
    }

    /* Accordion for Presenter Script */
    details.script-toggle {
      margin-top: 20px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: #f8fafc;
    }

    details.script-toggle summary {
      padding: 11px 16px;
      font-size: 15px;
      font-weight: 700;
      color: var(--navy);
      cursor: pointer;
      list-style: none;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    details.script-toggle summary::-webkit-details-marker {
      display: none;
    }

    details.script-toggle summary::after {
      content: "展開講稿 ▼";
      font-size: 13px;
      color: var(--blue);
    }

    details.script-toggle[open] summary::after {
      content: "收合講稿 ▲";
    }

    .script-body {
      padding: 14px 18px 18px 18px;
      border-top: 1px solid var(--border);
      font-size: 15.5px;
      color: #334155;
      line-height: 1.75;
      background: #ffffff;
      border-radius: 0 0 8px 8px;
    }

    .source-note {
      margin-top: 14px;
      font-size: 13.5px;
      color: var(--muted);
    }

    footer.site-footer {
      background: #0f172a;
      color: #94a3b8;
      text-align: center;
      padding: 24px;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <!-- Top Navigation -->
  <nav class="navbar">
    <div class="nav-inner">
      <div class="brand">
        <span class="brand-badge">經濟指標報告</span>
        <span>台灣消費者物價指數（CPI）分析</span>
      </div>
      <div class="nav-links">
        <a href="#sec1">1. 當期戰報</a>
        <a href="#sec2">2. 預期落差 (3)</a>
        <a href="#sec3">3. AI vs. 個人觀點 (1)(2)</a>
        <a href="#sec4">4. 預測方式 (4)</a>
        <a href="#sec5">5. 12月預測結果 (5)</a>
      </div>
    </div>
  </nav>

  <!-- Hero Banner -->
  <header class="hero">
    <div class="hero-inner">
      <span class="hero-tag">20 分鐘專題報告整理網頁｜完整涵蓋簡報架構規範 (1) 至 (5)</span>
      <h1>台灣消費者物價指數（CPI）即時分析與下期預測</h1>
      <p>從行政院主計總處最新公布之 2026 年 11 月 CPI 數據出發，拆解市場預期落差、對比 AI 與生活體感視角，並透過先行指標與季節性因子推估 12 月物價走勢。</p>
      <div class="hero-meta">
        <span class="meta-pill">指標發布機構：行政院主計總處（2026/12/08 公布）</span>
        <span class="meta-pill">核心指標：11 月 CPI 年增 2.53%（連 7 個月破 2%）</span>
        <span class="meta-pill">下期預測：12 月預估 2.45%～2.65%</span>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="container">

    <!-- ==================== SECTION 1 ==================== -->
    <section id="sec1" class="report-section">
      <div class="section-header">
        <div class="section-kicker">
          <span>PART 01｜當期即時經濟指標分析（背景與最新戰報）</span>
          <span class="time-badge">建議時間：0–4 分鐘</span>
        </div>
        <h2 class="section-title">11 月台灣 CPI 衝上 2.53%，連續 7 個月突破 2% 通膨警戒線</h2>
      </div>

      <div class="grid-2">
        <div>
          <div class="kpi-row">
            <div class="kpi-box alert">
              <div class="lbl">11 月 CPI 年增</div>
              <div class="num">2.53%</div>
              <div class="sub">較 10 月擴大</div>
            </div>
            <div class="kpi-box">
              <div class="lbl">突破 2% 警戒</div>
              <div class="num">連 7 月</div>
              <div class="sub">通膨壓力延續</div>
            </div>
            <div class="kpi-box alert">
              <div class="lbl">外食費年增率</div>
              <div class="num">3.16%</div>
              <div class="sub">日常最有感</div>
            </div>
          </div>

          <div class="sub-card">
            <h3>重點解讀：為什麼這份數據重要？</h3>
            <ul class="clean-list">
              <li><strong>• 指標白話文：</strong>衡量一般家庭購買「同一籃子生活必需品」，今年比去年貴了多少百分比。</li>
              <li><strong>• 漲勢再度擴大：</strong>11 月年增 2.53%（高於 10 月的 2.28%），顯示通膨並未明顯降溫。</li>
              <li><strong>• 全面性物價墊高：</strong>食、衣、住、行、育、樂、醫療七大類物價全數上漲，並非單一蔬果短期波動。</li>
            </ul>
          </div>
        </div>

        <div class="sub-card">
          <h3>2026 年 5–11 月台灣 CPI 年增率走勢（%）</h3>
          <svg viewBox="0 0 620 340" style="width: 100%; height: auto;">
            <line x1="60" y1="30" x2="590" y2="30" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="60" y1="95" x2="590" y2="95" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="60" y1="160" x2="590" y2="160" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="60" y1="225" x2="590" y2="225" stroke="#0f294a" stroke-width="2.5" stroke-dasharray="8,6"/>
            <line x1="60" y1="290" x2="590" y2="290" stroke="#94a3b8" stroke-width="2"/>

            <text x="50" y="35" text-anchor="end" font-size="14" fill="#475569" font-weight="700">2.6%</text>
            <text x="50" y="100" text-anchor="end" font-size="14" fill="#475569" font-weight="700">2.4%</text>
            <text x="50" y="165" text-anchor="end" font-size="14" fill="#475569" font-weight="700">2.2%</text>
            <text x="50" y="230" text-anchor="end" font-size="14" fill="#0f294a" font-weight="900">2.0%</text>
            <text x="50" y="295" text-anchor="end" font-size="14" fill="#475569" font-weight="700">1.8%</text>

            <rect x="425" y="202" width="160" height="22" rx="4" fill="#eff6ff"/>
            <text x="505" y="218" text-anchor="middle" font-size="13" fill="#0f294a" font-weight="700">央行 2.0% 通膨警戒線</text>

            <polyline fill="none" stroke="#dc2626" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"
              points="100,147 175,88.5 250,56 325,108 400,176.25 475,134 550,52.75"/>

            <circle cx="100" cy="147" r="6" fill="#dc2626"/>
            <text x="100" y="131" text-anchor="middle" font-size="14" fill="#dc2626" font-weight="700">2.24%</text>

            <circle cx="175" cy="88.5" r="6" fill="#dc2626"/>
            <text x="175" y="72" text-anchor="middle" font-size="14" fill="#dc2626" font-weight="700">2.42%</text>

            <circle cx="250" cy="56" r="6" fill="#dc2626"/>
            <text x="250" y="40" text-anchor="middle" font-size="14" fill="#dc2626" font-weight="700">2.52%</text>

            <circle cx="325" cy="108" r="6" fill="#dc2626"/>
            <text x="325" y="92" text-anchor="middle" font-size="14" fill="#dc2626" font-weight="700">2.36%</text>

            <circle cx="400" cy="176.25" r="6" fill="#dc2626"/>
            <text x="400" y="160" text-anchor="middle" font-size="14" fill="#dc2626" font-weight="700">2.15%</text>

            <circle cx="475" cy="134" r="6" fill="#dc2626"/>
            <text x="475" y="118" text-anchor="middle" font-size="14" fill="#dc2626" font-weight="700">2.28%</text>

            <circle cx="550" cy="52.75" r="8" fill="#dc2626" stroke="#ffffff" stroke-width="2"/>
            <text x="550" y="34" text-anchor="middle" font-size="16" fill="#b91c1c" font-weight="900">2.53%</text>

            <text x="100" y="318" text-anchor="middle" font-size="15" fill="#1e293b" font-weight="700">5月</text>
            <text x="175" y="318" text-anchor="middle" font-size="15" fill="#1e293b" font-weight="700">6月</text>
            <text x="250" y="318" text-anchor="middle" font-size="15" fill="#1e293b" font-weight="700">7月</text>
            <text x="325" y="318" text-anchor="middle" font-size="15" fill="#1e293b" font-weight="700">8月</text>
            <text x="400" y="318" text-anchor="middle" font-size="15" fill="#1e293b" font-weight="700">9月</text>
            <text x="475" y="318" text-anchor="middle" font-size="15" fill="#1e293b" font-weight="700">10月</text>
            <text x="550" y="318" text-anchor="middle" font-size="15" fill="#dc2626" font-weight="900">11月</text>
          </svg>
        </div>
      </div>

      <details class="script-toggle">
        <summary>口頭報告逐字稿參考（0:00 – 4:00）</summary>
        <div class="script-body">
          教授、各位同學大家好！今天要分享的即時經濟指標是<strong>台灣消費者物價指數（CPI）</strong>。如果去年買一個 100 元的便當，照最新物價漲幅來算，今年大概要花 102.5 元才買得到。CPI 衡量的就是「一般家庭購買同一籃子生活必需品，今年比去年貴了多少 %」。<br/><br/>
          根據行政院主計總處 12 月 8 日剛公布的 2026 年 11 月數據：第一，<strong>11 月 CPI 年增率衝上 2.53%</strong>，較 10 月（2.28%）再度擴大；第二，已<strong>連續第 7 個月</strong>站上 2% 的央行通膨警戒線；第三，學生與上班族最有感的<strong>「外食費」年增率更高達 3.16%</strong>，且七大類物價全數上漲，代表台灣面臨的是全面性物價墊高。
        </div>
      </details>
      <div class="source-note">資料來源：行政院主計總處（2026/12/08 公布）</div>
    </section>

    <!-- ==================== SECTION 2 ==================== -->
    <section id="sec2" class="report-section">
      <div class="section-header">
        <div class="section-kicker">
          <span>PART 02｜簡報規範 (3)：當期公布資料與市場原先預期落差分析</span>
          <span class="time-badge">建議時間：4–8 分鐘</span>
        </div>
        <h2 class="section-title">實際公布 2.53% 高出市場預期約 0.38 個百分點，機票與外食為主因</h2>
      </div>

      <div class="table-wrap">
        <table class="web-table">
          <thead>
            <tr>
              <th style="width: 25%;">市場原先預期（11 月 CPI）</th>
              <th style="width: 22%;">實際公布值（12/8 公布）</th>
              <th style="width: 23%;">預期落差幅度</th>
              <th style="width: 30%; text-align: left;">市場核心解讀</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td style="text-align: center; font-weight: 700;">約 2.15%（區間 2.1%～2.2%）</td>
              <td style="text-align: center; background: var(--light-red); color: var(--red); font-size: 22px; font-weight: 900;">2.53%</td>
              <td style="text-align: center; background: var(--light-red); color: var(--red); font-size: 18px; font-weight: 900;">高出約 0.38 個百分點</td>
              <td style="font-weight: 700; color: var(--navy);">通膨黏著度超乎預期，降溫速度慢</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="grid-equal">
        <div class="sub-card">
          <h3>物價結構對比：10 月 vs. 11 月年增率（%）</h3>
          <svg viewBox="0 0 500 265" style="width: 100%; height: auto;">
            <rect x="135" y="6" width="16" height="16" rx="3" fill="#1e40af"/>
            <text x="157" y="19" font-size="14" font-weight="700" fill="#1e293b">2026 年 10 月</text>
            <rect x="275" y="6" width="16" height="16" rx="3" fill="#dc2626"/>
            <text x="297" y="19" font-size="14" font-weight="700" fill="#1e293b">2026 年 11 月</text>

            <line x1="55" y1="40" x2="475" y2="40" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="55" y1="100" x2="475" y2="100" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="55" y1="160" x2="475" y2="160" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="55" y1="220" x2="475" y2="220" stroke="#94a3b8" stroke-width="2"/>

            <text x="45" y="45" text-anchor="end" font-size="13" fill="#475569" font-weight="700">3.5%</text>
            <text x="45" y="105" text-anchor="end" font-size="13" fill="#475569" font-weight="700">2.3%</text>
            <text x="45" y="165" text-anchor="end" font-size="13" fill="#475569" font-weight="700">1.2%</text>
            <text x="45" y="225" text-anchor="end" font-size="13" fill="#475569" font-weight="700">0.0%</text>

            <!-- 外食費 -->
            <rect x="85" y="66.7" width="44" height="153.3" rx="4" fill="#1e40af"/>
            <text x="107" y="60" text-anchor="middle" font-size="13.5" font-weight="700" fill="#1e40af">2.98%</text>
            <rect x="135" y="57.5" width="44" height="162.5" rx="4" fill="#dc2626"/>
            <text x="157" y="50" text-anchor="middle" font-size="14.5" font-weight="900" fill="#dc2626">3.16%</text>
            <text x="132" y="247" text-anchor="middle" font-size="15" font-weight="700" fill="#1e293b">外食費</text>

            <!-- 整體 CPI -->
            <rect x="225" y="102.7" width="44" height="117.3" rx="4" fill="#1e40af"/>
            <text x="247" y="96" text-anchor="middle" font-size="13.5" font-weight="700" fill="#1e40af">2.28%</text>
            <rect x="275" y="89.9" width="44" height="130.1" rx="4" fill="#dc2626"/>
            <text x="297" y="82" text-anchor="middle" font-size="14.5" font-weight="900" fill="#dc2626">2.53%</text>
            <text x="272" y="247" text-anchor="middle" font-size="15" font-weight="700" fill="#1e293b">整體 CPI</text>

            <!-- 核心 CPI -->
            <rect x="365" y="128.5" width="44" height="91.5" rx="4" fill="#1e40af"/>
            <text x="387" y="121" text-anchor="middle" font-size="13.5" font-weight="700" fill="#1e40af">1.78%</text>
            <rect x="415" y="124.9" width="44" height="95.1" rx="4" fill="#dc2626"/>
            <text x="437" y="117" text-anchor="middle" font-size="14.5" font-weight="900" fill="#dc2626">1.85%</text>
            <text x="412" y="247" text-anchor="middle" font-size="15" font-weight="700" fill="#1e293b">核心 CPI</text>
          </svg>
        </div>

        <div class="sub-card">
          <h3>為什麼市場猜錯了？三大落差主因</h3>
          <ul class="clean-list" style="gap: 15px;">
            <li><strong>1. 機票價格暴漲：</strong>漲幅創近 5 年最大，出國旅遊需求大幅推升交通類成本。</li>
            <li><strong>2. 外食黏著度高：</strong>年增擴大至 3.16%，餐飲業反映人事與食材成本，漲價後不回頭（價格向下僵固性）。</li>
            <li><strong>3. 民生全面墊高：</strong>醫療、房租與個人隨身用品同步上漲，抵銷商品降價效果。</li>
          </ul>
        </div>
      </div>

      <details class="script-toggle">
        <summary>口頭報告逐字稿參考（4:00 – 8:00）</summary>
        <div class="script-body">
          在數據公布前，財經機構普遍預期 11 月 CPI 會往 2% 靠攏（中位數約 2.15%），但實際公布卻達 2.53%，<strong>高出市場預期約 0.38 個百分點</strong>。從結構圖可以看出，扣除蔬果與能源的「核心 CPI」僅 1.85%，仍在 2% 以下；真正拉高整體數字的是「外食費（3.16%）」與「機票漲幅創 5 年最大」。餐飲業具備經濟學上的<strong>「價格向下僵固性」</strong>——反映成本調漲後就很難降回來，導致市場低估了通膨的黏著度。
        </div>
      </details>
      <div class="source-note">資料來源：行政院主計總處、市場機構調查中位數</div>
    </section>

    <!-- ==================== SECTION 3 ==================== -->
    <section id="sec3" class="report-section">
      <div class="section-header">
        <div class="section-kicker">
          <span>PART 03｜簡報規範 (1) & (2)：AI 的看法 vs. 自己的看法</span>
          <span class="time-badge">建議時間：8–13 分鐘</span>
        </div>
        <h2 class="section-title">AI 認為核心物價平穩可控，但我認為「外食體感通膨」已侵蝕購買力</h2>
      </div>

      <div class="grid-equal">
        <div class="view-card">
          <div class="view-head">(1) AI 的看法：宏觀數據與結構視角</div>
          <div class="view-body">
            <div class="view-item">
              <strong>• 通膨仍屬溫和區間</strong>
              2.53% 雖突破 2% 警戒線，但相較歐美前幾年高通膨仍算可控範圍。
            </div>
            <div class="view-item">
              <strong>• 屬短期季節性干擾</strong>
              機票大漲與旅遊旺季屬於結構性波動，並非經濟體系全面惡化。
            </div>
            <div class="view-item">
              <strong>• 央行暫無升息急迫性</strong>
              扣除蔬果能源後核心物價平穩（1.85%），貨幣政策可維持觀望。
            </div>
          </div>
        </div>

        <div class="view-card mine">
          <div class="view-head">(2) 自己的看法：生活體感與批判視角</div>
          <div class="view-body">
            <div class="view-item">
              <strong>• 「體感通膨」遠高於 2.53%</strong>
              平均數納入了冷氣、汽車等低頻商品；每天買的外食漲 3.16%，痛感遠超官方平均。
            </div>
            <div class="view-item">
              <strong>• 實質購買力持續縮水</strong>
              若薪資漲幅追不上外食與房租，將直接排擠日常其他消費與儲蓄。
            </div>
            <div class="view-item">
              <strong>• 央行陷入政策兩難</strong>
              物價黏著度高，使央行明年更難輕易降息刺激景氣或減輕房貸壓力。
            </div>
          </div>
        </div>
      </div>

      <details class="script-toggle">
        <summary>口頭報告逐字稿參考（8:00 – 13:00）</summary>
        <div class="script-body">
          如果把這份數據丟給 AI 分析，<strong>(1) AI 的看法</strong>非常理性：2.53% 比起歐美仍算溫和、機票大漲屬短期波動、核心物價平穩故央行無急迫升息壓力。<br/><br/>
          但我對這套標準答案抱持保留態度。<strong>(2) 我自己的看法</strong>是 AI 忽略了「消費頻率」與「體感落差」：冷氣跟汽車幾年才買一次，拉低了平均數；但便當是每天吃三餐，外食費漲 3.16%，加上房租與醫療上漲，實質購買力其實正在縮水，也讓央行明年更難輕易降息。
        </div>
      </details>
      <div class="source-note">核心對比：AI「加權平均的宏觀理性」vs. 個人「高頻日常消費的體感落差」</div>
    </section>

    <!-- ==================== SECTION 4 ==================== -->
    <section id="sec4" class="report-section">
      <div class="section-header">
        <div class="section-kicker">
          <span>PART 04｜簡報規範 (4)：選用預測方式並說明邏輯推理過程</span>
          <span class="time-badge">建議時間：13–16 分鐘</span>
        </div>
        <h2 class="section-title">採用「先行指標＋季節性因子合成法」，從三維度推估 12 月 CPI</h2>
      </div>

      <div class="method-callout">
        <strong>選用方法：「先行指標 ＋ 季節性因子合成法」</strong><br />
        核心精神：不盲目套用過去平均（因 12 月有特殊年底消費與企業調價效應），改從「上游成本傳導」、「年底旺季需求」與「去年基期」三維度動態推論。
      </div>

      <div class="steps-grid">
        <div class="step-box">
          <div class="step-top">
            <h4>步驟 1｜成本傳導面</h4>
            <span>（領先 1～2 個月）</span>
          </div>
          <div class="step-text">
            觀察「進口物價指數（IPI）」與「國際原油價格」，判斷上游能源與原物料成本是否持續轉嫁至終端售價。
          </div>
        </div>

        <div class="step-box b2">
          <div class="step-top">
            <h4>步驟 2｜季節需求面</h4>
            <span>（年底消費旺季）</span>
          </div>
          <div class="step-text">
            評估 12 月「聖誕、跨年聚餐、尾牙與寒假出國潮」，檢視外食餐飲與機票旅宿等服務類的漲價動能。
          </div>
        </div>

        <div class="step-box b3">
          <div class="step-top">
            <h4>步驟 3｜基期與黏著度</h4>
            <span>（價格向下僵固）</span>
          </div>
          <div class="step-text">
            對照去年 12 月物價基期（Base Effect），並納入台灣餐飲與服務業「漲價後不易回跌」的僵固特性。
          </div>
        </div>
      </div>

      <div class="formula-banner">
        推論合成邏輯：12 月 CPI 預估值 ＝ 11 月基準趨勢（2.53%） ＋ 年底旺季需求推升力道 － 國際能源成本緩衝力道
      </div>

      <details class="script-toggle">
        <summary>口頭報告逐字稿參考（13:00 – 16:00）</summary>
        <div class="script-body">
          在預測 12 月 CPI 時，我沒有用單純的「歷史移動平均法」，因為 12 月有特殊的年底節慶消費與調價效應。我選用的是<strong>「先行指標＋季節性因子合成法」</strong>：第一步看上游「進口物價（IPI）與油價」的成本傳導；第二步評估 12 月「聖誕、跨年、尾牙與寒假出國潮」的季節需求；第三步對照去年 12 月基期與餐飲價格僵固性，合成推估出下期區間。
        </div>
      </details>
      <div class="source-note">方法論說明：結合總體經濟領先指標與季節性調整邏輯</div>
    </section>

    <!-- ==================== SECTION 5 ==================== -->
    <section id="sec5" class="report-section">
      <div class="section-header">
        <div class="section-kicker">
          <span>PART 05｜簡報規範 (5)：依據預測方式與相關數據說明預測結果</span>
          <span class="time-badge">建議時間：16–20 分鐘</span>
        </div>
        <h2 class="section-title">預估 12 月台灣 CPI 落在 2.45%～2.65%（中位數 2.55%），連 8 月破 2%</h2>
      </div>

      <div class="grid-2">
        <div class="table-wrap" style="margin-bottom: 0;">
          <table class="web-table">
            <thead>
              <tr>
                <th style="width: 26%; text-align: left;">推理構面</th>
                <th style="width: 52%; text-align: left;">最新相關數據與市場資訊</th>
                <th style="width: 22%;">對 12 月影響</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td style="font-weight: 700; color: var(--navy);">1. 季節餐飲需求</td>
                <td>11 月外食費已達 3.16%，12 月進入聖誕、跨年與尾牙旺季，餐飲易漲難跌</td>
                <td style="text-align: center; font-weight: 900; color: var(--red);">↑ 推升物價</td>
              </tr>
              <tr style="background: #f8fafc;">
                <td style="font-weight: 700; color: var(--navy);">2. 旅遊交通動能</td>
                <td>11 月機票漲幅創 5 年新高，年底緊接跨年與寒假出國潮，票價維持高檔</td>
                <td style="text-align: center; font-weight: 900; color: var(--red);">↑ 推升物價</td>
              </tr>
              <tr>
                <td style="font-weight: 700; color: var(--navy);">3. 國際能源成本</td>
                <td>近期國際原油價格維持區間震盪、未現暴漲，減輕進口能源與運輸壓力</td>
                <td style="text-align: center; font-weight: 900; color: var(--teal);">↓ 緩衝漲幅</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="sub-card">
          <h3>CPI 走勢與 12 月預測值（%）</h3>
          <svg viewBox="0 0 380 245" style="width: 100%; height: auto;">
            <line x1="48" y1="30" x2="360" y2="30" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="48" y1="84" x2="360" y2="84" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="48" y1="138" x2="360" y2="138" stroke="#0f294a" stroke-width="2" stroke-dasharray="6,4"/>
            <line x1="48" y1="205" x2="360" y2="205" stroke="#94a3b8" stroke-width="2"/>

            <text x="40" y="35" text-anchor="end" font-size="13" fill="#475569" font-weight="700">2.8%</text>
            <text x="40" y="89" text-anchor="end" font-size="13" fill="#475569" font-weight="700">2.4%</text>
            <text x="40" y="143" text-anchor="end" font-size="13" fill="#0f294a" font-weight="900">2.0%</text>
            <text x="40" y="210" text-anchor="end" font-size="13" fill="#475569" font-weight="700">1.5%</text>

            <rect x="75" y="100.3" width="54" height="104.7" rx="4" fill="#1e40af"/>
            <text x="102" y="92" text-anchor="middle" font-size="14.5" font-weight="700" fill="#1e40af">2.28%</text>
            <text x="102" y="229" text-anchor="middle" font-size="14.5" font-weight="700" fill="#1e293b">10月實際</text>

            <rect x="175" y="66.6" width="54" height="138.4" rx="4" fill="#dc2626"/>
            <text x="202" y="58" text-anchor="middle" font-size="14.5" font-weight="700" fill="#dc2626">2.53%</text>
            <text x="202" y="229" text-anchor="middle" font-size="14.5" font-weight="700" fill="#1e293b">11月實際</text>

            <rect x="275" y="63.9" width="54" height="141.1" rx="4" fill="#b91c1c" stroke="#0f294a" stroke-width="2" stroke-dasharray="4,2"/>
            <text x="302" y="55" text-anchor="middle" font-size="15.5" font-weight="900" fill="#b91c1c">2.55%</text>
            <text x="302" y="229" text-anchor="middle" font-size="14.5" font-weight="900" fill="#b91c1c">12月預測</text>
          </svg>
        </div>
      </div>

      <div class="bottom-callouts">
        <div class="box-conclusion">
          預測結論：預估 12 月 CPI 落在 2.45%～2.65%（核心值 2.55%），旺季需求抵銷油價緩衝，物價維持高原盤整。
        </div>
        <div class="box-qa">
          台下互動 Q&amp;A：面對外食漲破 3%、CPI 連 7 月破 2%，你支持央行維持高利率抗通膨，還是降息減輕房貸壓力？
        </div>
      </div>

      <details class="script-toggle">
        <summary>口頭報告逐字稿參考（16:00 – 20:00）</summary>
        <div class="script-body">
          將最新資訊套入模型：年底聖誕跨年尾牙推升外食（3.16%），寒假出國潮延續機票漲勢（兩股推升力道）；但近期國際油價維持區間震盪未暴漲（一股緩衝力道）。一正一負拉扯下，預估 <strong>12 月台灣 CPI 落在 2.45%～2.65%（核心預測 2.55%）</strong>，連續第 8 個月破 2%。最後留給大家思考：在這樣的高生活物價下，你支持央行維持高利率抗通膨，還是降息減輕房貸壓力？謝謝大家！
        </div>
      </details>
      <div class="source-note">資料來源：主計總處歷史數據、國際原油期貨與航空旅運市場資訊</div>
    </section>

  </main>

  <footer class="site-footer">
    台灣消費者物價指數（CPI）20 分鐘經濟指標專題分析網頁｜已完整涵蓋簡報架構規範 (1) 至 (5)
  </footer>

</body>
</html>
