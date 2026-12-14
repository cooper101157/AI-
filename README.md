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

    .report-card {
      background: #FFFFFF;
      border: 1px solid #E2E8F0;
      box-shadow: 0 4px 20px -2px rgba(15, 23, 42, 0.05);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    .report-card:hover {
      box-shadow: 0 10px 28px -4px rgba(15, 23, 42, 0.09);
    }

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
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-coral-500 to-amber-500 flex items-center justify-center font-black text-white shadow-md shrink-0">
          CPI
        </div>
        <div class="truncate">
          <div class="text-xs font-semibold tracking-wider text-coral-500 uppercase">Taiwan Macro Briefing</div>
          <div class="text-sm sm:text-base font-bold truncate">台灣消費者物價指數深度解析與預測</div>
        </div>
      </div>

      <nav class="hidden xl:flex items-center gap-1 text-xs font-medium">
        <button onclick="navigateTo(0)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="0">總覽</button>
        <button onclick="navigateTo(1)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="1">1. 即時數據</button>
        <button onclick="navigateTo(2)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="2">2. AI vs 個人觀點</button>
        <button onclick="navigateTo(3)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="3">3. 市場預期落差</button>
        <button onclick="navigateTo(4)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="4">4. 預測模型邏輯</button>
        <button onclick="navigateTo(5)" class="nav-pill px-3 py-1.5 rounded-lg hover:bg-slate-800 text-slate-300 hover:text-white transition cursor-pointer" data-slide="5">5. 12月預測與模擬</button>
      </nav>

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
    <div class="w-full h-1 bg-slate-800">
      <div id="progress-bar" class="h-full bg-gradient-to-r from-coral-500 via-amber-400 to-emerald-500 transition-all duration-300" style="width: 16.6%;"></div>
    </div>
  </header>

  <!-- 簡報模式底部懸浮控制器 -->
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

  <!-- 提示訊息框 -->
  <div id="mode-toast" class="fixed top-20 right-4 z-50 hidden bg-navy-900 text-white text-xs sm:text-sm px-4 py-3 rounded-xl shadow-xl border border-slate-700 flex items-center gap-2.5">
    <i class="fa-solid fa-circle-info text-coral-500"></i>
    <span id="toast-text">已切換至簡報投影片模式</span>
  </div>

  <main id="report-container">

    <!-- ========================================== -->
    <!-- SLIDE 0: 頁首 HERO 區與核心 KPI 儀表板       -->
    <!-- ========================================== -->
    <section id="section-0" class="slide-section active-slide bg-gradient-to-b from-navy-900 via-navy-900 to-slate-900 text-white py-12 sm:py-16 border-b border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-wrap items-center gap-2.5 mb-6">
          <span class="px-3 py-1 rounded-full bg-coral-500/20 border border-coral-500/40 text-coral-400 text-xs font-bold tracking-wide">
            <i class="fa-solid fa-chart-line mr-1"></i> 經濟指標期末專題報告
          </span>
          <span class="px-3 py-1 rounded-full bg-slate-800 border border-slate-700 text-slate-300 text-xs font-medium">
            資料基準日：2026年12月8日（主計總處最新發布）
          </span>
          <span class="px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-400 text-xs font-medium">
            互動圖表與情境模擬版
          </span>
        </div>

        <div class="max-w-4xl mb-10">
          <h1 class="text-3xl sm:text-5xl font-black tracking-tight leading-tight mb-4">
            台灣消費者物價指數 <span class="text-transparent bg-clip-text bg-gradient-to-r from-coral-500 to-amber-400">(CPI)</span><br class="hidden sm:inline" />深度解析與下期預測
          </h1>
          <p class="text-base sm:text-xl text-slate-300 font-normal leading-relaxed">
            2026年11月最新通膨數據解讀、市場預期落差拆解，以及12月物價趨勢量化推演
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5 mb-10">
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

          <div class="bg-gradient-to-br from-emerald-900/60 to-slate-800/90 backdrop-blur border border-emerald-500/40 rounded-2xl p-5 relative overflow-hidden">
            <div class="absolute top-0 right-0 w-20 h-20 bg-emerald-500/15 rounded-bl-full"></div>
            <div class="text-xs font-semibold text-emerald-300 uppercase tracking-wider mb-1">12月 CPI 基準預測值</div>
            <div class="flex items-baseline gap-2.5 my-1">
              <span id="hero-forecast-val" class="text-3xl sm:text-4xl font-black text-emerald-400">2.58%</span>
              <span class="text-xs font-bold px-2 py-0.5 rounded-md bg-emerald-500/20 text-emerald-300">
                區間 2.55%~2.62%
              </span>
            </div>
            <p class="text-xs text-slate-300 mt-2">年底節慶旺季＋外食調價遞延，預計微幅墊高</p>
          </div>
        </div>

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
            <button onclick="navigateTo(4)" class="text-left p-3 rounded-xl bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-emerald-500 transition group cursor-pointer">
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

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- 圖表 1：趨勢折線圖 (7欄) -->
          <div class="lg:col-span-7 report-card rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                <div>
                  <h3 class="text-base sm:text-lg font-bold text-navy-900">圖表 1｜2026年5月–11月 CPI 與核心 CPI 走勢</h3>
                  <p class="text-xs text-slate-500">紅線為央行 2% 通膨警戒線，可切換顯示月度變化幅度</p>
                </div>
                <div class="flex items-center gap-1.5">
                  <button id="btn-show-yoy" onclick="switchTrendMode('yoy')" class="px-2.5 py-1 rounded-lg bg-coral-500 text-white text-xs font-bold cursor-pointer">年增率 %</button>
                  <button id="btn-show-mom" onclick="switchTrendMode('mom')" class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 text-xs font-bold cursor-pointer">較上月變動</button>
                </div>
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
                  <p class="text-xs text-slate-500">可切換檢視「消費類別」或「上游傳導指標」（年增率 %）</p>
                </div>
                <div class="flex items-center gap-1">
                  <button id="btn-cat-consumer" onclick="switchCategoryMode('consumer')" class="px-2 py-1 rounded-lg bg-navy-900 text-white text-xs font-bold cursor-pointer">消費類</button>
                  <button id="btn-cat-upstream" onclick="switchCategoryMode('upstream')" class="px-2 py-1 rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 text-xs font-bold cursor-pointer">上游指標</button>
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
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
            <span>模組一（續）</span>
            <span class="text-slate-400">|</span>
            <span class="text-coral-400">簡報規範項目 (1) 與 (2)</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-black text-navy-900">雙重視角解讀：總經數據分析 vs 庶民生活體感</h2>
        </div>

        <div class="bg-white rounded-2xl p-5 sm:p-6 mb-8 border border-slate-200 border-l-4 border-l-navy-900 shadow-sm">
          <div class="text-xs font-bold text-navy-800 uppercase tracking-wider mb-1">Key Takeaway｜核心對比結論</div>
          <p class="text-sm sm:text-base text-slate-700 leading-relaxed">
            官方定調全年通膨約 2.07% 屬「溫和可控」，但 <strong>AI 總經模型</strong>警告上游成本（PPI +20.14%）與匯率貶值正醞釀「輸入性通膨與升息壓力」；<strong>個人生活觀察</strong>則點出「帳面 2.53% 遠低於日常體感」，外食、房租與科技消費品漲價正實質侵蝕可支配所得。
          </p>
        </div>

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
                    過去電子產品常是壓低 CPI 的功臣，但今年 AI 伺服器排擠產能，帶動<strong>記憶體與電腦設備價格上漲</strong>（教養娛樂類 +3.22%），連買筆電或升級硬體都更有壓力。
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
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
            <span>模組一（完）</span>
            <span class="text-slate-400">|</span>
            <span class="text-coral-400">簡報規範項目 (3)</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-black text-navy-900">市場預期落差分析：為何 11 月通膨高於預期？</h2>
        </div>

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

          <div class="lg:col-span-7 flex flex-col justify-between gap-4">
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

            <div class="report-card rounded-2xl p-5 border-l-4 border-l-navy-900">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-black uppercase tracking-wider text-navy-900 bg-slate-100 px-2.5 py-1 rounded-md">主因三｜科技零組件與匯率傳導</span>
                <span class="text-sm font-black text-navy-900">教養娛樂類 +3.22%</span>
              </div>
              <h4 class="text-base font-bold text-navy-900 mb-1">AI 排擠效應推升記憶體與電腦價格，台幣走貶放大成本</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                AI 伺服器需求帶動上游記憶體與零組件報價走高，推升電腦與影音設備價格；同時新台幣匯率走弱使進口成本墊高，形成<strong>「非能源類」價格全面上行</strong>的意外力道。
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- SLIDE 4: 項目 (4) 預測模型推理過程與邏輯     -->
    <!-- ========================================== -->
    <section id="section-4" class="slide-section py-12 sm:py-16 bg-slate-100/70 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
            <span>模組二</span>
            <span class="text-slate-400">|</span>
            <span class="text-emerald-400">簡報規範項目 (4)</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-black text-navy-900">預測模型推理過程與多因子加權邏輯</h2>
        </div>

        <div class="bg-navy-900 text-white rounded-2xl p-5 sm:p-6 mb-8 border-l-4 border-emerald-500">
          <div class="text-xs font-bold text-emerald-400 uppercase tracking-wider mb-1">Key Takeaway｜模型核心架構</div>
          <p class="text-sm sm:text-base text-slate-100 leading-relaxed">
            本報告採用<strong>「時間序列慣性（AR 動能）＋ 結構性成本傳導（外食／機票／匯率）＋ 季節性旺季因子」</strong>三層混合推理模型，以 11 月實際值 <strong>2.53%</strong> 為起點，評估 12 月各驅動因子對年增率的邊際貢獻。
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
          <div class="report-card rounded-2xl p-6">
            <div class="w-10 h-10 rounded-xl bg-emerald-100 text-emerald-700 font-black flex items-center justify-center mb-4">01</div>
            <h3 class="text-base font-bold text-navy-900 mb-2">時間序列動能與基期校準</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              CPI 連續 7 個月站穩 2% 以上且 11 月加速至 2.53%，顯示短期物價動能向上；模型比對去年 12 月基期水準，評估自然基期對 12 月年增率的拉抬或壓抑幅度。
            </p>
          </div>

          <div class="report-card rounded-2xl p-6">
            <div class="w-10 h-10 rounded-xl bg-coral-100 text-coral-600 font-black flex items-center justify-center mb-4">02</div>
            <h3 class="text-base font-bold text-navy-900 mb-2">上游成本與匯率傳導權重</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              納入 PPI（+20.14%）、進口物價（+31.42%）與台幣匯率變化，設定「外食／服務類黏著度」與「進口成本傳導」權重，捕捉落後 1 至 2 個月才反映在終端零售的價格調整。
            </p>
          </div>

          <div class="report-card rounded-2xl p-6">
            <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-700 font-black flex items-center justify-center mb-4">03</div>
            <h3 class="text-base font-bold text-navy-900 mb-2">年底季節性與政策變數</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              12 月適逢聖誕、跨年聚餐與旅遊旺季，娛樂與交通需求升溫；同時納入能源價格走勢與 12/17 央行利率決策預期，作為上下界情境模擬的調整參數。
            </p>
          </div>
        </div>

        <div class="report-card rounded-2xl p-5 sm:p-6">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div>
              <h3 class="text-base sm:text-lg font-bold text-navy-900">圖表 4｜12月 CPI 預測邊際貢獻拆解（相較 11 月 2.53%）</h3>
              <p class="text-xs text-slate-500">基準情境下各分項對 12 月年增率的推升（正值）或舒緩（負值）方向</p>
            </div>
            <span class="text-xs font-bold text-emerald-700 bg-emerald-50 px-3 py-1 rounded-full border border-emerald-200">
              基準推演：+0.05 個百分點 → 2.58%
            </span>
          </div>
          <div class="relative w-full h-64">
            <canvas id="chartDrivers"></canvas>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- SLIDE 5: 項目 (5) 12月預測值、區間與互動模擬  -->
    <!-- ========================================== -->
    <section id="section-5" class="slide-section py-12 sm:py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold mb-2">
            <span>模組二（完）</span>
            <span class="text-slate-400">|</span>
            <span class="text-emerald-400">簡報規範項目 (5)</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-black text-navy-900">2026年12月 CPI 預測結果與互動情境模擬</h2>
        </div>

        <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-5 sm:p-6 mb-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
          <div class="flex items-start gap-4">
            <div class="w-11 h-11 rounded-xl bg-emerald-600 text-white flex items-center justify-center text-xl shrink-0">
              <i class="fa-solid fa-bullseye"></i>
            </div>
            <div>
              <div class="text-xs font-bold text-emerald-800 uppercase tracking-wider mb-1">Key Takeaway｜12月預測核心結論</div>
              <p class="text-sm sm:text-base text-slate-800 leading-relaxed">
                綜合模型推估，2026年12月台灣 CPI 年增率基準預測為 <strong class="text-emerald-700 text-lg">2.58%</strong>，合理預測區間為 <strong class="text-navy-900">2.55% ～ 2.62%</strong>（較11月微幅上升約 0.05 個百分點）。若年底外食與機票漲幅超出預期，上緣可能觸及 <strong>2.75%</strong>；若油價與蔬果供給明顯轉佳，則可望回落至 <strong>2.40%</strong> 附近。
              </p>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- 左側：互動情境模擬器 (5欄) -->
          <div class="lg:col-span-5 report-card rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2 mb-3">
                <h3 class="text-base sm:text-lg font-bold text-navy-900">
                  <i class="fa-solid fa-sliders text-coral-500 mr-1.5"></i> 12月 CPI 互動模擬器
                </h3>
                <button onclick="resetSimulation()" class="text-xs font-bold text-slate-500 hover:text-navy-900 underline cursor-pointer">重設基準</button>
              </div>
              <p class="text-xs text-slate-500 mb-4">點擊預設情境或拖曳滑桿，即時檢視 12 月預測年增率變化：</p>

              <!-- 預設情境按鈕 -->
              <div class="grid grid-cols-3 gap-2 mb-5">
                <button onclick="applyScenario('low')" class="px-2.5 py-2 rounded-xl bg-slate-100 hover:bg-emerald-50 border border-slate-200 hover:border-emerald-400 text-xs font-bold text-slate-700 hover:text-emerald-800 transition cursor-pointer">
                  偏低情境<br><span class="text-[11px] font-normal text-slate-500">油價／蔬果降</span>
                </button>
                <button onclick="applyScenario('base')" class="px-2.5 py-2 rounded-xl bg-emerald-50 border border-emerald-400 text-xs font-bold text-emerald-800 transition cursor-pointer">
                  基準情境<br><span class="text-[11px] font-normal text-emerald-700">模型預設 (2.58%)</span>
                </button>
                <button onclick="applyScenario('high')" class="px-2.5 py-2 rounded-xl bg-slate-100 hover:bg-coral-50 border border-slate-200 hover:border-coral-400 text-xs font-bold text-slate-700 hover:text-coral-700 transition cursor-pointer">
                  偏高情境<br><span class="text-[11px] font-normal text-slate-500">旺季／成本續升</span>
                </button>
              </div>

              <!-- 滑桿控制項 -->
              <div class="space-y-4">
                <div>
                  <div class="flex justify-between text-xs font-bold mb-1">
                    <span class="text-slate-700">外食與服務類黏著衝擊</span>
                    <span id="val-service" class="text-coral-600">+0.03%</span>
                  </div>
                  <input id="slider-service" type="range" min="-0.05" max="0.15" step="0.01" value="0.03" class="w-full" oninput="updateSimulation()">
                </div>

                <div>
                  <div class="flex justify-between text-xs font-bold mb-1">
                    <span class="text-slate-700">年底交通機票與娛樂旺季</span>
                    <span id="val-season" class="text-coral-600">+0.04%</span>
                  </div>
                  <input id="slider-season" type="range" min="-0.04" max="0.14" step="0.01" value="0.04" class="w-full" oninput="updateSimulation()">
                </div>

                <div>
                  <div class="flex justify-between text-xs font-bold mb-1">
                    <span class="text-slate-700">能源與蔬果供給變動</span>
                    <span id="val-supply" class="text-emerald-600">-0.02%</span>
                  </div>
                  <input id="slider-supply" type="range" min="-0.15" max="0.10" step="0.01" value="-0.02" class="w-full" oninput="updateSimulation()">
                </div>
              </div>
            </div>

            <!-- 模擬輸出結果 -->
            <div class="mt-6 p-4 rounded-2xl bg-navy-900 text-white flex items-center justify-between">
              <div>
                <div class="text-xs text-slate-400">模擬 12 月 CPI 年增率</div>
                <div id="sim-badge" class="text-xs font-bold text-emerald-400 mt-0.5">基準預測區間（2.55%~2.62%）</div>
              </div>
              <div id="sim-result" class="text-3xl font-black text-emerald-400">2.58%</div>
            </div>
          </div>

          <!-- 右側：圖表 5 歷史走勢銜接 12 月預測與區間 (7欄) -->
          <div class="lg:col-span-7 report-card rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                <div>
                  <h3 class="text-base sm:text-lg font-bold text-navy-900">圖表 5｜CPI 歷史軌跡與 12 月預測模擬區間</h3>
                  <p class="text-xs text-slate-500">虛線與陰影區間隨左側滑桿即時連動，呈現 12 月可能落點</p>
                </div>
                <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-navy-900 text-xs font-bold">
                  11月實績 2.53% → 12月預測 <span id="chart-sim-label" class="text-emerald-600">2.58%</span>
                </span>
              </div>
              <div class="relative w-full h-72 sm:h-80">
                <canvas id="chartForecast"></canvas>
              </div>
            </div>
            <div class="mt-4 pt-3 border-t border-slate-100 text-xs text-slate-600 flex flex-wrap items-center justify-between gap-2">
              <span><strong>主要預測依據：</strong>① 11月實績墊高起點（2.53%） ② 外食與機票旺季動能 ③ 上游 PPI/進口物價傳導</span>
              <span class="text-slate-400">2027年1月公布12月正式值</span>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <script>
    // ==========================================
    // 1. 簡報模式與章節導覽邏輯
    // ==========================================
    let isSlideMode = false;
    let currentSlide = 0;
    const totalSlides = 6;

    function showToast(msg) {
      const toast = document.getElementById('mode-toast');
      const text = document.getElementById('toast-text');
      text.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window.toastTimer);
      window.toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2400);
    }

    function updateProgress(index) {
      const pct = ((index + 1) / totalSlides) * 100;
      document.getElementById('progress-bar').style.width = `${pct}%`;
      document.getElementById('current-slide-num').textContent = index + 1;

      document.querySelectorAll('.nav-pill').forEach((btn) => {
        const s = Number(btn.getAttribute('data-slide'));
        if (s === index) {
          btn.classList.add('bg-coral-500', 'text-white');
          btn.classList.remove('text-slate-300', 'hover:bg-slate-800');
        } else {
          btn.classList.remove('bg-coral-500', 'text-white');
          btn.classList.add('text-slate-300', 'hover:bg-slate-800');
        }
      });
    }

    function navigateTo(index) {
      currentSlide = Math.max(0, Math.min(totalSlides - 1, index));
      updateProgress(currentSlide);

      if (isSlideMode) {
        document.querySelectorAll('.slide-section').forEach((sec, idx) => {
          sec.classList.toggle('active-slide', idx === currentSlide);
          if (idx === currentSlide) sec.scrollTop = 0;
        });
      } else {
        const target = document.getElementById(`section-${currentSlide}`);
        if (target) {
          target.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      }
    }

    function togglePresentationMode() {
      isSlideMode = !isSlideMode;
      document.body.classList.toggle('slide-mode', isSlideMode);
      document.getElementById('slide-controls').classList.toggle('hidden', !isSlideMode);

      const icon = document.getElementById('mode-icon');
      const label = document.getElementById('mode-label');

      if (isSlideMode) {
        icon.className = 'fa-solid fa-scroll';
        label.textContent = '返回滾動模式';
        navigateTo(currentSlide);
        showToast('已切換至簡報模式（可使用 ← → 鍵翻頁）');
      } else {
        icon.className = 'fa-solid fa-display';
        label.textContent = '切換簡報模式';
        document.querySelectorAll('.slide-section').forEach((sec) => sec.classList.remove('active-slide'));
        const el = document.getElementById(`section-${currentSlide}`);
        if (el) el.scrollIntoView({ behavior: 'auto' });
        showToast('已切換至完整滾動閱讀模式');
      }
    }

    function nextSlide() {
      navigateTo((currentSlide + 1) % totalSlides);
    }

    function prevSlide() {
      navigateTo((currentSlide - 1 + totalSlides) % totalSlides);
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

    window.addEventListener('scroll', () => {
      if (isSlideMode) return;
      const scrollPos = window.scrollY + 140;
      for (let i = totalSlides - 1; i >= 0; i--) {
        const sec = document.getElementById(`section-${i}`);
        if (sec && sec.offsetTop <= scrollPos) {
          currentSlide = i;
          updateProgress(i);
          break;
        }
      }
    });

    // ==========================================
    // 2. Chart.js 互動圖表初始化與切換
    // ==========================================
    const months = ['2026/05', '2026/06', '2026/07', '2026/08', '2026/09', '2026/10', '2026/11'];
    const cpiYoy = [2.05, 2.12, 2.24, 2.41, 2.28, 2.35, 2.53];
    const coreYoy = [1.88, 1.94, 2.02, 2.15, 2.18, 2.22, 2.31];
    const cpiMom = [0.12, 0.18, 0.21, 0.25, -0.08, 0.14, 0.26];
    const coreMom = [0.09, 0.14, 0.15, 0.19, 0.11, 0.12, 0.18];

    const chartTrend = new Chart(document.getElementById('chartTrend'), {
      type: 'line',
      data: {
        labels: months,
        datasets: [
          {
            label: 'CPI 年增率 (%)',
            data: cpiYoy,
            borderColor: '#F97316',
            backgroundColor: 'rgba(249, 115, 22, 0.12)',
            borderWidth: 3,
            pointRadius: 5,
            pointHoverRadius: 7,
            tension: 0.3,
            fill: true
          },
          {
            label: '核心 CPI 年增率 (%)',
            data: coreYoy,
            borderColor: '#0F172A',
            backgroundColor: 'transparent',
            borderWidth: 2.5,
            borderDash: [5, 5],
            pointRadius: 4,
            pointHoverRadius: 6,
            tension: 0.3
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        plugins: {
          legend: { position: 'top', labels: { usePointStyle: true, font: { weight: 'bold' } } },
          annotation: {
            annotations: {
              alertLine: {
                type: 'line',
                yMin: 2.0,
                yMax: 2.0,
                borderColor: '#EF4444',
                borderWidth: 1.5,
                borderDash: [4, 4],
                label: {
                  display: true,
                  content: '2% 通膨警戒線',
                  position: 'end',
                  backgroundColor: '#EF4444',
                  color: '#fff',
                  font: { size: 10, weight: 'bold' }
                }
              }
            }
          }
        },
        scales: {
          y: {
            ticks: { callback: (v) => v.toFixed(1) + '%' },
            grid: { color: '#F1F5F9' }
          },
          x: { grid: { display: false } }
        }
      }
    });

    function switchTrendMode(mode) {
      const btnYoy = document.getElementById('btn-show-yoy');
      const btnMom = document.getElementById('btn-show-mom');

      if (mode === 'yoy') {
        btnYoy.className = 'px-2.5 py-1 rounded-lg bg-coral-500 text-white text-xs font-bold cursor-pointer';
        btnMom.className = 'px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 text-xs font-bold cursor-pointer';
        chartTrend.data.datasets[0].label = 'CPI 年增率 (%)';
        chartTrend.data.datasets[0].data = cpiYoy;
        chartTrend.data.datasets[1].label = '核心 CPI 年增率 (%)';
        chartTrend.data.datasets[1].data = coreYoy;
        chartTrend.options.plugins.annotation.annotations.alertLine.display = true;
      } else {
        btnMom.className = 'px-2.5 py-1 rounded-lg bg-coral-500 text-white text-xs font-bold cursor-pointer';
        btnYoy.className = 'px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 text-xs font-bold cursor-pointer';
        chartTrend.data.datasets[0].label = 'CPI 月增率 (%)';
        chartTrend.data.datasets[0].data = cpiMom;
        chartTrend.data.datasets[1].label = '核心 CPI 月增率 (%)';
        chartTrend.data.datasets[1].data = coreMom;
        chartTrend.options.plugins.annotation.annotations.alertLine.display = false;
      }
      chartTrend.update();
    }

    // 圖表 2：消費類 vs 上游指標
    const consumerLabels = ['交通及通訊類', '教養娛樂類', '外食費', 'CPI 總指數', '核心 CPI'];
    const consumerData = [4.68, 3.22, 3.16, 2.53, 2.31];
    const upstreamLabels = ['進口物價年增', '生產者物價 (PPI)', '11月 CPI 實績', '10月市場預期'];
    const upstreamData = [31.42, 20.14, 2.53, 2.33];

    const chartCategories = new Chart(document.getElementById('chartCategories'), {
      type: 'bar',
      data: {
        labels: consumerLabels,
        datasets: [{
          label: '11月年增率 (%)',
          data: consumerData,
          backgroundColor: ['#F97316', '#FB923C', '#F59E0B', '#0F172A', '#475569'],
          borderRadius: 6
        }]
      },
      options: {
        indexAxis: 'y',
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: { display: false }
        },
        scales: {
          x: {
            ticks: { callback: (v) => v + '%' },
            grid: { color: '#F1F5F9' }
          },
          y: { grid: { display: false } }
        }
      }
    });

    function switchCategoryMode(mode) {
      const b1 = document.getElementById('btn-cat-consumer');
      const b2 = document.getElementById('btn-cat-upstream');
      if (mode === 'consumer') {
        b1.className = 'px-2 py-1 rounded-lg bg-navy-900 text-white text-xs font-bold cursor-pointer';
        b2.className = 'px-2 py-1 rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 text-xs font-bold cursor-pointer';
        chartCategories.data.labels = consumerLabels;
        chartCategories.data.datasets[0].data = consumerData;
        chartCategories.data.datasets[0].backgroundColor = ['#F97316', '#FB923C', '#F59E0B', '#0F172A', '#475569'];
      } else {
        b2.className = 'px-2 py-1 rounded-lg bg-navy-900 text-white text-xs font-bold cursor-pointer';
        b1.className = 'px-2 py-1 rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 text-xs font-bold cursor-pointer';
        chartCategories.data.labels = upstreamLabels;
        chartCategories.data.datasets[0].data = upstreamData;
        chartCategories.data.datasets[0].backgroundColor = ['#EF4444', '#F97316', '#0F172A', '#94A3B8'];
      }
      chartCategories.update();
    }

    // 圖表 3：市場預期 vs 實際公布
    new Chart(document.getElementById('chartSurprise'), {
      type: 'bar',
      data: {
        labels: ['市場預期下緣', '市場預期均值', '10月實際值', '11月實際公布'],
        datasets: [{
          label: 'CPI 年增率 (%)',
          data: [2.30, 2.33, 2.35, 2.53],
          backgroundColor: ['#CBD5E1', '#94A3B8', '#64748B', '#F97316'],
          borderRadius: 8
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: { legend: { display: false } },
        scales: {
          y: {
            min: 2.0,
            max: 2.7,
            ticks: { callback: (v) => v.toFixed(2) + '%' },
            grid: { color: '#F1F5F9' }
          },
          x: { grid: { display: false } }
        }
      }
    });

    // 圖表 4：12月預測邊際貢獻拆解
    new Chart(document.getElementById('chartDrivers'), {
      type: 'bar',
      data: {
        labels: ['外食與服務黏著', '交通機票與旅遊旺季', '上游成本／匯率傳導', '油價與蔬果供給調節'],
        datasets: [{
          label: '對 12 月年增率邊際影響 (百分點)',
          data: [0.03, 0.04, 0.00, -0.02],
          backgroundColor: (ctx) => {
            const v = ctx.raw;
            if (v > 0) return '#F97316';
            if (v < 0) return '#10B981';
            return '#64748B';
          },
          borderRadius: 6
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: { legend: { display: false } },
        scales: {
          y: {
            ticks: { callback: (v) => (v > 0 ? '+' : '') + v.toFixed(2) + '%' },
            grid: { color: '#F1F5F9' }
          },
          x: { grid: { display: false } }
        }
      }
    });

    // 圖表 5 & 互動模擬器
    const forecastLabels = ['2026/08', '2026/09', '2026/10', '2026/11 (實績)', '2026/12 (預測)'];
    const actualSeries = [2.41, 2.28, 2.35, 2.53, null];
    const forecastSeries = [null, null, null, 2.53, 2.58];
    const upperBand = [null, null, null, 2.53, 2.62];
    const lowerBand = [null, null, null, 2.53, 2.55];

    const chartForecast = new Chart(document.getElementById('chartForecast'), {
      type: 'line',
      data: {
        labels: forecastLabels,
        datasets: [
          {
            label: '歷史實際 CPI (%)',
            data: actualSeries,
            borderColor: '#0F172A',
            backgroundColor: '#0F172A',
            borderWidth: 3,
            pointRadius: 5,
            tension: 0.25
          },
          {
            label: '12月預測點值 (%)',
            data: forecastSeries,
            borderColor: '#10B981',
            backgroundColor: '#10B981',
            borderWidth: 3,
            borderDash: [6, 4],
            pointRadius: 7,
            tension: 0.25
          },
          {
            label: '預測上緣 (%)',
            data: upperBand,
            borderColor: 'rgba(16, 185, 129, 0.35)',
            borderDash: [2, 3],
            pointRadius: 0,
            fill: '+1',
            backgroundColor: 'rgba(16, 185, 129, 0.14)'
          },
          {
            label: '預測下緣 (%)',
            data: lowerBand,
            borderColor: 'rgba(16, 185, 129, 0.35)',
            borderDash: [2, 3],
            pointRadius: 0,
            fill: false
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        plugins: {
          legend: {
            position: 'top',
            labels: {
              filter: (item) => !item.text.includes('緣')
            }
          }
        },
        scales: {
          y: {
            min: 2.15,
            max: 2.85,
            ticks: { callback: (v) => v.toFixed(2) + '%' },
            grid: { color: '#F1F5F9' }
          },
          x: { grid: { display: false } }
        }
      }
    });

    function fmtDelta(num) {
      return (num >= 0 ? '+' : '') + num.toFixed(2) + '%';
    }

    function updateSimulation() {
      const s = parseFloat(document.getElementById('slider-service').value);
      const t = parseFloat(document.getElementById('slider-season').value);
      const u = parseFloat(document.getElementById('slider-supply').value);

      document.getElementById('val-service').textContent = fmtDelta(s);
      document.getElementById('val-season').textContent = fmtDelta(t);
      document.getElementById('val-supply').textContent = fmtDelta(u);

      const baseNov = 2.53;
      const predicted = Number((baseNov + s + t + u).toFixed(2));
      const lowEdge = Number((predicted - 0.03).toFixed(2));
      const highEdge = Number((predicted + 0.04).toFixed(2));

      const simEl = document.getElementById('sim-result');
      const badgeEl = document.getElementById('sim-badge');
      const heroEl = document.getElementById('hero-forecast-val');
      const chartLabelEl = document.getElementById('chart-sim-label');

      simEl.textContent = predicted.toFixed(2) + '%';
      heroEl.textContent = predicted.toFixed(2) + '%';
      chartLabelEl.textContent = predicted.toFixed(2) + '%';
      badgeEl.textContent = `模擬區間：${lowEdge.toFixed(2)}% ～ ${highEdge.toFixed(2)}%`;

      if (predicted >= 2.65) {
        simEl.className = 'text-3xl font-black text-coral-500';
        badgeEl.className = 'text-xs font-bold text-coral-400 mt-0.5';
      } else if (predicted <= 2.48) {
        simEl.className = 'text-3xl font-black text-sky-400';
        badgeEl.className = 'text-xs font-bold text-sky-300 mt-0.5';
      } else {
        simEl.className = 'text-3xl font-black text-emerald-400';
        badgeEl.className = 'text-xs font-bold text-emerald-400 mt-0.5';
      }

      chartForecast.data.datasets[1].data = [null, null, null, baseNov, predicted];
      chartForecast.data.datasets[2].data = [null, null, null, baseNov, highEdge];
      chartForecast.data.datasets[3].data = [null, null, null, baseNov, lowEdge];
      chartForecast.update();
    }

    function applyScenario(type) {
      const sEl = document.getElementById('slider-service');
      const tEl = document.getElementById('slider-season');
      const uEl = document.getElementById('slider-supply');

      if (type === 'low') {
        sEl.value = 0.01;
        tEl.value = 0.01;
        uEl.value = -0.10;
      } else if (type === 'high') {
        sEl.value = 0.07;
        tEl.value = 0.08;
        uEl.value = 0.04;
      } else {
        sEl.value = 0.03;
        tEl.value = 0.04;
        uEl.value = -0.02;
      }
      updateSimulation();
    }

    function resetSimulation() {
      applyScenario('base');
    }
  </script>
</body>
</html>
