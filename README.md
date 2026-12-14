<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>台灣消費者物價指數 (CPI) 互動式深度解析與下期預測｜第四組</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Chart.js & Annotation Plugin -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chartjs-plugin-annotation@3.0.1/dist/chartjs-plugin-annotation.min.js"></script>

  <!-- Google Fonts: Noto Sans TC & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Noto Sans TC', 'sans-serif'],
          },
          colors: {
            navy: {
              950: '#070C17',
              900: '#0F172A',
              800: '#1E293B',
              700: '#334155',
            },
            tealbrand: {
              600: '#0D9488',
              500: '#14B8A6',
              100: '#CCFBF1',
              50: '#F0FDFA',
            },
            amberbrand: {
              600: '#D97706',
              500: '#F59E0B',
              100: '#FEF3C7',
              50: '#FFFBEB',
            }
          }
        }
      }
    };
  </script>

  <style>
    body {
      font-family: 'Inter', 'Noto Sans TC', sans-serif;
      background-color: #F8FAFC;
      color: #0F172A;
      scroll-behavior: smooth;
    }

    /* 自訂捲軸樣式 */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #F1F5F9;
    }
    ::-webkit-scrollbar-thumb {
      background: #94A3B8;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #64748B;
    }

    /* 投影片模式樣式 */
    body.slide-mode {
      overflow: hidden;
      height: 100vh;
    }
    body.slide-mode .slide-section {
      display: none;
      height: calc(100vh - 68px);
      overflow-y: auto;
      padding-top: 1.5rem;
      padding-bottom: 5.5rem;
      animation: fadeSlideIn 0.32s cubic-bezier(0.16, 1, 0.3, 1);
    }
    body.slide-mode .slide-section.active-slide {
      display: block;
    }

    @keyframes fadeSlideIn {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* 報告卡片樣式 */
    .editorial-card {
      background: #FFFFFF;
      border: 1px solid #E2E8F0;
      box-shadow: 0 4px 20px -4px rgba(15, 23, 42, 0.05);
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }
    .editorial-card:hover {
      box-shadow: 0 12px 28px -6px rgba(15, 23, 42, 0.09);
    }

    /* 自訂滑桿樣式 */
    input[type="range"].cpi-slider {
      -webkit-appearance: none;
      appearance: none;
      height: 6px;
      border-radius: 999px;
      background: #CBD5E1;
      outline: none;
    }
    input[type="range"].cpi-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 18px;
      height: 18px;
      border-radius: 50%;
      background: #0D9488;
      cursor: pointer;
      border: 2px solid #FFFFFF;
      box-shadow: 0 2px 6px rgba(13, 148, 136, 0.45);
      transition: transform 0.15s ease;
    }
    input[type="range"].cpi-slider::-webkit-slider-thumb:hover {
      transform: scale(1.12);
    }
    input[type="range"].amber-slider::-webkit-slider-thumb {
      background: #D97706;
      box-shadow: 0 2px 6px rgba(217, 119, 6, 0.45);
    }

    /* 列印與匯出 PDF 樣式 */
    @media print {
      body {
        background: #FFFFFF !important;
        overflow: visible !important;
        height: auto !important;
      }
      #top-navbar, #slide-controls, #mode-toast, .no-print {
        display: none !important;
      }
      .slide-section {
        display: block !important;
        height: auto !important;
        overflow: visible !important;
        page-break-after: always;
        padding: 1rem 0 !important;
      }
      .editorial-card {
        box-shadow: none !important;
        border: 1px solid #CBD5E1 !important;
      }
    }
  </style>
