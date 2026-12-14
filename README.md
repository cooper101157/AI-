<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>台灣消費者物價指數（CPI）20 分鐘經濟指標報告</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-canvas: #0f172a;
      --slide-bg: #f8fafc;
      --navy: #0f294a;
      --blue: #1e40af;
      --light-blue: #eff6ff;
      --red: #dc2626;
      --dark-red: #b91c1c;
      --light-red: #fef2f2;
      --teal: #0d9488;
      --light-teal: #f0fdfa;
      --white: #ffffff;
      --text: #1e293b;
      --muted: #475569;
      --border: #cbd5e1;
      --row-alt: #f1f5f9;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg-canvas);
      font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: var(--text);
      overflow: hidden;
      width: 100vw;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      user-select: none;
    }

    /* 16:9 Fixed Logical Viewport (1280x720) auto-scaled to fit screen */
    #stage {
      width: 1280px;
      height: 720px;
      position: relative;
      transform-origin: center center;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.55);
      border-radius: 6px;
      overflow: hidden;
      background: var(--slide-bg);
    }

    .slide {
      width: 1280px;
      height: 720px;
      background: var(--slide-bg);
      position: absolute;
      inset: 0;
      display: none;
      flex-direction: column;
      padding: 0 56px 18px 56px;
    }

    .slide.active {
      display: flex;
    }

    /* Top Accent Bar */
    .top-bar {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 10px;
      background: var(--navy);
    }

    /* Header */
    .slide-header {
      margin-top: 22px;
      padding-bottom: 12px;
      border-bottom: 2.5px solid var(--border);
    }

    .header-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
    }

    .kicker {
      font-size: 16px;
      font-weight: 700;
      color: var(--blue);
      letter-spacing: 0.3px;
    }

    .page-num {
      font-size: 16px;
      font-weight: 700;
      color: var(--muted);
    }

    .slide-title {
      font-size: 29px;
      font-weight: 900;
      color: var(--navy);
      line-height: 1.25;
    }

    /* Main Content Area */
    .slide-body {
      flex: 1;
      margin-top: 16px;
      margin-bottom: 12px;
      display: flex;
      gap: 22px;
      min-height: 0;
    }

    /* Footer */
    .slide-footer {
      border-top: 1.5px solid var(--border);
      padding-top: 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 15px;
      color: var(--muted);
    }

    /* Common Card Styles */
    .card {
      background: var(--white);
      border: 1.5px solid var(--border);
      border-radius: 10px;
      padding: 18px 20px;
      display: flex;
      flex-direction: column;
    }

    .card-title {
      font-size: 21px;
      font-weight: 700;
      color: var(--navy);
      margin-bottom: 12px;
    }

    /* Slide 1 Specific */
    .s1-left {
      width: 530px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
    }

    .kpi-card {
      background: var(--white);
      border: 1.5px solid var(--border);
      border-radius: 10px;
      padding: 14px 10px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .kpi-card.alert {
      background: var(--light-red);
    }

    .kpi-card::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 7px;
      background: var(--navy);
    }

    .kpi-card.alert::before {
      background: var(--red);
    }

    .kpi-label {
      font-size: 16px;
      font-weight: 700;
      color: var(--muted);
      margin-top: 4px;
    }

    .kpi-val {
      font-size: 36px;
      font-weight: 900;
      color: var(--navy);
      margin: 8px 0 6px 0;
      line-height: 1.1;
    }

    .kpi-card.alert .kpi-val {
      color: var(--red);
    }

    .kpi-sub {
      font-size: 15px;
      font-weight: 700;
      color: var(--text);
    }

    .bullet-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 13px;
      font-size: 19px;
      line-height: 1.45;
    }

    .bullet-list li strong {
      color: var(--navy);
    }

    .s1-right {
      flex: 1;
    }

    /* Slide 2 Specific */
    .s2-col {
      flex-direction: column;
      gap: 16px;
    }

    table.data-table {
      width: 100%;
      border-collapse: collapse;
      background: var(--white);
      border-radius: 8px;
      overflow: hidden;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
    }

    table.data-table th {
      background: var(--navy);
      color: var(--white);
      font-size: 18px;
      font-weight: 700;
      padding: 12px 14px;
      text-align: center;
      border: 1px solid #1e3a5f;
    }

    table.data-table td {
      font-size: 18px;
      padding: 13px 14px;
      border: 1px solid var(--border);
      vertical-align: middle;
      line-height: 1.38;
    }

    .s2-bottom {
      display: flex;
      gap: 20px;
      flex: 1;
      min-height: 0;
    }

    /* Slide 3 Specific */
    .compare-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 26px;
      width: 100%;
    }

    .compare-box {
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      border: 2px solid var(--blue);
      background: var(--light-blue);
    }

    .compare-box.mine {
      border-color: var(--dark-red);
      background: var(--light-red);
    }

    .compare-head {
      background: var(--blue);
      color: var(--white);
      font-size: 22px;
      font-weight: 700;
      padding: 15px 22px;
    }

    .compare-box.mine .compare-head {
      background: var(--dark-red);
    }

    .compare-body {
      padding: 22px 24px;
      display: flex;
      flex-direction: column;
      gap: 18px;
      font-size: 19px;
      line-height: 1.48;
    }

    .compare-item strong {
      display: block;
      font-size: 20px;
      color: var(--navy);
      margin-bottom: 4px;
    }

    .compare-box.mine .compare-item strong {
      color: var(--dark-red);
    }

    /* Slide 4 Specific */
    .s4-col {
      flex-direction: column;
      gap: 16px;
    }

    .method-banner {
      background: var(--light-blue);
      border: 1.5px solid var(--blue);
      border-radius: 10px;
      padding: 14px 20px;
      font-size: 18.5px;
      line-height: 1.45;
      color: var(--navy);
    }

    .steps-row {
      display: flex;
      align-items: stretch;
      gap: 12px;
      flex: 1;
    }

    .step-card {
      flex: 1;
      background: var(--white);
      border: 2px solid var(--navy);
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .step-card.s-blue { border-color: var(--blue); }
    .step-card.s-teal { border-color: var(--teal); }

    .step-head {
      background: var(--navy);
      color: var(--white);
      text-align: center;
      padding: 12px 10px;
    }

    .step-card.s-blue .step-head { background: var(--blue); }
    .step-card.s-teal .step-head { background: var(--teal); }

    .step-head h3 {
      font-size: 20px;
      font-weight: 700;
      margin-bottom: 3px;
    }

    .step-head span {
      font-size: 15px;
      opacity: 0.92;
    }

    .step-desc {
      padding: 18px 16px;
      font-size: 18px;
      line-height: 1.5;
      color: var(--text);
    }

    .step-arrow {
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 30px;
      font-weight: 900;
      color: var(--red);
      width: 28px;
    }

    .formula-bar {
      background: var(--navy);
      color: var(--white);
      border-radius: 10px;
      padding: 14px 20px;
      text-align: center;
      font-size: 19px;
      font-weight: 700;
      line-height: 1.45;
    }

    /* Slide 5 Specific */
    .s5-col {
      flex-direction: column;
      gap: 15px;
    }

    .s5-top {
      display: flex;
      gap: 20px;
      flex: 1;
      min-height: 0;
    }

    .s5-bottom {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
    }

    .summary-box {
      background: var(--navy);
      color: var(--white);
      border-radius: 10px;
      padding: 14px 18px;
      font-size: 17.5px;
      font-weight: 700;
      line-height: 1.42;
      display: flex;
      align-items: center;
    }

    .qa-box {
      background: var(--light-red);
      border: 2px solid var(--red);
      color: var(--dark-red);
      border-radius: 10px;
      padding: 14px 18px;
      font-size: 17.5px;
      font-weight: 700;
      line-height: 1.42;
      display: flex;
      align-items: center;
    }

    /* Floating Presentation Controls */
    #controls {
      position: fixed;
      bottom: 16px;
      right: 20px;
      display: flex;
      gap: 8px;
      z-index: 1000;
      background: rgba(15, 23, 42, 0.85);
      padding: 8px 12px;
      border-radius: 999px;
      backdrop-filter: blur(6px);
      border: 1px solid rgba(255, 255, 255, 0.15);
    }

    #controls button {
      background: #1e293b;
      color: #f8fafc;
      border: 1px solid #334155;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      font-family: inherit;
      transition: background 0.15s;
    }

    #controls button:hover {
      background: #3b82f6;
      border-color: #3b82f6;
    }

    /* Presenter Notes Drawer */
    #notes-drawer {
      position: fixed;
      bottom: 64px;
      right: 20px;
      width: 440px;
      max-height: 320px;
      overflow-y: auto;
      background: rgba(15, 23, 42, 0.95);
      color: #f1f5f9;
      border: 1px solid #475569;
      border-radius: 12px;
      padding: 16px 18px;
      font-size: 15px;
      line-height: 1.6;
      z-index: 999;
      display: none;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.5);
      user-select: text;
    }

    #notes-drawer h4 {
      color: #93c5fd;
      margin-bottom: 8px;
      font-size: 16px;
    }

    /* Print Support (Save as PDF) */
    @media print {
      body {
        background: white;
        overflow: visible;
        display: block;
        height: auto;
      }
      #stage {
        transform: none !important;
        width: 100%;
        height: auto;
        box-shadow: none;
      }
      .slide {
        position: relative;
        display: flex !important;
        page-break-after: always;
        border: 1px solid #cbd5e1;
      }
      #controls, #notes-drawer {
        display: none !important;
      }
    }
  </style>
