# Ir-career-strength-and-path-founder
This is a website for international relation students who felt struggle in finding internship,work opportunities and career path way.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IR Career Strengths & Path Finder | UM AIX1007 AI Prototype</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            serif: ['Playfair Display', 'serif'],
          },
          colors: {
            navy: {
              950: '#071124',
              900: '#0B1933',
              800: '#13274D',
              700: '#1E3A6E',
            },
            gold: {
              400: '#FBBF24',
              500: '#D97706',
              600: '#B45309',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Custom subtle scrollbars and smooth transitions */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
      border-radius: 8px;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 8px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
    .tab-fade {
      animation: fadeIn 0.28s ease-out forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: #0B1933;
      border: 3px solid #D97706;
      cursor: pointer;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

  <!-- Responsible AI & PDPA Disclaimer Banner -->
  <div id="ethicsBanner" class="bg-navy-950 text-slate-200 text-xs sm:text-sm px-4 py-2.5 border-b border-navy-800">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2">
      <div class="flex items-start sm:items-center gap-2">
        <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold bg-amber-500/20 text-amber-300 border border-amber-400/30 shrink-0">
          Responsible AI Notice
        </span>
        <p class="text-slate-300 leading-snug">
          All senior pathways are anonymized in compliance with Malaysia PDPA &amp; UM research ethics. AI outputs serve as decision-support guidance and do not replace formal academic counseling.
        </p>
      </div>
      <div class="flex items-center gap-2 self-end sm:self-auto shrink-0">
        <button onclick="openEthicsModal()" class="text-amber-300 hover:text-amber-200 underline font-medium px-2 py-1 rounded">
          Privacy Policy
        </button>
        <button onclick="dismissBanner()" class="text-slate-400 hover:text-white px-2 py-1 rounded-lg bg-navy-800/80 text-xs">
          Dismiss
        </button>
      </div>
    </div>
  </div>

  <!-- Main Header -->
  <header class="bg-gradient-to-r from-navy-900 via-navy-800 to-navy-900 text-white shadow-lg border-b border-navy-700">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
        <div>
          <div class="flex flex-wrap items-center gap-2 mb-2">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-teal-500/20 text-teal-200 border border-teal-400/30">
              <span class="w-2 h-2 rounded-full bg-teal-400 animate-pulse"></span>
              AIX1007 AI Prototype
            </span>
            <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-medium bg-white/10 text-amber-200 border border-white/15">
              Department of International &amp; Strategic Studies (UM)
            </span>
          </div>
          <h1 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold tracking-tight text-white">
            IR Career Strengths &amp; Path Finder
          </h1>
          <p class="mt-1.5 text-slate-300 text-sm sm:text-base max-w-2xl">
            An AI-powered career discovery engine and RAG senior knowledge platform helping International Relations students uncover workscope fit and actionable alumni pathways.
          </p>
        </div>

        <!-- Quick Status Pill -->
        <div class="flex items-center gap-3 bg-navy-950/60 border border-white/10 rounded-2xl p-3.5 self-start lg:self-center">
          <div class="w-10 h-10 rounded-xl bg-amber-500/20 border border-amber-400/30 flex items-center justify-center text-amber-300 shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z" />
            </svg>
          </div>
          <div>
            <div class="text-xs text-slate-400 font-medium">Hybrid AI Engine</div>
            <div class="text-xs sm:text-sm font-semibold text-white">Scoring Matrix + Gemini RAG</div>
          </div>
        </div>
      </div>

      <!-- Navigation Tabs -->
      <nav class="mt-6 flex flex-wrap gap-2 border-t border-white/10 pt-4" aria-label="Primary Tabs">
        <button id="tab-btn-diagnostic" onclick="switchTab('diagnostic')" class="tab-nav-btn flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold transition-all bg-white text-navy-900 shadow-sm">
          <svg class="w-4 h-4 text-amber-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
          </svg>
          <span>1. IR Strength &amp; Workscope Diagnostic</span>
        </button>

        <button id="tab-btn-alumni" onclick="switchTab('alumni')" class="tab-nav-btn flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold transition-all text-slate-200 hover:bg-white/10">
          <svg class="w-4 h-4 text-teal-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
          <span>2. Alumni Knowledge Base (AI Senior Mentor)</span>
        </button>

        <button id="tab-btn-architecture" onclick="switchTab('architecture')" class="tab-nav-btn flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold transition-all text-slate-200 hover:bg-white/10">
          <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
          </svg>
          <span>3. AIX1007 Project &amp; Ethics Info</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Main Content Container -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">

    <!-- =================================================================== -->
    <!-- TAB 1: IR STRENGTH & WORKSCOPE DIAGNOSTIC                           -->
    <!-- =================================================================== -->
    <section id="tab-diagnostic" class="tab-fade space-y-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">

        <!-- Left Column: 6-Question Diagnostic Form -->
        <div class="lg:col-span-5 bg-white rounded-2xl shadow-sm border border-slate-200 p-6">
          <div class="flex items-center justify-between border-b border-slate-100 pb-4 mb-5">
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Step 1 • Student Profile</span>
              <h2 class="text-xl font-bold text-navy-900 mt-0.5">Workscope Diagnostic Quiz</h2>
            </div>
            <button type="button" onclick="fillSampleProfile()" class="text-xs font-semibold px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 transition">
              Auto-Fill Demo
            </button>
          </div>

          <form id="diagnosticForm" onsubmit="handleDiagnosticSubmit(event)" class="space-y-5">
            <!-- Q1 -->
            <div>
              <label for="qSubfield" class="block text-sm font-semibold text-navy-900 mb-1.5">
                1. Favorite IR Subfield / Academic Track
              </label>
              <select id="qSubfield" required class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm text-slate-800 focus:border-navy-700 focus:bg-white focus:outline-none">
                <option value="diplomacy">Diplomacy &amp; Foreign Policy</option>
                <option value="ipe">International Political Economy (IPE) &amp; Trade</option>
                <option value="security">Security, Defense &amp; Strategic Studies</option>
                <option value="governance">Global Governance, Law &amp; Human Rights</option>
                <option value="asean">Regional Studies (ASEAN &amp; Indo-Pacific)</option>
              </select>
            </div>

            <!-- Q2 -->
            <div>
              <label for="qSkill" class="block text-sm font-semibold text-navy-900 mb-1.5">
                2. Core Soft Skill Strength
              </label>
              <select id="qSkill" required class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm text-slate-800 focus:border-navy-700 focus:bg-white focus:outline-none">
                <option value="writing">Policy Brief Writing &amp; Qualitative Research</option>
                <option value="speaking">Public Speaking, Debate &amp; Negotiation</option>
                <option value="crosscultural">Cross-Cultural Communication &amp; Empathy</option>
                <option value="risk">Geopolitical Crisis &amp; Quantitative Risk Analysis</option>
                <option value="networking">Stakeholder Management &amp; Coalition Building</option>
              </select>
            </div>

            <!-- Q3 -->
            <div>
              <label for="qEnvironment" class="block text-sm font-semibold text-navy-900 mb-1.5">
                3. Preferred Work Environment
              </label>
              <select id="qEnvironment" required class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm text-slate-800 focus:border-navy-700 focus:bg-white focus:outline-none">
                <option value="gov">Government / Public Sector (e.g., Wisma Putra, MITI)</option>
                <option value="thinktank">Think Tanks &amp; Policy Research Institutes</option>
                <option value="ngo">International NGOs / Humanitarian &amp; UN Agencies</option>
                <option value="mnc">Multinational Corporations (ESG, Public Policy, Gov Relations)</option>
                <option value="consulting">Political Risk &amp; Strategic Consulting Firms</option>
              </select>
            </div>

            <!-- Q4 -->
            <div>
              <label for="qRegion" class="block text-sm font-semibold text-navy-900 mb-1.5">
                4. Language &amp; Regional Focus
              </label>
              <select id="qRegion" required class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm text-slate-800 focus:border-navy-700 focus:bg-white focus:outline-none">
                <option value="malaysia_asean">Bilingual (BM + English) — Malaysia &amp; ASEAN Focus</option>
                <option value="east_asia">Mandarin / Japanese / Korean — East Asia Focus</option>
                <option value="middle_east">Arabic / French — Middle East &amp; Multilateral Focus</option>
                <option value="global_eng">English + Data/Digital Policy — Global Tech &amp; Trade</option>
              </select>
            </div>

            <!-- Q5: Research vs Field Operations Slider -->
            <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200/80">
              <div class="flex justify-between items-center mb-1.5">
                <label for="qBalance" class="text-sm font-semibold text-navy-900">
                  5. Research vs. Field Operations Style
                </label>
                <span id="balanceLabel" class="text-xs font-bold text-amber-700 bg-amber-100 px-2 py-0.5 rounded-md">
                  Balanced (50/50)
                </span>
              </div>
              <input id="qBalance" type="range" min="0" max="100" value="50" oninput="updateSliderLabel(this.value)" class="w-full h-2 bg-slate-200 rounded-lg appearance-none cursor-pointer" />
              <div class="flex justify-between text-[11px] text-slate-500 mt-1 font-medium">
                <span>Deep Desk Research</span>
                <span>Hybrid</span>
                <span>Field &amp; Stakeholder Ops</span>
              </div>
            </div>

            <!-- Q6 -->
            <div>
              <label class="block text-sm font-semibold text-navy-900 mb-2">
                6. Primary Career Priority
              </label>
              <div class="grid grid-cols-2 gap-2">
                <label class="cursor-pointer">
                  <input type="radio" name="qPriority" value="policy" checked class="peer sr-only" />
                  <div class="p-2.5 text-center text-xs font-semibold rounded-xl border border-slate-200 bg-slate-50 text-slate-700 peer-checked:bg-navy-900 peer-checked:text-white peer-checked:border-navy-900 transition">
                    Policy Influence
                  </div>
                </label>
                <label class="cursor-pointer">
                  <input type="radio" name="qPriority" value="impact" class="peer sr-only" />
                  <div class="p-2.5 text-center text-xs font-semibold rounded-xl border border-slate-200 bg-slate-50 text-slate-700 peer-checked:bg-navy-900 peer-checked:text-white peer-checked:border-navy-900 transition">
                    Social &amp; Humanitarian Impact
                  </div>
                </label>
                <label class="cursor-pointer">
                  <input type="radio" name="qPriority" value="corporate" class="peer sr-only" />
                  <div class="p-2.5 text-center text-xs font-semibold rounded-xl border border-slate-200 bg-slate-50 text-slate-700 peer-checked:bg-navy-900 peer-checked:text-white peer-checked:border-navy-900 transition">
                    Corporate &amp; ESG Growth
                  </div>
                </label>
                <label class="cursor-pointer">
                  <input type="radio" name="qPriority" value="mobility" class="peer sr-only" />
                  <div class="p-2.5 text-center text-xs font-semibold rounded-xl border border-slate-200 bg-slate-50 text-slate-700 peer-checked:bg-navy-900 peer-checked:text-white peer-checked:border-navy-900 transition">
                    Global Diplomatic Mobility
                  </div>
                </label>
              </div>
            </div>

            <button type="submit" class="w-full py-3 px-5 rounded-xl bg-navy-900 hover:bg-navy-800 text-white font-semibold text-sm shadow-md transition flex items-center justify-center gap-2">
              <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
              <span>Analyze My IR Career Fit</span>
            </button>
          </form>
        </div>

        <!-- Right Column: Personalized Career Fit Dashboard -->
        <div class="lg:col-span-7 space-y-6">
          <!-- Placeholder State Before Submission -->
          <div id="dashboardEmpty" class="bg-white rounded-2xl shadow-sm border border-slate-200 p-8 text-center">
            <div class="w-16 h-16 mx-auto rounded-2xl bg-navy-900/5 text-navy-800 flex items-center justify-center mb-4">
              <svg class="w-8 h-8 text-amber-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />
              </svg>
            </div>
            <h3 class="text-lg font-bold text-navy-900">Ready to Map Your IR Workscope</h3>
            <p class="text-sm text-slate-600 max-w-md mx-auto mt-2">
              Complete the 6-dimension diagnostic on the left—or click <strong>Auto-Fill Demo</strong>—to generate your compatibility scores across 5 real-world IR career tracks.
            </p>
            <div class="mt-6 flex flex-wrap justify-center gap-2 text-xs text-slate-500">
              <span class="px-3 py-1 rounded-full bg-slate-100">PTD / Diplomatic Service</span>
              <span class="px-3 py-1 rounded-full bg-slate-100">Think Tank Policy Analyst</span>
              <span class="px-3 py-1 rounded-full bg-slate-100">MNC Gov Relations &amp; ESG</span>
              <span class="px-3 py-1 rounded-full bg-slate-100">UN / Humanitarian Ops</span>
              <span class="px-3 py-1 rounded-full bg-slate-100">Geopolitical Risk Consulting</span>
            </div>
          </div>

          <!-- Populated Results Dashboard -->
          <div id="dashboardResults" class="hidden space-y-6 tab-fade">
            <!-- Top 3 Matching Workscopes -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6">
              <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                <div>
                  <span class="text-xs font-bold uppercase tracking-wider text-amber-600">Step 2 • Algorithmic Match</span>
                  <h3 class="text-xl font-bold text-navy-900">Top 3 Matching IR Workscopes</h3>
                </div>
                <span class="text-xs font-medium px-2.5 py-1 rounded-full bg-teal-50 text-teal-800 border border-teal-200">
                  Calibrated for UM IR Curriculum
                </span>
              </div>
              <div id="topMatchesContainer" class="space-y-4"></div>
            </div>

            <!-- Core Strengths Breakdown & 3-Step Roadmap Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <!-- Core Strengths Chart -->
              <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6">
                <h4 class="text-base font-bold text-navy-900 mb-1">IR Core Competency Profile</h4>
                <p class="text-xs text-slate-500 mb-4">Derived from your subfield, skill, and operational preference</p>
                <div id="strengthBarsContainer" class="space-y-3.5"></div>
              </div>

              <!-- Actionable 3-Step Roadmap -->
              <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6">
                <h4 class="text-base font-bold text-navy-900 mb-1">Actionable UM Career Roadmap</h4>
                <p class="text-xs text-slate-500 mb-4">Tailored next steps before graduation</p>
                <div id="roadmapStepsContainer" class="space-y-3"></div>
              </div>
            </div>

            <!-- Gemini API Deep Career Roadmap Generator -->
            <div class="bg-gradient-to-br from-navy-900 to-navy-800 text-white rounded-2xl shadow-md p-6 border border-navy-700">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div>
                  <div class="flex items-center gap-2">
                    <span class="px-2 py-0.5 rounded text-[11px] font-bold bg-amber-400 text-navy-950">GEMINI AI SYNTHESIS</span>
                    <span class="text-xs text-slate-300">Personalized Strategy</span>
                  </div>
                  <h4 class="text-lg font-bold mt-1">Need a Deeper, Custom Career Strategy?</h4>
                  <p class="text-xs sm:text-sm text-slate-300 mt-0.5">
                    Generate tailored entry-level job titles in Malaysia/ASEAN, skill-gap advice, and an interview pitch based on your exact diagnostic answers.
                  </p>
                </div>
                <button id="btnGenerateAiRoadmap" onclick="generateDeepAiRoadmap()" class="shrink-0 px-4 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-navy-950 font-bold text-sm shadow transition flex items-center justify-center gap-2">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />
                  </svg>
                  <span>Generate Deeper AI Career Roadmap</span>
                </button>
              </div>

              <!-- Loading State -->
              <div id="aiRoadmapLoading" class="hidden mt-5 pt-5 border-t border-white/10 flex items-center gap-3 text-sm text-amber-200">
                <svg class="w-5 h-5 animate-spin text-amber-400" fill="none" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z"></path>
                </svg>
                <span>Synthesizing UM IR curriculum insights and ASEAN job market pathways...</span>
              </div>

              <!-- Output Box -->
              <div id="aiRoadmapOutput" class="hidden mt-5 pt-5 border-t border-white/15 text-sm text-slate-100 leading-relaxed space-y-3"></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- TAB 2: ALUMNI PATHWAY KNOWLEDGE BASE (AI SENIOR MENTOR)             -->
    <!-- =================================================================== -->
    <section id="tab-alumni" class="hidden tab-fade">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

        <!-- Left Panel: Filterable Anonymized Alumni Directory -->
        <div class="lg:col-span-5 bg-white rounded-2xl shadow-sm border border-slate-200 p-5 flex flex-col max-h-[760px]">
          <div class="border-b border-slate-100 pb-3 mb-3">
            <div class="flex items-center justify-between">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Verified RAG Corpus</span>
              <span class="text-[11px] font-medium px-2 py-0.5 rounded bg-slate-100 text-slate-600">PDPA Anonymized</span>
            </div>
            <h2 class="text-lg font-bold text-navy-900 mt-0.5">UM IR Alumni Pathway Cards</h2>
            <p class="text-xs text-slate-500 mt-0.5">Select a sector filter or inspect how UM seniors transitioned from campus to career.</p>

            <!-- Filter Pills -->
            <div class="flex flex-wrap gap-1.5 mt-3" id="alumniFilterPills">
              <button onclick="filterAlumni('all')" data-filter="all" class="alumni-filter-btn px-2.5 py-1 rounded-lg text-xs font-semibold bg-navy-900 text-white">All (5)</button>
              <button onclick="filterAlumni('thinktank')" data-filter="thinktank" class="alumni-filter-btn px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">Think Tank</button>
              <button onclick="filterAlumni('diplomacy')" data-filter="diplomacy" class="alumni-filter-btn px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">Diplomacy/PTD</button>
              <button onclick="filterAlumni('corporate')" data-filter="corporate" class="alumni-filter-btn px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">MNC / ESG</button>
              <button onclick="filterAlumni('ngo')" data-filter="ngo" class="alumni-filter-btn px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">UN / NGO</button>
              <button onclick="filterAlumni('consulting')" data-filter="consulting" class="alumni-filter-btn px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">Risk Consulting</button>
            </div>
          </div>

          <!-- Scrollable Alumni Cards List -->
          <div id="alumniCardsList" class="space-y-3 overflow-y-auto pr-1 flex-1"></div>
        </div>

        <!-- Right Panel: Interactive AI Senior Mentor Chat -->
        <div class="lg:col-span-7 bg-white rounded-2xl shadow-sm border border-slate-200 flex flex-col h-[760px]">
          <!-- Chat Header -->
          <div class="p-5 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2 bg-slate-50/70 rounded-t-2xl">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-navy-900 text-amber-400 flex items-center justify-center font-serif font-bold text-lg shadow-sm">
                AI
              </div>
              <div>
                <h3 class="text-base font-bold text-navy-900">Ask AI Senior Mentor</h3>
                <p class="text-xs text-slate-500">Grounded in UM IR Alumni Pathways &amp; Malaysian Entry-Level Hiring Data</p>
              </div>
            </div>
            <button onclick="resetMentorChat()" class="text-xs font-semibold text-slate-500 hover:text-navy-900 px-2.5 py-1.5 rounded-lg border border-slate-200 bg-white">
              Clear Chat
            </button>
          </div>

          <!-- Chat Messages Feed -->
          <div id="mentorChatFeed" class="flex-1 p-5 overflow-y-auto space-y-4 bg-slate-50/30">
            <!-- Initial Welcome Message -->
            <div class="flex items-start gap-3">
              <div class="w-8 h-8 rounded-lg bg-navy-900 text-amber-400 flex items-center justify-center text-xs font-bold shrink-0 mt-0.5">
                AI
              </div>
              <div class="bg-white border border-slate-200 rounded-2xl rounded-tl-none p-4 shadow-sm max-w-[88%]">
                <p class="text-sm text-slate-800 leading-relaxed">
                  Salam &amp; hello! I am your <strong>UM IR AI Senior Mentor</strong>. Instead of struggling to cold-message busy graduates, ask me anything about breaking into diplomacy, policy think tanks, NGOs, or corporate government affairs.
                </p>
                <p class="text-xs text-slate-500 mt-2">
                  I ground my advice in our curated dataset of anonymized University of Malaya IR alumni (<strong>Alumni #01 – #05</strong>) and cite which senior profiles match your question.
                </p>
              </div>
            </div>
          </div>

          <!-- Pre-populated Quick Prompt Chips -->
          <div class="px-5 py-2.5 bg-slate-50 border-t border-slate-100">
            <div class="text-[11px] font-semibold text-slate-500 mb-1.5">Suggested Questions from UM IR Juniors:</div>
            <div class="flex flex-wrap gap-1.5">
              <button onclick="sendQuickPrompt('How do I prepare for Wisma Putra / PTD?')" class="text-xs px-3 py-1.5 rounded-full bg-white hover:bg-navy-900 hover:text-white text-navy-900 border border-slate-200 font-medium transition">
                How do I prepare for Wisma Putra / PTD?
              </button>
              <button onclick="sendQuickPrompt('How to land a think tank internship with no experience?')" class="text-xs px-3 py-1.5 rounded-full bg-white hover:bg-navy-900 hover:text-white text-navy-900 border border-slate-200 font-medium transition">
                How to land a think tank internship with no experience?
              </button>
              <button onclick="sendQuickPrompt('What private sector jobs hire IR graduates in Malaysia?')" class="text-xs px-3 py-1.5 rounded-full bg-white hover:bg-navy-900 hover:text-white text-navy-900 border border-slate-200 font-medium transition">
                What private sector jobs hire IR graduates in Malaysia?
              </button>
            </div>
          </div>

          <!-- Chat Input Form -->
          <form onsubmit="handleMentorChatSubmit(event)" class="p-4 border-t border-slate-200 bg-white rounded-b-2xl flex items-center gap-2">
            <input id="mentorChatInput" type="text" placeholder="Ask about PTD exams, ISIS Malaysia internships, ESG roles, or senior advice..." required class="flex-1 rounded-xl border border-slate-300 bg-slate-50 px-4 py-2.5 text-sm text-slate-800 focus:border-navy-800 focus:bg-white focus:outline-none" />
            <button id="mentorSendBtn" type="submit" class="px-4 py-2.5 rounded-xl bg-navy-900 hover:bg-navy-800 text-white font-semibold text-sm transition flex items-center gap-1.5 shrink-0">
              <span>Ask Mentor</span>
              <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3" />
              </svg>
            </button>
          </form>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- TAB 3: AIX1007 PROJECT & ETHICS INFO (FOR JUDGES & COORDINATOR)     -->
    <!-- =================================================================== -->
    <section id="tab-architecture" class="hidden tab-fade space-y-6">
      <!-- Top Summary Banner -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-slate-100 pb-5">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider text-amber-600">AIX1007 Assessment Documentation</span>
            <h2 class="text-2xl font-serif font-bold text-navy-900 mt-1">System Architecture &amp; Responsible AI Governance</h2>
            <p class="text-sm text-slate-600 mt-1">
              Designed for External Judges &amp; Department Coordinator evaluation (Taxonomy Level P2 – Manipulation &amp; A3 – Valuing).
            </p>
          </div>
          <button onclick="togglePromptInspector()" id="promptInspectorToggleBtn" class="px-4 py-2.5 rounded-xl bg-navy-900 hover:bg-navy-800 text-white text-sm font-semibold shadow-sm transition flex items-center gap-2 self-start md:self-center">
            <svg class="w-4 h-4 text-teal-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
            </svg>
            <span>Open Prompt Inspector</span>
          </button>
        </div>

        <!-- 3-Pillar Architecture Cards -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-6">
          <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 rounded-xl bg-navy-900 text-white flex items-center justify-center font-bold text-sm mb-3">01</div>
            <h3 class="font-bold text-navy-900 text-base">Deterministic Scoring Matrix</h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">
              Eliminates arbitrary LLM guessing by first computing weighted compatibility scores across 5 IR career domains using student subfields, soft skills, and operational preferences.
            </p>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 rounded-xl bg-teal-700 text-white flex items-center justify-center font-bold text-sm mb-3">02</div>
            <h3 class="font-bold text-navy-900 text-base">Anonymized Alumni RAG Corpus</h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">
              Solves the senior-access bottleneck by grounding Gemini LLM responses in structured, verified UM IR alumni career transitions—requiring explicit citation of Alumni IDs.
            </p>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 rounded-xl bg-amber-600 text-white flex items-center justify-center font-bold text-sm mb-3">03</div>
            <h3 class="font-bold text-navy-900 text-base">Generative Strategy Synthesis</h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">
              Combines structured diagnostic outputs with LLM contextualization to produce tailored Malaysian &amp; ASEAN entry-level job titles, skill-gap bridges, and UM co-curricular steps.
            </p>
          </div>
        </div>

        <!-- Collapsible Prompt Inspector Panel -->
        <div id="promptInspectorPanel" class="hidden mt-6 p-5 rounded-2xl bg-navy-950 text-slate-200 border border-navy-800 space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold uppercase tracking-wider text-amber-400">Live System Prompt Engineering (Transparency Log)</span>
            <span class="text-xs text-slate-400">Model: gemini-3-flash-preview</span>
          </div>
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 text-xs font-mono">
            <div class="bg-navy-900/90 p-4 rounded-xl border border-white/10">
              <div class="text-teal-300 font-bold mb-2">// 1. Diagnostic Career Roadmap System Prompt</div>
              <pre class="whitespace-pre-wrap text-slate-300 leading-relaxed">Role: Senior University of Malaya (UM) International Relations Career Advisor.
Task: Analyze the student's 6 diagnostic inputs and top 3 scored workscopes.
Constraints:
- Recommend 3 realistic entry-level roles in Malaysia/ASEAN.
- Identify 2 specific skill gaps and how UM courses/clubs (e.g., UM Model UN, IR Society) bridge them.
- Maintain balanced representation between public diplomacy and private-sector IR tracks.</pre>
            </div>
            <div class="bg-navy-900/90 p-4 rounded-xl border border-white/10">
              <div class="text-amber-300 font-bold mb-2">// 2. Alumni RAG Mentor System Prompt</div>
              <pre class="whitespace-pre-wrap text-slate-300 leading-relaxed">Role: UM IR AI Senior Mentor grounded strictly in the verified Alumni Pathway Corpus (Alumni #01 to #05).
Constraints:
- Ground answers in the retrieved alumni records.
- Explicitly cite [Alumni #XX] whenever referencing a pathway or tip.
- Never fabricate personal identities or confidential employer details.
- If a question falls outside the corpus, state limitations clearly.</pre>
            </div>
          </div>
        </div>
      </div>

      <!-- Responsible AI & Ethics Framework Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6">
          <h3 class="text-lg font-bold text-navy-900 mb-3 flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-teal-600"></span>
            Data Privacy &amp; Malaysia PDPA Compliance
          </h3>
          <ul class="space-y-2.5 text-sm text-slate-600">
            <li class="flex items-start gap-2">
              <span class="text-teal-600 font-bold">✓</span>
              <span><strong>De-identification:</strong> All alumni contributors are indexed strictly as <em>Alumni #01 – #05</em>; names, phone numbers, and LinkedIn URLs are stripped prior to AI ingestion.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-teal-600 font-bold">✓</span>
              <span><strong>Informed Consent:</strong> Alumni insights are collected voluntarily via structured consent forms exclusively for academic career guidance at UM.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-teal-600 font-bold">✓</span>
              <span><strong>Zero Student Data Retention:</strong> Student diagnostic inputs run in browser session memory without storing personally identifiable records.</span>
            </li>
          </ul>
        </div>

        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6">
          <h3 class="text-lg font-bold text-navy-900 mb-3 flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
            Bias Mitigation &amp; Human-in-the-Loop
          </h3>
          <ul class="space-y-2.5 text-sm text-slate-600">
            <li class="flex items-start gap-2">
              <span class="text-amber-600 font-bold">✓</span>
              <span><strong>Countering Public-Sector Bias:</strong> Traditional IR advising over-indexes on Wisma Putra (PTD). Our scoring weights private-sector ESG, MNC public policy, and risk consulting equally.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-amber-600 font-bold">✓</span>
              <span><strong>Hallucination Guardrails:</strong> The Senior Mentor uses Retrieval-Augmented Generation (RAG) prompts that require citing specific alumni cases rather than inventing generic advice.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-amber-600 font-bold">✓</span>
              <span><strong>Human Judgment:</strong> Positioned as a preliminary discovery tool to prepare students for deeper consultations with UM lecturers and career counselors.</span>
            </li>
          </ul>
        </div>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-slate-200 py-5 px-4 mt-12">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
      <div>
        <strong>IR Career Strengths &amp; Path Finder</strong> • AIX1007 AI Group Project Prototype (University of Malaya)
      </div>
      <div>
        Built with Deterministic Workscope Scoring + Gemini API RAG Synthesis
      </div>
    </div>
  </footer>

  <!-- Privacy & Ethics Modal -->
  <div id="ethicsModal" class="hidden fixed inset-0 z-50 bg-navy-950/70 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-2xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="text-lg font-bold text-navy-900">Responsible AI &amp; Data Governance Statement</h3>
        <button onclick="closeEthicsModal()" class="text-slate-400 hover:text-slate-700 p-1 rounded-lg">✕</button>
      </div>
      <div class="text-sm text-slate-600 space-y-3 leading-relaxed">
        <p>
          <strong>1. Anonymized Alumni Dataset:</strong> To protect graduate privacy under Malaysia's Personal Data Protection Act (PDPA), all senior profiles in this prototype are anonymized (Alumni #01–#05) and generalized by industry sector.
        </p>
        <p>
          <strong>2. Advisory Scope &amp; Limitations:</strong> AI-generated career roadmaps and mentor responses are informational aids. Students should verify civil service (SPA/PTD) requirements and corporate hiring criteria through official portals and UM academic advisors.
        </p>
      </div>
      <div class="pt-2 flex justify-end">
        <button onclick="closeEthicsModal()" class="px-4 py-2 rounded-xl bg-navy-900 text-white text-sm font-semibold hover:bg-navy-800">
          Understood
        </button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. VERIFIED ALUMNI PATHWAY CORPUS (PDPA ANONYMIZED RAG KNOWLEDGE BASE)
    // =========================================================================
    const ALUMNI_CORPUS = [
      {
        id: "Alumni #01",
        sector: "thinktank",
        sectorLabel: "Think Tank & Policy",
        role: "Policy Analyst",
        org: "ISIS Malaysia (Institute of Strategic & International Studies)",
        gradYear: "Class of 2023",
        entryRole: "Research Intern → Junior Policy Researcher",
        umCourses: ["Foreign Policy Analysis", "ASEAN Security & Regionalism", "Research Methodology in IR"],
        advice: "Publish 2–3 short op-eds or policy commentaries while still in Year 2 or Year 3. Think tanks value crisp 800-word policy briefs far more than long theoretical essays.",
        skills: ["Policy Brief Writing", "ASEAN Geopolitics", "Qualitative Interviewing"]
      },
      {
        id: "Alumni #02",
        sector: "diplomacy",
        sectorLabel: "Diplomacy / Public Sector",
        role: "Administrative & Diplomatic Officer (PTD)",
        org: "Ministry of Foreign Affairs (Wisma Putra)",
        gradYear: "Class of 2022",
        entryRole: "PTD Cadet (DPA) → Assistant Secretary, Bilateral Division",
        umCourses: ["Malaysian Foreign Policy", "International Law", "Diplomatic Practice & Protocol"],
        advice: "Start preparing for the SPA PSEE online psychometric/aptitude exam early, sharpen your Bahasa Melayu & English public speaking, and join Model UN to practice multilateral drafting.",
        skills: ["Multilateral Negotiation", "Diplomatic Drafting", "BM & English Fluency"]
      },
      {
        id: "Alumni #03",
        sector: "corporate",
        sectorLabel: "MNC / ESG & Gov Relations",
        role: "Public Policy & Government Relations Analyst",
        org: "Regional Cloud & Tech MNC (Kuala Lumpur)",
        gradYear: "Class of 2024",
        entryRole: "Public Policy Graduate Trainee",
        umCourses: ["International Political Economy (IPE)", "Global Governance", "Political Risk & Business"],
        advice: "Tech firms, banks, and energy MNCs urgently need IR grads who understand regulatory compliance, digital trade, and ESG frameworks. Pair your IR degree with basic Excel/data literacy.",
        skills: ["Regulatory Monitoring", "Stakeholder Engagement", "IPE & Digital Trade"]
      },
      {
        id: "Alumni #04",
        sector: "ngo",
        sectorLabel: "UN / Humanitarian NGO",
        role: "Regional Program & Protection Officer",
        org: "UNHCR / Humanitarian NGO Partner (KL)",
        gradYear: "Class of 2022",
        entryRole: "Field Protection Volunteer → Program Associate",
        umCourses: ["Human Rights in International Relations", "Migration & Refugee Studies", "Conflict Resolution"],
        advice: "Consistent volunteering with refugee learning centers or local NGOs in Klang Valley during semester breaks is the #1 differentiator when applying for UN and INGO entry-level posts.",
        skills: ["Field Operations", "Grant & Project Reporting", "Cross-Cultural Empathy"]
      },
      {
        id: "Alumni #05",
        sector: "consulting",
        sectorLabel: "Geopolitical Risk Consulting",
        role: "Southeast Asia Geopolitical Risk Analyst",
        org: "Regional Strategic Advisory Firm (KL / Singapore)",
        gradYear: "Class of 2023",
        entryRole: "Junior Due Diligence & Political Risk Analyst",
        umCourses: ["Strategic & Security Studies", "East Asian International Relations", "Quantitative Research Methods"],
        advice: "Learn how political events impact supply chains and foreign direct investment (FDI). Being able to write concise executive risk memos for corporate clients opens high-growth doors.",
        skills: ["Supply Chain Risk", "OSINT Research", "Executive Memo Writing"]
      }
    ];

    // =========================================================================
    // 2. WORKSCOPE DEFINITIONS & DETERMINISTIC SCORING ENGINE
    // =========================================================================
    const WORKSCOPE_TRACKS = {
      diplomacy: {
        title: "Diplomatic & Foreign Service Officer (PTD)",
        orgExamples: "Wisma Putra, MITI, ASEAN Secretariat, Embassies",
        summary: "Representing national interests, drafting diplomatic cables, and managing bilateral or multilateral negotiations.",
        steps: [
          "Master Bahasa Melayu & English formal drafting + diplomatic protocol.",
          "Lead UM Model UN (UMMUN) or IR Society diplomatic simulations.",
          "Target SPA PTD intake prep & internships at Wisma Putra / IDFR."
        ]
      },
      thinktank: {
        title: "Policy Analyst (Think Tanks & Research Institutes)",
        orgExamples: "ISIS Malaysia, Khazanah Research Institute (KRI), IDEAS, ISEAS",
        summary: "Conducting deep geopolitical and socio-economic research to advise policymakers and shape public discourse.",
        steps: [
          "Convert UM term papers into crisp 800-word policy briefs.",
          "Take advanced IR Research Methodology & ASEAN Regionalism electives.",
          "Apply for 3-month research internships at ISIS Malaysia or KRI in Year 2/3."
        ]
      },
      corporate: {
        title: "Corporate Government Affairs & ESG Specialist",
        orgExamples: "Tech MNCs, Petronas, Khazanah, Regional Banks & GLCs",
        summary: "Navigating regulatory shifts, government relations, trade compliance, and corporate sustainability (ESG).",
        steps: [
          "Build commercial literacy in IPE, trade tariffs, and ESG reporting.",
          "Take electives in International Political Economy & Business Ethics.",
          "Target corporate affairs / public policy graduate programs in KL."
        ]
      },
      ngo: {
        title: "Humanitarian & International NGO Program Coordinator",
        orgExamples: "UNHCR, UNICEF, MERCY Malaysia, ICRC, Regional Advocacy NGOs",
        summary: "Designing and executing grassroots humanitarian, migration, climate, and human rights programs.",
        steps: [
          "Develop grant writing, project monitoring (M&E), and field coordination skills.",
          "Enroll in Human Rights, Conflict Resolution & Migration electives.",
          "Volunteer consistently with Klang Valley refugee/community NGOs."
        ]
      },
      consulting: {
        title: "Geopolitical & Political Risk Consultant",
        orgExamples: "Control Risks, Eurasia Group, BowerGroupAsia, Big 4 Advisory",
        summary: "Advising global investors and corporations on political stability, regulatory risk, and market entry in ASEAN.",
        steps: [
          "Combine open-source intelligence (OSINT) with concise executive writing.",
          "Focus on Security Studies, East Asia, and Quantitative Methods electives.",
          "Target due-diligence or strategic advisory internships in KL/Singapore."
        ]
      }
    };

    let latestDiagnosticState = null;

    // =========================================================================
    // 3. TAB NAVIGATION & UI HELPERS
    // =========================================================================
    function switchTab(tabKey) {
      const tabs = ['diagnostic', 'alumni', 'architecture'];
      tabs.forEach(t => {
        const panel = document.getElementById(`tab-${t}`);
        const btn = document.getElementById(`tab-btn-${t}`);
        if (t === tabKey) {
          panel.classList.remove('hidden');
          btn.classList.add('bg-white', 'text-navy-900', 'shadow-sm');
          btn.classList.remove('text-slate-200', 'hover:bg-white/10');
        } else {
          panel.classList.add('hidden');
          btn.classList.remove('bg-white', 'text-navy-900', 'shadow-sm');
          btn.classList.add('text-slate-200', 'hover:bg-white/10');
        }
      });
    }

    function updateSliderLabel(val) {
      const label = document.getElementById('balanceLabel');
      const num = parseInt(val, 10);
      if (num < 35) {
        label.textContent = `Research-Heavy (${100 - num}% Desk)`;
      } else if (num > 65) {
        label.textContent = `Field & Ops Heavy (${num}% Ops)`;
      } else {
        label.textContent = `Balanced (${100 - num}/${num})`;
      }
    }

    function fillSampleProfile() {
      document.getElementById('qSubfield').value = 'ipe';
      document.getElementById('qSkill').value = 'networking';
      document.getElementById('qEnvironment').value = 'mnc';
      document.getElementById('qRegion').value = 'global_eng';
      document.getElementById('qBalance').value = 65;
      updateSliderLabel(65);
      document.querySelector('input[name="qPriority"][value="corporate"]').checked = true;
      handleDiagnosticSubmit(new Event('submit'));
    }

    function dismissBanner() {
      document.getElementById('ethicsBanner').classList.add('hidden');
    }

    function openEthicsModal() {
      document.getElementById('ethicsModal').classList.remove('hidden');
    }

    function closeEthicsModal() {
      document.getElementById('ethicsModal').classList.add('hidden');
    }

    function togglePromptInspector() {
      const panel = document.getElementById('promptInspectorPanel');
      const btn = document.getElementById('promptInspectorToggleBtn');
      const isHidden = panel.classList.contains('hidden');
      if (isHidden) {
        panel.classList.remove('hidden');
        btn.querySelector('span').textContent = 'Hide Prompt Inspector';
      } else {
        panel.classList.add('hidden');
        btn.querySelector('span').textContent = 'Open Prompt Inspector';
      }
    }

    // =========================================================================
    // 4. DIAGNOSTIC SCORING & RENDERING
    // =========================================================================
    function handleDiagnosticSubmit(e) {
      e.preventDefault();

      const subfield = document.getElementById('qSubfield').value;
      const skill = document.getElementById('qSkill').value;
      const environment = document.getElementById('qEnvironment').value;
      const region = document.getElementById('qRegion').value;
      const balance = parseInt(document.getElementById('qBalance').value, 10);
      const priority = document.querySelector('input[name="qPriority"]:checked').value;

      // Base scores out of 100
      const scores = {
        diplomacy: 48,
        thinktank: 48,
        corporate: 48,
        ngo: 48,
        consulting: 48
      };

      // Weight Q1: Subfield
      if (subfield === 'diplomacy') { scores.diplomacy += 22; scores.thinktank += 10; }
      if (subfield === 'ipe') { scores.corporate += 22; scores.consulting += 14; scores.thinktank += 8; }
      if (subfield === 'security') { scores.consulting += 22; scores.diplomacy += 14; scores.thinktank += 10; }
      if (subfield === 'governance') { scores.ngo += 24; scores.diplomacy += 12; }
      if (subfield === 'asean') { scores.thinktank += 18; scores.diplomacy += 15; scores.consulting += 12; }

      // Weight Q2: Core Soft Skill
      if (skill === 'writing') { scores.thinktank += 22; scores.consulting += 12; }
      if (skill === 'speaking') { scores.diplomacy += 22; scores.ngo += 10; }
      if (skill === 'crosscultural') { scores.ngo += 22; scores.diplomacy += 14; }
      if (skill === 'risk') { scores.consulting += 24; scores.thinktank += 12; }
      if (skill === 'networking') { scores.corporate += 22; scores.diplomacy += 12; scores.ngo += 10; }

      // Weight Q3: Environment
      if (environment === 'gov') { scores.diplomacy += 25; }
      if (environment === 'thinktank') { scores.thinktank += 25; }
      if (environment === 'ngo') { scores.ngo += 25; }
      if (environment === 'mnc') { scores.corporate += 25; }
      if (environment === 'consulting') { scores.consulting += 25; }

      // Weight Q4: Language & Region
      if (region === 'malaysia_asean') { scores.diplomacy += 10; scores.thinktank += 8; }
      if (region === 'east_asia') { scores.consulting += 10; scores.corporate += 10; }
      if (region === 'middle_east') { scores.ngo += 10; scores.diplomacy += 10; }
      if (region === 'global_eng') { scores.corporate += 12; scores.consulting += 8; }

      // Weight Q5: Research (0) vs Field Ops (100)
      if (balance <= 40) {
        scores.thinktank += 12;
        scores.consulting += 8;
      } else if (balance >= 60) {
        scores.ngo += 12;
        scores.corporate += 8;
        scores.diplomacy += 8;
      } else {
        scores.diplomacy += 6;
        scores.corporate += 6;
      }

      // Weight Q6: Priority
      if (priority === 'policy') { scores.thinktank += 12; scores.diplomacy += 10; }
      if (priority === 'impact') { scores.ngo += 15; }
      if (priority === 'corporate') { scores.corporate += 15; scores.consulting += 8; }
      if (priority === 'mobility') { scores.diplomacy += 14; scores.ngo += 8; }

      // Normalize & sort
      const ranked = Object.keys(scores)
        .map(key => ({
          key,
          pct: Math.min(98, Math.max(54, scores[key])),
          ...WORKSCOPE_TRACKS[key]
        }))
        .sort((a, b) => b.pct - a.pct);

      const top3 = ranked.slice(0, 3);

      // Compute Core Competency Dimensions
      const competencies = [
        {
          name: "Policy & Geopolitical Analysis",
          val: Math.min(96, 62 + (skill === 'writing' || skill === 'risk' ? 26 : 12) + (balance < 50 ? 8 : 0))
        },
        {
          name: "Diplomatic & Stakeholder Negotiation",
          val: Math.min(96, 60 + (skill === 'speaking' || skill === 'networking' ? 28 : 14))
        },
        {
          name: "Cross-Cultural & Regional Fluency",
          val: Math.min(95, 68 + (skill === 'crosscultural' ? 22 : 12))
        },
        {
          name: "Field & Operational Agility",
          val: Math.min(95, 48 + Math.round(balance * 0.45))
        }
      ];

      latestDiagnosticState = {
        subfield,
        skill,
        environment,
        region,
        balance,
        priority,
        top3,
        competencies
      };

      renderDiagnosticDashboard(top3, competencies);
    }

    function renderDiagnosticDashboard(top3, competencies) {
      document.getElementById('dashboardEmpty').classList.add('hidden');
      const resultsEl = document.getElementById('dashboardResults');
      resultsEl.classList.remove('hidden');

      // Reset previous AI deep roadmap output when re-running quiz
      document.getElementById('aiRoadmapOutput').classList.add('hidden');
      document.getElementById('aiRoadmapOutput').innerHTML = '';

      // 1. Render Top 3 Workscopes
      const matchesHtml = top3.map((item, idx) => {
        const badgeColors = idx === 0
          ? 'bg-amber-100 text-amber-800 border-amber-300'
          : 'bg-slate-100 text-slate-700 border-slate-200';
        const barColor = idx === 0 ? 'bg-navy-900' : idx === 1 ? 'bg-teal-700' : 'bg-amber-600';

        return `
          <div class="p-4 rounded-xl border ${idx === 0 ? 'border-navy-800/30 bg-slate-50/80' : 'border-slate-200 bg-white'}">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-1.5">
              <div class="flex items-center gap-2">
                <span class="text-xs font-bold px-2 py-0.5 rounded-md border ${badgeColors}">#${idx + 1} Fit</span>
                <h4 class="font-bold text-navy-900 text-sm sm:text-base">${item.title}</h4>
              </div>
              <span class="text-sm font-extrabold text-navy-900">${item.pct}% Match</span>
            </div>
            <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden mb-2">
              <div class="h-full ${barColor} rounded-full transition-all duration-500" style="width: ${item.pct}%"></div>
            </div>
            <p class="text-xs text-slate-600 leading-relaxed">${item.summary}</p>
            <div class="mt-2 text-[11px] font-medium text-teal-800">
              <strong>Target Employers:</strong> ${item.orgExamples}
            </div>
          </div>
        `;
      }).join('');
      document.getElementById('topMatchesContainer').innerHTML = matchesHtml;

      // 2. Render Core Strengths
      const strengthsHtml = competencies.map(c => `
        <div>
          <div class="flex justify-between text-xs font-semibold text-slate-700 mb-1">
            <span>${c.name}</span>
            <span class="text-navy-900 font-bold">${c.val}%</span>
          </div>
          <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
            <div class="h-full bg-gradient-to-r from-navy-800 to-teal-600 rounded-full" style="width: ${c.val}%"></div>
          </div>
        </div>
      `).join('');
      document.getElementById('strengthBarsContainer').innerHTML = strengthsHtml;

      // 3. Render 3-Step Roadmap for #1 Match
      const primaryTrack = top3[0];
      const stepLabels = ["Skill Focus", "UM Academic / Co-Curricular", "Target Entry Action"];
      const roadmapHtml = primaryTrack.steps.map((stepText, i) => `
        <div class="flex items-start gap-2.5 p-2.5 rounded-xl bg-slate-50 border border-slate-100">
          <span class="w-5 h-5 rounded-full bg-navy-900 text-amber-400 text-[11px] font-bold flex items-center justify-center shrink-0 mt-0.5">
            ${i + 1}
          </span>
          <div>
            <div class="text-[11px] font-bold uppercase tracking-wide text-teal-700">${stepLabels[i]}</div>
            <p class="text-xs text-slate-700 mt-0.5 leading-snug">${stepText}</p>
          </div>
        </div>
      `).join('');
      document.getElementById('roadmapStepsContainer').innerHTML = roadmapHtml;
    }

    // =========================================================================
    // 5. GEMINI API INTEGRATION (WITH EXPONENTIAL BACKOFF & GRACEFUL FALLBACK)
    // =========================================================================
    async function callGeminiWithBackoff(userPrompt, systemPrompt) {
      const apiKey = ""; // Runtime-provided API key
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

      const payload = {
        contents: [{ parts: [{ text: userPrompt }] }],
        systemInstruction: {
          parts: [{ text: systemPrompt }]
        }
      };

      const delays = [1000, 2000, 4000];
      for (let attempt = 0; attempt <= delays.length; attempt++) {
        try {
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }

          const data = await response.json();
          const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (text) return text;
          throw new Error("Empty candidate response");
        } catch (err) {
          if (attempt < delays.length) {
            await new Promise(res => setTimeout(res, delays[attempt]));
          } else {
            return null; // Trigger graceful offline fallback
          }
        }
      }
      return null;
    }

    function formatSimpleMarkdown(text) {
      return text
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/\*\*(.*?)\*\*/g, '<strong class="text-amber-300 font-semibold">$1</strong>')
        .replace(/\n\n/g, '</p><p class="mt-2">')
        .replace(/\n- /g, '<br>• ')
        .replace(/\n\* /g, '<br>• ')
        .replace(/\n/g, '<br>');
    }

    function formatChatMarkdown(text) {
      return text
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/\*\*(.*?)\*\*/g, '<strong class="text-navy-900 font-semibold">$1</strong>')
        .replace(/\[(Alumni #\d+)\]/g, '<span class="inline-flex items-center px-1.5 py-0.5 rounded text-[11px] font-bold bg-teal-100 text-teal-800 border border-teal-200">$1</span>')
        .replace(/\n\n/g, '</p><p class="mt-2">')
        .replace(/\n- /g, '<br>• ')
        .replace(/\n\* /g, '<br>• ')
        .replace(/\n/g, '<br>');
    }

    async function generateDeepAiRoadmap() {
      if (!latestDiagnosticState) return;

      const btn = document.getElementById('btnGenerateAiRoadmap');
      const loader = document.getElementById('aiRoadmapLoading');
      const output = document.getElementById('aiRoadmapOutput');

      btn.disabled = true;
      btn.classList.add('opacity-60', 'cursor-not-allowed');
      loader.classList.remove('hidden');
      output.classList.add('hidden');

      const s = latestDiagnosticState;
      const systemPrompt = `You are a Senior University of Malaya (UM) International Relations Career Advisor. Provide concise, practical, structured career advice tailored to Malaysian & ASEAN IR graduates. Use bold headings and bullet points. Keep total length under 220 words.`;

      const userPrompt = `Student Profile:
- Top #1 Career Fit: ${s.top3[0].title} (${s.top3[0].pct}%)
- #2 Career Fit: ${s.top3[1].title} (${s.top3[1].pct}%)
- Favorite Subfield: ${s.subfield}
- Core Skill: ${s.skill}
- Preferred Environment: ${s.environment}
- Regional Focus: ${s.region}
- Research vs Ops Score (0=Desk, 100=Field): ${s.balance}

Generate:
1. **3 Sample Entry-Level Job Titles** in Malaysia/ASEAN suited to this profile.
2. **Key Skill-Gap Bridge** (1 technical/practical skill to add before graduating from UM).
3. **30-Second Elevator Pitch** the student can use when networking with UM IR alumni.`;

      const aiResponse = await callGeminiWithBackoff(userPrompt, systemPrompt);

      loader.classList.add('hidden');
      output.classList.remove('hidden');
      btn.disabled = false;
      btn.classList.remove('opacity-60', 'cursor-not-allowed');

      if (aiResponse) {
        output.innerHTML = `<p>${formatSimpleMarkdown(aiResponse)}</p>`;
      } else {
        // Graceful offline fallback tailored to the top match
        const top = s.top3[0];
        output.innerHTML = `
          <div class="text-xs text-amber-300 font-semibold mb-1">Offline Advisory Mode (Pre-Calibrated UM IR Guidance)</div>
          <p><strong class="text-amber-300">1. Sample Entry-Level Roles:</strong> Junior ${top.title}, ASEAN Policy &amp; Program Associate, or Research &amp; Stakeholder Analyst at ${top.orgExamples.split(',')[0]}.</p>
          <p class="mt-2"><strong class="text-amber-300">2. Key Skill-Gap Bridge:</strong> Pair your UM IR theoretical essays with concise 1-page executive policy memos and basic data visualization (Excel/PowerBI) to stand out to Malaysian recruiters.</p>
          <p class="mt-2"><strong class="text-amber-300">3. Alumni Networking Pitch:</strong> "Hi, I'm a final-year UM IR student focusing on ${s.subfield}. My strength is ${s.skill}, and I'm exploring ${top.title} roles—could I ask two quick questions about your transition from UM?"</p>
        `;
      }
    }

    // =========================================================================
    // 6. ALUMNI DIRECTORY & AI SENIOR MENTOR CHAT (RAG)
    // =========================================================================
    function renderAlumniCards(filter = 'all') {
      const container = document.getElementById('alumniCardsList');
      const filtered = filter === 'all'
        ? ALUMNI_CORPUS
        : ALUMNI_CORPUS.filter(a => a.sector === filter);

      container.innerHTML = filtered.map(a => `
        <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/60 hover:bg-white hover:shadow-sm transition space-y-2">
          <div class="flex items-center justify-between gap-2">
            <span class="text-xs font-extrabold text-navy-900 bg-amber-100 border border-amber-300 px-2 py-0.5 rounded-md">
              ${a.id} • ${a.gradYear}
            </span>
            <span class="text-[11px] font-semibold text-teal-800 bg-teal-50 border border-teal-200 px-2 py-0.5 rounded-full">
              ${a.sectorLabel}
            </span>
          </div>
          <div>
            <h4 class="font-bold text-sm text-navy-900">${a.role}</h4>
            <p class="text-xs text-slate-600 font-medium">${a.org}</p>
          </div>
          <div class="text-[11px] text-slate-600 bg-white p-2.5 rounded-lg border border-slate-100">
            <span class="font-semibold text-navy-900">Pathway:</span> ${a.entryRole}
          </div>
          <p class="text-xs text-slate-700 italic leading-relaxed">
            "${a.advice}"
          </p>
          <div class="flex flex-wrap gap-1 pt-1">
            ${a.umCourses.map(c => `<span class="text-[10px] px-2 py-0.5 rounded bg-slate-200/70 text-slate-700 font-medium">${c}</span>`).join('')}
          </div>
          <div class="pt-1">
            <button onclick="askAboutAlumni('${a.id}', '${a.role}')" class="text-[11px] font-semibold text-navy-800 hover:text-amber-700 underline">
              Ask AI Mentor about ${a.id}'s path →
            </button>
          </div>
        </div>
      `).join('');
    }

    function filterAlumni(sector) {
      document.querySelectorAll('.alumni-filter-btn').forEach(btn => {
        if (btn.dataset.filter === sector) {
          btn.classList.add('bg-navy-900', 'text-white');
          btn.classList.remove('bg-slate-100', 'text-slate-700');
        } else {
          btn.classList.remove('bg-navy-900', 'text-white');
          btn.classList.add('bg-slate-100', 'text-slate-700');
        }
      });
      renderAlumniCards(sector);
    }

    function askAboutAlumni(alumniId, role) {
      const prompt = `What specific steps and UM courses helped ${alumniId} become a ${role}?`;
      sendQuickPrompt(prompt);
    }

    function sendQuickPrompt(questionText) {
      const input = document.getElementById('mentorChatInput');
      input.value = questionText;
      handleMentorChatSubmit(new Event('submit'));
    }

    function appendChatMessage(sender, htmlContent) {
      const feed = document.getElementById('mentorChatFeed');
      const wrapper = document.createElement('div');

      if (sender === 'user') {
        wrapper.className = 'flex items-start justify-end gap-3 tab-fade';
        wrapper.innerHTML = `
          <div class="bg-navy-900 text-white rounded-2xl rounded-tr-none px-4 py-3 shadow-sm max-w-[85%] text-sm leading-relaxed">
            ${htmlContent}
          </div>
        `;
      } else {
        wrapper.className = 'flex items-start gap-3 tab-fade';
        wrapper.innerHTML = `
          <div class="w-8 h-8 rounded-lg bg-navy-900 text-amber-400 flex items-center justify-center text-xs font-bold shrink-0 mt-0.5">
            AI
          </div>
          <div class="bg-white border border-slate-200 rounded-2xl rounded-tl-none p-4 shadow-sm max-w-[88%] text-sm text-slate-800 leading-relaxed">
            ${htmlContent}
          </div>
        `;
      }

      feed.appendChild(wrapper);
      feed.scrollTop = feed.scrollHeight;
      return wrapper;
    }

    async function handleMentorChatSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('mentorChatInput');
      const sendBtn = document.getElementById('mentorSendBtn');
      const query = input.value.trim();
      if (!query) return;

      input.value = '';
      appendChatMessage('user', query.replace(/</g, "&lt;").replace(/>/g, "&gt;"));

      sendBtn.disabled = true;
      const loadingBubble = appendChatMessage(
        'ai',
        `<span class="inline-flex items-center gap-2 text-xs text-slate-500">
          <svg class="w-4 h-4 animate-spin text-navy-900" fill="none" viewBox="0 0 24 24">
            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z"></path>
          </svg>
          Retrieving matching UM IR alumni pathways...
        </span>`
      );

      // Build grounded RAG context from ALUMNI_CORPUS
      const corpusContext = ALUMNI_CORPUS.map(a =>
        `[${a.id}] (${a.gradYear}) | Role: ${a.role} at ${a.org} | Entry Path: ${a.entryRole} | Key UM Courses: ${a.umCourses.join(', ')} | Advice: "${a.advice}"`
      ).join('\n');

      const systemPrompt = `You are the UM IR AI Senior Mentor for University of Malaya International Relations students.
Answer the student's question grounded primarily in the verified anonymized alumni knowledge base below.
Rules:
1. Always cite the relevant alumni profile using exact bracket notation like [Alumni #01] or [Alumni #02].
2. Be encouraging, realistic, and tailored to the Malaysian/ASEAN IR job market.
3. Use clear bullet points and keep responses concise (under 200 words).

ALUMNI KNOWLEDGE BASE:
${corpusContext}`;

      const responseText = await callGeminiWithBackoff(query, systemPrompt);
      loadingBubble.remove();
      sendBtn.disabled = false;

      if (responseText) {
        appendChatMessage('ai', `<p>${formatChatMarkdown(responseText)}</p>`);
      } else {
        // Intelligent keyword-based offline RAG fallback
        const qLower = query.toLowerCase();
        let fallbackHtml = '';
        if (qLower.includes('ptd') || qLower.includes('wisma') || qLower.includes('diploma')) {
          fallbackHtml = `Based on [Alumni #02] (Class of 2022, Administrative &amp; Diplomatic Officer at Wisma Putra), here is how to prepare:<br>• <strong>Exam Prep:</strong> Start practicing SPA PSEE aptitude/psychometric assessments early.<br>• <strong>UM Courses &amp; Clubs:</strong> Leverage <em>Malaysian Foreign Policy</em>, <em>International Law</em>, and Model UN to sharpen multilateral drafting.<br>• <strong>Language Edge:</strong> Maintain strong bilingual fluency in both Bahasa Melayu and English.`;
        } else if (qLower.includes('think tank') || qLower.includes('isis') || qLower.includes('internship')) {
          fallbackHtml = `According to [Alumni #01] (Policy Analyst at ISIS Malaysia), you do not need prior corporate experience to land a think tank internship:<br>• <strong>Build a Writing Portfolio:</strong> Turn your UM IR essays into 2–3 crisp 800-word policy commentaries.<br>• <strong>Highlight Core Modules:</strong> Emphasize <em>Research Methodology in IR</em> and <em>ASEAN Security</em>.<br>• <strong>Apply Early:</strong> Submit a short writing sample directly alongside your CV for 3-month research internships.`;
        } else {
          fallbackHtml = `UM IR graduates thrive across both public and private sectors:<br>• <strong>Tech &amp; Corporate Gov Relations:</strong> [Alumni #03] joined a regional Tech MNC by pairing <em>International Political Economy (IPE)</em> with regulatory &amp; ESG analysis.<br>• <strong>Geopolitical Risk Consulting:</strong> [Alumni #05] advises firms on ASEAN supply chain risks using OSINT and concise executive memos.<br>• <strong>Humanitarian &amp; UN Roles:</strong> [Alumni #04] transitioned via consistent Klang Valley NGO volunteering.`;
        }
        appendChatMessage('ai', fallbackHtml);
      }
    }

    function resetMentorChat() {
      const feed = document.getElementById('mentorChatFeed');
      feed.innerHTML = `
        <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-lg bg-navy-900 text-amber-400 flex items-center justify-center text-xs font-bold shrink-0 mt-0.5">AI</div>
          <div class="bg-white border border-slate-200 rounded-2xl rounded-tl-none p-4 shadow-sm max-w-[88%]">
            <p class="text-sm text-slate-800 leading-relaxed">
              Chat cleared. Ask another question about UM IR career tracks, internships, or senior experiences ([Alumni #01] – [Alumni #05]).
            </p>
          </div>
        </div>
      `;
    }

    // Initialize default Alumni Cards on page load
    window.addEventListener('DOMContentLoaded', () => {
      renderAlumniCards('all');
    });
  </script>
</body>
</html>