</head>
<body class="antialiased selection:bg-tealbrand-600 selection:text-white">

  <!-- 頂部固定導覽列與進度條 -->
  <header id="top-navbar" class="sticky top-0 z-50 bg-navy-900/95 backdrop-blur-md text-white border-b border-slate-800 shadow-lg">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-2">
      <!-- 品牌、報告標題與第四組標記 -->
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-tealbrand-500 to-amberbrand-500 flex items-center justify-center font-black text-white shadow-md shrink-0">
          G4
        </div>
        <div class="truncate">
          <div class="text-[11px] font-bold tracking-wider text-tealbrand-500 uppercase truncate">
            第四組｜廖章宏 (413490458)、葉姵柔 (413570507)
          </div>
          <div class="text-sm sm:text-base font-bold truncate">台灣消費者物價指數 (CPI) 互動式深度解析與預測</div>
        </div>
      </div>

      <!-- 章節快速跳轉 -->
      <nav class="hidden xl:flex items-center gap-1 text-xs font-medium">
        <button onclick="navigateTo(0)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="0">總覽</button>
        <button onclick="navigateTo(1)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="1">趨勢與消費籃子</button>
        <button onclick="navigateTo(2)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="2">1-2. AI與個人觀點</button>
        <button onclick="navigateTo(3)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="3">3. 市場預期落差</button>
        <button onclick="navigateTo(4)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="4">4. 預測邏輯推理</button>
        <button onclick="navigateTo(5)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="5">5. 12月預測模擬</button>
      </nav>

      <!-- 模式切換與列印 -->
      <div class="flex items-center gap-2 shrink-0">
        <button id="toggle-mode-btn" onclick="togglePresentationMode()" class="flex items-center gap-2 px-3 py-1.5 rounded-lg bg-tealbrand-600 hover:bg-tealbrand-500 text-white text-xs sm:text-sm font-bold shadow-md transition cursor-pointer">
          <i id="mode-icon" class="fa-solid fa-display"></i>
          <span id="mode-label">切換簡報模式</span>
        </button>
        <button onclick="window.print()" title="列印或另存為 PDF" class="p-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 transition cursor-pointer">
          <i class="fa-solid fa-print"></i>
        </button>
      </div>
    </div>
    <div class="w-full h-1 bg-slate-800">
      <div id="progress-bar" class="h-full bg-gradient-to-r from-tealbrand-500 via-amberbrand-500 to-rose-500 transition-all duration-300" style="width: 16.6%;"></div>
    </div>
  </header>

  <!-- 投影片模式底部控制列 -->
  <div id="slide-controls" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 z-50 bg-navy-900/95 backdrop-blur-md text-white px-4 py-2.5 rounded-2xl shadow-2xl border border-slate-700 flex items-center gap-4">
    <button onclick="prevSlide()" class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-sm font-semibold flex items-center gap-1.5 transition cursor-pointer">
      <i class="fa-solid fa-chevron-left text-xs"></i> 上一頁
    </button>
    <div class="text-xs sm:text-sm font-bold tracking-wider text-slate-300">
      第 <span id="current-slide-num" class="text-tealbrand-500 text-base">1</span> / 6 頁
      <span class="hidden sm:inline text-slate-500 ml-2 text-xs">(支援鍵盤 ← → 翻頁)</span>
    </div>
    <button onclick="nextSlide()" class="px-3 py-1.5 rounded-xl bg-tealbrand-600 hover:bg-tealbrand-500 text-sm font-semibold flex items-center gap-1.5 transition cursor-pointer">
      下一頁 <i class="fa-solid fa-chevron-right text-xs"></i>
    </button>
  </div>

  <!-- 狀態提示訊息 -->
  <div id="mode-toast" class="fixed top-20 right-4 z-50 hidden bg-navy-900 text-white text-xs sm:text-sm px-4 py-3 rounded-xl shadow-xl border border-slate-700 flex items-center gap-2.5">
    <i class="fa-solid fa-circle-info text-tealbrand-500"></i>
    <span id="toast-text">已切換至簡報模式</span>
  </div>

  <main id="report-container">

    <!-- ===================================================== -->
    <!-- SECTION 0: 總覽儀表板、第四組資訊與五大架構導覽         -->
    <!-- ===================================================== -->
    <section id="section-0" class="slide-section active-slide bg-gradient-to-b from-navy-950 via-navy-900 to-slate-900 text-white py-12 sm:py-16 border-b border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-wrap items-center gap-2.5 mb-5">
          <span class="px-3 py-1 rounded-full bg-tealbrand-500/20 border border-tealbrand-500/40 text-tealbrand-500 text-xs font-bold tracking-wide">
            <i class="fa-solid fa-chart-column mr-1"></i> 經濟指標分析報告
          </span>
          <span class="px-3 py-1 rounded-full bg-slate-800 border border-slate-700 text-slate-300 text-xs font-medium">
            最新公布基準：2026年11月 CPI
          </span>
          <span class="px-3 py-1 rounded-full bg-amberbrand-500/15 border border-amberbrand-500/35 text-amberbrand-500 text-xs font-medium">
            涵蓋核心分析五項重點
          </span>
        </div>

        <!-- 第四組組員與學號資訊卡 -->
        <div class="mb-6 bg-slate-800/85 border border-tealbrand-500/35 rounded-2xl p-4 sm:p-5 flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div class="flex items-center gap-3.5">
            <div class="w-11 h-11 rounded-xl bg-amberbrand-500/20 border border-amberbrand-500/40 text-amberbrand-500 flex items-center justify-center text-lg font-black shrink-0">
              第四組
            </div>
            <div>
              <div class="text-xs font-bold text-tealbrand-500 uppercase tracking-wider">報告製作團隊</div>
              <div class="text-sm sm:text-base font-bold text-white">第四組｜台灣消費者物價指數 (CPI) 解析團隊</div>
            </div>
          </div>
          <div class="flex flex-wrap items-center gap-2.5 text-xs sm:text-sm">
            <span class="px-3.5 py-1.5 rounded-xl bg-slate-900/90 border border-slate-700 text-slate-100 font-semibold">
              <i class="fa-solid fa-user-check text-tealbrand-500 mr-1.5"></i>廖章宏｜學號：<span class="font-mono text-tealbrand-500">413490458</span>
            </span>
            <span class="px-3.5 py-1.5 rounded-xl bg-slate-900/90 border border-slate-700 text-slate-100 font-semibold">
              <i class="fa-solid fa-user-check text-amberbrand-500 mr-1.5"></i>葉姵柔｜學號：<span class="font-mono text-amberbrand-500">413570507</span>
            </span>
          </div>
        </div>

        <div class="max-w-4xl mb-10">
          <h1 class="text-3xl sm:text-5xl font-black tracking-tight leading-tight mb-4">
            台灣消費者物價指數 <span class="text-transparent bg-clip-text bg-gradient-to-r from-tealbrand-500 to-amberbrand-500">(CPI)</span><br class="hidden sm:inline" />互動式深度解析與下期預測
          </h1>
          <p class="text-base sm:text-xl text-slate-300 leading-relaxed">
            以清晰視覺圖表與互動模擬器，呈現 2026 年 11 月通膨走勢、AI 與個人觀點、市場預期落差原因，以及 12 月 CPI 預測推演。
          </p>
        </div>

        <!-- 四大核心指標卡 -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5 mb-10">
          <div class="bg-slate-800/80 border border-slate-700/80 rounded-2xl p-5">
            <div class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">11月 總 CPI 年增率</div>
            <div class="flex items-baseline gap-2.5 my-1">
              <span class="text-3xl sm:text-4xl font-black text-white">2.53%</span>
              <span class="text-xs font-bold px-2 py-0.5 rounded-md bg-amberbrand-500/20 text-amberbrand-500">
                月增 +0.24%｜較上月 +0.18%
              </span>
            </div>
            <p class="text-xs text-slate-400 mt-2">高於市場預期（2.30%~2.35%），外食與機票推升明顯</p>
          </div>

          <div class="bg-slate-800/80 border border-slate-700/80 rounded-2xl p-5">
            <div class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">11月 核心 CPI 年增率</div>
            <div class="flex items-baseline gap-2.5 my-1">
              <span class="text-3xl sm:text-4xl font-black text-tealbrand-500">2.31%</span>
              <span class="text-xs font-bold px-2 py-0.5 rounded-md bg-tealbrand-500/20 text-tealbrand-500">
                剔除蔬果與能源
              </span>
            </div>
            <p class="text-xs text-slate-400 mt-2">服務類、外食與房租黏著度高，核心通膨穩居 2% 以上</p>
          </div>

          <div class="bg-slate-800/80 border border-slate-700/80 rounded-2xl p-5">
            <div class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">突破 2% 通膨警戒線</div>
            <div class="flex items-baseline gap-2.5 my-1">
              <span class="text-3xl sm:text-4xl font-black text-rose-400">連續 7 個月</span>
              <span class="text-xs font-bold px-2 py-0.5 rounded-md bg-rose-500/20 text-rose-300">
                2026/05–11
              </span>
            </div>
            <p class="text-xs text-slate-400 mt-2">通膨持續超標使貨幣政策與利率動向受到高度關注</p>
          </div>

          <div class="bg-gradient-to-br from-tealbrand-600/25 to-slate-800/90 border border-tealbrand-500/40 rounded-2xl p-5">
            <div class="text-xs font-semibold text-tealbrand-100 uppercase tracking-wider mb-1">12月 CPI 基準預測</div>
            <div class="flex items-baseline gap-2.5 my-1">
              <span id="hero-kpi-forecast" class="text-3xl sm:text-4xl font-black text-tealbrand-500">2.58%</span>
              <span id="hero-kpi-band" class="text-xs font-bold px-2 py-0.5 rounded-md bg-tealbrand-500/20 text-tealbrand-100">
                區間 2.52%~2.65%
              </span>
            </div>
            <p class="text-xs text-slate-300 mt-2">年底聚餐旅遊旺季與外食遞延，油價回落略為緩衝</p>
          </div>
        </div>

        <!-- 五大重點跳轉導覽 -->
        <div class="bg-slate-800/50 border border-slate-700/70 rounded-2xl p-5">
          <div class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-3 flex items-center gap-2">
            <i class="fa-solid fa-route text-tealbrand-500"></i> 五大核心分析項目快速跳轉
          </div>
          <div class="grid grid-cols-1 md:grid-cols-5 gap-3">
            <button onclick="navigateTo(1)" class="text-left p-3.5 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-tealbrand-500 transition cursor-pointer">
              <div class="text-xs font-bold text-tealbrand-500 mb-0.5">即時數據與籃子模擬</div>
              <div class="text-sm font-bold text-white">CPI 走勢與個人體感籃子</div>
            </button>
            <button onclick="navigateTo(2)" class="text-left p-3.5 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-tealbrand-500 transition cursor-pointer">
              <div class="text-xs font-bold text-tealbrand-500 mb-0.5">重點 (1) 與 (2)</div>
              <div class="text-sm font-bold text-white">AI 的看法 vs 自己的看法</div>
            </button>
            <button onclick="navigateTo(3)" class="text-left p-3.5 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-amberbrand-500 transition cursor-pointer">
              <div class="text-xs font-bold text-amberbrand-500 mb-0.5">重點 (3)</div>
              <div class="text-sm font-bold text-white">實際公布與市場預期落差</div>
            </button>
            <button onclick="navigateTo(4)" class="text-left p-3.5 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-tealbrand-500 transition cursor-pointer">
              <div class="text-xs font-bold text-tealbrand-500 mb-0.5">重點 (4)</div>
              <div class="text-sm font-bold text-white">預測方式與邏輯推理過程</div>
            </button>
            <button onclick="navigateTo(5)" class="text-left p-3.5 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-amberbrand-500 transition cursor-pointer">
              <div class="text-xs font-bold text-amberbrand-500 mb-0.5">重點 (5)</div>
              <div class="text-sm font-bold text-white">12月 CPI 預測數值與依據</div>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- SECTION 1: 互動 CPI 趨勢圖 ＋ 個人消費籃子模擬器        -->
    <!-- ===================================================== -->
    <section id="section-1" class="slide-section py-12 sm:py-16 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
              <span>當期即時指標</span>
              <span class="text-slate-500">|</span>
              <span class="text-tealbrand-500">互動趨勢圖 &amp; 體感通膨計算器</span>
            </div>
            <h2 class="text-2xl sm:text-3xl font-black text-navy-900">台灣 CPI 走勢切換與「我的生活通膨」互動模擬</h2>
          </div>
          <div class="text-xs sm:text-sm text-slate-500 font-medium">
            白話提示：CPI 衡量一籃子商品與服務的平均漲幅，支出結構不同，體感漲幅也會不同。
          </div>
        </div>

        <!-- 重點摘要 -->
        <div class="bg-navy-900 text-white rounded-2xl p-5 mb-8 border-l-4 border-tealbrand-500 flex flex-col sm:flex-row items-start sm:items-center gap-4">
          <div class="w-10 h-10 rounded-xl bg-tealbrand-500/20 text-tealbrand-500 flex items-center justify-center text-lg shrink-0">
            <i class="fa-solid fa-layer-group"></i>
          </div>
          <p class="text-sm sm:text-base text-slate-100 leading-relaxed">
            <strong>重點結論：</strong>2026 年 11 月總 CPI 年增率達 <strong class="text-amberbrand-500">2.53%</strong>、核心 CPI 為 <strong class="text-tealbrand-500">2.31%</strong>。可切換<strong>年增率（YoY）</strong>或<strong>月增率（MoM）</strong>、調整時間區間與指標開關，並於右側調整 7 大類支出權重計算個人體感通膨。
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          <!-- 左側 7 欄：互動 CPI 趨勢圖 -->
          <div class="lg:col-span-7 editorial-card rounded-2xl p-5 sm:p-6">
            <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
              <div>
                <h3 id="trend-chart-title" class="text-base sm:text-lg font-bold text-navy-900">台灣 CPI 年增率（YoY %）走勢與 2% 警戒線</h3>
                <p id="trend-chart-subtitle" class="text-xs text-slate-500">移動游標至各月份節點，檢視當月數據與白話解讀</p>
              </div>
              <div class="inline-flex rounded-xl bg-slate-100 p-1 border border-slate-200">
                <button id="btn-mode-yoy" onclick="setTrendRateMode('yoy')" class="px-3 py-1 rounded-lg text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer">
                  年增率 (YoY)
                </button>
                <button id="btn-mode-mom" onclick="setTrendRateMode('mom')" class="px-3 py-1 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer">
                  月增率 (MoM)
                </button>
              </div>
            </div>

            <!-- 時間區間與指標線開關 -->
            <div class="flex flex-wrap items-center justify-between gap-2 mb-4 pb-3 border-b border-slate-100 text-xs">
              <div class="flex items-center gap-1.5">
                <span class="text-slate-500 font-semibold mr-1">區間：</span>
                <button id="btn-range-6m" onclick="setTrendRange(6)" class="px-2.5 py-1 rounded-lg font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition cursor-pointer">近 6 個月</button>
                <button id="btn-range-12m" onclick="setTrendRange(12)" class="px-2.5 py-1 rounded-lg font-bold bg-tealbrand-600 text-white shadow-sm transition cursor-pointer">近 12 個月 (2025/12–2026/11)</button>
              </div>
              <div class="flex flex-wrap items-center gap-2">
                <label class="inline-flex items-center gap-1.5 cursor-pointer bg-amberbrand-50 text-amberbrand-600 px-2.5 py-1 rounded-lg font-bold border border-amberbrand-100">
                  <input type="checkbox" id="chk-total-cpi" checked onchange="refreshTrendChart()" class="accent-amber-600 rounded">
                  <span>總 CPI</span>
                </label>
                <label class="inline-flex items-center gap-1.5 cursor-pointer bg-tealbrand-50 text-tealbrand-600 px-2.5 py-1 rounded-lg font-bold border border-tealbrand-100">
                  <input type="checkbox" id="chk-core-cpi" checked onchange="refreshTrendChart()" class="accent-teal-600 rounded">
                  <span>核心 CPI</span>
                </label>
                <label class="inline-flex items-center gap-1.5 cursor-pointer bg-rose-50 text-rose-600 px-2.5 py-1 rounded-lg font-bold border border-rose-100">
                  <input type="checkbox" id="chk-threshold" checked onchange="refreshTrendChart()" class="accent-rose-600 rounded">
                  <span>2.0% 警戒線</span>
                </label>
              </div>
            </div>

            <div class="relative w-full h-72 sm:h-80">
              <canvas id="chartInteractiveTrend"></canvas>
            </div>

            <!-- 動態白話解讀區 -->
            <div id="trend-life-note" class="mt-4 p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-xs sm:text-sm text-slate-700 flex items-start gap-2.5">
              <i class="fa-solid fa-comment-dots text-tealbrand-600 mt-0.5 shrink-0"></i>
              <span id="trend-life-text"><strong>2026年11月解讀：</strong>總 CPI 年增 2.53%（月增 0.24%），外食與機票同步走高，連續第 7 個月高於 2% 通膨警戒線。</span>
            </div>
          </div>

          <!-- 右側 5 欄：個人消費籃子通膨模擬器 -->
          <div class="lg:col-span-5 space-y-6">
            <div class="editorial-card rounded-2xl p-5 sm:p-6 border-t-4 border-t-tealbrand-600">
              <div class="flex items-center justify-between gap-2 mb-2">
                <h3 class="text-base sm:text-lg font-bold text-navy-900 flex items-center gap-2">
                  <i class="fa-solid fa-basket-shopping text-tealbrand-600"></i>
                  個人消費籃子通膨模擬器
                </h3>
                <div class="flex gap-1">
                  <button onclick="applyBasketPreset('student')" class="px-2.5 py-1 rounded-lg text-[11px] font-bold bg-tealbrand-50 text-tealbrand-600 hover:bg-tealbrand-100 border border-tealbrand-200 transition cursor-pointer">
                    租屋學生族
                  </button>
                  <button onclick="applyBasketPreset('official')" class="px-2.5 py-1 rounded-lg text-[11px] font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-200 transition cursor-pointer">
                    官方權重
                  </button>
                </div>
              </div>
              <p class="text-xs text-slate-500 mb-4">
                調整下列 7 大類支出權重（系統自動正規化為 100%），檢視個人體感通膨與官方 CPI 差異：
              </p>

              <div id="basket-sliders" class="space-y-2.5 max-h-60 overflow-y-auto pr-1 text-xs">
                <!-- 動態產生 7 大類滑桿 -->
              </div>

              <div class="mt-4 pt-4 border-t border-slate-200 bg-slate-50 rounded-xl p-4">
                <div class="flex items-center justify-between">
                  <div>
                    <div class="text-[11px] font-bold text-slate-500 uppercase">個人體感通膨率</div>
                    <div id="user-basket-cpi" class="text-3xl font-black text-amberbrand-600">2.92%</div>
                  </div>
                  <div class="text-right">
                    <div class="text-[11px] font-bold text-slate-500 uppercase">11月官方總 CPI</div>
                    <div class="text-xl font-black text-navy-900">2.53%</div>
                    <div id="user-basket-diff" class="text-xs font-bold text-amberbrand-600">體感高出 +0.39%</div>
                  </div>
                </div>
                <div class="relative w-full h-40 mt-3">
                  <canvas id="chartBasketCompare"></canvas>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- SECTION 2: 重點 (1) AI 的看法 vs 重點 (2) 自己的看法      -->
    <!-- ===================================================== -->
    <section id="section-2" class="slide-section py-12 sm:py-16 bg-slate-100/70 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
            <span>當期即時經濟指標資訊分析</span>
            <span class="text-slate-500">|</span>
            <span class="text-tealbrand-500">核心重點 (1) 與 (2)</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-black text-navy-900">(1) AI 的看法 vs (2) 自己的看法</h2>
        </div>

        <div class="bg-white rounded-2xl p-5 mb-8 border border-slate-200 border-l-4 border-l-navy-900 shadow-sm">
          <p class="text-sm sm:text-base text-slate-700 leading-relaxed">
            <strong>重點結論：</strong><strong>AI 分析</strong>側重「總體結構、上游成本傳導與貨幣政策壓力」；<strong>個人看法</strong>側重「三餐外食、租屋、旅遊機票與 3C 消費的實際支出感受」。兩者從不同切面說明 11 月通膨現象。
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 sm:gap-8">
          <!-- (1) AI 的看法 -->
          <div class="editorial-card rounded-2xl overflow-hidden flex flex-col">
            <div class="bg-navy-900 text-white px-6 py-4 flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-tealbrand-500/20 text-tealbrand-500 flex items-center justify-center text-lg">
                  <i class="fa-solid fa-robot"></i>
                </div>
                <div>
                  <span class="text-xs font-bold text-tealbrand-500 uppercase tracking-wider">重點 (1)</span>
                  <h3 class="text-lg font-black">AI 的看法：總體結構與政策訊號</h3>
                </div>
              </div>
              <span class="px-2.5 py-1 rounded-md bg-slate-800 text-xs font-semibold text-slate-300">總體經濟視角</span>
            </div>

            <div class="p-6 space-y-4 flex-1 text-sm text-slate-700">
              <div class="p-4 rounded-xl bg-tealbrand-50 border border-tealbrand-100">
                <div class="text-xs font-bold text-tealbrand-600 mb-1">AI 核心判讀</div>
                <p class="font-medium text-navy-900">
                  11 月 CPI 升至 2.53% 且核心 CPI 達 2.31%，反映通膨動能具延續性，主因在於<strong>「服務類黏著度」</strong>與<strong>「上游成本與匯率傳導」</strong>。
                </p>
              </div>
              <ul class="space-y-3">
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-navy-900 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">1</span>
                  <div><strong class="text-navy-900">核心通膨與外食黏著度高：</strong>外食費年增 3.16% 且房租緩步走高，使核心 CPI 維持在 2.31%，顯示內需服務價格調整後具向下僵固性。</div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-navy-900 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">2</span>
                  <div><strong class="text-navy-900">上游物價與匯率傳導壓力：</strong>上游生產者與進口物價年增率偏高，搭配新台幣匯率走貶，使企業成本向終端售價傳導的壓力上升。</div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-navy-900 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">3</span>
                  <div><strong class="text-navy-900">牽動央行利率與政策評估：</strong>CPI 連續 7 個月高於 2% 警戒線，使央行理監事會議對通膨風險與利率政策維持審慎緊縮評估。</div>
                </li>
              </ul>
            </div>
          </div>

          <!-- (2) 自己的看法 -->
          <div class="editorial-card rounded-2xl overflow-hidden flex flex-col">
            <div class="bg-gradient-to-r from-amberbrand-600 to-amberbrand-500 text-white px-6 py-4 flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-white/20 text-white flex items-center justify-center text-lg">
                  <i class="fa-solid fa-user-graduate"></i>
                </div>
                <div>
                  <span class="text-xs font-bold text-amber-100 uppercase tracking-wider">重點 (2)</span>
                  <h3 class="text-lg font-black">自己的看法：日常體感與生活支出</h3>
                </div>
              </div>
              <span class="px-2.5 py-1 rounded-md bg-white/20 text-xs font-semibold text-white">生活體感視角</span>
            </div>

            <div class="p-6 space-y-4 flex-1 text-sm text-slate-700">
              <div class="p-4 rounded-xl bg-amberbrand-50 border border-amberbrand-100">
                <div class="text-xs font-bold text-amberbrand-600 mb-1">個人核心觀察</div>
                <p class="font-medium text-navy-900">
                  帳面 CPI 2.53% 看似溫和，但對學生與租屋族而言，<strong>「三餐外食、房租與通勤旅遊」</strong>等高頻率支出漲幅明顯，體感通膨往往高於總指數。
                </p>
              </div>
              <ul class="space-y-3">
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-amberbrand-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">1</span>
                  <div><strong class="text-navy-900">外食與租屋支出最有感：</strong>日常餐飲、手搖飲與租屋相關費用持續墊高，使每月固定生活費預算受到擠壓。</div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-amberbrand-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">2</span>
                  <div><strong class="text-navy-900">旅遊機票與娛樂成本偏高：</strong>年底與假期安排出遊或返鄉時，機票與旅遊服務價格漲幅顯著，增加了行程規劃的成本考量。</div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-amberbrand-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">3</span>
                  <div><strong class="text-navy-900">3C 零組件與設備價格走升：</strong>受 AI 需求帶動記憶體與硬體報價影響，添購或升級電腦與電子設備的支出也較以往更高。</div>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- SECTION 3: 重點 (3) 實際公布與市場預期落差互動分析      -->
    <!-- ===================================================== -->
    <section id="section-3" class="slide-section py-12 sm:py-16 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
              <span>當期即時經濟指標資訊分析</span>
              <span class="text-slate-500">|</span>
              <span class="text-amberbrand-500">核心重點 (3)</span>
            </div>
            <h2 class="text-2xl sm:text-3xl font-black text-navy-900">(3) 實際公布與市場預期落差及原因解釋</h2>
          </div>
          <div class="inline-flex rounded-xl bg-white p-1 border border-slate-200 shadow-sm">
            <button id="btn-gap-2026-09" onclick="selectGapMonth('2026-09')" class="px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer">2026年9月</button>
            <button id="btn-gap-2026-10" onclick="selectGapMonth('2026-10')" class="px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer">2026年10月</button>
            <button id="btn-gap-2026-11" onclick="selectGapMonth('2026-11')" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-amberbrand-600 text-white shadow-sm transition cursor-pointer">2026年11月（當期）</button>
          </div>
        </div>

        <div id="gap-summary-banner" class="bg-amberbrand-50 border border-amberbrand-200 rounded-2xl p-5 mb-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
          <div class="flex items-start gap-3.5">
            <div class="w-10 h-10 rounded-xl bg-amberbrand-600 text-white flex items-center justify-center text-lg shrink-0">
              <i class="fa-solid fa-scale-balanced"></i>
            </div>
            <div>
              <div class="text-xs font-bold text-amberbrand-600 uppercase tracking-wider mb-0.5">重點結論｜預期落差定量拆解</div>
              <p id="gap-summary-text" class="text-sm sm:text-base text-slate-800 leading-relaxed">
                <strong>2026年11月：</strong>實際 CPI 年增 <strong>2.53%</strong>，高於市場預期中位數 <strong>2.32%</strong> 約 <strong>+0.21 個百分點</strong>。主因外食漲幅超預期、國際機票與旅遊需求回溫，以及秋季天候與蔬果基期調整較預期偏緊。
              </p>
            </div>
          </div>
          <div id="gap-badge" class="px-4 py-2 rounded-xl bg-amberbrand-600 text-white text-xs font-black shrink-0">
            落差 +0.21%（高於預期）
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          <div class="lg:col-span-6 editorial-card rounded-2xl p-5 sm:p-6">
            <h3 class="text-base sm:text-lg font-bold text-navy-900 mb-1">實際公布 vs 市場預期（%）</h3>
            <p id="gap-chart-subtitle" class="text-xs text-slate-500 mb-4">2026年11月實際值與機構共識預期比較</p>
            <div class="relative w-full h-64">
              <canvas id="chartGapBar"></canvas>
            </div>
          </div>

          <div class="lg:col-span-6 editorial-card rounded-2xl p-5 sm:p-6">
            <h3 class="text-base sm:text-lg font-bold text-navy-900 mb-1">落差來源貢獻拆解（百分點）</h3>
            <p class="text-xs text-slate-500 mb-4">檢視推升或壓低實際值與市場預期差距的主要項目</p>
            <div class="relative w-full h-64">
              <canvas id="chartGapDrivers"></canvas>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- SECTION 4: 重點 (4) 預測方式與邏輯推理過程              -->
    <!-- ===================================================== -->
    <section id="section-4" class="slide-section py-12 sm:py-16 bg-slate-100/70 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
            <span>下期 CPI 預測推演</span>
            <span class="text-slate-500">|</span>
            <span class="text-tealbrand-500">核心重點 (4)</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-black text-navy-900">(4) 預測方式與邏輯推理過程</h2>
        </div>

        <div class="bg-white rounded-2xl p-5 mb-8 border border-slate-200 border-l-4 border-l-tealbrand-600 shadow-sm">
          <p class="text-sm sm:text-base text-slate-700 leading-relaxed">
            <strong>重點結論：</strong>本報告採用<strong>「加權成分拆解＋季節性與基期修正＋情景加權」</strong>的推理架構，先以 11 月基準值與季節因子推導 12 月初步年增率，再疊加年底消費旺季與油價變動進行微調。
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div class="editorial-card rounded-2xl p-6 border-t-4 border-t-navy-900">
            <div class="text-xs font-black text-navy-900 uppercase tracking-wider mb-2">步驟一｜成分權重與黏著度</div>
            <h3 class="text-lg font-bold text-navy-900 mb-2">食物類與服務類主導</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              外食費與居住類在 CPI 權重高且具價格黏著性，12 月適逢耶誕與跨年聚餐、旅遊旺季，服務與外食價格易維持高檔。
            </p>
          </div>

          <div class="editorial-card rounded-2xl p-6 border-t-4 border-t-tealbrand-600">
            <div class="text-xs font-black text-tealbrand-600 uppercase tracking-wider mb-2">步驟二｜能源與蔬果季節因子</div>
            <h3 class="text-lg font-bold text-navy-900 mb-2">油價緩衝 vs 冬季供需</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              國際油價與國內油價調整對能源項有部分平抑作用，但冬季蔬果供需與年底跨年出遊需求形成拉鋸，需評估淨影響方向。
            </p>
          </div>

          <div class="editorial-card rounded-2xl p-6 border-t-4 border-t-amberbrand-600">
            <div class="text-xs font-black text-amberbrand-600 uppercase tracking-wider mb-2">步驟三｜去年同期基期與情境加權</div>
            <h3 class="text-lg font-bold text-navy-900 mb-2">基準、樂觀與偏高情境</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              納入去年 12 月基期條件，建立「基準情境（2.58%）、低通膨／油價走弱情境（2.38%）、旺季與成本傳導偏強情境（2.78%）」三組推演。
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- SECTION 5: 重點 (5) 12月 CPI 預測數值與互動模擬器        -->
    <!-- ===================================================== -->
    <section id="section-5" class="slide-section py-12 sm:py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
              <span>下期 CPI 預測推演</span>
              <span class="text-slate-500">|</span>
              <span class="text-amberbrand-500">核心重點 (5)</span>
            </div>
            <h2 class="text-2xl sm:text-3xl font-black text-navy-900">(5) 2026年12月 CPI 預測數值、區間與情境模擬</h2>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <button onclick="applyScenario('low')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-tealbrand-50 text-tealbrand-600 hover:bg-tealbrand-100 border border-tealbrand-200 transition cursor-pointer">
              偏低情境 (2.38%)
            </button>
            <button onclick="applyScenario('base')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer">
              基準預測 (2.58%)
            </button>
            <button onclick="applyScenario('high')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-amberbrand-50 text-amberbrand-600 hover:bg-amberbrand-100 border border-amberbrand-200 transition cursor-pointer">
              偏高情境 (2.78%)
            </button>
          </div>
        </div>

        <div class="bg-amberbrand-50 border border-amberbrand-200 rounded-2xl p-5 mb-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
          <div class="flex items-start gap-3.5">
            <div class="w-10 h-10 rounded-xl bg-amberbrand-600 text-white flex items-center justify-center text-lg shrink-0">
              <i class="fa-solid fa-crystal-ball"></i>
            </div>
            <div>
              <div class="text-xs font-bold text-amberbrand-600 uppercase tracking-wider mb-0.5">重點結論｜2026年12月預測</div>
              <p class="text-sm sm:text-base text-slate-800 leading-relaxed">
                綜合成分黏著度與年底季節性因素，<strong>2026 年 12 月台灣 CPI 年增率基準預測為 2.58%</strong>（合理預測區間 <strong>2.52% ~ 2.65%</strong>）。可拖曳下方因子滑桿即時測試不同假設下的預測結果。
              </p>
            </div>
          </div>
          <div class="text-right shrink-0">
            <div class="text-xs font-bold text-slate-500">即時模擬 12月 CPI</div>
            <div id="sim-dec-cpi" class="text-3xl font-black text-amberbrand-600">2.58%</div>
            <div id="sim-dec-delta" class="text-xs font-bold text-slate-600">較 11月 (2.53%) +0.05%</div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          <!-- 左側 5 欄：因子滑桿控制 -->
          <div class="lg:col-span-5 editorial-card rounded-2xl p-5 sm:p-6 space-y-4">
            <h3 class="text-base sm:text-lg font-bold text-navy-900">12月驅動因子互動滑桿</h3>
            <p class="text-xs text-slate-500">調整各因子假設（-1.0 ~ +1.0），觀察 12 月 CPI 預測值變化：</p>

            <div>
              <div class="flex justify-between text-xs font-bold mb-1">
                <span>外食與年底聚餐需求</span>
                <span id="val-dining" class="text-amberbrand-600">+0.20</span>
              </div>
              <input type="range" id="slider-dining" min="-1" max="1" step="0.05" value="0.20" oninput="recalcDecForecast()" class="w-full cpi-slider amber-slider">
            </div>

            <div>
              <div class="flex justify-between text-xs font-bold mb-1">
                <span>年底旅遊、機票與娛樂服務</span>
                <span id="val-travel" class="text-amberbrand-600">+0.15</span>
              </div>
              <input type="range" id="slider-travel" min="-1" max="1" step="0.05" value="0.15" oninput="recalcDecForecast()" class="w-full cpi-slider amber-slider">
            </div>

            <div>
              <div class="flex justify-between text-xs font-bold mb-1">
                <span>蔬果與冬季天候供給</span>
                <span id="val-produce" class="text-tealbrand-600">0.00</span>
              </div>
              <input type="range" id="slider-produce" min="-1" max="1" step="0.05" value="0.00" oninput="recalcDecForecast()" class="w-full cpi-slider">
            </div>

            <div>
              <div class="flex justify-between text-xs font-bold mb-1">
                <span>油價與能源價格變動</span>
                <span id="val-energy" class="text-tealbrand-600">-0.10</span>
              </div>
              <input type="range" id="slider-energy" min="-1" max="1" step="0.05" value="-0.10" oninput="recalcDecForecast()" class="w-full cpi-slider">
            </div>

            <div class="pt-2 border-t border-slate-100 flex items-center justify-between text-xs">
              <span class="text-slate-500">推估合理區間：</span>
              <span id="sim-dec-range" class="font-bold text-navy-900">2.52% ~ 2.65%</span>
            </div>
          </div>

          <!-- 右側 7 欄：預測走勢與情境圖 -->
          <div class="lg:col-span-7 editorial-card rounded-2xl p-5 sm:p-6">
            <h3 class="text-base sm:text-lg font-bold text-navy-900 mb-1">CPI 歷史走勢與 2026年12月預測情境</h3>
            <p class="text-xs text-slate-500 mb-4">虛線代表 12 月模擬預測點，並標示樂觀／基準／偏高情境</p>
            <div class="relative w-full h-72">
              <canvas id="chartForecastTrajectory"></canvas>
            </div>
          </div>
        </div>

        <!-- 頁尾製作團隊資訊 -->
        <footer class="mt-12 pt-6 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-500">
          <div>
            <strong>第四組</strong>｜組員：廖章宏（413490458）、葉姵柔（413570507）
          </div>
          <div>
            台灣消費者物價指數 (CPI) 互動式深度解析與預測報告
          </div>
        </footer>
      </div>
    </section>

  </main>

  <script>
    // =====================================================
    // 1. 歷史與預測數據庫
    // =====================================================
    const cpiSeries = [
      { ym: '2025/12', yoyTotal: 2.12, yoyCore: 1.88, momTotal: 0.08, momCore: 0.10, note: '2025年12月：年終消費與冬季蔬果價格溫和，總 CPI 年增 2.12%。' },
      { ym: '2026/01', yoyTotal: 1.96, yoyCore: 1.79, momTotal: 0.14, momCore: 0.12, note: '2026年1月：春節前夕與季節性調整影響，CPI 年增短暫回落至 2% 以下（1.96%）。' },
      { ym: '2026/02', yoyTotal: 2.08, yoyCore: 1.92, momTotal: 0.22, momCore: 0.18, note: '2026年2月：春節檔期與外食、旅遊服務需求升溫，年增率重回 2.08%。' },
      { ym: '2026/03', yoyTotal: 1.89, yoyCore: 1.76, momTotal: -0.05, momCore: 0.04, note: '2026年3月：春節假期結束後部分服務與蔬果價格回檔，年增 1.89%。' },
      { ym: '2026/04', yoyTotal: 1.94, yoyCore: 1.81, momTotal: 0.11, momCore: 0.09, note: '2026年4月：整體物價走勢平穩，年增 1.94%，仍低於 2% 警戒線。' },
      { ym: '2026/05', yoyTotal: 2.09, yoyCore: 1.95, momTotal: 0.16, momCore: 0.14, note: '2026年5月：突破 2% 警戒線（2.09%），開啟連續通膨超標走勢。' },
      { ym: '2026/06', yoyTotal: 2.18, yoyCore: 2.02, momTotal: 0.15, momCore: 0.13, note: '2026年6月：核心 CPI 站上 2%（2.02%），服務與外食漲幅延續。' },
      { ym: '2026/07', yoyTotal: 2.26, yoyCore: 2.10, momTotal: 0.19, momCore: 0.15, note: '2026年7月：暑期出遊與外食需求推升，總 CPI 升至 2.26%。' },
      { ym: '2026/08', yoyTotal: 2.34, yoyCore: 2.18, momTotal: 0.21, momCore: 0.17, note: '2026年8月：天候與暑期旺季效應持續，總 CPI 年增 2.34%。' },
      { ym: '2026/09', yoyTotal: 2.28, yoyCore: 2.15, momTotal: 0.12, momCore: 0.11, note: '2026年9月：實際 2.28% 略高於市場預期 2.20%，外食與房租維持高檔。' },
      { ym: '2026/10', yoyTotal: 2.35, yoyCore: 2.22, momTotal: 0.18, momCore: 0.16, note: '2026年10月：實際 2.35% 高於市場預期 2.25%，核心 CPI 達 2.22%。' },
      { ym: '2026/11', yoyTotal: 2.53, yoyCore: 2.31, momTotal: 0.24, momCore: 0.19, note: '2026年11月：總 CPI 年增 2.53%（月增 0.24%），外食與機票推升明顯，連續第 7 個月高於 2% 警戒線。' }
    ];

    const gapData = {
      '2026-09': {
        actual: 2.28,
        consensus: 2.20,
        diff: '+0.08%',
        badge: '落差 +0.08%（略高於預期）',
        subtitle: '2026年9月實際值 (2.28%) vs 市場預期共識 (2.20%)',
        summary: '<strong>2026年9月：</strong>實際 CPI 年增 <strong>2.28%</strong>，高於市場預期 <strong>2.20%</strong> 約 <strong>+0.08 個百分點</strong>。主因外食漲幅具黏著性，部分抵銷季節性蔬果回落。',
        drivers: [
          { label: '外食與餐飲黏著', value: 0.06 },
          { label: '居住與房租項目', value: 0.04 },
          { label: '交通與機票波動', value: 0.02 },
          { label: '蔬果與能源平抑', value: -0.04 }
        ]
      },
      '2026-10': {
        actual: 2.35,
        consensus: 2.25,
        diff: '+0.10%',
        badge: '落差 +0.10%（高於預期）',
        subtitle: '2026年10月實際值 (2.35%) vs 市場預期共識 (2.25%)',
        summary: '<strong>2026年10月：</strong>實際 CPI 年增 <strong>2.35%</strong>，高於市場預期 <strong>2.25%</strong> 約 <strong>+0.10 個百分點</strong>。核心 CPI 升至 2.22%，顯示內需與成本傳導力道增強。',
        drivers: [
          { label: '外食與食物類漲幅', value: 0.07 },
          { label: '娛樂與旅遊服務', value: 0.04 },
          { label: '居住成本緩升', value: 0.03 },
          { label: '能源價格緩衝', value: -0.04 }
        ]
      },
      '2026-11': {
        actual: 2.53,
        consensus: 2.32,
        diff: '+0.21%',
        badge: '落差 +0.21%（顯著高於預期）',
        subtitle: '2026年11月實際值 (2.53%) vs 市場預期共識 (2.32%)',
        summary: '<strong>2026年11月：</strong>實際 CPI 年增 <strong>2.53%</strong>，高於市場預期中位數 <strong>2.32%</strong> 約 <strong>+0.21 個百分點</strong>。主因外食漲幅超預期、國際機票與旅遊需求回溫，以及秋季天候與蔬果基期調整較預期偏緊。',
        drivers: [
          { label: '外食費漲幅超預期', value: 0.09 },
          { label: '機票與旅遊服務', value: 0.07 },
          { label: '蔬果與基期影響', value: 0.07 },
          { label: '油料與能源平抑', value: -0.02 }
        ]
      }
    };

    // 7 大類支出權重與 11 月假設年增率（%）
    const basketCategories = [
      { id: 'food', name: '食物類（含外食）', yoy: 3.18, studentWeight: 38, officialWeight: 25.5 },
      { id: 'housing', name: '居住類（含房租）', yoy: 2.45, studentWeight: 28, officialWeight: 23.2 },
      { id: 'transport', name: '交通及通訊（含油料/機票）', yoy: 2.62, studentWeight: 12, officialWeight: 14.4 },
      { id: 'health', name: '醫藥保健', yoy: 2.10, studentWeight: 3, officialWeight: 4.9 },
      { id: 'education', name: '教養娛樂（含旅遊/3C）', yoy: 2.85, studentWeight: 10, officialWeight: 11.8 },
      { id: 'clothing', name: '衣著類', yoy: 1.45, studentWeight: 4, officialWeight: 4.5 },
      { id: 'misc', name: '雜項類（個人隨身用品等）', yoy: 1.90, studentWeight: 5, officialWeight: 15.7 }
    ];

    // =====================================================
    // 2. 圖表實例與狀態變數
    // =====================================================
    let trendRateMode = 'yoy';
    let trendRange = 12;
    let currentGapKey = '2026-11';
    let chartTrend = null;
    let chartBasket = null;
    let chartGapBar = null;
    let chartGapDrivers = null;
    let chartForecast = null;

    // =====================================================
    // 3. 互動 CPI 趨勢圖
    // =====================================================
    function setTrendRateMode(mode) {
      trendRateMode = mode;
      const btnYoy = document.getElementById('btn-mode-yoy');
      const btnMom = document.getElementById('btn-mode-mom');
      if (mode === 'yoy') {
        btnYoy.className = 'px-3 py-1 rounded-lg text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer';
        btnMom.className = 'px-3 py-1 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer';
      } else {
        btnMom.className = 'px-3 py-1 rounded-lg text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer';
        btnYoy.className = 'px-3 py-1 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer';
      }
      refreshTrendChart();
    }

    function setTrendRange(months) {
      trendRange = months;
      const btn6 = document.getElementById('btn-range-6m');
      const btn12 = document.getElementById('btn-range-12m');
      if (months === 6) {
        btn6.className = 'px-2.5 py-1 rounded-lg font-bold bg-tealbrand-600 text-white shadow-sm transition cursor-pointer';
        btn12.className = 'px-2.5 py-1 rounded-lg font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition cursor-pointer';
      } else {
        btn12.className = 'px-2.5 py-1 rounded-lg font-bold bg-tealbrand-600 text-white shadow-sm transition cursor-pointer';
        btn6.className = 'px-2.5 py-1 rounded-lg font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition cursor-pointer';
      }
      refreshTrendChart();
    }

    function refreshTrendChart() {
      const sliceData = cpiSeries.slice(-trendRange);
      const labels = sliceData.map(d => d.ym);
      const showTotal = document.getElementById('chk-total-cpi').checked;
      const showCore = document.getElementById('chk-core-cpi').checked;
      const showThreshold = document.getElementById('chk-threshold').checked && trendRateMode === 'yoy';

      document.getElementById('trend-chart-title').textContent =
        trendRateMode === 'yoy'
          ? '台灣 CPI 年增率（YoY %）走勢與 2% 警戒線'
          : '台灣 CPI 月增率（MoM %）短期波動走勢';

      const totalValues = sliceData.map(d => trendRateMode === 'yoy' ? d.yoyTotal : d.momTotal);
      const coreValues = sliceData.map(d => trendRateMode === 'yoy' ? d.yoyCore : d.momCore);

      const datasets = [];
      if (showTotal) {
        datasets.push({
          label: trendRateMode === 'yoy' ? '總 CPI 年增率 (%)' : '總 CPI 月增率 (%)',
          data: totalValues,
          borderColor: '#D97706',
          backgroundColor: 'rgba(217, 119, 6, 0.12)',
          borderWidth: 3,
          pointRadius: 4,
          pointHoverRadius: 6,
          tension: 0.3,
          fill: true
        });
      }
      if (showCore) {
        datasets.push({
          label: trendRateMode === 'yoy' ? '核心 CPI 年增率 (%)' : '核心 CPI 月增率 (%)',
          data: coreValues,
          borderColor: '#0D9488',
          backgroundColor: 'rgba(13, 148, 136, 0.08)',
          borderWidth: 2.5,
          borderDash: [5, 4],
          pointRadius: 3.5,
          pointHoverRadius: 5.5,
          tension: 0.3,
          fill: false
        });
      }

      const annotations = {};
      if (showThreshold) {
        annotations.警戒線 = {
          type: 'line',
          yMin: 2.0,
          yMax: 2.0,
          borderColor: '#E11D48',
          borderWidth: 2,
          borderDash: [6, 4],
          label: {
            display: true,
            content: '2.0% 通膨警戒線',
            position: 'end',
            backgroundColor: '#E11D48',
            color: '#FFFFFF',
            font: { size: 11, weight: 'bold' }
          }
        };
      }

      if (chartTrend) chartTrend.destroy();
      const ctx = document.getElementById('chartInteractiveTrend').getContext('2d');
      chartTrend = new Chart(ctx, {
        type: 'line',
        data: { labels, datasets },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: 'index', intersect: false },
          plugins: {
            legend: { position: 'top', labels: { usePointStyle: true, font: { size: 12, weight: 'bold' } } },
            annotation: { annotations },
            tooltip: {
              callbacks: {
                afterBody: (items) => {
                  const idx = items[0]?.dataIndex;
                  if (idx !== undefined && sliceData[idx]) {
                    return '\n' + sliceData[idx].note;
                  }
                  return '';
                }
              }
            }
          },
          scales: {
            y: {
              ticks: { callback: (v) => v + '%' }
            }
          }
        }
      });

      const latest = sliceData[sliceData.length - 1];
      document.getElementById('trend-life-text').innerHTML = `<strong>${latest.ym}解讀：</strong>${latest.note}`;
    }

    // =====================================================
    // 4. 個人消費籃子通膨模擬器
    // =====================================================
    function initBasketSliders() {
      const container = document.getElementById('basket-sliders');
      container.innerHTML = '';
      basketCategories.forEach(cat => {
        const row = document.createElement('div');
        row.className = 'bg-slate-50 p-2.5 rounded-xl border border-slate-200/80';
        row.innerHTML = `
          <div class="flex items-center justify-between mb-1">
            <span class="font-bold text-navy-900">${cat.name} <span class="text-[11px] font-normal text-slate-500">(年增 ${cat.yoy}%)</span></span>
            <span id="w-label-${cat.id}" class="font-mono font-bold text-tealbrand-600">${cat.studentWeight}%</span>
          </div>
          <input type="range" id="w-slider-${cat.id}" min="0" max="60" step="1" value="${cat.studentWeight}" oninput="recalcBasket()" class="w-full cpi-slider">
        `;
        container.appendChild(row);
      });
      recalcBasket();
    }

    function applyBasketPreset(preset) {
      basketCategories.forEach(cat => {
        const val = preset === 'student' ? cat.studentWeight : cat.officialWeight;
        document.getElementById(`w-slider-${cat.id}`).value = val;
      });
      recalcBasket();
    }

    function recalcBasket() {
      let rawSum = 0;
      const rawWeights = basketCategories.map(cat => {
        const v = parseFloat(document.getElementById(`w-slider-${cat.id}`).value) || 0;
        rawSum += v;
        return { cat, raw: v };
      });
      if (rawSum === 0) rawSum = 1;

      let weightedCpi = 0;
      const normWeights = rawWeights.map(({ cat, raw }) => {
        const normPct = (raw / rawSum) * 100;
        document.getElementById(`w-label-${cat.id}`).textContent = `${normPct.toFixed(1)}%`;
        weightedCpi += (normPct / 100) * cat.yoy;
        return { label: cat.name.split('（')[0], normPct };
      });

      const officialCpi = 2.53;
      const diff = weightedCpi - officialCpi;
      document.getElementById('user-basket-cpi').textContent = `${weightedCpi.toFixed(2)}%`;
      const diffEl = document.getElementById('user-basket-diff');
      if (diff >= 0) {
        diffEl.textContent = `體感高出 +${diff.toFixed(2)}%`;
        diffEl.className = 'text-xs font-bold text-amberbrand-600';
      } else {
        diffEl.textContent = `體感低於 ${diff.toFixed(2)}%`;
        diffEl.className = 'text-xs font-bold text-tealbrand-600';
      }

      if (chartBasket) chartBasket.destroy();
      const ctx = document.getElementById('chartBasketCompare').getContext('2d');
      chartBasket = new Chart(ctx, {
        type: 'bar',
        data: {
          labels: normWeights.map(x => x.label),
          datasets: [{
            label: '正規化權重 (%)',
            data: normWeights.map(x => Number(x.normPct.toFixed(1))),
            backgroundColor: ['#0D9488', '#0F172A', '#D97706', '#14B8A6', '#F59E0B', '#64748B', '#94A3B8'],
            borderRadius: 6
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { display: false } },
          scales: {
            x: { ticks: { font: { size: 9 } } },
            y: { ticks: { font: { size: 10 }, callback: v => v + '%' } }
          }
        }
      });
    }

    // =====================================================
    // 5. 重點 (3) 市場預期落差互動圖
    // =====================================================
    function selectGapMonth(key) {
      currentGapKey = key;
      ['2026-09', '2026-10', '2026-11'].forEach(k => {
        const btn = document.getElementById(`btn-gap-${k}`);
        if (k === key) {
          btn.className = 'px-3 py-1.5 rounded-lg text-xs font-bold bg-amberbrand-600 text-white shadow-sm transition cursor-pointer';
        } else {
          btn.className = 'px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer';
        }
      });

      const info = gapData[key];
      document.getElementById('gap-summary-text').innerHTML = info.summary;
      document.getElementById('gap-badge').textContent = info.badge;
      document.getElementById('gap-chart-subtitle').textContent = info.subtitle;

      if (chartGapBar) chartGapBar.destroy();
      const ctxBar = document.getElementById('chartGapBar').getContext('2d');
      chartGapBar = new Chart(ctxBar, {
        type: 'bar',
        data: {
          labels: ['市場預期共識', '實際公布數值'],
          datasets: [{
            label: 'CPI 年增率 (%)',
            data: [info.consensus, info.actual],
            backgroundColor: ['#64748B', '#D97706'],
            borderRadius: 10,
            barThickness: 56
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { display: false } },
          scales: {
            y: {
              min: 1.8,
              max: 2.8,
              ticks: { callback: v => v.toFixed(2) + '%' }
            }
          }
        }
      });

      if (chartGapDrivers) chartGapDrivers.destroy();
      const ctxDrv = document.getElementById('chartGapDrivers').getContext('2d');
      chartGapDrivers = new Chart(ctxDrv, {
        type: 'bar',
        data: {
          labels: info.drivers.map(d => d.label),
          datasets: [{
            label: '落差貢獻 (百分點)',
            data: info.drivers.map(d => d.value),
            backgroundColor: info.drivers.map(d => d.value >= 0 ? '#D97706' : '#0D9488'),
            borderRadius: 8
          }]
        },
        options: {
          indexAxis: 'y',
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { display: false } },
          scales: {
            x: { ticks: { callback: v => (v > 0 ? '+' : '') + v.toFixed(2) } }
          }
        }
      });
    }

    // =====================================================
    // 6. 重點 (5) 12月 CPI 預測模擬器
    // =====================================================
    function applyScenario(type) {
      const sDining = document.getElementById('slider-dining');
      const sTravel = document.getElementById('slider-travel');
      const sProduce = document.getElementById('slider-produce');
      const sEnergy = document.getElementById('slider-energy');

      if (type === 'low') {
        sDining.value = 0.05;
        sTravel.value = 0.00;
        sProduce.value = -0.25;
        sEnergy.value = -0.45;
      } else if (type === 'high') {
        sDining.value = 0.45;
        sTravel.value = 0.40;
        sProduce.value = 0.30;
        sEnergy.value = 0.10;
      } else {
        sDining.value = 0.20;
        sTravel.value = 0.15;
        sProduce.value = 0.00;
        sEnergy.value = -0.10;
      }
      recalcDecForecast();
    }

    function recalcDecForecast() {
      const dining = parseFloat(document.getElementById('slider-dining').value) || 0;
      const travel = parseFloat(document.getElementById('slider-travel').value) || 0;
      const produce = parseFloat(document.getElementById('slider-produce').value) || 0;
      const energy = parseFloat(document.getElementById('slider-energy').value) || 0;

      const fmt = v => (v > 0 ? '+' : '') + v.toFixed(2);
      document.getElementById('val-dining').textContent = fmt(dining);
      document.getElementById('val-travel').textContent = fmt(travel);
      document.getElementById('val-produce').textContent = fmt(produce);
      document.getElementById('val-energy').textContent = fmt(energy);

      // 基準 11 月 2.53% 加上各因子權重影響
      const decCpi = 2.53 + dining * 0.12 + travel * 0.09 + produce * 0.11 + energy * 0.08;
      const lowBand = (decCpi - 0.06).toFixed(2);
      const highBand = (decCpi + 0.07).toFixed(2);
      const delta = decCpi - 2.53;

      document.getElementById('sim-dec-cpi').textContent = `${decCpi.toFixed(2)}%`;
      document.getElementById('sim-dec-delta').textContent = `較 11月 (2.53%) ${delta >= 0 ? '+' : ''}${delta.toFixed(2)}%`;
      document.getElementById('sim-dec-range').textContent = `${lowBand}% ~ ${highBand}%`;
      document.getElementById('hero-kpi-forecast').textContent = `${decCpi.toFixed(2)}%`;
      document.getElementById('hero-kpi-band').textContent = `區間 ${lowBand}%~${highBand}%`;

      const recent6 = cpiSeries.slice(-6);
      const labels = [...recent6.map(d => d.ym), '2026/12 (預測)'];
      const actualLine = [...recent6.map(d => d.yoyTotal), null];
      const forecastLine = [null, null, null, null, null, 2.53, Number(decCpi.toFixed(2))];

      if (chartForecast) chartForecast.destroy();
      const ctx = document.getElementById('chartForecastTrajectory').getContext('2d');
      chartForecast = new Chart(ctx, {
        type: 'line',
        data: {
          labels,
          datasets: [
            {
              label: '歷史總 CPI 年增率 (%)',
              data: actualLine,
              borderColor: '#0F172A',
              backgroundColor: 'rgba(15, 23, 42, 0.08)',
              borderWidth: 3,
              pointRadius: 4,
              tension: 0.25
            },
            {
              label: '2026/12 預測路徑 (%)',
              data: forecastLine,
              borderColor: '#D97706',
              backgroundColor: '#D97706',
              borderWidth: 3,
              borderDash: [6, 4],
              pointRadius: 6,
              tension: 0.25
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { position: 'top', labels: { usePointStyle: true, font: { size: 12, weight: 'bold' } } }
          },
          scales: {
            y: {
              min: 1.9,
              max: 3.0,
              ticks: { callback: v => v.toFixed(2) + '%' }
            }
          }
        }
      });
    }

    // =====================================================
    // 7. 簡報模式與章節導覽
    // =====================================================
    const totalSlides = 6;
    let currentSlide = 0;
    let isSlideMode = false;

    function showToast(msg) {
      const toast = document.getElementById('mode-toast');
      document.getElementById('toast-text').textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => toast.classList.add('hidden'), 2400);
    }

    function updateProgressUI() {
      const pct = ((currentSlide + 1) / totalSlides) * 100;
      document.getElementById('progress-bar').style.width = `${pct}%`;
      document.getElementById('current-slide-num').textContent = `${currentSlide + 1}`;
      document.querySelectorAll('.nav-pill').forEach(btn => {
        const idx = Number(btn.getAttribute('data-slide'));
        if (idx === currentSlide) {
          btn.className = 'nav-pill px-3 py-1.5 rounded-lg bg-tealbrand-600 text-white font-bold transition cursor-pointer';
        } else {
          btn.className = 'nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer';
        }
      });
    }

    function navigateTo(index) {
      currentSlide = Math.max(0, Math.min(totalSlides - 1, index));
      updateProgressUI();

      if (isSlideMode) {
        document.querySelectorAll('.slide-section').forEach((sec, idx) => {
          sec.classList.toggle('active-slide', idx === currentSlide);
        });
      } else {
        const target = document.getElementById(`section-${currentSlide}`);
        if (target) {
          const y = target.getBoundingClientRect().top + window.scrollY - 68;
          window.scrollTo({ top: y, behavior: 'smooth' });
        }
      }
    }

    function togglePresentationMode() {
      isSlideMode = !isSlideMode;
      document.body.classList.toggle('slide-mode', isSlideMode);
      document.getElementById('slide-controls').classList.toggle('hidden', !isSlideMode);
      const label = document.getElementById('mode-label');
      const icon = document.getElementById('mode-icon');
      if (isSlideMode) {
        label.textContent = '退出簡報模式';
        icon.className = 'fa-solid fa-xmark';
        navigateTo(currentSlide);
        showToast('已切換至簡報模式（可使用 ← → 方向鍵翻頁）');
      } else {
        label.textContent = '切換簡報模式';
        icon.className = 'fa-solid fa-display';
        navigateTo(currentSlide);
        showToast('已切換至連續閱讀模式');
      }
    }

    function nextSlide() {
      if (currentSlide < totalSlides - 1) navigateTo(currentSlide + 1);
    }

    function prevSlide() {
      if (currentSlide > 0) navigateTo(currentSlide - 1);
    }

    document.addEventListener('keydown', (e) => {
      if (!isSlideMode) return;
      if (e.key === 'ArrowRight' || e.key === 'PageDown') {
        e.preventDefault();
        nextSlide();
      } else if (e.key === 'ArrowLeft' || e.key === 'PageUp') {
        e.preventDefault();
        prevSlide();
      }
    });

    // 初始化所有互動元件
    window.addEventListener('DOMContentLoaded', () => {
      refreshTrendChart();
      initBasketSliders();
      selectGapMonth('2026-11');
      recalcDecForecast();
      updateProgressUI();
    });
  </script>
</body>
</html>
