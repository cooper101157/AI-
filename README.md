<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>台灣消費者物價指數 (CPI) 互動式深度解析與下期預測</title>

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
      <!-- 品牌與報告標題 -->
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-tealbrand-500 to-amberbrand-500 flex items-center justify-center font-black text-white shadow-md shrink-0">
          CPI
        </div>
        <div class="truncate">
          <div class="text-[11px] font-bold tracking-wider text-tealbrand-500 uppercase">Taiwan Macro &amp; Inflation Report</div>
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
    <!-- SECTION 0: 總覽儀表板與五大架構導覽                       -->
    <!-- ===================================================== -->
    <section id="section-0" class="slide-section active-slide bg-gradient-to-b from-navy-950 via-navy-900 to-slate-900 text-white py-12 sm:py-16 border-b border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-wrap items-center gap-2.5 mb-6">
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
                <strong>2026年11月：</strong>市場原先預期約 <strong>2.33%</strong>（區間 2.30%~2.35%），實際公布為 <strong>2.53%</strong>，落差達 <strong>+0.20 個百分點</strong>，高於市場先前預期。
              </p>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- 左側 6 欄：預期 vs 實際落差圖 -->
          <div class="lg:col-span-6 editorial-card rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-2">
                <h3 id="gap-chart-title" class="text-base sm:text-lg font-bold text-navy-900">2026年11月 市場預期 vs 實際公布落差</h3>
                <span id="gap-badge" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-600 text-xs font-black border border-rose-200">
                  落差 +0.20%
                </span>
              </div>
              <p class="text-xs text-slate-500 mb-4">點擊下方因子標籤可高亮對應成因說明</p>

              <div class="relative w-full h-64 sm:h-72">
                <canvas id="chartExpectationGap"></canvas>
              </div>
            </div>

            <div class="mt-4 pt-3 border-t border-slate-100">
              <div class="text-xs font-bold text-slate-500 mb-2">點擊查看落差影響因子：</div>
              <div class="flex flex-wrap gap-2">
                <button onclick="highlightFactor('dining')" id="chip-dining" class="factor-chip px-3 py-1.5 rounded-xl text-xs font-bold bg-amberbrand-100 text-amberbrand-600 border border-amberbrand-300 transition cursor-pointer">
                  <i class="fa-solid fa-utensils mr-1"></i> 外食與服務僵固
                </button>
                <button onclick="highlightFactor('food')" id="chip-food" class="factor-chip px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 border border-slate-200 hover:bg-slate-200 transition cursor-pointer">
                  <i class="fa-solid fa-carrot mr-1"></i> 蔬果與季節波動
                </button>
                <button onclick="highlightFactor('fx')" id="chip-fx" class="factor-chip px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 border border-slate-200 hover:bg-slate-200 transition cursor-pointer">
                  <i class="fa-solid fa-coins mr-1"></i> 油價、機票與匯率傳導
                </button>
              </div>
            </div>
          </div>

          <!-- 右側 6 欄：落差成因說明卡 -->
          <div class="lg:col-span-6 flex flex-col justify-between gap-4">
            <div id="factor-card-dining" class="editorial-card rounded-2xl p-5 border-l-4 border-l-amberbrand-600 bg-amberbrand-50/40">
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs font-black text-amberbrand-600 uppercase">因子一｜外食與服務價格黏著</span>
                <span class="text-xs font-bold text-slate-500">11月外食 +3.16%</span>
              </div>
              <h4 class="text-base font-bold text-navy-900 mb-1">餐飲調價與服務類延續性超出預期</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                市場原先預期先前漲幅會逐步收斂，但外食與服務價格具向下僵固性，11 月外食漲幅反而擴大，推升整體 CPI 表現。
              </p>
            </div>

            <div id="factor-card-food" class="editorial-card rounded-2xl p-5 border-l-4 border-l-tealbrand-600">
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs font-black text-tealbrand-600 uppercase">因子二｜蔬果與季節性供需</span>
                <span class="text-xs font-bold text-slate-500">天候與產期節奏</span>
              </div>
              <h4 class="text-base font-bold text-navy-900 mb-1">季節交替使部分品項不如預期平緩</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                若僅依據短期天氣平穩而低估部分品項的產期銜接或消費需求變化，容易使預測低於實際公布數值。
              </p>
            </div>

            <div id="factor-card-fx" class="editorial-card rounded-2xl p-5 border-l-4 border-l-navy-900">
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs font-black text-navy-900 uppercase">因子三｜機票、能源與匯率傳導</span>
                <span class="text-xs font-bold text-slate-500">交通類 +4.68%</span>
              </div>
              <h4 class="text-base font-bold text-navy-900 mb-1">機票走高與匯率貶值抵銷油價回落</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                11 月國際油價回落雖減輕部分油料費壓力，但航空機票漲幅強勁且新台幣匯率走貶推升進口成本，使實際 CPI 高於市場預期。
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- SECTION 4: 重點 (4) 預測方式切換與邏輯推理過程          -->
    <!-- ===================================================== -->
    <section id="section-4" class="slide-section py-12 sm:py-16 bg-slate-100/70 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-tealbrand-600 text-white text-xs font-bold mb-2">
              <span>預測下期經濟指標數值</span>
              <span class="text-teal-100">|</span>
              <span class="text-white">核心重點 (4)</span>
            </div>
            <h2 class="text-2xl sm:text-3xl font-black text-navy-900">(4) 選擇預測方式與邏輯推理過程</h2>
          </div>

          <div class="inline-flex rounded-xl bg-white p-1 border border-slate-200 shadow-sm">
            <button id="btn-model-structural" onclick="switchForecastModel('structural')" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer">
              模型 A：結構因子＋傳導修正法
            </button>
            <button id="btn-model-trend" onclick="switchForecastModel('trend')" class="px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer">
              模型 B：時間序列＋季節分解法
            </button>
          </div>
        </div>

        <div class="bg-navy-900 text-white rounded-2xl p-5 mb-8 border-l-4 border-tealbrand-500">
          <div id="model-overview-title" class="text-xs font-bold text-tealbrand-500 uppercase tracking-wider mb-1">
            目前選定：模型 A（結構因子＋傳導修正法）
          </div>
          <p id="model-overview-desc" class="text-sm sm:text-base text-slate-100 leading-relaxed">
            以 11 月 CPI 與核心 CPI 為起點，拆解<strong>「外食與服務僵固慣性」</strong>、<strong>「油價回落與匯率/進口傳導」</strong>與<strong>「12 月節慶季節變數」</strong>，兼顧數據基礎與經濟邏輯。
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <div class="editorial-card rounded-2xl p-6 border-t-4 border-t-navy-900">
            <div class="flex items-center justify-between mb-3">
              <span class="px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-black">推理步驟 1</span>
              <span id="step1-weight" class="text-xs font-bold text-tealbrand-600">結構起點 11月 2.53%</span>
            </div>
            <h3 id="step1-title" class="text-lg font-black text-navy-900 mb-2">以 11 月實際 CPI 為基準起點</h3>
            <p id="step1-body" class="text-sm text-slate-600 leading-relaxed">
              11 月總 CPI 達 2.53%、核心 CPI 達 2.31%，確認外食與服務項目具備高度向下僵固性，形成 12 月的主要起跳水準。
            </p>
          </div>

          <div class="editorial-card rounded-2xl p-6 border-t-4 border-t-amberbrand-600">
            <div class="flex items-center justify-between mb-3">
              <span class="px-3 py-1 rounded-full bg-amberbrand-600 text-white text-xs font-black">推理步驟 2</span>
              <span id="step2-weight" class="text-xs font-bold text-amberbrand-600">傳導修正權重</span>
            </div>
            <h3 id="step2-title" class="text-lg font-black text-navy-900 mb-2">評估外食黏著、油價與匯率傳導</h3>
            <p id="step2-body" class="text-sm text-slate-600 leading-relaxed">
              將年底外食調價動能、11 月油價回落帶來的減壓效果，以及匯率與進口成本遞延效應納入加權加減。
            </p>
          </div>

          <div class="editorial-card rounded-2xl p-6 border-t-4 border-t-tealbrand-600">
            <div class="flex items-center justify-between mb-3">
              <span class="px-3 py-1 rounded-full bg-tealbrand-600 text-white text-xs font-black">推理步驟 3</span>
              <span id="step3-weight" class="text-xs font-bold text-tealbrand-600">季節校準權重</span>
            </div>
            <h3 id="step3-title" class="text-lg font-black text-navy-900 mb-2">納入 12 月耶誕跨年與消費旺季</h3>
            <p id="step3-body" class="text-sm text-slate-600 leading-relaxed">
              考量 12 月聚餐、旅遊與年底消費需求，推估 12 月 CPI 基準點預測與合理波動區間。
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- SECTION 5: 重點 (5) 12月預測數值、依據與互動情境模擬圖      -->
    <!-- ===================================================== -->
    <section id="section-5" class="slide-section py-12 sm:py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-tealbrand-600 text-white text-xs font-bold mb-2">
              <span>預測下期經濟指標數值</span>
              <span class="text-teal-100">|</span>
              <span class="text-white">核心重點 (5)</span>
            </div>
            <h2 class="text-2xl sm:text-3xl font-black text-navy-900">(5) 2026年12月 CPI 預測數值與數據依據</h2>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <button onclick="applyScenarioPreset('baseline')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer">
              基準情境 (2.58%)
            </button>
            <button onclick="applyScenarioPreset('sticky')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-amberbrand-100 text-amberbrand-600 hover:bg-amberbrand-200 border border-amberbrand-200 transition cursor-pointer">
              外食續強情境
            </button>
            <button onclick="applyScenarioPreset('cooling')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-tealbrand-100 text-tealbrand-600 hover:bg-tealbrand-200 border border-tealbrand-200 transition cursor-pointer">
              溫和降溫情境
            </button>
          </div>
        </div>

        <div class="bg-gradient-to-r from-navy-900 to-slate-800 text-white rounded-2xl p-6 mb-8 border border-slate-700 shadow-lg grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-8">
            <div class="text-xs font-bold text-tealbrand-500 uppercase tracking-wider mb-1">2026年12月 CPI 預測結論</div>
            <h3 class="text-xl sm:text-2xl font-black mb-2">
              預估 12 月台灣 CPI 年增率將微幅墊高至 <span id="forecast-headline-val" class="text-tealbrand-500 underline decoration-amberbrand-500 underline-offset-4">2.58%</span>
            </h3>
            <p id="forecast-headline-desc" class="text-sm text-slate-300 leading-relaxed">
              延續 11 月（2.53%）的偏熱走勢，12 月外食與節慶消費仍具支撐，但 11 月國際油價回落提供部分緩衝，整體呈現「微幅墊高、區間震盪」格局。
            </p>
          </div>
          <div class="lg:col-span-4 bg-slate-900/80 border border-slate-700 rounded-xl p-4 text-center">
            <div class="text-xs text-slate-400 mb-1">12月 預測點值與信賴區間</div>
            <div id="forecast-big-num" class="text-4xl sm:text-5xl font-black text-tealbrand-500 my-1">2.58%</div>
            <div id="forecast-band-text" class="text-xs font-semibold text-slate-300">合理區間：2.52% ~ 2.65%</div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          <!-- 左側 7 欄：互動預測曲線與區間圖 ＋ 驅動滑桿 -->
          <div class="lg:col-span-7 editorial-card rounded-2xl p-5 sm:p-6">
            <div class="flex items-center justify-between mb-3">
              <div>
                <h3 class="text-base sm:text-lg font-bold text-navy-900">12月 CPI 預測曲線與上下緣區間圖</h3>
                <p class="text-xs text-slate-500">調整下方三大驅動滑桿，即時檢視 12 月預測點值與區間變化</p>
              </div>
              <span id="forecast-model-tag" class="px-2.5 py-1 rounded-lg bg-tealbrand-50 text-tealbrand-600 text-xs font-bold border border-tealbrand-200">
                模型 A 推演
              </span>
            </div>

            <div class="relative w-full h-64 sm:h-72 mb-5">
              <canvas id="chartForecastScenario"></canvas>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-4 border-t border-slate-100 text-xs">
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
                <div class="flex justify-between font-bold mb-1">
                  <span class="text-navy-900">外食／服務衝擊</span>
                  <span id="lbl-drv-dining" class="text-amberbrand-600">+0.03%</span>
                </div>
                <input id="drv-dining" type="range" min="-0.05" max="0.10" step="0.01" value="0.03" oninput="recalculateForecast()" class="w-full cpi-slider amber-slider">
                <div class="text-[11px] text-slate-400 mt-1">反映外食黏著與年底調價</div>
              </div>

              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
                <div class="flex justify-between font-bold mb-1">
                  <span class="text-navy-900">油價／匯率傳導</span>
                  <span id="lbl-drv-fx" class="text-tealbrand-600">+0.02%</span>
                </div>
                <input id="drv-fx" type="range" min="-0.06" max="0.08" step="0.01" value="0.02" oninput="recalculateForecast()" class="w-full cpi-slider">
                <div class="text-[11px] text-slate-400 mt-1">油價回落 vs 匯率與進口成本</div>
              </div>

              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
                <div class="flex justify-between font-bold mb-1">
                  <span class="text-navy-900">季節／天氣變數</span>
                  <span id="lbl-drv-season" class="text-navy-900">0.00%</span>
                </div>
                <input id="drv-season" type="range" min="-0.05" max="0.07" step="0.01" value="0.00" oninput="recalculateForecast()" class="w-full cpi-slider">
                <div class="text-[11px] text-slate-400 mt-1">耶誕跨年旺季與蔬果供需</div>
              </div>
            </div>
          </div>

          <!-- 右側 5 欄：三大數據與資訊依據 -->
          <div class="lg:col-span-5 space-y-4">
            <div class="editorial-card rounded-2xl p-5 border-l-4 border-l-navy-900">
              <div class="text-xs font-black text-navy-900 uppercase mb-1">依據 1｜外食與服務類高黏著度</div>
              <p class="text-sm text-slate-600 leading-relaxed">
                11 月核心 CPI 達 2.31%、外食費年增 3.16%，顯示服務與餐飲價格基期已墊高，12 月進入年底聚餐與尾牙旺季，價格不易快速回落。
              </p>
            </div>

            <div class="editorial-card rounded-2xl p-5 border-l-4 border-l-amberbrand-600">
              <div class="text-xs font-black text-amberbrand-600 uppercase mb-1">依據 2｜上游成本與匯率遞延效應</div>
              <p class="text-sm text-slate-600 leading-relaxed">
                上游生產者與進口物價年增率仍處高檔，加上新台幣匯率走貶帶來的進口成本壓力，會以遞延方式部分反映在 12 月商品與服務報價中。
              </p>
            </div>

            <div class="editorial-card rounded-2xl p-5 border-l-4 border-l-tealbrand-600">
              <div class="text-xs font-black text-tealbrand-600 uppercase mb-1">依據 3｜油價回落提供部分緩衝</div>
              <p class="text-sm text-slate-600 leading-relaxed">
                11 月國際油價回落有助於減緩 12 月能源與油料費的漲幅壓力，因此模型推估 12 月 CPI 呈現「微幅墊高至 2.58% 左右」，而非劇烈飆升。
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="bg-navy-950 text-slate-400 py-8 text-xs border-t border-slate-800 no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
      <div>
        <strong class="text-white">台灣消費者物價指數 (CPI) 互動式深度解析與預測</strong>
      </div>
      <div class="text-slate-500">
        支援簡報投影片模式、鍵盤翻頁與列印匯出
      </div>
    </div>
  </footer>

  <script>
    // =========================================================================
    // 1. 簡報投影片模式與導覽控制
    // =========================================================================
    let isSlideMode = false;
    let currentSlide = 0;
    const totalSlides = 6;

    function showToast(msg) {
      const toast = document.getElementById('mode-toast');
      document.getElementById('toast-text').textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window.toastTimer);
      window.toastTimer = setTimeout(() => toast.classList.add('hidden'), 2600);
    }

    function togglePresentationMode() {
      isSlideMode = !isSlideMode;
      const body = document.body;
      const label = document.getElementById('mode-label');
      const icon = document.getElementById('mode-icon');
      const controls = document.getElementById('slide-controls');

      if (isSlideMode) {
        body.classList.add('slide-mode');
        label.textContent = '返回報告模式';
        icon.className = 'fa-solid fa-file-lines';
        controls.classList.remove('hidden');
        updateSlideView();
        showToast('已切換至簡報模式（可用 ← → 鍵翻頁）');
      } else {
        body.classList.remove('slide-mode');
        label.textContent = '切換簡報模式';
        icon.className = 'fa-solid fa-display';
        controls.classList.add('hidden');
        document.querySelectorAll('.slide-section').forEach(s => s.classList.remove('active-slide'));
        updateScrollProgress();
        showToast('已切換回完整報告模式');
      }
    }

    function updateSlideView() {
      document.querySelectorAll('.slide-section').forEach((sec, idx) => {
        if (idx === currentSlide) {
          sec.classList.add('active-slide');
          sec.scrollTop = 0;
        } else {
          sec.classList.remove('active-slide');
        }
      });
      document.getElementById('current-slide-num').textContent = currentSlide + 1;
      document.getElementById('progress-bar').style.width = `${((currentSlide + 1) / totalSlides) * 100}%`;

      document.querySelectorAll('.nav-pill').forEach(btn => {
        const idx = parseInt(btn.getAttribute('data-slide'), 10);
        if (idx === currentSlide) {
          btn.classList.add('bg-tealbrand-600', 'text-white');
          btn.classList.remove('text-slate-300');
        } else {
          btn.classList.remove('bg-tealbrand-600', 'text-white');
          btn.classList.add('text-slate-300');
        }
      });
    }

    function navigateTo(index) {
      currentSlide = Math.max(0, Math.min(totalSlides - 1, index));
      if (isSlideMode) {
        updateSlideView();
      } else {
        const target = document.getElementById(`section-${currentSlide}`);
        if (target) {
          const y = target.getBoundingClientRect().top + window.pageYOffset - 64;
          window.scrollTo({ top: y, behavior: 'smooth' });
        }
      }
    }

    function nextSlide() {
      if (currentSlide < totalSlides - 1) {
        currentSlide++;
        updateSlideView();
      } else {
        showToast('已是最後一頁');
      }
    }

    function prevSlide() {
      if (currentSlide > 0) {
        currentSlide--;
        updateSlideView();
      }
    }

    document.addEventListener('keydown', (e) => {
      if (!isSlideMode) return;
      if (e.key === 'ArrowRight' || e.key === 'PageDown') nextSlide();
      if (e.key === 'ArrowLeft' || e.key === 'PageUp') prevSlide();
    });

    function updateScrollProgress() {
      if (isSlideMode) return;
      const scrollTop = window.scrollY;
      const docHeight = document.documentElement.scrollHeight - window.innerHeight;
      const pct = docHeight > 0 ? Math.min(100, Math.max(10, (scrollTop / docHeight) * 100)) : 100;
      document.getElementById('progress-bar').style.width = `${pct}%`;
    }
    window.addEventListener('scroll', updateScrollProgress);

    // =========================================================================
    // 2. 互動 CPI 趨勢圖（支援 YoY/MoM、6m/12m 區間、指標開關與白話提示）
    // =========================================================================
    const monthlySeries = [
      { label: '2025/12', yoy: 1.88, coreYoy: 1.76, mom: 0.12, note: '2025年底總 CPI 尚在 2% 以下，物價相對溫和。' },
      { label: '2026/01', yoy: 1.94, coreYoy: 1.82, mom: 0.21, note: '年前採買與部分服務費微幅調整，年增接近 2%。' },
      { label: '2026/02', yoy: 1.82, coreYoy: 1.74, mom: -0.15, note: '節慶因素消退後月增回落，整體維持平穩。' },
      { label: '2026/03', yoy: 1.91, coreYoy: 1.79, mom: 0.14, note: '春季外食與旅遊需求緩步回升。' },
      { label: '2026/04', yoy: 1.96, coreYoy: 1.85, mom: 0.16, note: '距離 2.0% 通膨警戒線接近。' },
      { label: '2026/05', yoy: 2.12, coreYoy: 1.95, mom: 0.25, note: '突破 2.0% 警戒線，外食與服務類走強。' },
      { label: '2026/06', yoy: 2.18, coreYoy: 2.02, mom: 0.18, note: '連續第 2 個月高於 2%，核心 CPI 亦站上 2%。' },
      { label: '2026/07', yoy: 2.24, coreYoy: 2.08, mom: 0.22, note: '暑期旅遊與夏季消費帶動溫和走升。' },
      { label: '2026/08', yoy: 2.29, coreYoy: 2.15, mom: 0.19, note: '外食與房租黏著度顯現，通膨逐步墊高。' },
      { label: '2026/09', yoy: 2.31, coreYoy: 2.20, mom: 0.15, note: '開學季與換季消費支撐，年增率達 2.31%。' },
      { label: '2026/10', yoy: 2.35, coreYoy: 2.24, mom: 0.17, note: '核心 CPI 持續走高，物價壓力延續。' },
      { label: '2026/11', yoy: 2.53, coreYoy: 2.31, mom: 0.24, note: '總 CPI 年增 2.53%（月增 0.24%），外食與機票推升明顯，連 7 月破 2%。' }
    ];

    let trendRateMode = 'yoy';
    let trendRangeMonths = 12;
    let trendChartInstance = null;

    function setTrendRateMode(mode) {
      trendRateMode = mode;
      const btnYoy = document.getElementById('btn-mode-yoy');
      const btnMom = document.getElementById('btn-mode-mom');
      if (mode === 'yoy') {
        btnYoy.className = 'px-3 py-1 rounded-lg text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer';
        btnMom.className = 'px-3 py-1 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer';
        document.getElementById('trend-chart-title').textContent = '台灣 CPI 年增率（YoY %）走勢與 2% 警戒線';
      } else {
        btnMom.className = 'px-3 py-1 rounded-lg text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer';
        btnYoy.className = 'px-3 py-1 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer';
        document.getElementById('trend-chart-title').textContent = '台灣 CPI 月增率（MoM %）短期波動走勢';
      }
      refreshTrendChart();
    }

    function setTrendRange(months) {
      trendRangeMonths = months;
      const b6 = document.getElementById('btn-range-6m');
      const b12 = document.getElementById('btn-range-12m');
      if (months === 6) {
        b6.className = 'px-2.5 py-1 rounded-lg font-bold bg-tealbrand-600 text-white shadow-sm transition cursor-pointer';
        b12.className = 'px-2.5 py-1 rounded-lg font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition cursor-pointer';
      } else {
        b12.className = 'px-2.5 py-1 rounded-lg font-bold bg-tealbrand-600 text-white shadow-sm transition cursor-pointer';
        b6.className = 'px-2.5 py-1 rounded-lg font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition cursor-pointer';
      }
      refreshTrendChart();
    }

    function refreshTrendChart() {
      if (!trendChartInstance) return;
      const sliceData = monthlySeries.slice(-trendRangeMonths);
      const showTotal = document.getElementById('chk-total-cpi').checked;
      const showCore = document.getElementById('chk-core-cpi').checked;
      const showThreshold = document.getElementById('chk-threshold').checked;

      trendChartInstance.data.labels = sliceData.map(d => d.label);

      const dsTotal = trendChartInstance.data.datasets[0];
      dsTotal.hidden = !showTotal;
      dsTotal.label = trendRateMode === 'yoy' ? '總 CPI 年增率 (%)' : '總 CPI 月增率 (%)';
      dsTotal.data = sliceData.map(d => trendRateMode === 'yoy' ? d.yoy : d.mom);

      const dsCore = trendChartInstance.data.datasets[1];
      dsCore.hidden = !showCore || trendRateMode !== 'yoy';
      dsCore.label = '核心 CPI 年增率 (%)';
      dsCore.data = sliceData.map(d => d.coreYoy);

      trendChartInstance.options.plugins.annotation.annotations.警戒線 = {
        type: 'line',
        display: showThreshold && trendRateMode === 'yoy',
        yMin: 2.0,
        yMax: 2.0,
        borderColor: '#E11D48',
        borderWidth: 2,
        borderDash: [6, 5],
        label: {
          display: showThreshold && trendRateMode === 'yoy',
          content: '2.0% 通膨警戒線',
          position: 'start',
          backgroundColor: 'rgba(225, 29, 72, 0.9)',
          color: '#FFFFFF',
          font: { size: 11, weight: 'bold' },
          padding: 4
        }
      };

      trendChartInstance.options.scales.y.min = trendRateMode === 'yoy' ? 1.6 : -0.3;
      trendChartInstance.options.scales.y.max = trendRateMode === 'yoy' ? 2.75 : 0.45;
      trendChartInstance.update();
    }

    // =========================================================================
    // 3. 個人消費籃子通膨模擬器（7 大類權重互動）
    // =========================================================================
    const basketCategories = [
      { id: 'food', name: '食物類（外食/食材）', inflation: 3.16, officialWeight: 25.4, studentWeight: 38.0 },
      { id: 'housing', name: '居住類（房租/水電）', inflation: 2.42, officialWeight: 23.8, studentWeight: 32.0 },
      { id: 'transport', name: '交通及通訊（機票/油資）', inflation: 4.68, officialWeight: 14.2, studentWeight: 12.0 },
      { id: 'edu', name: '教養娛樂（3C/課程/旅遊）', inflation: 3.22, officialWeight: 11.5, studentWeight: 10.0 },
      { id: 'health', name: '醫藥保健類', inflation: 1.85, officialWeight: 5.1, studentWeight: 2.0 },
      { id: 'clothing', name: '衣著類', inflation: 1.45, officialWeight: 4.2, studentWeight: 3.0 },
      { id: 'misc', name: '雜項類（個人用品/服務）', inflation: 1.92, officialWeight: 15.8, studentWeight: 3.0 }
    ];

    let basketChartInstance = null;

    function initBasketSliders() {
      const container = document.getElementById('basket-sliders');
      container.innerHTML = '';
      basketCategories.forEach(cat => {
        const row = document.createElement('div');
        row.innerHTML = `
          <div class="flex justify-between items-center mb-0.5">
            <span class="font-semibold text-slate-700">${cat.name} <span class="text-slate-400">(${cat.inflation > 0 ? '+' : ''}${cat.inflation.toFixed(2)}%)</span></span>
            <span id="w-lbl-${cat.id}" class="font-bold text-tealbrand-600">${cat.studentWeight.toFixed(0)}%</span>
          </div>
          <input id="w-slider-${cat.id}" type="range" min="0" max="60" step="1" value="${cat.studentWeight}" oninput="updateBasketSimulation()" class="w-full cpi-slider">
        `;
        container.appendChild(row);
      });
      updateBasketSimulation();
    }

    function applyBasketPreset(preset) {
      basketCategories.forEach(cat => {
        const val = preset === 'student' ? cat.studentWeight : cat.officialWeight;
        document.getElementById(`w-slider-${cat.id}`).value = val;
      });
      updateBasketSimulation();
      showToast(preset === 'student' ? '已套用「租屋學生族」消費權重' : '已套用「官方 CPI」權重比例');
    }

    function updateBasketSimulation() {
      let totalRaw = 0;
      const weights = basketCategories.map(cat => {
        const v = parseFloat(document.getElementById(`w-slider-${cat.id}`).value);
        totalRaw += v;
        return { ...cat, raw: v };
      });

      if (totalRaw <= 0) totalRaw = 1;

      let weightedSum = 0;
      weights.forEach(item => {
        const normPct = (item.raw / totalRaw) * 100;
        document.getElementById(`w-lbl-${item.id}`).textContent = `${normPct.toFixed(0)}%`;
        weightedSum += (normPct / 100) * item.inflation;
      });

      const userCpi = +weightedSum.toFixed(2);
      const headlineCpi = 2.53;
      const diff = +(userCpi - headlineCpi).toFixed(2);

      document.getElementById('user-basket-cpi').textContent = `${userCpi.toFixed(2)}%`;
      const diffEl = document.getElementById('user-basket-diff');
      if (diff > 0) {
        diffEl.textContent = `體感高出 +${diff.toFixed(2)}%`;
        diffEl.className = 'text-xs font-bold text-amberbrand-600';
      } else if (diff < 0) {
        diffEl.textContent = `體感低於 ${diff.toFixed(2)}%`;
        diffEl.className = 'text-xs font-bold text-tealbrand-600';
      } else {
        diffEl.textContent = '與官方總 CPI 一致';
        diffEl.className = 'text-xs font-bold text-slate-600';
      }

      if (basketChartInstance) {
        basketChartInstance.data.datasets[0].data = [userCpi, headlineCpi, 2.31];
        basketChartInstance.update('none');
      }
    }

    // =========================================================================
    // 4. 重點 (3) 市場預期落差互動圖表與因子高亮
    // =========================================================================
    const gapDataByMonth = {
      '2026-09': {
        title: '2026年9月 市場預期 vs 實際公布落差',
        consensus: 2.28,
        actual: 2.31,
        diff: '+0.03%',
        summary: '<strong>2026年9月：</strong>市場預期約 <strong>2.28%</strong>，實際公布為 <strong>2.31%</strong>，落差僅 <strong>+0.03%</strong>，大致符合市場預期。'
      },
      '2026-10': {
        title: '2026年10月 市場預期 vs 實際公布落差',
        consensus: 2.30,
        actual: 2.35,
        diff: '+0.05%',
        summary: '<strong>2026年10月：</strong>市場預期約 <strong>2.30%</strong>，實際公布為 <strong>2.35%</strong>，略高出 <strong>+0.05%</strong>，核心通膨溫和墊高。'
      },
      '2026-11': {
        title: '2026年11月 市場預期 vs 實際公布落差',
        consensus: 2.33,
        actual: 2.53,
        diff: '+0.20%',
        summary: '<strong>2026年11月：</strong>市場原先預期約 <strong>2.33%</strong>（區間 2.30%~2.35%），實際公布為 <strong>2.53%</strong>，落差達 <strong>+0.20 個百分點</strong>，高於市場先前預期。'
      }
    };

    let selectedGapMonth = '2026-11';
    let gapChartInstance = null;

    function selectGapMonth(monthKey) {
      selectedGapMonth = monthKey;
      ['2026-09', '2026-10', '2026-11'].forEach(k => {
        const btn = document.getElementById(`btn-gap-${k}`);
        if (k === monthKey) {
          btn.className = 'px-3 py-1.5 rounded-lg text-xs font-bold bg-amberbrand-600 text-white shadow-sm transition cursor-pointer';
        } else {
          btn.className = 'px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer';
        }
      });

      const info = gapDataByMonth[monthKey];
      document.getElementById('gap-chart-title').textContent = info.title;
      document.getElementById('gap-badge').textContent = `落差 ${info.diff}`;
      document.getElementById('gap-summary-text').innerHTML = info.summary;

      if (gapChartInstance) {
        const diffVal = +(info.actual - info.consensus).toFixed(2);
        gapChartInstance.data.datasets[0].data = [info.consensus, info.actual, Math.max(0, diffVal)];
        gapChartInstance.update();
      }
    }

    function highlightFactor(factorKey) {
      const keys = ['dining', 'food', 'fx'];
      keys.forEach(k => {
        const chip = document.getElementById(`chip-${k}`);
        const card = document.getElementById(`factor-card-${k}`);
        if (k === factorKey) {
          chip.className = 'factor-chip px-3 py-1.5 rounded-xl text-xs font-bold bg-amberbrand-600 text-white border border-amberbrand-600 shadow-sm transition cursor-pointer';
          card.classList.add('ring-2', 'ring-amberbrand-500', 'bg-amberbrand-50/50');
        } else {
          chip.className = 'factor-chip px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 border border-slate-200 hover:bg-slate-200 transition cursor-pointer';
          card.classList.remove('ring-2', 'ring-amberbrand-500', 'bg-amberbrand-50/50');
        }
      });
    }

    // =========================================================================
    // 5. 重點 (4) & (5) 預測模型切換與 12 月情境模擬圖表
    // =========================================================================
    let activeModel = 'structural';
    let forecastScenarioChart = null;

    const modelConfigs = {
      structural: {
        tag: '模型 A 推演',
        baseDec: 2.53,
        overviewTitle: '目前選定：模型 A（結構因子＋傳導修正法）',
        overviewDesc: '以 11 月 CPI（2.53%）為起點，拆解「外食與服務僵固慣性」、「油價回落與匯率/進口傳導」以及「12 月節慶季節變數」，兼顧統計基礎與經濟成因。',
        step1Weight: '結構起點 11月 2.53%',
        step1Title: '以 11 月實際 CPI 為基準起點',
        step1Body: '11 月總 CPI 達 2.53%、核心 CPI 達 2.31%，確認外食與服務項目具備高度向下僵固性，形成 12 月的主要起跳水準。',
        step2Weight: '傳導修正權重',
        step2Title: '評估外食黏著、油價與匯率傳導',
        step2Body: '將年底外食調價動能、11 月油價回落帶來的減壓效果，以及匯率與進口成本遞延效應納入加權加減。',
        step3Weight: '季節校準權重',
        step3Title: '納入 12 月耶誕跨年與消費旺季',
        step3Body: '考量 12 月聚餐、旅遊與年底消費需求，推估 12 月 CPI 基準點預測與合理波動區間。'
      },
      trend: {
        tag: '模型 B 推演',
        baseDec: 2.51,
        overviewTitle: '目前選定：模型 B（時間序列＋季節分解法）',
        overviewDesc: '側重近期月增率與年增率趨勢延伸，搭配歷史季節因子平滑化，較強調「過去數月慣性延伸」，對突發外食調價或匯率波動的反應較為平緩。',
        step1Weight: '趨勢慣性權重',
        step1Title: '延伸近半年 CPI 攀升斜率',
        step1Body: '從 5 月突破 2% 至 11 月達 2.53%，年增率呈階梯式上行，時間序列模型先延伸其慣性斜率。',
        step2Weight: '季節指數權重',
        step2Title: '套用 12 月歷史季節性係數',
        step2Body: '檢視歷年 12 月因年終聚餐與消費活動帶來的季節性波動，作為調整基準的參考依據。',
        step3Weight: '外部衝擊微調',
        step3Title: '以滑桿調整外部突發變數',
        step3Body: '若 12 月外食調價或匯率衝擊超出歷史常態，可透過下方滑桿即時查看向上或向下的調整幅度。'
      }
    };

    function switchForecastModel(modelKey) {
      activeModel = modelKey;
      const btnA = document.getElementById('btn-model-structural');
      const btnB = document.getElementById('btn-model-trend');

      if (modelKey === 'structural') {
        btnA.className = 'px-3 py-1.5 rounded-lg text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer';
        btnB.className = 'px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer';
      } else {
        btnB.className = 'px-3 py-1.5 rounded-lg text-xs font-bold bg-navy-900 text-white shadow-sm transition cursor-pointer';
        btnA.className = 'px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-navy-900 transition cursor-pointer';
      }

      const cfg = modelConfigs[modelKey];
      document.getElementById('forecast-model-tag').textContent = cfg.tag;
      document.getElementById('model-overview-title').textContent = cfg.overviewTitle;
      document.getElementById('model-overview-desc').textContent = cfg.overviewDesc;
      document.getElementById('step1-weight').textContent = cfg.step1Weight;
      document.getElementById('step1-title').textContent = cfg.step1Title;
      document.getElementById('step1-body').textContent = cfg.step1Body;
      document.getElementById('step2-weight').textContent = cfg.step2Weight;
      document.getElementById('step2-title').textContent = cfg.step2Title;
      document.getElementById('step2-body').textContent = cfg.step2Body;
      document.getElementById('step3-weight').textContent = cfg.step3Weight;
      document.getElementById('step3-title').textContent = cfg.step3Title;
      document.getElementById('step3-body').textContent = cfg.step3Body;

      recalculateForecast();
    }

    function applyScenarioPreset(preset) {
      const diningEl = document.getElementById('drv-dining');
      const fxEl = document.getElementById('drv-fx');
      const seasonEl = document.getElementById('drv-season');

      if (preset === 'baseline') {
        diningEl.value = 0.03;
        fxEl.value = 0.02;
        seasonEl.value = 0.00;
        showToast('已套用「基準情境」參數');
      } else if (preset === 'sticky') {
        diningEl.value = 0.07;
        fxEl.value = 0.04;
        seasonEl.value = 0.02;
        showToast('已套用「外食續強情境」參數');
      } else if (preset === 'cooling') {
        diningEl.value = 0.00;
        fxEl.value = -0.02;
        seasonEl.value = -0.01;
        showToast('已套用「溫和降溫情境」參數');
      }
      recalculateForecast();
    }

    function recalculateForecast() {
      const cfg = modelConfigs[activeModel];
      const dDining = parseFloat(document.getElementById('drv-dining').value);
      const dFx = parseFloat(document.getElementById('drv-fx').value);
      const dSeason = parseFloat(document.getElementById('drv-season').value);

      document.getElementById('lbl-drv-dining').textContent = `${dDining >= 0 ? '+' : ''}${dDining.toFixed(2)}%`;
      document.getElementById('lbl-drv-fx').textContent = `${dFx >= 0 ? '+' : ''}${dFx.toFixed(2)}%`;
      document.getElementById('lbl-drv-season').textContent = `${dSeason >= 0 ? '+' : ''}${dSeason.toFixed(2)}%`;

      const pointForecast = +(cfg.baseDec + dDining + dFx + dSeason).toFixed(2);
      const lowBand = +(pointForecast - 0.06).toFixed(2);
      const highBand = +(pointForecast + 0.07).toFixed(2);

      document.getElementById('forecast-headline-val').textContent = `${pointForecast.toFixed(2)}%`;
      document.getElementById('forecast-big-num').textContent = `${pointForecast.toFixed(2)}%`;
      document.getElementById('forecast-band-text').textContent = `合理區間：${lowBand.toFixed(2)}% ~ ${highBand.toFixed(2)}%`;

      document.getElementById('hero-kpi-forecast').textContent = `${pointForecast.toFixed(2)}%`;
      document.getElementById('hero-kpi-band').textContent = `區間 ${lowBand.toFixed(2)}%~${highBand.toFixed(2)}%`;

      if (pointForecast >= 2.63) {
        document.getElementById('forecast-headline-desc').textContent =
          '外食調價與成本傳導疊加效應較強，12 月 CPI 預測上緣走高，需留意通膨黏著度進一步擴大。';
      } else if (pointForecast <= 2.50) {
        document.getElementById('forecast-headline-desc').textContent =
          '在油價回落與季節緩衝下，12 月通膨可望較 11 月略為收斂，維持溫和可控格局。';
      } else {
        document.getElementById('forecast-headline-desc').textContent =
          '延續 11 月（2.53%）的偏熱走勢，12 月外食與節慶消費仍具支撐，但 11 月國際油價回落提供部分緩衝，整體呈現「微幅墊高、區間震盪」格局。';
      }

      if (forecastScenarioChart) {
        forecastScenarioChart.data.datasets[1].data = [null, null, null, null, 2.53, highBand];
        forecastScenarioChart.data.datasets[0].data = [2.24, 2.29, 2.31, 2.35, 2.53, pointForecast];
        forecastScenarioChart.data.datasets[2].data = [null, null, null, null, 2.53, lowBand];
        forecastScenarioChart.update('none');
      }
    }

    // =========================================================================
    // 6. 初始化所有 Chart.js 圖表
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      Chart.defaults.font.family = "'Inter', 'Noto Sans TC', sans-serif";
      Chart.defaults.color = '#475569';

      // 圖表 A：互動 CPI 趨勢圖
      const ctxTrend = document.getElementById('chartInteractiveTrend').getContext('2d');
      trendChartInstance = new Chart(ctxTrend, {
        type: 'line',
        data: {
          labels: monthlySeries.map(d => d.label),
          datasets: [
            {
              label: '總 CPI 年增率 (%)',
              data: monthlySeries.map(d => d.yoy),
              borderColor: '#D97706',
              backgroundColor: 'rgba(217, 119, 6, 0.12)',
              borderWidth: 3,
              pointRadius: 4.5,
              pointHoverRadius: 7,
              pointBackgroundColor: '#D97706',
              fill: true,
              tension: 0.28
            },
            {
              label: '核心 CPI 年增率 (%)',
              data: monthlySeries.map(d => d.coreYoy),
              borderColor: '#0D9488',
              backgroundColor: 'transparent',
              borderWidth: 2.5,
              borderDash: [5, 4],
              pointRadius: 3.5,
              pointBackgroundColor: '#0D9488',
              tension: 0.28
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: 'index', intersect: false },
          onHover: (event, elements) => {
            if (elements && elements.length > 0) {
              const idx = elements[0].index;
              const slice = monthlySeries.slice(-trendRangeMonths);
              const item = slice[idx];
              if (item) {
                document.getElementById('trend-life-text').innerHTML =
                  `<strong>${item.label} 解讀：</strong>年增 ${item.yoy.toFixed(2)}%（核心 ${item.coreYoy.toFixed(2)}%，月增 ${item.mom >= 0 ? '+' : ''}${item.mom.toFixed(2)}%）— ${item.note}`;
              }
            }
          },
          plugins: {
            legend: { position: 'top', labels: { usePointStyle: true, boxWidth: 8, font: { weight: 'bold' } } },
            tooltip: {
              backgroundColor: '#0F172A',
              padding: 12,
              callbacks: {
                label: (ctx) => `${ctx.dataset.label}: ${ctx.parsed.y >= 0 && trendRateMode === 'mom' ? '+' : ''}${ctx.parsed.y.toFixed(2)}%`
              }
            },
            annotation: {
              annotations: {
                警戒線: {
                  type: 'line',
                  yMin: 2.0,
                  yMax: 2.0,
                  borderColor: '#E11D48',
                  borderWidth: 2,
                  borderDash: [6, 5],
                  label: {
                    display: true,
                    content: '2.0% 通膨警戒線',
                    position: 'start',
                    backgroundColor: 'rgba(225, 29, 72, 0.9)',
                    color: '#FFFFFF',
                    font: { size: 11, weight: 'bold' },
                    padding: 4
                  }
                }
              }
            }
          },
          scales: {
            y: {
              min: 1.6,
              max: 2.75,
              ticks: { callback: (v) => v.toFixed(1) + '%' },
              grid: { color: '#F1F5F9' }
            },
            x: { grid: { display: false } }
          }
        }
      });

      // 圖表 B：個人體感通膨 vs 官方 CPI 對比圖
      const ctxBasket = document.getElementById('chartBasketCompare').getContext('2d');
      basketChartInstance = new Chart(ctxBasket, {
        type: 'bar',
        data: {
          labels: ['個人體感通膨', '11月總 CPI', '11月核心 CPI'],
          datasets: [{
            label: '通膨率 (%)',
            data: [2.92, 2.53, 2.31],
            backgroundColor: ['#D97706', '#0F172A', '#0D9488'],
            borderRadius: 8,
            barThickness: 32
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#0F172A',
              callbacks: { label: (ctx) => `${ctx.parsed.y.toFixed(2)}%` }
            }
          },
          scales: {
            y: {
              beginAtZero: true,
              max: 4.0,
              ticks: { callback: (v) => v.toFixed(1) + '%' },
              grid: { color: '#E2E8F0' }
            },
            x: { grid: { display: false }, ticks: { font: { size: 11, weight: 'bold' } } }
          }
        }
      });

      initBasketSliders();

      // 圖表 C：市場預期 vs 實際公布落差圖
      const ctxGap = document.getElementById('chartExpectationGap').getContext('2d');
      const initGap = gapDataByMonth[selectedGapMonth];
      gapChartInstance = new Chart(ctxGap, {
        type: 'bar',
        data: {
          labels: ['市場預期 (%)', '實際公布 (%)', '預期落差 (pp)'],
          datasets: [{
            label: '數值 (%)',
            data: [initGap.consensus, initGap.actual, +(initGap.actual - initGap.consensus).toFixed(2)],
            backgroundColor: ['#64748B', '#0F172A', '#D97706'],
            borderRadius: 8,
            barThickness: 44
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#0F172A',
              callbacks: {
                label: (ctx) => `${ctx.label}: ${ctx.parsed.y.toFixed(2)}%`
              }
            }
          },
          scales: {
            y: {
              beginAtZero: true,
              max: 3.0,
              ticks: { callback: (v) => v.toFixed(1) + '%' },
              grid: { color: '#F1F5F9' }
            },
            x: { grid: { display: false }, ticks: { font: { size: 11, weight: 'bold' } } }
          }
        }
      });

      // 圖表 D：12 月預測曲線與區間圖
      const ctxForecast = document.getElementById('chartForecastScenario').getContext('2d');
      forecastScenarioChart = new Chart(ctxForecast, {
        type: 'line',
        data: {
          labels: ['2026/07', '2026/08', '2026/09', '2026/10', '2026/11', '2026/12 (預測)'],
          datasets: [
            {
              label: '12月點預測走勢 (%)',
              data: [2.24, 2.29, 2.31, 2.35, 2.53, 2.58],
              borderColor: '#0D9488',
              backgroundColor: 'rgba(13, 148, 136, 0.14)',
              borderWidth: 3.5,
              pointRadius: [4, 4, 4, 4, 5, 7],
              pointBackgroundColor: ['#0F172A', '#0F172A', '#0F172A', '#0F172A', '#D97706', '#0D9488'],
              fill: true,
              tension: 0.25
            },
            {
              label: '預測上緣區間 (%)',
              data: [null, null, null, null, 2.53, 2.65],
              borderColor: 'rgba(217, 119, 6, 0.65)',
              borderDash: [4, 4],
              borderWidth: 2,
              pointRadius: 3,
              fill: false
            },
            {
              label: '預測下緣區間 (%)',
              data: [null, null, null, null, 2.53, 2.52],
              borderColor: 'rgba(13, 148, 136, 0.65)',
              borderDash: [4, 4],
              borderWidth: 2,
              pointRadius: 3,
              fill: '-2'
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { position: 'top', labels: { usePointStyle: true, boxWidth: 8, font: { size: 11, weight: 'bold' } } },
            tooltip: {
              backgroundColor: '#0F172A',
              callbacks: { label: (ctx) => `${ctx.dataset.label}: ${ctx.parsed.y.toFixed(2)}%` }
            }
          },
          scales: {
            y: {
              min: 2.1,
              max: 2.8,
              ticks: { callback: (v) => v.toFixed(2) + '%' },
              grid: { color: '#F1F5F9' }
            },
            x: { grid: { display: false }, ticks: { font: { size: 11, weight: 'bold' } } }
          }
        }
      });

      recalculateForecast();
    });
  </script>
</body>
</html>