</head>
<body>

<div id="stage">

  <!-- ==================== SLIDE 1 ==================== -->
  <section class="slide active" data-notes="【第 1 頁講稿（0–4 分鐘）】1. 生活化開場：如果去年買一個 100 元的便當，照最新物價漲幅，今年大概要花 102.5 元。2. 指標定義：CPI 衡量一般家庭購買「同一籃子生活必需品」今年比去年貴了多少 %。3. 最新戰報：主計總處 12/8 公布 11 月 CPI 年增 2.53%（高於 10 月的 2.28%），連續 7 個月突破 2% 警戒線，外食費年增更達 3.16%，且七大類物價全數上漲。">
    <div class="top-bar"></div>
    <header class="slide-header">
      <div class="header-meta">
        <span class="kicker">PART 01｜當期即時經濟指標分析（背景與最新戰報）</span>
        <span class="page-num">01 / 05</span>
      </div>
      <h1 class="slide-title">11 月台灣 CPI 衝上 2.53%，連續 7 個月突破 2% 通膨警戒線</h1>
    </header>

    <div class="slide-body">
      <div class="s1-left">
        <div class="kpi-grid">
          <div class="kpi-card alert">
            <div class="kpi-label">11 月 CPI 年增</div>
            <div class="kpi-val">2.53%</div>
            <div class="kpi-sub">較 10 月擴大</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">突破 2% 警戒</div>
            <div class="kpi-val">連 7 月</div>
            <div class="kpi-sub">通膨壓力延續</div>
          </div>
          <div class="kpi-card alert">
            <div class="kpi-label">外食費年增率</div>
            <div class="kpi-val">3.16%</div>
            <div class="kpi-sub">日常最有感</div>
          </div>
        </div>

        <div class="card" style="flex: 1;">
          <div class="card-title">重點解讀：為什麼這份數據重要？</div>
          <ul class="bullet-list">
            <li><strong>• 指標白話文：</strong>衡量家庭買同一籃子生活必需品，今年比去年貴了多少 %。</li>
            <li><strong>• 漲勢再度擴大：</strong>11 月年增 2.53%（高於 10 月的 2.28%），通膨未明顯降溫。</li>
            <li><strong>• 全面性物價墊高：</strong>食衣住行育樂醫療七大類物價全數上漲，非單一蔬果波動。</li>
          </ul>
        </div>
      </div>

      <div class="card s1-right">
        <div class="card-title">2026 年 5–11 月台灣 CPI 年增率走勢（%）</div>
        <svg viewBox="0 0 620 390" style="width: 100%; height: 100%;">
          <!-- Grid lines -->
          <line x1="65" y1="40" x2="590" y2="40" stroke="#e2e8f0" stroke-width="1.5"/>
          <line x1="65" y1="115" x2="590" y2="115" stroke="#e2e8f0" stroke-width="1.5"/>
          <line x1="65" y1="190" x2="590" y2="190" stroke="#e2e8f0" stroke-width="1.5"/>
          <line x1="65" y1="265" x2="590" y2="265" stroke="#0f294a" stroke-width="2.5" stroke-dasharray="8,6"/>
          <line x1="65" y1="340" x2="590" y2="340" stroke="#94a3b8" stroke-width="2"/>

          <!-- Y Axis Labels (Scale: 1.8% at y=340, 2.6% at y=40 -> 375px per 1%) -->
          <text x="54" y="45" text-anchor="end" font-size="15" fill="#475569" font-weight="700">2.6%</text>
          <text x="54" y="120" text-anchor="end" font-size="15" fill="#475569" font-weight="700">2.4%</text>
          <text x="54" y="195" text-anchor="end" font-size="15" fill="#475569" font-weight="700">2.2%</text>
          <text x="54" y="270" text-anchor="end" font-size="15" fill="#0f294a" font-weight="900">2.0%</text>
          <text x="54" y="345" text-anchor="end" font-size="15" fill="#475569" font-weight="700">1.8%</text>

          <!-- Threshold Label -->
          <rect x="425" y="242" width="160" height="24" rx="4" fill="#eff6ff"/>
          <text x="505" y="259" text-anchor="middle" font-size="14" fill="#0f294a" font-weight="700">央行 2.0% 通膨警戒線</text>

          <!-- Line Path: 5月(2.24->175), 6月(2.42->107.5), 7月(2.52->70), 8月(2.36->130), 9月(2.15->208.75), 10月(2.28->160), 11月(2.53->66.25) -->
          <polyline fill="none" stroke="#dc2626" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"
            points="105,175 180,107.5 255,70 330,130 405,208.75 480,160 555,66.25"/>

          <!-- Data Points & Labels -->
          <circle cx="105" cy="175" r="6" fill="#dc2626"/>
          <text x="105" y="158" text-anchor="middle" font-size="15" fill="#dc2626" font-weight="700">2.24%</text>

          <circle cx="180" cy="107.5" r="6" fill="#dc2626"/>
          <text x="180" y="90" text-anchor="middle" font-size="15" fill="#dc2626" font-weight="700">2.42%</text>

          <circle cx="255" cy="70" r="6" fill="#dc2626"/>
          <text x="255" y="53" text-anchor="middle" font-size="15" fill="#dc2626" font-weight="700">2.52%</text>

          <circle cx="330" cy="130" r="6" fill="#dc2626"/>
          <text x="330" y="113" text-anchor="middle" font-size="15" fill="#dc2626" font-weight="700">2.36%</text>

          <circle cx="405" cy="208.75" r="6" fill="#dc2626"/>
          <text x="405" y="192" text-anchor="middle" font-size="15" fill="#dc2626" font-weight="700">2.15%</text>

          <circle cx="480" cy="160" r="6" fill="#dc2626"/>
          <text x="480" y="143" text-anchor="middle" font-size="15" fill="#dc2626" font-weight="700">2.28%</text>

          <circle cx="555" cy="66.25" r="8" fill="#dc2626" stroke="#ffffff" stroke-width="2"/>
          <text x="555" y="46" text-anchor="middle" font-size="17" fill="#b91c1c" font-weight="900">2.53%</text>

          <!-- X Axis Labels -->
          <text x="105" y="368" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="700">5月</text>
          <text x="180" y="368" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="700">6月</text>
          <text x="255" y="368" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="700">7月</text>
          <text x="330" y="368" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="700">8月</text>
          <text x="405" y="368" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="700">9月</text>
          <text x="480" y="368" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="700">10月</text>
          <text x="555" y="368" text-anchor="middle" font-size="16" fill="#dc2626" font-weight="900">11月</text>
        </svg>
      </div>
    </div>

    <footer class="slide-footer">
      <span>資料來源：行政院主計總處（2026/12/08 公布）</span>
      <span>建議報告時間：0–4 分鐘（按 N 鍵可開啟講稿）</span>
    </footer>
  </section>

  <!-- ==================== SLIDE 2 ==================== -->
  <section class="slide" data-notes="【第 2 頁講稿（4–8 分鐘）— 對應規範 (3)】1. 預期落差：市場原先預期 11 月 CPI 向 2% 靠攏（中位數約 2.15%），實際公布 2.53%，高出約 0.38 個百分點。2. 結構對比：核心 CPI 僅 1.85% 仍低於 2%，真正拉高數據的是外食費（3.16%）與機票暴漲。3. 經濟學原理解釋：餐飲業具備「價格向下僵固性」，反映人事食材成本漲價後不回頭，導致市場低估通膨黏著度。">
    <div class="top-bar"></div>
    <header class="slide-header">
      <div class="header-meta">
        <span class="kicker">PART 02｜簡報規範 (3)：當期公布資料與市場原先預期落差分析</span>
        <span class="page-num">02 / 05</span>
      </div>
      <h1 class="slide-title">實際公布 2.53% 高出市場預期約 0.38 個百分點，機票與外食為主因</h1>
    </header>

    <div class="slide-body s2-col">
      <table class="data-table">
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
            <td style="text-align: center; background: var(--light-red); color: var(--red); font-size: 25px; font-weight: 900;">2.53%</td>
            <td style="text-align: center; background: var(--light-red); color: var(--red); font-size: 20px; font-weight: 900;">高出約 0.38 個百分點</td>
            <td style="font-weight: 700; color: var(--navy);">通膨黏著度超乎預期，降溫速度慢</td>
          </tr>
        </tbody>
      </table>

      <div class="s2-bottom">
        <div class="card" style="width: 550px;">
          <div class="card-title">物價結構對比：10 月 vs. 11 月年增率（%）</div>
          <svg viewBox="0 0 500 280" style="width: 100%; height: 100%;">
            <!-- Legend -->
            <rect x="135" y="8" width="16" height="16" rx="3" fill="#1e40af"/>
            <text x="157" y="21" font-size="15" font-weight="700" fill="#1e293b">2026 年 10 月</text>
            <rect x="275" y="8" width="16" height="16" rx="3" fill="#dc2626"/>
            <text x="297" y="21" font-size="15" font-weight="700" fill="#1e293b">2026 年 11 月</text>

            <!-- Grid lines (0% at y=235, 3.5% at y=45 -> ~54.3px per 1%) -->
            <line x1="55" y1="45" x2="475" y2="45" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="55" y1="108" x2="475" y2="108" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="55" y1="171" x2="475" y2="171" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="55" y1="235" x2="475" y2="235" stroke="#94a3b8" stroke-width="2"/>

            <text x="45" y="50" text-anchor="end" font-size="14" fill="#475569" font-weight="700">3.5%</text>
            <text x="45" y="113" text-anchor="end" font-size="14" fill="#475569" font-weight="700">2.3%</text>
            <text x="45" y="176" text-anchor="end" font-size="14" fill="#475569" font-weight="700">1.2%</text>
            <text x="45" y="240" text-anchor="end" font-size="14" fill="#475569" font-weight="700">0.0%</text>

            <!-- Group 1: 外食費 (2.98% -> h=161.8, y=73.2; 3.16% -> h=171.5, y=63.5) -->
            <rect x="85" y="73.2" width="44" height="161.8" rx="4" fill="#1e40af"/>
            <text x="107" y="66" text-anchor="middle" font-size="14" font-weight="700" fill="#1e40af">2.98%</text>
            <rect x="135" y="63.5" width="44" height="171.5" rx="4" fill="#dc2626"/>
            <text x="157" y="56" text-anchor="middle" font-size="15" font-weight="900" fill="#dc2626">3.16%</text>
            <text x="132" y="262" text-anchor="middle" font-size="16" font-weight="700" fill="#1e293b">外食費</text>

            <!-- Group 2: 整體 CPI (2.28% -> h=123.8, y=111.2; 2.53% -> h=137.3, y=97.7) -->
            <rect x="225" y="111.2" width="44" height="123.8" rx="4" fill="#1e40af"/>
            <text x="247" y="104" text-anchor="middle" font-size="14" font-weight="700" fill="#1e40af">2.28%</text>
            <rect x="275" y="97.7" width="44" height="137.3" rx="4" fill="#dc2626"/>
            <text x="297" y="90" text-anchor="middle" font-size="15" font-weight="900" fill="#dc2626">2.53%</text>
            <text x="272" y="262" text-anchor="middle" font-size="16" font-weight="700" fill="#1e293b">整體 CPI</text>

            <!-- Group 3: 核心 CPI (1.78% -> h=96.6, y=138.4; 1.85% -> h=100.4, y=134.6) -->
            <rect x="365" y="138.4" width="44" height="96.6" rx="4" fill="#1e40af"/>
            <text x="387" y="131" text-anchor="middle" font-size="14" font-weight="700" fill="#1e40af">1.78%</text>
            <rect x="415" y="134.6" width="44" height="100.4" rx="4" fill="#dc2626"/>
            <text x="437" y="127" text-anchor="middle" font-size="15" font-weight="900" fill="#dc2626">1.85%</text>
            <text x="412" y="262" text-anchor="middle" font-size="16" font-weight="700" fill="#1e293b">核心 CPI</text>
          </svg>
        </div>

        <div class="card" style="flex: 1;">
          <div class="card-title">為什麼市場猜錯了？三大落差主因</div>
          <ul class="bullet-list" style="gap: 15px;">
            <li><strong>1. 機票價格暴漲：</strong>漲幅創近 5 年最大，出國旅遊需求推升交通類成本。</li>
            <li><strong>2. 外食黏著度高：</strong>年增擴大至 3.16%，餐飲業反映人事食材成本，漲價後不回頭（價格向下僵固性）。</li>
            <li><strong>3. 民生全面墊高：</strong>醫療、房租與個人隨身用品同步上漲，抵銷商品降價。</li>
          </ul>
        </div>
      </div>
    </div>

    <footer class="slide-footer">
      <span>資料來源：行政院主計總處、市場機構調查中位數</span>
      <span>建議報告時間：4–8 分鐘</span>
    </footer>
  </section>

  <!-- ==================== SLIDE 3 ==================== -->
  <section class="slide" data-notes="【第 3 頁講稿（8–13 分鐘）— 對應規範 (1) & (2)】1. AI 觀點（左欄）：理性宏觀視角，認為 2.53% 相較歐美仍屬溫和、機票大漲屬短期波動、核心物價平穩故央行無急迫升息壓力。2. 個人觀點（右欄）：點出 AI 忽略「消費頻率」，平均數納入冷氣汽車等低頻商品，但每天三餐外食漲 3.16%，體感通膨遠高於官方數據，實質購買力縮水，且高黏著物價讓央行明年更難降息。">
    <div class="top-bar"></div>
    <header class="slide-header">
      <div class="header-meta">
        <span class="kicker">PART 03｜簡報規範 (1) & (2)：AI 的看法 vs. 自己的看法</span>
        <span class="page-num">03 / 05</span>
      </div>
      <h1 class="slide-title">AI 認為核心物價平穩可控，但我認為「外食體感通膨」已侵蝕購買力</h1>
    </header>

    <div class="slide-body">
      <div class="compare-grid">
        <div class="compare-box">
          <div class="compare-head">(1) AI 的看法：宏觀數據與結構視角</div>
          <div class="compare-body">
            <div class="compare-item">
              <strong>• 通膨仍屬溫和區間</strong>
              2.53% 雖突破 2% 警戒線，但相較歐美前幾年高通膨仍算可控範圍。
            </div>
            <div class="compare-item">
              <strong>• 屬短期季節性干擾</strong>
              機票大漲與旅遊旺季屬於結構性波動，並非經濟體系全面惡化。
            </div>
            <div class="compare-item">
              <strong>• 央行暫無升息急迫性</strong>
              扣除蔬果能源後核心物價平穩（1.85%），貨幣政策可維持觀望。
            </div>
          </div>
        </div>

        <div class="compare-box mine">
          <div class="compare-head">(2) 自己的看法：生活體感與批判視角</div>
          <div class="compare-body">
            <div class="compare-item">
              <strong>• 「體感通膨」遠高於 2.53%</strong>
              平均數納入了冷氣、汽車等低頻商品；每天買的外食漲 3.16%，痛感遠超官方平均。
            </div>
            <div class="compare-item">
              <strong>• 實質購買力持續縮水</strong>
              若薪資漲幅追不上外食與房租，將直接排擠日常其他消費與儲蓄。
            </div>
            <div class="compare-item">
              <strong>• 央行陷入政策兩難</strong>
              物價黏著度高，使央行明年更難輕易降息刺激景氣或減輕房貸壓力。
            </div>
          </div>
        </div>
      </div>
    </div>

    <footer class="slide-footer">
      <span>核心對比：AI「加權平均的宏觀理性」vs. 個人「高頻日常消費的體感落差」</span>
      <span>建議報告時間：8–13 分鐘</span>
    </footer>
  </section>

  <!-- ==================== SLIDE 4 ==================== -->
  <section class="slide" data-notes="【第 4 頁講稿（13–16 分鐘）— 對應規範 (4)】1. 說明方法：不採用單純「歷史移動平均法」（因 12 月有特殊年底消費效應），改採「先行指標＋季節性因子合成法」。2. 三步驟邏輯：步驟一觀察進口物價（IPI）與油價（領先 1–2 個月）；步驟二評估 12 月聖誕跨年尾牙與寒假出國旺季需求；步驟三對照去年 12 月基期並納入餐飲價格向下僵固性。">
    <div class="top-bar"></div>
    <header class="slide-header">
      <div class="header-meta">
        <span class="kicker">PART 04｜簡報規範 (4)：選用預測方式並說明邏輯推理過程</span>
        <span class="page-num">04 / 05</span>
      </div>
      <h1 class="slide-title">採用「先行指標＋季節性因子合成法」，從三維度推估 12 月 CPI</h1>
    </header>

    <div class="slide-body s4-col">
      <div class="method-banner">
        <strong>選用方法：「先行指標 ＋ 季節性因子合成法」</strong><br />
        核心精神：不盲目套用過去平均，改從「上游成本傳導」、「年底旺季需求」與「去年基期」三維度動態推論。
      </div>

      <div class="steps-row">
        <div class="step-card">
          <div class="step-head">
            <h3>步驟 1｜成本傳導面</h3>
            <span>（領先 1～2 個月）</span>
          </div>
          <div class="step-desc">
            觀察「進口物價指數（IPI）」與「國際原油價格」，判斷上游能源與原物料成本是否持續轉嫁至終端售價。
          </div>
        </div>

        <div class="step-arrow">➔</div>

        <div class="step-card s-blue">
          <div class="step-head">
            <h3>步驟 2｜季節需求面</h3>
            <span>（年底消費旺季）</span>
          </div>
          <div class="step-desc">
            評估 12 月「聖誕、跨年聚餐、尾牙與寒假出國潮」，檢視外食餐飲與機票旅宿等服務類的漲價動能。
          </div>
        </div>

        <div class="step-arrow">➔</div>

        <div class="step-card s-teal">
          <div class="step-head">
            <h3>步驟 3｜基期與黏著度</h3>
            <span>（價格向下僵固）</span>
          </div>
          <div class="step-desc">
            對照去年 12 月物價基期（Base Effect），並納入台灣餐飲與服務業「漲價後不易回跌」的僵固特性。
          </div>
        </div>
      </div>

      <div class="formula-bar">
        推論合成邏輯：<br />
        12 月 CPI 預估值 ＝ 11 月基準趨勢（2.53%） ＋ 年底旺季需求推升力道 － 國際能源成本緩衝力道
      </div>
    </div>

    <footer class="slide-footer">
      <span>方法論說明：結合總體經濟領先指標與季節性調整邏輯</span>
      <span>建議報告時間：13–16 分鐘</span>
    </footer>
  </section>

  <!-- ==================== SLIDE 5 ==================== -->
  <section class="slide" data-notes="【第 5 頁講稿（16–20 分鐘）— 對應規範 (5)】1. 數據推導：外食費已達 3.16% 加上聖誕跨年尾牙旺季（推升）；機票漲幅創 5 年新高加上寒假出國潮（推升）；近期國際油價區間震盪未暴漲（緩衝）。2. 預測結論：預估 12 月 CPI 落在 2.45%～2.65%，核心值 2.55%，連續第 8 個月破 2%。3. 結尾互動提問：帶領台下思考央行在「抗通膨」與「降息減輕房貸壓力」之間的兩難。">
    <div class="top-bar"></div>
    <header class="slide-header">
      <div class="header-meta">
        <span class="kicker">PART 05｜簡報規範 (5)：依據預測方式與相關數據說明預測結果</span>
        <span class="page-num">05 / 05</span>
      </div>
      <h1 class="slide-title">預估 12 月台灣 CPI 落在 2.45%～2.65%（中位數 2.55%），連 8 月破 2%</h1>
    </header>

    <div class="slide-body s5-col">
      <div class="s5-top">
        <div style="width: 710px; display: flex;">
          <table class="data-table">
            <thead>
              <tr>
                <th style="width: 26%; text-align: left;">推理構面</th>
                <th style="width: 53%; text-align: left;">最新相關數據與市場資訊</th>
                <th style="width: 21%;">對 12 月影響</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td style="font-weight: 700; color: var(--navy);">1. 季節餐飲需求</td>
                <td>11 月外食費已達 3.16%，12 月進入聖誕、跨年與尾牙旺季，餐飲易漲難跌</td>
                <td style="text-align: center; font-weight: 900; color: var(--red);">↑ 推升物價</td>
              </tr>
              <tr style="background: var(--row-alt);">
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

        <div class="card" style="flex: 1;">
          <div class="card-title">CPI 走勢與 12 月預測值（%）</div>
          <svg viewBox="0 0 380 265" style="width: 100%; height: 100%;">
            <!-- Grid lines (1.5% at y=220, 2.8% at y=35 -> ~142.3px per 1%) -->
            <line x1="48" y1="35" x2="360" y2="35" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="48" y1="92" x2="360" y2="92" stroke="#e2e8f0" stroke-width="1.5"/>
            <line x1="48" y1="149" x2="360" y2="149" stroke="#0f294a" stroke-width="2" stroke-dasharray="6,4"/>
            <line x1="48" y1="220" x2="360" y2="220" stroke="#94a3b8" stroke-width="2"/>

            <text x="40" y="40" text-anchor="end" font-size="13" fill="#475569" font-weight="700">2.8%</text>
            <text x="40" y="97" text-anchor="end" font-size="13" fill="#475569" font-weight="700">2.4%</text>
            <text x="40" y="154" text-anchor="end" font-size="13" fill="#0f294a" font-weight="900">2.0%</text>
            <text x="40" y="225" text-anchor="end" font-size="13" fill="#475569" font-weight="700">1.5%</text>

            <!-- 10月實際: 2.28% -> h=(2.28-1.5)*142.3=111, y=109 -->
            <rect x="75" y="109" width="54" height="111" rx="4" fill="#1e40af"/>
            <text x="102" y="101" text-anchor="middle" font-size="15" font-weight="700" fill="#1e40af">2.28%</text>
            <text x="102" y="245" text-anchor="middle" font-size="15" font-weight="700" fill="#1e293b">10月實際</text>

            <!-- 11月實際: 2.53% -> h=(2.53-1.5)*142.3=146.6, y=73.4 -->
            <rect x="175" y="73.4" width="54" height="146.6" rx="4" fill="#dc2626"/>
            <text x="202" y="65" text-anchor="middle" font-size="15" font-weight="700" fill="#dc2626">2.53%</text>
            <text x="202" y="245" text-anchor="middle" font-size="15" font-weight="700" fill="#1e293b">11月實際</text>

            <!-- 12月預測: 2.55% -> h=(2.55-1.5)*142.3=149.4, y=70.6 -->
            <rect x="275" y="70.6" width="54" height="149.4" rx="4" fill="#b91c1c" stroke="#0f294a" stroke-width="2" stroke-dasharray="4,2"/>
            <text x="302" y="62" text-anchor="middle" font-size="16" font-weight="900" fill="#b91c1c">2.55%</text>
            <text x="302" y="245" text-anchor="middle" font-size="15" font-weight="900" fill="#b91c1c">12月預測</text>
          </svg>
        </div>
      </div>

      <div class="s5-bottom">
        <div class="summary-box">
          預測結論：預估 12 月 CPI 落在 2.45%～2.65%（核心值 2.55%），旺季需求抵銷油價緩衝，物價維持高原盤整。
        </div>
        <div class="qa-box">
          台下互動 Q&amp;A：面對外食漲破 3%、CPI 連 7 月破 2%，你支持央行維持高利率抗通膨，還是降息減輕房貸壓力？
        </div>
      </div>
    </div>

    <footer class="slide-footer">
      <span>資料來源：主計總處歷史數據、國際原油期貨與航空旅運市場資訊</span>
      <span>建議報告時間：16–20 分鐘</span>
    </footer>
  </section>

