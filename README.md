<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>台灣消費者物價指數 (CPI) 深度解析與下期預測｜期末成果發表</title>
  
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
              950: '#090E1A',
              900: '#0F172A',
              800: '#1E293B',
              700: '#334155',
            },
            coral: {
              500: '#F97316',
              600: '#EA580C',
              50: '#FFF7ED',
              100: '#FFEDD5',
            },
            emerald: {
              500: '#10B981',
              600: '#059669',
              50: '#ECFDF5',
              100: '#D1FAE5',
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      font-family: 'Inter', 'Noto Sans TC', sans-serif;
      background-color: #F8FAFC;
      color: #0F172A;
      scroll-behavior: smooth;
    }

    /* 自訂捲軸 */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #F1F5F9;
    }
    ::-webkit-scrollbar-thumb {
      background: #94A3B8;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #64748B;
    }

    /* 簡報模式樣式 */
    body.slide-mode {
      overflow: hidden;
      height: 100vh;
    }
    body.slide-mode .slide-section {
      display: none;
      height: calc(100vh - 68px);
      overflow-y: auto;
      padding-top: 1.5rem;
      padding-bottom: 5rem;
      animation: fadeSlideIn 0.35s cubic-bezier(0.16, 1, 0.3, 1);
    }
    body.slide-mode .slide-section.active-slide {
      display: block;
    }

    @keyframes fadeSlideIn {
      from {
        opacity: 0;
        transform: translateY(12px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* 卡片懸浮與質感陰影 */
    .report-card {
      background: #FFFFFF;
      border: 1px solid #E2E8F0;
      box-shadow: 0 4px 20px -2px rgba(15, 23, 42, 0.05);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    .report-card:hover {
      box-shadow: 0 10px 28px -4px rgba(15, 23, 42, 0.09);
    }

    /* 範圍滑桿美化 */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      height: 6px;
      border-radius: 999px;
      background: #CBD5E1;
      outline: none;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 18px;
      height: 18px;
      border-radius: 50%;
      background: #F97316;
      cursor: pointer;
      border: 2px solid #FFFFFF;
      box-shadow: 0 2px 6px rgba(249, 115, 22, 0.45);
    }

    /* 列印與匯出 PDF 友善樣式 */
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
      .report-card {
        box-shadow: none !important;
        border: 1px solid #CBD5E1 !important;
      }
    }
  </style>
</head>
<body class="antialiased selection:bg-coral-500 selection:text-white">

  <!-- 頂部固定導覽列與閱讀進度條 -->
  <header id="top-navbar" class="sticky top-0 z-50 bg-navy-900/95 backdrop-blur-md text-white border-b border-slate-800 shadow-lg">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-2">
      <!-- 品牌與主題識別 -->
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-coral-500 to-amber-500 flex items-center justify-center font-black text-white shadow-md shrink-0">
          CPI
        </div>
        <div class="truncate">
          <div class="text-xs font-semibold tracking-wider text-coral-500 uppercase">Taiwan Macro Briefing</div>
          <div class="text-sm sm:text-base font-bold truncate">台灣消費者物價指數深度解析與預測</div>
        </div>
      </div>

      <!-- 快速章節錨點 / 投影片跳轉 -->
      <nav class="hidden xl:flex items-center gap-1 text-xs font-medium">
        <button onclick="navigateTo(0)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition" data-slide="0">總覽</button>
        <button onclick="navigateTo(1)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition" data-slide="1">1. 即時數據</button>
        <button onclick="navigateTo(2)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition" data-slide="2">2. AI vs 個人觀點</button>
        <button onclick="navigateTo(3)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition" data-slide="3">3. 市場預期落差</button>
        <button onclick="navigateTo(4)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition" data-slide="4">4. 預測模型邏輯</button>
        <button onclick="navigateTo(5)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition" data-slide="5">5. 12月預測與模擬</button>
      </nav>

      <!-- 模式切換與匯出工具 -->
      <div class="flex items-center gap-2 shrink-0">
        <button id="toggle-mode-btn" onclick="togglePresentationMode()" class="flex items-center gap-2 px-3 py-1.5 rounded-lg bg-coral-500 hover:bg-coral-600 text-white text-xs sm:text-sm font-bold shadow-md transition cursor-pointer">
          <i id="mode-icon" class="fa-solid fa-display"></i>
          <span id="mode-label">切換簡報模式</span>
        </button>
        <button onclick="window.print()" title="列印或另存為 PDF" class="p-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 transition cursor-pointer">
          <i class="fa-solid fa-print"></i>
        </button>
      </div>
    </div>
    <!-- 閱讀 / 簡報進度條 -->
    <div class="w-full h-1 bg-slate-800">
      <div id="progress-bar" class="h-full bg-gradient-to-r from-coral-500 via-amber-400 to-emerald-500 transition-all duration-300" style="width: 16.6%;"></div>
    </div>
  </header>

  <!-- 簡報模式底部懸浮控制器（僅簡報模式顯示） -->
  <div id="slide-controls" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 z-50 bg-navy-900/95 backdrop-blur-md text-white px-4 py-2.5 rounded-2xl shadow-2xl border border-slate-700 flex items-center gap-4">
    <button onclick="prevSlide()" class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-sm font-semibold flex items-center gap-1.5 transition cursor-pointer">
      <i class="fa-solid fa-chevron-left text-xs"></i> 上一頁
    </button>
    <div class="text-xs sm:text-sm font-bold tracking-wider text-slate-300">
      第 <span id="current-slide-num" class="text-coral-500 text-base">1</span> / 6 頁
      <span class="hidden sm:inline text-slate-500 ml-2 text-xs">(支援鍵盤 ← → 翻頁)</span>
    </div>
    <button onclick="nextSlide()" class="px-3 py-1.5 rounded-xl bg-coral-500 hover:bg-coral-600 text-sm font-semibold flex items-center gap-1.5 transition cursor-pointer">
      下一頁 <i class="fa-solid fa-chevron-right text-xs"></i>
    </button>
  </div>

  <!-- 提示訊息框（取代 alert） -->
  <div id="mode-toast" class="fixed top-20 right-4 z-50 hidden bg-navy-900 text-white text-xs sm:text-sm px-4 py-3 rounded-xl shadow-xl border border-slate-700 flex items-center gap-2.5">
    <i class="fa-solid fa-circle-info text-coral-500"></i>
    <span id="toast-text">已切換至簡報投影片模式</span>
  </div>

  <!-- 主要內容容器 -->
  <main id="report-container">

    <!-- ========================================== -->
    <!-- SLIDE 0: 頁首 HERO 區與核心 KPI 儀表板       -->
    <!-- ========================================== -->
    <section id="section-0" class="slide-section active-slide bg-gradient-to-b from-navy-900 via-navy-900 to-slate-900 text-white py-12 sm:py-16 border-b border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <!-- 頂部標籤列 -->
        <div class="flex flex-wrap items-center gap-2.5 mb-6">
          <span class="px-3 py-1 rounded-full bg-coral-500/20 border border-coral-500/40 text-coral-400 text-xs font-bold tracking-wide">
            <i class="fa-solid fa-chart-line mr-1"></i> 經濟指標期末專題報告
          </span>
          <span class="px-3 py-1 rounded-full bg-slate-800 border border-slate-700 text-slate-300 text-xs font-medium">
            資料基準日：2026年12月8日（主計總處最新發布）
          </span>
          <span class="px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-400 text-xs font-medium">
            涵蓋完整五大簡報架構規範
          </span>
        </div>

        <!-- 主副標題 -->
        <div class="max-w-4xl mb-10">
          <h1 class="text-3xl sm:text-5xl font-black tracking-tight leading-tight mb-4">
            台灣消費者物價指數 <span class="text-transparent bg-clip-text bg-gradient-to-r from-coral-500 to-amber-400">(CPI)</span><br class="hidden sm:inline" />深度解析與下期預測
          </h1>
          <p class="text-base sm:text-xl text-slate-300 font-normal leading-relaxed">
            2026年11月最新通膨數據解讀、市場預期落差拆解，以及12月物價趨勢量化推演
          </p>
        </div>

        <!-- 四個核心 KPI 數據卡 -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5 mb-10">
          <!-- KPI 1 -->
          <div class="bg-slate-800/80 backdrop-blur border border-slate-700/80 rounded-2xl p-5 relative overflow-hidden">
            <div class="absolute top-0 right-0 w-20 h-20 bg-coral-500/10 rounded-bl-full"></div>
            <div class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">11月 CPI 年增率（實際值）</div>
            <div class="flex items-baseline gap-2.5 my-1">
              <span class="text-3xl sm:text-4xl font-black text-white">2.53%</span>
              <span class="text-xs font-bold px-2 py-0.5 rounded-md bg-coral-500/20 text-coral-400">
                <i class="fa-solid fa-arrow-trend-up mr-0.5"></i> 較10月 +0.18%
              </span>
            </div>
            <p class="text-xs text-slate-400 mt-2">高於市場預期（2.30%~2.35%），創近期波段新高</p>
          </div>

          <!-- KPI 2 -->
          <div class="bg-slate-800/80 backdrop-blur border border-slate-700/80 rounded-2xl p-5 relative overflow-hidden">
            <div class="absolute top-0 right-0 w-20 h-20 bg-amber-500/10 rounded-bl-full"></div>
            <div class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">11月 核心 CPI 年增率</div>
            <div class="flex items-baseline gap-2.5 my-1">
              <span class="text-3xl sm:text-4xl font-black text-white">2.31%</span>
              <span class="text-xs font-bold px-2 py-0.5 rounded-md bg-amber-500/20 text-amber-300">
                剔除蔬果能源
              </span>
            </div>
            <p class="text-xs text-slate-400 mt-2">反映外食與房租等服務類價格具高度黏著性</p>
          </div>

          <!-- KPI 3 -->
          <div class="bg-slate-800/80 backdrop-blur border border-slate-700/80 rounded-2xl p-5 relative overflow-hidden">
            <div class="absolute top-0 right-0 w-20 h-20 bg-rose-500/10 rounded-bl-full"></div>
            <div class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-1">連續突破 2% 通膨警戒線</div>
            <div class="flex items-baseline gap-2.5 my-1">
              <span class="text-3xl sm:text-4xl font-black text-coral-500">7 個月</span>
              <span class="text-xs font-bold px-2 py-0.5 rounded-md bg-rose-500/20 text-rose-300">
                2026年5月~11月
              </span>
            </div>
            <p class="text-xs text-slate-400 mt-2">前11月平均年增 2.04%，央行12/17升息壓力升溫</p>
          </div>

          <!-- KPI 4 -->
          <div class="bg-gradient-to-br from-emerald-900/60 to-slate-800/90 backdrop-blur border border-emerald-500/40 rounded-2xl p-5 relative overflow-hidden">
            <div class="absolute top-0 right-0 w-20 h-20 bg-emerald-500/15 rounded-bl-full"></div>
            <div class="text-xs font-semibold text-emerald-300 uppercase tracking-wider mb-1">12月 CPI 基準預測值</div>
            <div class="flex items-baseline gap-2.5 my-1">
              <span class="text-3xl sm:text-4xl font-black text-emerald-400">2.58%</span>
              <span class="text-xs font-bold px-2 py-0.5 rounded-md bg-emerald-500/20 text-emerald-300">
                區間 2.55%~2.62%
              </span>
            </div>
            <p class="text-xs text-slate-300 mt-2">年底節慶旺季＋外食調價遞延，預計微幅墊高</p>
          </div>
        </div>

        <!-- 簡報邏輯導覽路徑圖（排版連結性） -->
        <div class="bg-slate-800/50 border border-slate-700/70 rounded-2xl p-5">
          <div class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-3 flex items-center gap-2">
            <i class="fa-solid fa-diagram-project text-coral-500"></i> 簡報五大核心邏輯鏈（點擊可快速跳轉）
          </div>
          <div class="grid grid-cols-1 md:grid-cols-5 gap-3">
            <button onclick="navigateTo(1)" class="text-left p-3 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-coral-500 transition group cursor-pointer">
              <div class="text-xs font-bold text-coral-500 mb-0.5">STEP 01｜現況盤點</div>
              <div class="text-sm font-bold text-white group-hover:text-coral-400">當期即時數據與結構</div>
            </button>
            <button onclick="navigateTo(2)" class="text-left p-3 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-coral-500 transition group cursor-pointer">
              <div class="text-xs font-bold text-coral-500 mb-0.5">STEP 02｜雙重視角</div>
              <div class="text-sm font-bold text-white group-hover:text-coral-400">(1) AI 與 (2) 個人看法</div>
            </button>
            <button onclick="navigateTo(3)" class="text-left p-3 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-coral-500 transition group cursor-pointer">
              <div class="text-xs font-bold text-coral-500 mb-0.5">STEP 03｜歸因拆解</div>
              <div class="text-sm font-bold text-white group-hover:text-coral-400">(3) 市場預期落差解釋</div>
            </button>
            <button onclick="navigateTo(4)" class="text-left p-3 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-coral-500 transition group cursor-pointer">
              <div class="text-xs font-bold text-emerald-400 mb-0.5">STEP 04｜方法論建立</div>
              <div class="text-sm font-bold text-white group-hover:text-emerald-300">(4) 預測模型推理過程</div>
            </button>
            <button onclick="navigateTo(5)" class="text-left p-3 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-emerald-500 transition group cursor-pointer">
              <div class="text-xs font-bold text-emerald-400 mb-0.5">STEP 05｜數值推演</div>
              <div class="text-sm font-bold text-white group-hover:text-emerald-300">(5) 12月預測與依據</div>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- SLIDE 1: 模組一｜當期即時經濟指標資訊分析      -->
    <!-- ========================================== -->
    <section id="section-1" class="slide-section py-12 sm:py-16 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <!-- 區塊標頭 -->
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
              <span>模組一</span>
              <span class="text-slate-400">|</span>
              <span class="text-coral-400">當期即時經濟指標資訊分析</span>
            </div>
            <h2 class="text-2xl sm:text-3xl font-black text-navy-900">2026年11月台灣 CPI 走勢與漲幅結構</h2>
          </div>
          <div class="text-xs sm:text-sm text-slate-500 font-medium">
            資料來源：行政院主計總處（2026/12/08 公布）
          </div>
        </div>

        <!-- 核心結論摘要卡片 (Key Takeaway) -->
        <div class="bg-navy-900 text-white rounded-2xl p-5 sm:p-6 mb-8 border-l-4 border-coral-500 shadow-md flex flex-col sm:flex-row items-start sm:items-center gap-4">
          <div class="w-11 h-11 rounded-xl bg-coral-500/20 text-coral-400 flex items-center justify-center text-xl shrink-0">
            <i class="fa-solid fa-bolt"></i>
          </div>
          <div>
            <div class="text-xs font-bold text-coral-400 uppercase tracking-wider mb-1">Key Takeaway｜核心重點結論</div>
            <p class="text-sm sm:text-base text-slate-100 leading-relaxed">
              11月 CPI 年增率由 10 月的 <strong class="text-amber-300">2.35% 擴大至 2.53%</strong>，連續第 7 個月高於 2% 通膨警戒線。本波上漲並非單一蔬果波動，而是由<strong class="text-coral-400">「交通機票（+4.68%）、教養娛樂（+3.22%）與外食費（+3.16%）」</strong>三大剛性服務與商品全面推升。
            </p>
          </div>
        </div>

        <!-- 雙圖表視覺化網格 -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- 圖表 1：趨勢折線圖 (7欄) -->
          <div class="lg:col-span-7 report-card rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                <div>
                  <h3 class="text-base sm:text-lg font-bold text-navy-900">圖表 1｜2026年5月–11月 CPI 與核心 CPI 走勢</h3>
                  <p class="text-xs text-slate-500">紅線為央行 2% 通膨警戒線，可見連續 7 個月超標且 11 月再度走揚</p>
                </div>
                <span class="px-2.5 py-1 rounded-lg bg-coral-50 text-coral-600 text-xs font-bold border border-coral-200">
                  11月達 2.53%
                </span>
              </div>
              <div class="relative w-full h-72 sm:h-80">
                <canvas id="chartTrend"></canvas>
              </div>
            </div>
            <div class="mt-4 pt-3 border-t border-slate-100 grid grid-cols-3 gap-2 text-center text-xs">
              <div class="p-2 rounded-lg bg-slate-50">
                <span class="text-slate-500 block">10月 CPI</span>
                <strong class="text-navy-900 text-sm">2.35%</strong>
              </div>
              <div class="p-2 rounded-lg bg-coral-50">
                <span class="text-coral-600 block font-semibold">11月 CPI</span>
                <strong class="text-coral-600 text-sm">2.53% (+0.18%)</strong>
              </div>
              <div class="p-2 rounded-lg bg-slate-50">
                <span class="text-slate-500 block">前11月平均</span>
                <strong class="text-navy-900 text-sm">2.04%</strong>
              </div>
            </div>
          </div>

          <!-- 圖表 2：橫向長條圖 (5欄) -->
          <div class="lg:col-span-5 report-card rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                <div>
                  <h3 class="text-base sm:text-lg font-bold text-navy-900">圖表 2｜11月關鍵分類與上游物價漲幅</h3>
                  <p class="text-xs text-slate-500">七大類重點項目與上游 PPI / 進口物價壓力對比（年增率 %）</p>
                </div>
              </div>
              <div class="relative w-full h-72 sm:h-80">
                <canvas id="chartCategories"></canvas>
              </div>
            </div>
            <div class="mt-4 pt-3 border-t border-slate-100 text-xs text-slate-600 flex items-center justify-between">
              <span><i class="fa-solid fa-triangle-exclamation text-coral-500 mr-1"></i> 上游進口物價年增 <strong class="text-navy-900">+31.42%</strong></span>
              <span class="text-slate-400">PPI 年增 +20.14%</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- SLIDE 2: 項目 (1) AI 的看法 vs (2) 自己的看法 -->
    <!-- ========================================== -->
    <section id="section-2" class="slide-section py-12 sm:py-16 bg-slate-100/70 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <!-- 區塊標頭 -->
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
            <span>模組一（續）</span>
            <span class="text-slate-400">|</span>
            <span class="text-coral-400">簡報規範項目 (1) 與 (2)</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-black text-navy-900">雙重視角解讀：總經數據分析 vs 庶民生活體感</h2>
        </div>

        <!-- 核心結論摘要卡片 -->
        <div class="bg-white rounded-2xl p-5 sm:p-6 mb-8 border border-slate-200 border-l-4 border-l-navy-900 shadow-sm">
          <div class="text-xs font-bold text-navy-800 uppercase tracking-wider mb-1">Key Takeaway｜核心對比結論</div>
          <p class="text-sm sm:text-base text-slate-700 leading-relaxed">
            官方定調全年通膨約 2.07% 屬「溫和可控」，但 <strong>AI 總經模型</strong>警告上游成本（PPI +20.14%）與匯率貶值正醞釀「輸入性通膨與升息壓力」；<strong>個人生活觀察</strong>則點出「帳面 2.53% 遠低於日常體感」，外食、房租與科技消費品漲價正實質侵蝕可支配所得。
          </p>
        </div>

        <!-- 左右雙欄對比卡片 -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 sm:gap-8">
          
          <!-- 項目 (1) AI 的看法 -->
          <div class="report-card rounded-2xl overflow-hidden flex flex-col">
            <div class="bg-navy-900 text-white px-6 py-4 flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-sky-500/20 text-sky-400 flex items-center justify-center text-lg">
                  <i class="fa-solid fa-robot"></i>
                </div>
                <div>
                  <span class="text-xs font-bold text-sky-400 uppercase tracking-wider">簡報規範 (1)</span>
                  <h3 class="text-lg font-black">AI 的看法：總體經濟與貨幣政策視角</h3>
                </div>
              </div>
              <span class="px-2.5 py-1 rounded-md bg-slate-800 text-xs font-semibold text-slate-300">結構面解析</span>
            </div>

            <div class="p-6 space-y-4 flex-1">
              <div class="p-4 rounded-xl bg-sky-50/70 border border-sky-100">
                <div class="text-xs font-bold text-sky-800 mb-1">AI 核心診斷</div>
                <p class="text-sm text-slate-700 font-medium">
                  表面為「溫和通膨（全年預估 2.07%）」，實則面臨<strong>「服務類價格僵固」</strong>與<strong>「上游輸入性成本傳導」</strong>的雙重夾擊。
                </p>
              </div>

              <ul class="space-y-3.5 text-sm text-slate-700">
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-navy-900 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">1</span>
                  <div>
                    <strong class="text-navy-900">服務類通膨具高度黏著性：</strong>
                    外食費年增 <span class="font-bold text-coral-600">3.16%</span>（連續 6 個月突破 3%），加上房租緩步走高，一旦服務價格調漲便極難回跌，使核心 CPI 居高不下（2.31%）。
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-navy-900 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">2</span>
                  <div>
                    <strong class="text-navy-900">上游成本與匯率雙重傳導風險：</strong>
                    11月生產者物價（PPI）年增 <span class="font-bold text-coral-600">20.14%</span>、進口物價年增 <span class="font-bold text-coral-600">31.42%</span>，搭配新台幣貶至 <span class="font-bold text-navy-900">32.9 元</span>區間，廠商成本壓力正逐步轉嫁至終端零售。
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-navy-900 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">3</span>
                  <div>
                    <strong class="text-navy-900">牽動台灣央行貨幣政策轉向：</strong>
                    CPI 連 7 月破 2% 且 11 月明顯反彈，成為市場預期央行在 <span class="font-bold text-navy-900">12月17日理監事會議</span>可能終結「連10凍」、啟動<strong>升息半碼（0.125%）</strong>的關鍵依據。
                  </div>
                </li>
              </ul>
            </div>
          </div>

          <!-- 項目 (2) 自己的看法 -->
          <div class="report-card rounded-2xl overflow-hidden flex flex-col">
            <div class="bg-gradient-to-r from-coral-600 to-coral-500 text-white px-6 py-4 flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-white/20 text-white flex items-center justify-center text-lg">
                  <i class="fa-solid fa-user-tie"></i>
                </div>
                <div>
                  <span class="text-xs font-bold text-orange-100 uppercase tracking-wider">簡報規範 (2)</span>
                  <h3 class="text-lg font-black">自己的看法：體感通膨 vs 帳面數字</h3>
                </div>
              </div>
              <span class="px-2.5 py-1 rounded-md bg-white/20 text-xs font-semibold text-white">生活化觀察</span>
            </div>

            <div class="p-6 space-y-4 flex-1">
              <div class="p-4 rounded-xl bg-coral-50 border border-coral-100">
                <div class="text-xs font-bold text-coral-800 mb-1">個人核心觀察</div>
                <p class="text-sm text-slate-700 font-medium">
                  <strong>「2.53% 只是平均數的溫柔假象！」</strong>對學生與一般上班族而言，每天睜開眼就要花的剛性支出，漲幅遠超過官方總指數。
                </p>
              </div>

              <ul class="space-y-3.5 text-sm text-slate-700">
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-coral-500 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">1</span>
                  <div>
                    <strong class="text-navy-900">三餐外食與房租「天天有感」：</strong>
                    便當、手搖飲與餐飲連鎖店年底陸續調價，外食費漲幅（<span class="font-bold text-coral-600">+3.16%</span>）加上租屋族的房租與電費負擔，直接吃掉薪資漲幅，形成「高頻率消費痛點」。
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-coral-500 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">2</span>
                  <div>
                    <strong class="text-navy-900">年末出國旅遊與娛樂成本大增：</strong>
                    年底規劃跨年或寒假出國時，發現<strong>國際機票創近 5 年最大漲幅</strong>（交通類 +4.68%），住宿與娛樂費用同步走高，休閒預算被迫縮水。
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="w-6 h-6 rounded-full bg-coral-500 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">3</span>
                  <div>
                    <strong class="text-navy-900">AI 熱潮意外讓 3C 產品變貴：</strong>
                    過去電子產品常是壓低 CPI 的功臣，但今年 AI 伺服器排擠產能，帶動<strong>記憶體與電腦設備價格上漲</strong>（教養娛樂類 +3.22%），連學生買筆電或升級硬體都更有壓力。
                  </div>
                </li>
              </ul>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- SLIDE 3: 項目 (3) 當期公布資料與市場預期落差   -->
    <!-- ========================================== -->
    <section id="section-3" class="slide-section py-12 sm:py-16 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <!-- 區塊標頭 -->
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
            <span>模組一（完）</span>
            <span class="text-slate-400">|</span>
            <span class="text-coral-400">簡報規範項目 (3)</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-black text-navy-900">市場預期落差分析：為何 11 月通膨高於預期？</h2>
        </div>

        <!-- 核心結論摘要卡片 -->
        <div class="bg-amber-50 border border-amber-200 rounded-2xl p-5 sm:p-6 mb-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
          <div class="flex items-start gap-4">
            <div class="w-11 h-11 rounded-xl bg-amber-500 text-white flex items-center justify-center text-xl shrink-0">
              <i class="fa-solid fa-scale-unbalanced"></i>
            </div>
            <div>
              <div class="text-xs font-bold text-amber-800 uppercase tracking-wider mb-1">Key Takeaway｜預期落差定量結論</div>
              <p class="text-sm sm:text-base text-slate-800 leading-relaxed">
                市場原先普遍預期 11 月 CPI 將維持在 10 月（2.35%）水準，落在 <strong class="text-navy-900">2.30% ～ 2.35%</strong>；實際公布值高達 <strong class="text-coral-600 text-lg">2.53%</strong>，產生 <strong class="bg-coral-500 text-white px-2 py-0.5 rounded">+0.18 至 +0.23 個百分點</strong>的顯著上行意外（Upside Surprise）。
              </p>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- 左側：圖表 3 預期落差對比圖 (5欄) -->
          <div class="lg:col-span-5 report-card rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <h3 class="text-base sm:text-lg font-bold text-navy-900 mb-1">圖表 3｜市場預期 vs 實際公布落差</h3>
              <p class="text-xs text-slate-500 mb-4">市場低估了服務類與匯率貶值的推升力道（單位：%）</p>
              <div class="relative w-full h-64 sm:h-72">
                <canvas id="chartSurprise"></canvas>
              </div>
            </div>
            <div class="mt-4 p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-600">
              <strong class="text-navy-900">為何市場會誤判？</strong> 市場原本看到 11 月國際油價回跌、天候穩定蔬果平穩，便推估通膨持平；卻忽略了「非能源類」的機票、外食與科技零組件全面補漲。
            </div>
          </div>

          <!-- 右側：落差三大主因拆解卡片 (7欄) -->
          <div class="lg:col-span-7 flex flex-col justify-between gap-4">
            <!-- 原因 1 -->
            <div class="report-card rounded-2xl p-5 border-l-4 border-l-coral-500">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-black uppercase tracking-wider text-coral-600 bg-coral-50 px-2.5 py-1 rounded-md">主因一｜交通服務大漲</span>
                <span class="text-sm font-black text-coral-600">交通及通訊類 +4.68%</span>
              </div>
              <h4 class="text-base font-bold text-navy-900 mb-1">國際機票漲幅創近 5 年新高</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                雖然 11 月國際油價有所回落、油料費壓力減輕，但跨境旅遊需求強勁，航空公司票價調漲使<strong>機票價格創下 5 年最大年增幅</strong>，直接抵銷油價下跌紅利，推高整體交通類指數。
              </p>
            </div>

            <!-- 原因 2 -->
            <div class="report-card rounded-2xl p-5 border-l-4 border-l-amber-500">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-black uppercase tracking-wider text-amber-700 bg-amber-50 px-2.5 py-1 rounded-md">主因二｜年底調價潮啟動</span>
                <span class="text-sm font-black text-amber-600">外食費 +3.16%</span>
              </div>
              <h4 class="text-base font-bold text-navy-900 mb-1">餐飲業者反映食材與人事成本，外食漲幅擴大</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                過去數月累積的食材、電價與基本工資成本，促使餐飲業者趕在年底消費旺季前調整菜單價格，外食費年增率進一步擴大至 <strong>3.16%</strong>（連6月破3%），貢獻了顯著的 CPI 增量。
              </p>
            </div>

            <!-- 原因 3 -->
            <div class="report-card rounded-2xl p-5 border-l-4 border-l-navy-800">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-black uppercase tracking-wider text-navy-800 bg-slate-100 px-2.5 py-1 rounded-md">主因三｜匯率貶值與科技通膨</span>
                <span class="text-sm font-black text-navy-800">台幣貶破 32.9 元</span>
              </div>
              <h4 class="text-base font-bold text-navy-900 mb-1">台幣 11 月貶值逾 2% ＋ AI 帶動記憶體與電腦設備漲價</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                新台幣匯率 11 月單月貶值逾 2%（貶破 32.9 元大關），推升進口商品報價；同時全球 AI 算力需求排擠產能，導致<strong>記憶體與個人電腦設備價格罕見走揚</strong>，推升教養娛樂類年增 3.22%。
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- SLIDE 4: 項目 (4) 預測方式與邏輯推理過程       -->
    <!-- ========================================== -->
    <section id="section-4" class="slide-section py-12 sm:py-16 bg-slate-100/70 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <!-- 區塊標頭 -->
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-700 text-white text-xs font-bold mb-2">
            <span>模組二</span>
            <span class="text-emerald-200">|</span>
            <span class="text-emerald-100">簡報規範項目 (4)｜預測下期經濟指標數值</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-black text-navy-900">預測方法論：時間序列慣性＋基本面領先指標修正法</h2>
        </div>

        <!-- 核心結論摘要卡片 -->
        <div class="bg-navy-900 text-white rounded-2xl p-5 sm:p-6 mb-8 border-l-4 border-emerald-500 shadow-md">
          <div class="text-xs font-bold text-emerald-400 uppercase tracking-wider mb-1">Key Takeaway｜為何採用此混合模型？</div>
          <p class="text-sm sm:text-base text-slate-100 leading-relaxed">
            單純看歷史平均（時間序列）會低估突發的成本轉嫁；單看原物料又容易過度反應。因此本報告採用<strong>「ARIMA 趨勢延伸 ＋ 結構因子加權修正法」</strong>，先抓出物價黏著的「基本盤」，再用上游 PPI、匯率與季節性旺季進行「微調校準」。
          </p>
        </div>

        <!-- 三步驟視覺化推理流程圖 -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 relative">
          
          <!-- Step 1 -->
          <div class="report-card rounded-2xl p-6 relative flex flex-col justify-between border-t-4 border-t-navy-900">
            <div>
              <div class="flex items-center justify-between mb-4">
                <span class="px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-black">STEP 01</span>
                <span class="text-xs font-bold text-slate-400">權重佔比：50%</span>
              </div>
              <div class="w-12 h-12 rounded-2xl bg-slate-100 text-navy-900 flex items-center justify-center text-xl mb-4">
                <i class="fa-solid fa-wave-square"></i>
              </div>
              <h3 class="text-lg font-black text-navy-900 mb-2">捕捉價格黏著慣性（時間序列基準線）</h3>
              <p class="text-sm text-slate-600 leading-relaxed mb-4">
                物價具有高度「向下僵固性」（漲上去就很難跌回來）。我們以近 3 個月 CPI 動能（9月~11月）與 11 月核心 CPI（2.31%）作為慣性錨點，建立 12 月的基礎水位。
              </p>
            </div>
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs">
              <span class="font-bold text-navy-900 block mb-0.5">邏輯推理輸出：</span>
              <span class="text-slate-600">外食與房租慣性強，使 12 月 CPI 基準底線穩固在 <strong class="text-navy-900">2.48% ~ 2.52%</strong>。</span>
            </div>
          </div>

          <!-- Step 2 -->
          <div class="report-card rounded-2xl p-6 relative flex flex-col justify-between border-t-4 border-t-coral-500">
            <div>
              <div class="flex items-center justify-between mb-4">
                <span class="px-3 py-1 rounded-full bg-coral-500 text-white text-xs font-black">STEP 02</span>
                <span class="text-xs font-bold text-coral-500">權重佔比：30%</span>
              </div>
              <div class="w-12 h-12 rounded-2xl bg-coral-50 text-coral-600 flex items-center justify-center text-xl mb-4">
                <i class="fa-solid fa-industry"></i>
              </div>
              <h3 class="text-lg font-black text-navy-900 mb-2">納入領先指標傳導（上游成本與匯率）</h3>
              <p class="text-sm text-slate-600 leading-relaxed mb-4">
                生產者物價（PPI）與進口物價通常領先 CPI 約 1 至 2 個月反映。我們將 11 月 PPI（+20.14%）、進口物價（+31.42%）與台幣匯率（32.9~33元）納入傳導係數計算。
              </p>
            </div>
            <div class="p-3 rounded-xl bg-coral-50/70 border border-coral-100 text-xs">
              <span class="font-bold text-coral-800 block mb-0.5">邏輯推理輸出：</span>
              <span class="text-slate-700">上游成本與匯率貶值遞延反映，對 12 月 CPI 產生約 <strong class="text-coral-600">+0.06% ~ +0.08%</strong> 推升力道。</span>
            </div>
          </div>

          <!-- Step 3 -->
          <div class="report-card rounded-2xl p-6 relative flex flex-col justify-between border-t-4 border-t-emerald-500">
            <div>
              <div class="flex items-center justify-between mb-4">
                <span class="px-3 py-1 rounded-full bg-emerald-600 text-white text-xs font-black">STEP 03</span>
                <span class="text-xs font-bold text-emerald-600">權重佔比：20%</span>
              </div>
              <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center text-xl mb-4">
                <i class="fa-solid fa-calendar-check"></i>
              </div>
              <h3 class="text-lg font-black text-navy-900 mb-2">疊加季節性與政策因子（年底旺季與油價）</h3>
              <p class="text-sm text-slate-600 leading-relaxed mb-4">
                針對 12 月特有的季節變數進行正負向加減碼：正向為「耶誕跨年聚餐、旅遊旺季與商家年底調價潮」；負向緩衝為「11月國際油價回落帶來的油料費降幅」。
              </p>
            </div>
            <div class="p-3 rounded-xl bg-emerald-50/70 border border-emerald-100 text-xs">
              <span class="font-bold text-emerald-800 block mb-0.5">邏輯推理輸出：</span>
              <span class="text-slate-700">旺季漲價略大於油價回落緩衝，淨加碼約 <strong class="text-emerald-700">+0.02%</strong>，最終收斂於 <strong class="text-emerald-700">2.58%</strong>。</span>
            </div>
          </div>

        </div>

        <!-- 簡化公式視覺條 -->
        <div class="mt-8 bg-white border border-slate-200 rounded-2xl p-4 sm:p-5 flex flex-wrap items-center justify-center gap-3 text-xs sm:text-sm font-bold text-navy-900 shadow-sm">
          <span class="px-3 py-1.5 rounded-lg bg-slate-100">12月 CPI 預測值 (2.58%)</span>
          <span class="text-slate-400">=</span>
          <span class="px-3 py-1.5 rounded-lg bg-navy-900 text-white">時間序列慣性基準 (2.50%)</span>
          <span class="text-coral-500">+</span>
          <span class="px-3 py-1.5 rounded-lg bg-coral-100 text-coral-800">上游成本與匯率遞延 (+0.06%)</span>
          <span class="text-emerald-600">+</span>
          <span class="px-3 py-1.5 rounded-lg bg-emerald-100 text-emerald-800">年底旺季與油價淨效應 (+0.02%)</span>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- SLIDE 5: 項目 (5) 12月預測數值、依據與互動模擬 -->
    <!-- ========================================== -->
    <section id="section-5" class="slide-section py-12 sm:py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <!-- 區塊標頭 -->
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-700 text-white text-xs font-bold mb-2">
              <span>模組二（完）</span>
              <span class="text-emerald-200">|</span>
              <span class="text-emerald-100">簡報規範項目 (5)</span>
            </div>
            <h2 class="text-2xl sm:text-3xl font-black text-navy-900">2026年12月 CPI 數值預測與數據實證依據</h2>
          </div>
          <div class="text-xs sm:text-sm text-slate-500 font-medium">
            預計公布時間：2027年1月上旬（主計總處）
          </div>
        </div>

        <!-- 核心預測結論卡片 -->
        <div class="bg-gradient-to-r from-navy-900 to-slate-800 text-white rounded-2xl p-6 mb-8 border border-slate-700 shadow-lg grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-8">
            <div class="text-xs font-bold text-emerald-400 uppercase tracking-wider mb-1">Key Takeaway｜下期（2026年12月）預測結論</div>
            <h3 class="text-xl sm:text-2xl font-black mb-2">
              預估 12 月台灣 CPI 年增率將微幅墊高至 <span class="text-emerald-400 underline decoration-coral-500 underline-offset-4">2.58%</span>（合理區間 2.55% ～ 2.62%）
            </h3>
            <p class="text-sm text-slate-300 leading-relaxed">
              延續 11 月（2.53%）的走升動能，主計總處亦評估 12 月外食費漲幅恐高於 11 月；但受惠於 11 月國際油價回落抵銷部分漲勢，整體呈現<strong>「緩步墊高、溫和偏熱」</strong>格局，尚不致失控暴衝。
            </p>
          </div>
          <div class="lg:col-span-4 bg-slate-900/80 border border-slate-700 rounded-xl p-4 text-center">
            <div class="text-xs text-slate-400 mb-1">點預測基準值（Point Forecast）</div>
            <div id="hero-forecast-display" class="text-4xl sm:text-5xl font-black text-emerald-400 my-1">2.58%</div>
            <div id="hero-range-display" class="text-xs font-semibold text-slate-300">預測區間：2.55% ~ 2.62%</div>
          </div>
        </div>

        <!-- 圖表 4 + 互動情境模擬器 + 三大數據支撐理由 -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          
          <!-- 左側：圖表 4 預測走勢與區間圖 + 互動敏感度小工具 (6欄) -->
          <div class="lg:col-span-6 space-y-6">
            <!-- 圖表 4 -->
            <div class="report-card rounded-2xl p-5 sm:p-6">
              <div class="flex items-center justify-between mb-3">
                <div>
                  <h3 class="text-base sm:text-lg font-bold text-navy-900">圖表 4｜2026年12月 CPI 預測區間推演</h3>
                  <p class="text-xs text-slate-500">結合歷史實際值（8~11月）與12月樂觀／基準／悲觀情境</p>
                </div>
                <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 text-xs font-bold border border-emerald-200">
                  基準 +2.58%
                </span>
              </div>
              <div class="relative w-full h-64">
                <canvas id="chartForecast"></canvas>
              </div>
            </div>

            <!-- 互動情境敏感度模擬器（上台報告亮點） -->
            <div class="report-card rounded-2xl p-5 sm:p-6 bg-gradient-to-br from-slate-50 to-orange-50/30 border-coral-200">
              <div class="flex items-center justify-between mb-3">
                <div class="flex items-center gap-2">
                  <span class="w-7 h-7 rounded-lg bg-coral-500 text-white flex items-center justify-center text-xs">
                    <i class="fa-solid fa-sliders"></i>
                  </span>
                  <h4 class="text-sm sm:text-base font-black text-navy-900">現場互動：12月 CPI 情境敏感度模擬器</h4>
                </div>
                <button onclick="resetSimulator()" class="text-xs font-bold text-coral-600 hover:underline cursor-pointer">
                  重設基準值
                </button>
              </div>
              <p class="text-xs text-slate-500 mb-4">拖動下方滑桿，即時觀察「外食漲價力道」與「匯率/油價變數」如何影響 12 月 CPI 預測值：</p>

              <div class="space-y-4">
                <!-- 滑桿 1：外食與服務類漲幅 -->
                <div>
                  <div class="flex justify-between text-xs font-bold mb-1">
                    <span class="text-navy-900">變數 A：12月外食費與服務類年增動能</span>
                    <span id="slider-food-label" class="text-coral-600">基準預估 (+3.30%)</span>
                  </div>
                  <input id="slider-food" type="range" min="-0.06" max="0.08" step="0.01" value="0" oninput="updateSimulation()" class="w-full" />
                  <div class="flex justify-between text-[11px] text-slate-400 mt-0.5">
                    <span>漲勢趨緩 (3.0%)</span>
                    <span>基準 (3.3%)</span>
                    <span>年底大漲價 (3.6%)</span>
                  </div>
                </div>

                <!-- 滑桿 2：匯率貶值與國際油價衝擊 -->
                <div>
                  <div class="flex justify-between text-xs font-bold mb-1">
                    <span class="text-navy-900">變數 B：台幣匯率貶值與國際油價波動</span>
                    <span id="slider-fx-label" class="text-emerald-700">溫和抵銷 (油價回落/台幣32.9)</span>
                  </div>
                  <input id="slider-fx" type="range" min="-0.06" max="0.08" step="0.01" value="0" oninput="updateSimulation()" class="w-full" />
                  <div class="flex justify-between text-[11px] text-slate-400 mt-0.5">
                    <span>油價大跌/台幣升值</span>
                    <span>基準情境</span>
                    <span>油價反彈/台幣貶破33.2</span>
                  </div>
                </div>
              </div>

              <div class="mt-4 pt-3 border-t border-slate-200 flex items-center justify-between">
                <span class="text-xs font-bold text-slate-600">模擬 12 月 CPI 預測結果：</span>
                <div class="flex items-center gap-2">
                  <span id="sim-result-badge" class="px-3 py-1 rounded-lg bg-navy-900 text-emerald-400 font-black text-base">2.58%</span>
                  <span id="sim-status-text" class="text-xs font-semibold text-slate-500">（符合基準預期）</span>
                </div>
              </div>
            </div>
          </div>

          <!-- 右側：依循模型給出的三大數據支撐理由 (6欄) -->
          <div class="lg:col-span-6 flex flex-col justify-between gap-4">
            <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
              <div class="flex items-center gap-2.5 mb-2">
                <span class="w-7 h-7 rounded-lg bg-navy-900 text-white text-xs font-black flex items-center justify-center">1</span>
                <h3 class="text-base font-black text-navy-900">外食費與服務類「價格僵固性」延續（對應 Step 1）</h3>
              </div>
              <p class="text-sm text-slate-600 leading-relaxed mb-3">
                根據主計總處官員說法，近期餐飲商家陸續反映營運成本調高售價，外食費已連續 6 個月年增逾 3%（11月達 3.16%），且官方明確評估<strong>「12月外食費漲幅恐高於11月」</strong>。由於外食與房租在 CPI 權重高且具向下僵固性，為 12 月 CPI 提供最穩固的上升支撐。
              </p>
              <div class="flex flex-wrap gap-2 text-xs">
                <span class="px-2.5 py-1 rounded-md bg-coral-50 text-coral-700 font-semibold">外食連6月破3%</span>
                <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 font-semibold">主計總處預警12月續揚</span>
              </div>
            </div>

            <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
              <div class="flex items-center gap-2.5 mb-2">
                <span class="w-7 h-7 rounded-lg bg-coral-500 text-white text-xs font-black flex items-center justify-center">2</span>
                <h3 class="text-base font-black text-navy-900">上游物價飆升與匯率貶值遞延轉嫁（對應 Step 2）</h3>
              </div>
              <p class="text-sm text-slate-600 leading-relaxed mb-3">
                11月生產者物價指數（PPI）年增 <strong>20.14%</strong>、進口物價指數年增高達 <strong>31.42%</strong>，加上新台幣匯率在 11 月貶值逾 2% 後，12 月持續在 <strong>32.9～33.0 元</strong>偏弱整理。進口原物料、科技零組件與食品原料成本將在 12 月進一步向終端零售價格傳導。
              </p>
              <div class="flex flex-wrap gap-2 text-xs">
                <span class="px-2.5 py-1 rounded-md bg-amber-50 text-amber-800 font-semibold">PPI 年增 +20.14%</span>
                <span class="px-2.5 py-1 rounded-md bg-amber-50 text-amber-800 font-semibold">進口物價 +31.42%</span>
              </div>
            </div>

            <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
              <div class="flex items-center gap-2.5 mb-2">
                <span class="w-7 h-7 rounded-lg bg-emerald-600 text-white text-xs font-black flex items-center justify-center">3</span>
                <h3 class="text-base font-black text-navy-900">年末節慶旺季需求 vs 油價回落緩衝（對應 Step 3）</h3>
              </div>
              <p class="text-sm text-slate-600 leading-relaxed mb-3">
                12月適逢耶誕節、公司尾牙聚餐與跨年旅遊旺季，餐飲、旅館住宿與航空票價易漲難跌；不過，<strong>11月國際油價有所回落</strong>，使 12 月國內油料費跌幅擴大，適度抵銷了部分服務類漲幅，因此模型推估 12 月 CPI 將呈現「溫和墊高至 2.58%」，而非失控急升。
              </p>
              <div class="flex flex-wrap gap-2 text-xs">
                <span class="px-2.5 py-1 rounded-md bg-emerald-50 text-emerald-700 font-semibold">油價回落提供緩衝</span>
                <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 font-semibold">耶誕跨年旺季支撐</span>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- 頁尾註記 -->
  <footer class="bg-navy-950 text-slate-400 py-8 text-xs border-t border-slate-800 no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
      <div>
        <strong class="text-white">台灣消費者物價指數 (CPI) 深度解析與下期預測</strong>｜經濟指標期末專題簡報
      </div>
      <div class="text-slate-500">
        數據參考：行政院主計總處（2026年12月8日發布之11月物價變動概況）
      </div>
    </div>
  </footer>

  <!-- JavaScript 互動邏輯與 Chart.js 圖表繪製 -->
  <script>
    // ==========================================
    // 1. 全域狀態管理：簡報模式 vs 完整報告模式
    // ==========================================
    let isSlideMode = false;
    let currentSlide = 0;
    const totalSlides = 6;
    let forecastChartInstance = null;

    function showToast(message) {
      const toast = document.getElementById('mode-toast');
      const toastText = document.getElementById('toast-text');
      toastText.textContent = message;
      toast.classList.remove('hidden');
      clearTimeout(window.toastTimer);
      window.toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2600);
    }

    function togglePresentationMode() {
      isSlideMode = !isSlideMode;
      const body = document.body;
      const modeLabel = document.getElementById('mode-label');
      const modeIcon = document.getElementById('mode-icon');
      const slideControls = document.getElementById('slide-controls');

      if (isSlideMode) {
        body.classList.add('slide-mode');
        modeLabel.textContent = '返回報告模式';
        modeIcon.className = 'fa-solid fa-file-lines';
        slideControls.classList.remove('hidden');
        updateSlideView();
        showToast('已進入簡報投影片模式（可使用鍵盤 ← → 鍵翻頁）');
      } else {
        body.classList.remove('slide-mode');
        modeLabel.textContent = '切換簡報模式';
        modeIcon.className = 'fa-solid fa-display';
        slideControls.classList.add('hidden');
        document.querySelectorAll('.slide-section').forEach(sec => sec.classList.remove('active-slide'));
        updateScrollProgress();
        showToast('已切換回一頁式完整報告模式');
      }
    }

    function updateSlideView() {
      const sections = document.querySelectorAll('.slide-section');
      sections.forEach((sec, idx) => {
        if (idx === currentSlide) {
          sec.classList.add('active-slide');
          sec.scrollTop = 0;
        } else {
          sec.classList.remove('active-slide');
        }
      });

      document.getElementById('current-slide-num').textContent = currentSlide + 1;
      const pct = ((currentSlide + 1) / totalSlides) * 100;
      document.getElementById('progress-bar').style.width = `${pct}%`;

      // 高亮導覽列按鈕
      document.querySelectorAll('.nav-pill').forEach(btn => {
        const slideIdx = parseInt(btn.getAttribute('data-slide'), 10);
        if (slideIdx === currentSlide) {
          btn.classList.add('bg-coral-500', 'text-white');
          btn.classList.remove('text-slate-300');
        } else {
          btn.classList.remove('bg-coral-500', 'text-white');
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
          const yOffset = -64;
          const y = target.getBoundingClientRect().top + window.pageYOffset + yOffset;
          window.scrollTo({ top: y, behavior: 'smooth' });
        }
      }
    }

    function nextSlide() {
      if (currentSlide < totalSlides - 1) {
        currentSlide++;
        updateSlideView();
      } else {
        showToast('已經是最後一頁簡報囉！');
      }
    }

    function prevSlide() {
      if (currentSlide > 0) {
        currentSlide--;
        updateSlideView();
      }
    }

    // 鍵盤左右鍵支援
    document.addEventListener('keydown', (e) => {
      if (!isSlideMode) return;
      if (e.key === 'ArrowRight' || e.key === 'PageDown') {
        nextSlide();
      } else if (e.key === 'ArrowLeft' || e.key === 'PageUp') {
        prevSlide();
      }
    });

    // 長卷軸模式下的進度條更新
    function updateScrollProgress() {
      if (isSlideMode) return;
      const scrollTop = window.scrollY;
      const docHeight = document.documentElement.scrollHeight - window.innerHeight;
      const scrolled = docHeight > 0 ? Math.min(100, Math.max(10, (scrollTop / docHeight) * 100)) : 100;
      document.getElementById('progress-bar').style.width = `${scrolled}%`;
    }
    window.addEventListener('scroll', updateScrollProgress);

    // ==========================================
    // 2. Chart.js 互動圖表初始化
    // ==========================================
    window.addEventListener('DOMContentLoaded', () => {
      Chart.defaults.font.family = "'Inter', 'Noto Sans TC', sans-serif";
      Chart.defaults.color = '#475569';

      // ------------------------------------------
      // 圖表 1：2026年5月–11月 CPI 與核心 CPI 走勢折線圖
      // ------------------------------------------
      const ctxTrend = document.getElementById('chartTrend').getContext('2d');
      new Chart(ctxTrend, {
        type: 'line',
        data: {
          labels: ['2026/05', '2026/06', '2026/07', '2026/08', '2026/09', '2026/10', '2026/11'],
          datasets: [
            {
              label: '總 CPI 年增率 (%)',
              data: [2.12, 2.18, 2.24, 2.29, 2.31, 2.35, 2.53],
              borderColor: '#F97316',
              backgroundColor: 'rgba(249, 115, 22, 0.12)',
              borderWidth: 3.5,
              pointBackgroundColor: '#F97316',
              pointBorderColor: '#FFFFFF',
              pointBorderWidth: 2,
              pointRadius: 5,
              pointHoverRadius: 7,
              fill: true,
              tension: 0.3
            },
            {
              label: '核心 CPI 年增率 (%)',
              data: [1.95, 2.02, 2.08, 2.15, 2.20, 2.24, 2.31],
              borderColor: '#0F172A',
              backgroundColor: 'transparent',
              borderWidth: 2.5,
              borderDash: [5, 4],
              pointBackgroundColor: '#0F172A',
              pointBorderColor: '#FFFFFF',
              pointBorderWidth: 2,
              pointRadius: 4,
              tension: 0.3
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: {
            mode: 'index',
            intersect: false,
          },
          plugins: {
            legend: {
              position: 'top',
              labels: { usePointStyle: true, boxWidth: 8, font: { weight: 'bold' } }
            },
            tooltip: {
              backgroundColor: '#0F172A',
              padding: 12,
              callbacks: {
                label: (ctx) => `${ctx.dataset.label}: ${ctx.parsed.y.toFixed(2)}%`
              }
            },
            annotation: {
              annotations: {
                inflationTarget: {
                  type: 'line',
                  yMin: 2.0,
                  yMax: 2.0,
                  borderColor: '#EF4444',
                  borderWidth: 2,
                  borderDash: [6, 6],
                  label: {
                    display: true,
                    content: '2.0% 通膨警戒線 (連續7個月超標)',
                    position: 'start',
                    backgroundColor: 'rgba(239, 68, 68, 0.9)',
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
              min: 1.7,
              max: 2.8,
              ticks: {
                callback: (val) => val.toFixed(1) + '%'
              },
              grid: { color: '#F1F5F9' }
            },
            x: {
              grid: { display: false }
            }
          }
        }
      });

      // ------------------------------------------
      // 圖表 2：11月重點項目與上游物價橫向長條圖
      // ------------------------------------------
      const ctxCat = document.getElementById('chartCategories').getContext('2d');
      new Chart(ctxCat, {
        type: 'bar',
        data: {
          labels: [
            '進口物價指數 (上游)',
            '生產者物價 PPI (上游)',
            '交通及通訊類 (機票飆漲)',
            '教養娛樂類 (3C/記憶體)',
            '外食費 (連6月破3%)',
            '11月總 CPI 年增率',
            '11月核心 CPI 年增率'
          ],
          datasets: [{
            label: '年增率 (%)',
            data: [31.42, 20.14, 4.68, 3.22, 3.16, 2.53, 2.31],
            backgroundColor: [
              '#64748B',
              '#94A3B8',
              '#F97316',
              '#FB923C',
              '#F59E0B',
              '#0F172A',
              '#10B981'
            ],
            borderRadius: 6,
            barThickness: 20
          }]
        },
        options: {
          indexAxis: 'y',
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#0F172A',
              callbacks: {
                label: (ctx) => `年增率: +${ctx.parsed.x.toFixed(2)}%`
              }
            }
          },
          scales: {
            x: {
              beginAtZero: true,
              max: 36,
              ticks: { callback: (val) => val + '%' },
              grid: { color: '#F1F5F9' }
            },
            y: {
              grid: { display: false },
              ticks: { font: { size: 11, weight: '600' } }
            }
          }
        }
      });

      // ------------------------------------------
      // 圖表 3：11月市場預期 vs 實際公布落差圖
      // ------------------------------------------
      const ctxSurprise = document.getElementById('chartSurprise').getContext('2d');
      new Chart(ctxSurprise, {
        type: 'bar',
        data: {
          labels: ['10月實際值', '11月市場預期下緣', '11月市場預期上緣', '11月實際公布值'],
          datasets: [{
            label: 'CPI 年增率 (%)',
            data: [2.35, 2.30, 2.35, 2.53],
            backgroundColor: ['#94A3B8', '#CBD5E1', '#CBD5E1', '#F97316'],
            borderRadius: 8,
            barThickness: 38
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
                label: (ctx) => `數值: ${ctx.parsed.y.toFixed(2)}%`
              }
            },
            annotation: {
              annotations: {
                gapNote: {
                  type: 'label',
                  xValue: 3,
                  yValue: 2.63,
                  backgroundColor: '#FEF2F2',
                  borderColor: '#EF4444',
                  borderWidth: 1,
                  borderRadius: 6,
                  color: '#DC2626',
                  content: ['高出預期 +0.18%~0.23%'],
                  font: { size: 11, weight: 'bold' },
                  padding: 5
                }
              }
            }
          },
          scales: {
            y: {
              min: 2.0,
              max: 2.75,
              ticks: { callback: (val) => val.toFixed(2) + '%' },
              grid: { color: '#F1F5F9' }
            },
            x: {
              grid: { display: false },
              ticks: { font: { size: 11, weight: '600' } }
            }
          }
        }
      });

      // ------------------------------------------
      // 圖表 4：2026年12月 CPI 預測區間圖
      // ------------------------------------------
      const ctxForecast = document.getElementById('chartForecast').getContext('2d');
      forecastChartInstance = new Chart(ctxForecast, {
        type: 'line',
        data: {
          labels: ['2026/08', '2026/09', '2026/10', '2026/11 (實際)', '2026/12 (預測)'],
          datasets: [
            {
              label: '悲觀上緣情境 (2.62%)',
              data: [null, null, null, 2.53, 2.62],
              borderColor: 'rgba(249, 115, 22, 0.45)',
              borderDash: [4, 4],
              borderWidth: 2,
              pointRadius: 3,
              fill: false
            },
            {
              label: '基準預測走勢 (12月: 2.58%)',
              data: [2.29, 2.31, 2.35, 2.53, 2.58],
              borderColor: '#10B981',
              backgroundColor: 'rgba(16, 185, 129, 0.14)',
              borderWidth: 3.5,
              pointBackgroundColor: ['#0F172A', '#0F172A', '#0F172A', '#F97316', '#10B981'],
              pointRadius: [4, 4, 4, 6, 7],
              fill: true,
              tension: 0.25
            },
            {
              label: '樂觀下緣情境 (2.55%)',
              data: [null, null, null, 2.53, 2.55],
              borderColor: 'rgba(16, 185, 129, 0.45)',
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
            legend: {
              position: 'top',
              labels: { usePointStyle: true, boxWidth: 8, font: { size: 11, weight: 'bold' } }
            },
            tooltip: {
              backgroundColor: '#0F172A',
              callbacks: {
                label: (ctx) => `${ctx.dataset.label}: ${ctx.parsed.y.toFixed(2)}%`
              }
            }
          },
          scales: {
            y: {
              min: 2.15,
              max: 2.72,
              ticks: { callback: (val) => val.toFixed(2) + '%' },
              grid: { color: '#F1F5F9' }
            },
            x: {
              grid: { display: false }
            }
          }
        }
      });
    });

    // ==========================================
    // 3. 12月 CPI 情境敏感度模擬器邏輯
    // ==========================================
    function updateSimulation() {
      const baseForecast = 2.58;
      const foodDelta = parseFloat(document.getElementById('slider-food').value);
      const fxDelta = parseFloat(document.getElementById('slider-fx').value);

      const simulatedVal = +(baseForecast + foodDelta + fxDelta).toFixed(2);
      const lowerBound = +(simulatedVal - 0.03).toFixed(2);
      const upperBound = +(simulatedVal + 0.04).toFixed(2);

      // 更新滑桿文字說明
      const foodRate = +(3.30 + foodDelta * 5).toFixed(2);
      document.getElementById('slider-food-label').textContent =
        foodDelta === 0 ? `基準預估 (+${foodRate}%)` :
        foodDelta > 0 ? `漲幅擴大 (+${foodRate}%)` : `漲勢趨緩 (+${foodRate}%)`;

      document.getElementById('slider-fx-label').textContent =
        fxDelta === 0 ? '溫和抵銷 (油價回落/台幣32.9)' :
        fxDelta > 0 ? '成本惡化 (油價反彈/台幣貶破33)' : '成本舒緩 (油價續跌/台幣回升)';

      // 更新模擬數值顯示
      document.getElementById('sim-result-badge').textContent = `${simulatedVal.toFixed(2)}%`;
      document.getElementById('hero-forecast-display').textContent = `${simulatedVal.toFixed(2)}%`;
      document.getElementById('hero-range-display').textContent = `動態模擬區間：${lowerBound.toFixed(2)}% ~ ${upperBound.toFixed(2)}%`;

      const statusText = document.getElementById('sim-status-text');
      if (simulatedVal > 2.62) {
        statusText.textContent = '（通膨升溫壓力顯著，央行升息機率大增）';
        statusText.className = 'text-xs font-bold text-coral-600';
      } else if (simulatedVal < 2.54) {
        statusText.textContent = '（通膨壓力較預期溫和，接近11月水準）';
        statusText.className = 'text-xs font-bold text-emerald-600';
      } else {
        statusText.textContent = '（落於基準預測區間，緩步墊高格局）';
        statusText.className = 'text-xs font-semibold text-slate-500';
      }

      // 同步更新圖表 4 的 12 月數據點
      if (forecastChartInstance) {
        forecastChartInstance.data.datasets[0].data[4] = upperBound;
        forecastChartInstance.data.datasets[1].data[4] = simulatedVal;
        forecastChartInstance.data.datasets[1].label = `動態預測走勢 (12月: ${simulatedVal.toFixed(2)}%)`;
        forecastChartInstance.data.datasets[2].data[4] = lowerBound;
        forecastChartInstance.update('none');
      }
    }

    function resetSimulator() {
      document.getElementById('slider-food').value = 0;
      document.getElementById('slider-fx').value = 0;
      updateSimulation();
      showToast('已重設為基準預測情境（2.58%）');
    }
  </script>
</body>
</html>