</div>

<!-- Presenter Notes Drawer -->
<div id="notes-drawer">
  <h4>講者逐字稿提示（按 N 鍵收合）</h4>
  <div id="notes-content"></div>
</div>

<!-- Floating Controls -->
<div id="controls">
  <button id="btn-prev" title="上一頁 (←)">◀ 上一頁</button>
  <button id="btn-next" title="下一頁 (→ / 空白鍵)">下一頁 ▶</button>
  <button id="btn-notes" title="顯示/隱藏講稿 (N)">講稿</button>
  <button id="btn-full" title="全螢幕簡報 (F)">全螢幕</button>
</div>

<script>
  const slides = Array.from(document.querySelectorAll('.slide'));
  const stage = document.getElementById('stage');
  const notesDrawer = document.getElementById('notes-drawer');
  const notesContent = document.getElementById('notes-content');
  let current = 0;

  function resizeStage() {
    const scaleX = window.innerWidth / 1280;
    const scaleY = window.innerHeight / 720;
    const scale = Math.min(scaleX, scaleY);
    stage.style.transform = `scale(${scale})`;
  }

  function showSlide(index) {
    if (index < 0) index = 0;
    if (index >= slides.length) index = slides.length - 1;
    current = index;
    slides.forEach((s, i) => s.classList.toggle('active', i === current));
    notesContent.textContent = slides[current].getAttribute('data-notes') || '';
  }

  document.getElementById('btn-prev').addEventListener('click', () => showSlide(current - 1));
  document.getElementById('btn-next').addEventListener('click', () => showSlide(current + 1));
  document.getElementById('btn-notes').addEventListener('click', () => {
    notesDrawer.style.display = notesDrawer.style.display === 'block' ? 'none' : 'block';
  });
  document.getElementById('btn-full').addEventListener('click', () => {
    if (!document.fullscreenElement) {
      document.documentElement.requestFullscreen().catch(() => {});
    } else {
      document.exitFullscreen();
    }
  });

  document.addEventListener('keydown', (e) => {
    if (e.key === 'ArrowRight' || e.key === ' ' || e.key === 'PageDown') {
      e.preventDefault();
      showSlide(current + 1);
    } else if (e.key === 'ArrowLeft' || e.key === 'PageUp') {
      e.preventDefault();
      showSlide(current - 1);
    } else if (e.key.toLowerCase() === 'n') {
      notesDrawer.style.display = notesDrawer.style.display === 'block' ? 'none' : 'block';
    } else if (e.key.toLowerCase() === 'f') {
      document.getElementById('btn-full').click();
    }
  });

  window.addEventListener('resize', resizeStage);
  resizeStage();
  showSlide(0);
</script>
</body>
</html>
