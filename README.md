<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Modern Projects Management Software — CBPF-ETH-26-S-INGO-41155</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js, SheetJS (XLSX), and Lucide Icons -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Geist+Mono:wght@400;500;600&family=Geist:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-canvas: #f6f7f9;
      --bg-sidebar: #0f1012;
      --bg-card: #ffffff;
      --accent: #ff4f00;
      --accent-soft: rgba(255, 79, 0, 0.1);
      --border: #e5e7eb;
      --text-main: #111827;
      --text-muted: #6b7280;
    }
    * { box-sizing: border-box; }
    body {
      font-family: 'Geist', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-canvas);
      color: var(--text-main);
      margin: 0;
      overflow-x: hidden;
    }
    .font-mono-tech {
      font-family: 'Geist Mono', ui-monospace, SFMono-Regular, monospace;
      font-variant-numeric: tabular-nums;
    }
    .sidebar {
      background-color: var(--bg-sidebar);
      color: #d1d5db;
    }
    .nav-item.active {
      background: linear-gradient(90deg, rgba(255, 79, 0, 0.22), rgba(255, 79, 0, 0.04));
      color: #ffffff;
      border-left: 3px solid var(--accent);
    }
    .nav-item:hover:not(.active) {
      background-color: rgba(255, 255, 255, 0.06);
      color: #ffffff;
    }
    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 14px;
    }
    .btn-accent {
      background-color: var(--accent);
      color: #fff;
    }
    .btn-accent:hover {
      background-color: #e64700;
    }
    .scrollbar-thin::-webkit-scrollbar { width: 6px; height: 6px; }
    .scrollbar-thin::-webkit-scrollbar-thumb { background: rgba(107, 114, 128, 0.35); border-radius: 999px; }
    .scrollbar-thin::-webkit-scrollbar-track { background: transparent; }

    #sidebarDrawer { transition: transform 0.22s ease; }
    @media (max-width: 1023px) {
      #sidebarDrawer.closed { transform: translateX(-100%); }
      #sidebarDrawer.open { transform: translateX(0); }
    }

    @media print {
      #sidebarDrawer, #topBar, #toastContainer, #modalBackdrop, #confirmBackdrop, #authGate, .no-print {
        display: none !important;
      }
      #mainScroll { overflow: visible !important; padding: 0 !important; }
      .card { box-shadow: none !important; break-inside: avoid; }
    }
  </style>
</head>
<body class="h-screen flex overflow-hidden">

  <!-- Mobile Backdrop -->
  <div id="mobileOverlay" onclick="toggleDrawer(false)" class="fixed inset-0 bg-black/50 z-30 hidden lg:hidden"></div>

  <!-- Dark Sidebar (#0f1012) -->
  <aside id="sidebarDrawer" class="sidebar closed lg:translate-x-0 fixed lg:static inset-y-0 left-0 z-40 w-72 flex flex-col shrink-0 border-r border-white/10">
    <div class="p-4 border-b border-white/10 flex items-center justify-between gap-2">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-[#ff4f00] flex items-center justify-center text-white font-bold shrink-0">
          <i data-lucide="layers" class="w-5 h-5"></i>
        </div>
        <div class="min-w-0">
          <div class="text-sm font-semibold text-white truncate">MPMS · CBPF</div>
          <div class="text-[11px] font-mono-tech text-orange-400 truncate">ETH-26-S-INGO-41155</div>
        </div>
      </div>
      <button onclick="toggleDrawer(false)" class="lg:hidden p-1.5 rounded-lg text-gray-400 hover:text-white hover:bg-white/10" aria-label="Close navigation">
        <i data-lucide="x" class="w-4 h-4"></i>
      </button>
    </div>

    <div class="px-3 py-2.5 border-b border-white/10">
      <div class="relative">
        <i data-lucide="search" class="w-3.5 h-3.5 text-gray-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
        <input id="moduleSearch" oninput="renderNav()" type="text" placeholder="Filter 42 modules..."
          class="w-full pl-8 pr-3 py-1.5 text-xs rounded-lg bg-white/5 text-white placeholder-gray-400 border border-white/10 focus:outline-none focus:border-[#ff4f00]" />
      </div>
    </div>

    <nav id="navList" class="flex-1 overflow-y-auto scrollbar-thin py-2 px-2 space-y-0.5"></nav>

    <div class="p-3 border-t border-white/10 space-y-2 text-xs">
      <div class="flex items-center justify-between text-gray-400">
        <span class="flex items-center gap-1.5">
          <span id="syncDot" class="w-2 h-2 rounded-full bg-emerald-400"></span>
          <span id="syncStatusLabel">Offline-Ready</span>
        </span>
        <span id="periodBadge" class="font-mono-tech text-[10px] px-1.5 py-0.5 rounded bg-white/10 text-gray-200">2026-Q4</span>
      </div>
      <div class="flex items-center justify-between gap-2">
        <button onclick="openAuthGate()" class="flex-1 py-1.5 px-2.5 rounded-lg bg-white/10 hover:bg-white/15 text-white font-medium truncate text-left flex items-center gap-1.5">
          <i data-lucide="user-check" class="w-3.5 h-3.5 text-orange-400 shrink-0"></i>
          <span id="currentUserLabel" class="truncate">Mohammed Sultan Tura</span>
        </button>
        <button onclick="exportBackupJSON()" title="Export JSON Backup" class="p-1.5 rounded-lg bg-white/10 hover:bg-white/15 text-gray-200" aria-label="Export JSON Backup">
          <i data-lucide="download" class="w-3.5 h-3.5"></i>
        </button>
      </div>
    </div>
  </aside>

  <!-- Main Workspace -->
  <div class="flex-1 flex flex-col min-w-0 h-screen">
    <header id="topBar" class="h-14 bg-white border-b border-gray-200 px-4 lg:px-6 flex items-center justify-between gap-3 shrink-0">
      <div class="flex items-center gap-3 min-w-0">
        <button onclick="toggleDrawer(true)" class="lg:hidden p-2 rounded-lg border border-gray-200 text-gray-700 hover:bg-gray-50" aria-label="Open navigation">
          <i data-lucide="menu" class="w-4 h-4"></i>
        </button>
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <h1 id="pageTitle" class="text-sm sm:text-base font-semibold text-gray-900 truncate">Executive Dashboard</h1>
            <span id="pageCategoryChip" class="hidden sm:inline-flex text-[11px] font-medium px-2 py-0.5 rounded-full bg-orange-50 text-[#ff4f00] border border-orange-200">Core</span>
          </div>
          <p id="pageSubtitle" class="text-[11px] text-gray-500 truncate">Imagine1day, AISDA &amp; NRC · Zayi Woreda, Kamashi Zone, Benishangul-Gumuz</p>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <select id="reportingPeriodSelect" onchange="changeReportingPeriod(this.value)"
          class="text-xs border border-gray-200 rounded-lg px-2.5 py-1.5 bg-gray-50 font-mono-tech focus:outline-none focus:border-[#ff4f00]">
          <option value="2026-Q1">2026-Q1</option>
          <option value="2026-Q2">2026-Q2</option>
          <option value="2026-Q3">2026-Q3</option>
          <option value="2026-Q4" selected>2026-Q4</option>
        </select>
        <button onclick="window.print()" class="hidden sm:inline-flex items-center gap-1.5 text-xs px-3 py-1.5 rounded-lg border border-gray-200 hover:bg-gray-50 text-gray-700">
          <i data-lucide="printer" class="w-3.5 h-3.5"></i> Print
        </button>
        <button onclick="resetDemoBaseline()" class="inline-flex items-center gap-1.5 text-xs px-3 py-1.5 rounded-lg btn-accent font-medium">
          <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
          <span class="hidden sm:inline">Reset Baseline</span>
        </button>
      </div>
    </header>

    <main id="mainScroll" class="flex-1 overflow-y-auto scrollbar-thin p-4 lg:p-6 space-y-5">
      <div id="viewContainer" class="max-w-[1440px] mx-auto space-y-5"></div>
    </main>
  </div>

  <!-- CRUD Modal -->
  <div id="modalBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl border border-gray-200 w-full max-w-xl max-h-[90vh] flex flex-col shadow-xl">
      <div class="px-5 py-4 border-b border-gray-200 flex items-center justify-between">
        <h3 id="modalTitle" class="text-sm font-semibold text-gray-900">Record</h3>
        <button type="button" onclick="closeModal()" class="p-1 rounded-lg hover:bg-gray-100 text-gray-500" aria-label="Close modal">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <form id="modalForm" class="p-5 overflow-y-auto space-y-3 text-sm"></form>
      <div class="px-5 py-3.5 border-t border-gray-200 flex justify-end gap-2 bg-gray-50 rounded-b-2xl">
        <button type="button" onclick="closeModal()" class="px-4 py-1.5 rounded-lg border border-gray-300 text-gray-700 text-xs font-medium hover:bg-white">Cancel</button>
        <button type="submit" form="modalForm" class="px-4 py-1.5 rounded-lg btn-accent text-xs font-medium">Save Record</button>
      </div>
    </div>
  </div>

  <!-- Confirm Modal -->
  <div id="confirmBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl border border-gray-200 w-full max-w-sm p-5 shadow-xl space-y-4">
      <div class="flex items-start gap-3">
        <div class="w-9 h-9 rounded-full bg-orange-100 text-[#ff4f00] flex items-center justify-center shrink-0">
          <i data-lucide="alert-triangle" class="w-4 h-4"></i>
        </div>
        <div>
          <h3 id="confirmTitle" class="text-sm font-semibold text-gray-900">Confirm Action</h3>
          <p id="confirmMessage" class="text-xs text-gray-600 mt-1">Are you sure?</p>
        </div>
      </div>
      <div class="flex justify-end gap-2">
        <button type="button" id="confirmCancelBtn" class="px-3.5 py-1.5 rounded-lg border border-gray-300 text-xs font-medium text-gray-700 hover:bg-gray-50">Cancel</button>
        <button type="button" id="confirmOkBtn" class="px-3.5 py-1.5 rounded-lg btn-accent text-xs font-medium">Confirm</button>
      </div>
    </div>
  </div>

  <!-- Auth Gate Overlay -->
  <div id="authGate" class="fixed inset-0 bg-[#0f1012]/85 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl border border-gray-200 w-full max-w-md p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-[#ff4f00] flex items-center justify-center text-white">
            <i data-lucide="shield-check" class="w-5 h-5"></i>
          </div>
          <div>
            <h2 class="text-base font-semibold text-gray-900">CBPF Consortium Sign-In</h2>
            <p class="text-xs text-gray-500">ETH-26-S-INGO-41155 · Offline &amp; Demo Ready</p>
          </div>
        </div>
        <button type="button" onclick="closeAuthGate()" class="p-1 rounded-lg hover:bg-gray-100 text-gray-500" aria-label="Close sign in">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <div class="space-y-2.5 text-xs">
        <label class="block font-medium text-gray-700">Email / Consortium Account</label>
        <input id="authEmail" type="email" value="mohammedscho2023@gmail.com" class="w-full px-3 py-2 rounded-lg border border-gray-300" />
        <label class="block font-medium text-gray-700">Role</label>
        <select id="authRole" class="w-full px-3 py-2 rounded-lg border border-gray-300">
          <option value="Admin">Consortium Admin (Full Access)</option>
          <option value="MEAL Lead">MEAL Lead (LogFrame, Distributions, Audits)</option>
          <option value="Finance Officer">Finance Officer (Budget, BVA, Procurement)</option>
          <option value="Field Coordinator">Field Coordinator (Distributions, EMIS, GPS)</option>
        </select>
      </div>
      <div class="flex gap-2 pt-2">
        <button type="button" onclick="demoBypassAuth()" class="flex-1 py-2 rounded-lg btn-accent text-xs font-semibold">Continue as Owner Admin</button>
        <button type="button" onclick="submitAuthGate()" class="px-4 py-2 rounded-lg border border-gray-300 text-xs font-medium text-gray-700 hover:bg-gray-50">Sign In</button>
      </div>
    </div>
  </div>

  <!-- Toast Container -->
  <div id="toastContainer" class="fixed bottom-4 right-4 z-[60] flex flex-col gap-2 max-w-sm"></div>

  <script>
    /* =========================================================================
       1. CONSTANTS & 42 MODULE DEFINITIONS
       ========================================================================= */
    const STORAGE_KEY = 'MPMS_CBPF_ETH_26_S_INGO_41155_V2';
    const MONTHS = ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
    const SECTORS = ['Education','Protection','WASH','Health & Nutrition','Shelter & NFI','MPCA / CVA'];

    const MODULES = [
      { id: 'dashboard', label: 'Executive Dashboard', cat: 'Core', icon: 'layout-dashboard' },
      { id: 'projects', label: 'Projects & Partners', cat: 'Core', icon: 'briefcase' },
      { id: 'logframe', label: 'LogFrame & Indicators', cat: 'MEAL', icon: 'target' },
      { id: 'workplan', label: 'Workplan & Gantt', cat: 'Planning', icon: 'gantt-chart' },
      { id: 'milestones', label: 'Planning & Milestones', cat: 'Planning', icon: 'flag' },
      { id: 'budget', label: 'Budget & BVA', cat: 'Finance', icon: 'wallet' },
      { id: 'sectors', label: 'Sector & Cross-Cutting', cat: 'MEAL', icon: 'pie-chart' },
      { id: 'beneficiaries', label: 'Beneficiary Targets & Reach', cat: 'MEAL', icon: 'users' },
      { id: 'staff', label: 'Staff Roster & LOE', cat: 'Ops', icon: 'user-cog' },
      { id: 'inventory', label: 'Parts, Kits & Inventory', cat: 'Logistics', icon: 'package' },
      { id: 'cva_5w', label: '5W, CVA & PDM', cat: 'MEAL', icon: 'map-pin' },
      { id: 'reports_periodic', label: 'Periodic Reports', cat: 'Reporting', icon: 'file-clock' },
      { id: 'distributions', label: 'Distributions', cat: 'Logistics', icon: 'truck' },
      { id: 'documents', label: 'Project Documents', cat: 'Docs', icon: 'folder-open' },
      { id: 'users', label: 'Users & Access', cat: 'Admin', icon: 'shield' },
      { id: 'agile', label: 'Agile Board, Sprints & RAID', cat: 'Planning', icon: 'kanban' },
      { id: 'analytics', label: 'Analytics & Insights', cat: 'MEAL', icon: 'trending-up' },
      { id: 'report_builder', label: 'Report Builder', cat: 'Reporting', icon: 'file-spreadsheet' },
      { id: 'import_excel', label: 'Import Projects (Excel)', cat: 'Data', icon: 'upload-cloud' },
      { id: 'asr_students', label: 'ASR Student Profiles', cat: 'Education', icon: 'graduation-cap' },
      { id: 'registration', label: 'Pre-Primary & Primary Reg.', cat: 'Education', icon: 'clipboard-check' },
      { id: 'formats', label: 'Customize Formats', cat: 'Admin', icon: 'sliders' },
      { id: 'library', label: 'Resource Library', cat: 'Docs', icon: 'book-open' },
      { id: 'upload_center', label: 'Upload Center', cat: 'Data', icon: 'file-up' },
      { id: 'calendar', label: 'Operational Calendar', cat: 'Planning', icon: 'calendar' },
      { id: 'audit', label: 'Audit & Compliance', cat: 'Governance', icon: 'clipboard-list' },
      { id: 'admin_center', label: 'Admin Center', cat: 'Admin', icon: 'settings' },
      { id: 'support', label: 'Support Desk', cat: 'Ops', icon: 'life-buoy' },
      { id: 'approvals', label: 'Approvals Workflow', cat: 'Governance', icon: 'check-circle-2' },
      { id: 'procurement', label: 'Procurement Tracker', cat: 'Logistics', icon: 'shopping-cart' },
      { id: 'assets', label: 'Assets & Stock', cat: 'Logistics', icon: 'boxes' },
      { id: 'data_control', label: 'Data Entry Control', cat: 'Data', icon: 'database' },
      { id: 'ai_assistant', label: 'AI Assistant', cat: 'Intelligence', icon: 'sparkles' },
      { id: 'comms', label: 'Communications Hub', cat: 'Ops', icon: 'message-square' },
      { id: 'data_collection', label: 'Free Data Collection Hub', cat: 'Data', icon: 'clipboard-list' },
      { id: 'social_hub', label: 'Social & Messaging Hub', cat: 'Ops', icon: 'share-2' },
      { id: 'backup_sync', label: 'Backup & Sync', cat: 'Admin', icon: 'refresh-cw' },
      { id: 'cloud_deploy', label: 'Cloud Storage & Deploy', cat: 'Admin', icon: 'cloud-upload' },
      { id: 'narrative_reader', label: 'Narrative Reader', cat: 'Reporting', icon: 'book-text' },
      { id: 'system_builder', label: 'System Builder', cat: 'Admin', icon: 'wrench' },
      { id: 'emis', label: 'Education EMIS', cat: 'Education', icon: 'school' },
      { id: 'gps', label: 'GPS & Locations', cat: 'MEAL', icon: 'compass' },
      { id: 'sadd', label: 'SADD Disaggregation', cat: 'MEAL', icon: 'bar-chart-3' },
      { id: 'proposal_toc', label: 'Proposal Studio (ToC)', cat: 'Planning', icon: 'git-branch' },
      { id: 'donors', label: 'Donors & Results Frameworks', cat: 'Governance', icon: 'award' }
    ];

    const SHEET_HINTS = {
      projects: ['project_code', 'title', 'donor', 'budget_usd', 'woreda'],
      partners: ['partner_code', 'name', 'role', 'allocation_usd'],
      logframe: ['code', 'sector', 'indicator', 'baseline', 'target', 'actual'],
      workplan: ['code', 'activity', 'partner', 'start_month', 'end_month', 'status'],
      budget: ['code', 'category', 'line_item', 'budget_usd', 'actual_usd', 'committed_usd'],
      beneficiaries: ['group', 'sector', 'male', 'female', 'pwd', 'target'],
      staff: ['code', 'role', 'partner', 'loe_pct', 'monthly_cost_usd'],
      inventory: ['sku', 'item_name', 'unit', 'stock_qty', 'unit_cost_usd']
    };

    const IMPORT_TARGETS = [
      { key: 'projects', label: 'Projects' },
      { key: 'partners', label: 'Consortium Partners' },
      { key: 'logframe', label: 'LogFrame Indicators' },
      { key: 'workplan', label: 'Workplan Activities' },
      { key: 'budget', label: 'Budget Lines' },
      { key: 'beneficiaries', label: 'Beneficiary Targets' },
      { key: 'staff', label: 'Staff Roster' },
      { key: 'inventory', label: 'Inventory & Kits' }
    ];

    /* =========================================================================
       2. BASELINE DATABASE (CBPF-ETH-26-S-INGO-41155)
       ========================================================================= */
    function createInitialDatabase() {
      const indicators = [];
      const sectorTargets = [
        { s: 'Education', n: 8, base: 'EiE' },
        { s: 'Protection', n: 7, base: 'CP' },
        { s: 'WASH', n: 7, base: 'WASH' },
        { s: 'Health & Nutrition', n: 6, base: 'HN' },
        { s: 'Shelter & NFI', n: 6, base: 'SNFI' },
        { s: 'MPCA / CVA', n: 6, base: 'CVA' }
      ];
      let idx = 1;
      sectorTargets.forEach(st => {
        for (let i = 1; i <= st.n; i++) {
          const target = 250 * i + idx * 45;
          const actual = Math.round(target * (0.42 + ((idx * 7) % 35) / 100));
          indicators.push({
            id: `IND-${String(idx).padStart(2, '0')}`,
            code: `${st.base}.${i}`,
            sector: st.s,
            title: `${st.s} Output/Outcome Indicator ${i} — Zayi Woreda`,
            baseline: 0,
            target,
            actual,
            unit: i % 2 === 0 ? 'Individuals' : 'Units',
            verification: 'Attendance / PDM / Distribution Ledger',
            lead: idx % 3 === 0 ? 'NRC' : idx % 2 === 0 ? 'AISDA' : 'Imagine1day'
          });
          idx++;
        }
      });

      const activities = [];
      for (let i = 1; i <= 48; i++) {
        const startM = ((i - 1) % 10);
        const span = 2 + (i % 3);
        const months = MONTHS.map((_, mIdx) => mIdx >= startM && mIdx < Math.min(12, startM + span) ? 1 : 0);
        const progress = i <= 18 ? 100 : i <= 34 ? 55 + ((i * 5) % 35) : (i * 7) % 40;
        activities.push({
          id: `ACT-${String(i).padStart(2, '0')}`,
          code: `WP-${String(i).padStart(2, '0')}`,
          title: `Activity ${i}: ${SECTORS[i % SECTORS.length]} Field Delivery — Kebele ${(i % 8) + 1}`,
          partner: i % 3 === 0 ? 'NRC' : i % 2 === 0 ? 'AISDA' : 'Imagine1day',
          months,
          progress,
          status: progress === 100 ? 'Completed' : progress > 0 ? 'In Progress' : 'Planned'
        });
      }

      const catDefs = [
        { cat: 'A. Staff & Personnel', count: 7, share: 0.24 },
        { cat: 'B. Supplies & Materials', count: 8, share: 0.26 },
        { cat: 'C. Equipment & Kits', count: 6, share: 0.11 },
        { cat: 'D. Contractual Services', count: 6, share: 0.09 },
        { cat: 'E. Travel & Field Ops', count: 6, share: 0.08 },
        { cat: 'F. Transfers & Grants (CVA)', count: 5, share: 0.09 },
        { cat: 'G. General Operating', count: 5, share: 0.06 },
        { cat: 'PSC (7% Indirect)', count: 1, share: 0.07 }
      ];
      const TOTAL_BUDGET = 500000.03;
      const budgetLines = [];
      let bIdx = 1;
      let runningBudget = 0;
      catDefs.forEach((cd, cIdx) => {
        const catTotal = cIdx === catDefs.length - 1
          ? +(TOTAL_BUDGET - runningBudget).toFixed(2)
          : +(TOTAL_BUDGET * cd.share).toFixed(2);
        let catUsed = 0;
        for (let j = 0; j < cd.count; j++) {
          const isLast = j === cd.count - 1;
          const lineBudget = isLast
            ? +(catTotal - catUsed).toFixed(2)
            : +(catTotal / cd.count).toFixed(2);
          catUsed += lineBudget;
          runningBudget += lineBudget;
          const pctSpend = cd.cat.startsWith('PSC') ? 0.62 : 0.48 + ((bIdx * 3) % 32) / 100;
          const actual = +(lineBudget * Math.min(0.95, pctSpend)).toFixed(2);
          const committed = +(lineBudget * 0.11).toFixed(2);
          budgetLines.push({
            id: `BL-${String(bIdx).padStart(2, '0')}`,
            code: `${cd.cat.slice(0, 1)}.${j + 1}`,
            category: cd.cat,
            lineItem: `${cd.cat} — Line ${j + 1}`,
            sector: SECTORS[bIdx % SECTORS.length],
            partner: bIdx % 3 === 0 ? 'NRC' : bIdx % 2 === 0 ? 'AISDA' : 'Imagine1day',
            budget: lineBudget,
            actual,
            committed
          });
          bIdx++;
        }
      });

      const staff = [
        { id: 'ST-1', code: 'A.1', name: 'Alemu Tadesse', role: 'Consortium Team Leader', partner: 'Imagine1day', loe: 100, monthlyCost: 3400 },
        { id: 'ST-2', code: 'A.2', name: 'Selamawit Bekele', role: 'MEAL Coordinator', partner: 'Imagine1day', loe: 100, monthlyCost: 2650 },
        { id: 'ST-3', code: 'A.3', name: 'Dawit Kebede', role: 'Finance & Grants Manager', partner: 'Imagine1day', loe: 80, monthlyCost: 2400 },
        { id: 'ST-4', code: 'A.4', name: 'Hanna Mekonnen', role: 'Education in Emergencies Specialist', partner: 'AISDA', loe: 100, monthlyCost: 2250 },
        { id: 'ST-5', code: 'A.5', name: 'Yonas Girma', role: 'WASH & Shelter Engineer', partner: 'NRC', loe: 100, monthlyCost: 2500 },
        { id: 'ST-6', code: 'A.6', name: 'Meron Hailu', role: 'Protection & Gender Officer', partner: 'AISDA', loe: 100, monthlyCost: 1950 },
        { id: 'ST-7', code: 'A.7', name: 'Bereket Wolde', role: 'Logistics & Supply Chain Lead', partner: 'NRC', loe: 90, monthlyCost: 2100 },
        { id: 'ST-8', code: 'A.8', name: 'Tigist Abebe', role: 'CVA & Accountability Officer', partner: 'NRC', loe: 100, monthlyCost: 1850 },
        { id: 'ST-9', code: 'FP-1', name: 'Zayi Woreda Focal Point', role: 'Government Liaison Focal Point', partner: 'AISDA', loe: 50, monthlyCost: 900 }
      ];

      const inventory = [
        { id: 'INV-01', sku: 'KIT-EDU-01', name: 'School-in-a-Box Kit', unit: 'Kit', stock: 120, distributed: 85, unitCost: 290, partner: 'Imagine1day' },
        { id: 'INV-02', sku: 'KIT-EDU-02', name: 'Student Learning Pack (Primary)', unit: 'Pack', stock: 4200, distributed: 3150, unitCost: 14, partner: 'Imagine1day' },
        { id: 'INV-03', sku: 'KIT-EDU-03', name: 'ECD Play & Numeracy Set', unit: 'Set', stock: 95, distributed: 60, unitCost: 165, partner: 'AISDA' },
        { id: 'INV-04', sku: 'KIT-WSH-01', name: 'Jerrycan 20L Collapsible', unit: 'Piece', stock: 2600, distributed: 1980, unitCost: 9, partner: 'NRC' },
        { id: 'INV-05', sku: 'KIT-WSH-02', name: 'Household Hygiene Kit', unit: 'Kit', stock: 1400, distributed: 920, unitCost: 28, partner: 'NRC' },
        { id: 'INV-06', sku: 'KIT-WSH-03', name: 'AquaTabs Water Purification Box', unit: 'Box', stock: 3100, distributed: 2240, unitCost: 4.5, partner: 'AISDA' },
        { id: 'INV-07', sku: 'KIT-SHL-01', name: 'Emergency Tarpaulin 4x6m', unit: 'Sheet', stock: 1100, distributed: 780, unitCost: 34, partner: 'NRC' },
        { id: 'INV-08', sku: 'KIT-SHL-02', name: 'Thermal Blankets Bundle', unit: 'Bundle', stock: 1850, distributed: 1310, unitCost: 18, partner: 'NRC' },
        { id: 'INV-09', sku: 'KIT-PRT-01', name: 'Child-Friendly Space Recreation Kit', unit: 'Kit', stock: 45, distributed: 32, unitCost: 420, partner: 'AISDA' },
        { id: 'INV-10', sku: 'KIT-PRT-02', name: 'Dignity Kit (Women & Girls)', unit: 'Kit', stock: 1250, distributed: 890, unitCost: 22, partner: 'AISDA' },
        { id: 'INV-11', sku: 'KIT-HLT-01', name: 'MUAC Screening Tape Pack', unit: 'Pack', stock: 320, distributed: 240, unitCost: 12, partner: 'Imagine1day' },
        { id: 'INV-12', sku: 'KIT-HLT-02', name: 'ORS & Zinc Supplement Carton', unit: 'Carton', stock: 180, distributed: 110, unitCost: 75, partner: 'AISDA' },
        { id: 'INV-13', sku: 'KIT-SOL-01', name: 'Solar Lantern Lamp', unit: 'Unit', stock: 760, distributed: 510, unitCost: 26, partner: 'NRC' },
        { id: 'INV-14', sku: 'KIT-MAT-01', name: 'Sleeping Mat Woven', unit: 'Piece', stock: 1500, distributed: 1020, unitCost: 15, partner: 'NRC' }
      ];

      const cvaTranches = [
        { id: 'CVA-1', tranche: 'Tranche 1 (Emergency MPCA)', households: 950, amountPerHhUsd: 120, disbursedUsd: 102600, status: 'Verified', kebeles: 'Zayi 01, 02, 03' },
        { id: 'CVA-2', tranche: 'Tranche 2 (Recovery Top-Up)', households: 950, amountPerHhUsd: 80, disbursedUsd: 45600, status: 'In Progress', kebeles: 'Zayi 04, 05, 06' }
      ];

      return {
        meta: {
          projectCode: 'CBPF-ETH-26-S-INGO-41155',
          period: '2026-Q4',
          user: { name: 'Mohammed Sultan Tura', email: 'mohammedscho2023@gmail.com', role: 'Admin' },
          lastUpdated: new Date().toISOString()
        },
        projects: [
          {
            id: 'PRJ-01',
            code: 'CBPF-ETH-26-S-INGO-41155',
            title: 'Multi-Sectoral Integrated Lifesaving & EiE Response',
            donor: 'Ethiopia Humanitarian Fund (CBPF / OCHA)',
            region: 'Benishangul-Gumuz',
            zone: 'Kamashi Zone',
            woreda: 'Zayi Woreda',
            budgetUsd: 500000.03,
            directTargets: 28927,
            indirectTargets: 18700,
            status: 'Active'
          }
        ],
        partners: [
          { id: 'PT-1', code: 'LEAD', name: 'Imagine1day', role: 'Lead / Consortium Management & EiE', allocationUsd: 195000.03, focal: 'Alemu Tadesse' },
          { id: 'PT-2', code: 'P-02', name: 'AISDA', role: 'Implementing Partner — Protection, CP & ECD', allocationUsd: 135000.00, focal: 'Hanna Mekonnen' },
          { id: 'PT-3', code: 'P-03', name: 'NRC', role: 'Implementing Partner — WASH, Shelter & CVA', allocationUsd: 170000.00, focal: 'Yonas Girma' }
        ],
        indicators,
        activities,
        budgetLines,
        beneficiaries: [
          { id: 'BEN-1', group: 'Children (5–17 yrs)', sector: 'Education', male: 7420, female: 7180, pwd: 610, target: 15200, reached: 11340 },
          { id: 'BEN-2', group: 'Adults (18–59 yrs)', sector: 'MPCA / CVA', male: 4100, female: 5320, pwd: 390, target: 9600, reached: 7410 },
          { id: 'BEN-3', group: 'Older Persons (60+)', sector: 'Shelter & NFI', male: 980, female: 1247, pwd: 280, target: 2327, reached: 1780 },
          { id: 'BEN-4', group: 'Under-5 Children', sector: 'Health & Nutrition', male: 910, female: 890, pwd: 95, target: 1800, reached: 1390 }
        ],
        staff,
        inventory,
        cvaTranches,
        distributions: [
          { id: 'DST-01', date: '2026-10-14', kebele: 'Zayi 01', item: 'Student Learning Pack (Primary)', qty: 950, partner: 'Imagine1day', verified: true, recipient: 'Primary Cluster A' },
          { id: 'DST-02', date: '2026-11-03', kebele: 'Zayi 02', item: 'Jerrycan 20L Collapsible', qty: 640, partner: 'NRC', verified: true, recipient: 'IDP Households' },
          { id: 'DST-03', date: '2026-11-22', kebele: 'Zayi 03', item: 'Dignity Kit (Women & Girls)', qty: 410, partner: 'AISDA', verified: false, recipient: 'Women Support Group' }
        ],
        documents: [
          { id: 'DOC-1', name: 'CBPF_Grant_Agreement_41155.pdf', category: 'Grant', owner: 'Imagine1day', updated: '2026-08-12', size: '2.4 MB' },
          { id: 'DOC-2', name: 'Zayi_Woreda_Needs_Assessment.xlsx', category: 'MEAL', owner: 'AISDA', updated: '2026-09-05', size: '1.1 MB' },
          { id: 'DOC-3', name: 'CVA_PDM_Report_Tranche1.docx', category: 'Accountability', owner: 'NRC', updated: '2026-11-18', size: '840 KB' }
        ],
        agile: {
          tasks: [
            { id: 'TSK-1', title: 'Finalize Zayi 04 school rehabilitation BoQ', col: 'Done', sprint: 'Sprint 4', priority: 'High', assignee: 'NRC' },
            { id: 'TSK-2', title: 'Verify biometric/list reconciliation for CVA T1', col: 'In Progress', sprint: 'Sprint 4', priority: 'Critical', assignee: 'AISDA' },
            { id: 'TSK-3', title: 'Conduct PDM household interviews (n=250)', col: 'In Progress', sprint: 'Sprint 4', priority: 'Medium', assignee: 'Imagine1day' },
            { id: 'TSK-4', title: 'Submit Q4 CBPF Narrative & BVA Annex', col: 'To Do', sprint: 'Sprint 5', priority: 'High', assignee: 'Imagine1day' }
          ],
          raid: [
            { id: 'R-1', type: 'Risk', title: 'Seasonal road washouts in Kamashi Zone', prob: 4, impact: 4, owner: 'NRC', status: 'Mitigating' },
            { id: 'R-2', type: 'Issue', title: 'Delayed school textbook clearance', prob: 3, impact: 3, owner: 'Imagine1day', status: 'Open' },
            { id: 'R-3', type: 'Dependency', title: 'Woreda Education Office teacher deployment', prob: 2, impact: 4, owner: 'AISDA', status: 'Tracked' }
          ]
        },
        students: [
          { id: 'STU-1', name: 'Abebe Bikila Jr.', grade: 'Grade 3', gender: 'M', school: 'Zayi Primary', attendance: 92, pwd: false },
          { id: 'STU-2', name: 'Chaltu Gemechu', grade: 'Grade 5', gender: 'F', school: 'Zayi Primary', attendance: 96, pwd: true },
          { id: 'STU-3', name: 'Mekdes Tolosa', grade: 'ECD', gender: 'F', school: 'Kore ECD Center', attendance: 88, pwd: false }
        ],
        auditLog: [
          { id: 'AUD-1', time: '2026-12-20 09:15', user: 'Mohammed Sultan Tura', action: 'Initialized baseline CBPF-ETH-26-S-INGO-41155', module: 'System' }
        ],
        approvals: [
          { id: 'APR-1', title: 'PR-2026-044: Tarpaulin & Solar Lamps', amountUsd: 38400, requester: 'NRC', status: 'Pending' },
          { id: 'APR-2', title: 'CVA Tranche 2 Disbursement Batch', amountUsd: 45600, requester: 'AISDA', status: 'Approved' }
        ],
        procurement: [
          { id: 'PR-044', item: 'Emergency Tarpaulin 4x6m (1,100)', partner: 'NRC', amountUsd: 37400, status: 'Tender Eval' },
          { id: 'PR-045', item: 'Primary Learning Packs (2,000)', partner: 'Imagine1day', amountUsd: 28000, status: 'PO Issued' }
        ],
        tickets: [
          { id: 'TKT-1', subject: 'Offline sync queue on Zayi field tablet', priority: 'Medium', status: 'Resolved' }
        ],
        messages: [
          { id: 'MSG-1', from: 'NRC Logistics', text: 'Tranche 1 WASH kits cleared Kamashi checkpoint.', time: '2h ago' },
          { id: 'MSG-2', from: 'AISDA MEAL', text: 'Protection desk logged 14 new referrals this week.', time: '45m ago' }
        ],
        config: {
          currency: 'USD',
          dateFormat: 'YYYY-MM-DD',
          strictDataEntry: true,
          aiNotes: 'Zayi Woreda burn rate is tracking closely with direct beneficiary reach (78% of 28,927 target).'
        },
        cloudConfig: {
          provider: 'cloudflare_r2',
          endpoint: '',
          bucket: 'cbpf-41155-backups',
          deployTarget: 'github_pages',
          repoUrl: 'https://github.com/org/mpms-cbpf',
          deployHookUrl: '',
          autoSyncOnSave: false,
          lastCloudSync: null
        },
        dataCollection: {
          forms: [
            {
              id: 'FRM-KOBO-1',
              title: 'Zayi PDM & Household Verification (Kobo-Style)',
              source: 'KoboToolbox',
              kebeleDefault: 'Zayi 01',
              fields: [
                { id: 'f1', label: 'Household ID / Code', type: 'text', required: true },
                { id: 'f2', label: 'Beneficiaries Reached', type: 'number', required: true },
                { id: 'f3', label: 'Sector', type: 'select', options: ['Education','Protection','WASH','Health & Nutrition','Shelter & NFI','MPCA / CVA'], required: true },
                { id: 'f4', label: 'GPS Coordinates', type: 'gps', required: false },
                { id: 'f5', label: 'Survey Date', type: 'date', required: true },
                { id: 'f6', label: 'Receipt / Photo Ref', type: 'file_ref', required: false }
              ]
            }
          ],
          submissions: [
            { id: 'SUB-101', formId: 'FRM-KOBO-1', formTitle: 'Zayi PDM & Household Verification (Kobo-Style)', source: 'KoboToolbox', kebele: 'Zayi 01', sector: 'Education', reached: 120, gps: '9.8412, 35.6120', date: '2026-12-18', photoRef: 'IMG_ZAYI_01.jpg', status: 'Synced' }
          ],
          offlineQueue: [
            { id: 'Q-01', formTitle: 'Zayi PDM & Household Verification (Kobo-Style)', kebele: 'Zayi 05', sector: 'WASH', reached: 85, gps: '9.8590, 35.6401', date: '2026-12-21', photoRef: 'WA_KIT_05.jpg', retries: 0, lastError: '' }
          ],
          connectors: [
            { id: 'CON-KOBO', name: 'KoboToolbox (OCHA / HXL Free)', url: 'https://kf.kobotoolbox.org', mode: 'XLSForm / REST API', status: 'Connected', webhook: 'https://kc.kobotoolbox.org/api/v1/data' },
            { id: 'CON-ODK', name: 'ODK Collect & Central', url: 'https://getodk.org', mode: 'OpenRosa XML', status: 'Ready', webhook: '' },
            { id: 'CON-COMMCARE', name: 'Dimagi CommCare (Free Tier)', url: 'https://www.commcarehq.org', mode: 'Case Sync', status: 'Ready', webhook: '' },
            { id: 'CON-SHEETS', name: 'Google Forms & Sheets Bridge', url: 'https://docs.google.com/spreadsheets', mode: 'CSV / Webhook', status: 'Connected', webhook: '' }
          ]
        },
        socialHub: {
          telegram: {
            channelHandle: '@cbpf_zayi_field',
            botTokenMasked: 'bot7412***:AAH-cbpf-eth-41155',
            autoCrossPost: true,
            posts: [
              { id: 'TG-1', tag: 'Zayi 01 · EiE', text: '120 primary learners verified during PDM spot-check; kits reconciled.', time: '1h ago', views: 184 }
            ]
          },
          whatsapp: {
            deskNumber: '+251911004155',
            broadcastList: 'Zayi Woreda Focal Points (18)',
            threads: [
              { id: 'WA-1', contact: 'Zayi Woreda Focal Point', kebele: 'Zayi 02', direction: 'out', text: 'Please confirm morning attendance sheet for WASH jerrycan handover.', receipt: 'Read', time: '2h ago' },
              { id: 'WA-2', contact: 'Zayi Woreda Focal Point', kebele: 'Zayi 02', direction: 'in', text: 'Confirmed — 640 jerrycans distributed, zero protection incidents.', receipt: 'Received', time: '95m ago' }
            ]
          },
          unifiedFeed: [
            { id: 'FED-1', title: 'CVA Tranche 1 Verification Milestone', channels: ['Telegram', 'WhatsApp', 'LinkedIn'], summary: '950 HH verified across Zayi 01–03 under CBPF-ETH-26-S-INGO-41155.', time: '3h ago' }
          ]
        }
      };
    }

    /* =========================================================================
       3. STATE, SAFE STORAGE & HELPERS
       ========================================================================= */
    const memoryStorage = {};
    function safeGetStorage(key) {
      try { return window.localStorage.getItem(key); } catch (_) { return memoryStorage[key] ?? null; }
    }
    function safeSetStorage(key, val) {
      try { window.localStorage.setItem(key, val); } catch (_) { memoryStorage[key] = val; }
    }
    function safeIcons() {
      try {
        if (window.lucide && typeof window.lucide.createIcons === 'function') {
          window.lucide.createIcons();
        }
      } catch (err) {
        console.warn('Lucide icons skipped:', err);
      }
    }

    let DB = loadDB();
    let activeModule = 'dashboard';
    let charts = {};
    let tableFilter = '';
    let confirmCallback = null;

    function esc(v) {
      return String(v ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function loadDB() {
      const base = createInitialDatabase();
      try {
        const raw = safeGetStorage(STORAGE_KEY) || safeGetStorage('MPMS_CBPF_ETH_26_S_INGO_41155_V1');
        if (!raw) return base;
        const p = JSON.parse(raw);
        if (!p || typeof p !== 'object') return base;
        return {
          ...base,
          ...p,
          meta: {
            ...base.meta,
            ...(p.meta || {}),
            user: (p.meta?.user?.email === 'me-lead@imagine1day.org' && p.meta?.user?.name === 'Demo Admin')
              ? base.meta.user
              : { ...base.meta.user, ...(p.meta?.user || {}) }
          },
          config: { ...base.config, ...(p.config || {}) },
          cloudConfig: { ...(base.cloudConfig || {}), ...(p.cloudConfig || {}) },
          agile: {
            tasks: Array.isArray(p.agile?.tasks) ? p.agile.tasks : base.agile.tasks,
            raid: Array.isArray(p.agile?.raid) ? p.agile.raid : base.agile.raid
          },
          dataCollection: {
            forms: Array.isArray(p.dataCollection?.forms) ? p.dataCollection.forms : base.dataCollection.forms,
            submissions: Array.isArray(p.dataCollection?.submissions) ? p.dataCollection.submissions : base.dataCollection.submissions,
            offlineQueue: Array.isArray(p.dataCollection?.offlineQueue) ? p.dataCollection.offlineQueue : base.dataCollection.offlineQueue,
            connectors: Array.isArray(p.dataCollection?.connectors) ? p.dataCollection.connectors : base.dataCollection.connectors
          },
          socialHub: {
            telegram: { ...base.socialHub.telegram, ...(p.socialHub?.telegram || {}), posts: Array.isArray(p.socialHub?.telegram?.posts) ? p.socialHub.telegram.posts : base.socialHub.telegram.posts },
            whatsapp: { ...base.socialHub.whatsapp, ...(p.socialHub?.whatsapp || {}), threads: Array.isArray(p.socialHub?.whatsapp?.threads) ? p.socialHub.whatsapp.threads : base.socialHub.whatsapp.threads },
            unifiedFeed: Array.isArray(p.socialHub?.unifiedFeed) ? p.socialHub.unifiedFeed : base.socialHub.unifiedFeed
          }
        };
      } catch (e) {
        return base;
      }
    }

    function saveDB(silent = false) {
      try {
        DB.meta.lastUpdated = new Date().toISOString();
        safeSetStorage(STORAGE_KEY, JSON.stringify(DB));
        if (!silent) updateSyncBadge('Saved locally');
      } catch (e) {
        showToast('Storage quota warning — export JSON backup.', 'error');
      }
    }

    function resetDemoBaseline() {
      openConfirm('Reset Baseline Data', 'Restore CBPF-ETH-26-S-INGO-41155 to its original $500,000.03 baseline?', () => {
        DB = createInitialDatabase();
        saveDB();
        renderAll();
        showToast('Baseline restored.', 'success');
      });
    }

    function updateSyncBadge(text) {
      const el = document.getElementById('syncStatusLabel');
      if (el) el.textContent = text;
    }

    function fmtUSD(v) {
      return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 2 }).format(Number(v || 0));
    }

    function fmtNum(v) {
      return new Intl.NumberFormat('en-US').format(Number(v || 0));
    }

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toastContainer');
      if (!container) return;
      const colors = {
        success: 'bg-emerald-900 text-emerald-50 border-emerald-700',
        error: 'bg-red-900 text-red-50 border-red-700',
        info: 'bg-[#0f1012] text-white border-white/15'
      };
      const el = document.createElement('div');
      el.className = `px-4 py-2.5 rounded-xl border text-xs shadow-lg flex items-center gap-2 ${colors[type] || colors.info}`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => el.remove(), 3200);
    }

    function logAudit(action, moduleName) {
      DB.auditLog.unshift({
        id: 'AUD-' + Date.now(),
        time: new Date().toISOString().slice(0, 16).replace('T', ' '),
        user: DB.meta.user?.name || 'Mohammed Sultan Tura',
        action,
        module: moduleName
      });
      if (DB.auditLog.length > 200) DB.auditLog.length = 200;
    }

    function toggleDrawer(open) {
      const drawer = document.getElementById('sidebarDrawer');
      const overlay = document.getElementById('mobileOverlay');
      if (!drawer || !overlay) return;
      if (open) {
        drawer.classList.remove('closed');
        drawer.classList.add('open');
        overlay.classList.remove('hidden');
      } else {
        drawer.classList.add('closed');
        drawer.classList.remove('open');
        overlay.classList.add('hidden');
      }
    }

    function changeReportingPeriod(p) {
      DB.meta.period = p;
      const badge = document.getElementById('periodBadge');
      if (badge) badge.textContent = p;
      logAudit(`Switched reporting period to ${p}`, 'Period');
      saveDB();
      renderView();
      showToast(`Switched reporting period to ${p}`);
    }

    /* =========================================================================
       4. AUTH GATE
       ========================================================================= */
    function openAuthGate() {
      const gate = document.getElementById('authGate');
      if (!gate) return;
      const emailEl = document.getElementById('authEmail');
      const roleEl = document.getElementById('authRole');
      if (emailEl) emailEl.value = DB.meta.user?.email || 'mohammedscho2023@gmail.com';
      if (roleEl) roleEl.value = DB.meta.user?.role || 'Admin';
      gate.classList.remove('hidden');
      gate.classList.add('flex');
      safeIcons();
    }
    function closeAuthGate() {
      const gate = document.getElementById('authGate');
      if (!gate) return;
      gate.classList.add('hidden');
      gate.classList.remove('flex');
    }
    function demoBypassAuth() {
      DB.meta.user = { name: 'Mohammed Sultan Tura', email: 'mohammedscho2023@gmail.com', role: 'Admin' };
      logAudit('Signed in as Owner Admin', 'Auth');
      saveDB();
      updateUserUI();
      closeAuthGate();
      if (activeModule === 'users') renderView();
      showToast('Signed in as Admin (mohammedscho2023@gmail.com).', 'success');
    }
    function submitAuthGate() {
      const email = (document.getElementById('authEmail')?.value || '').trim() || 'mohammedscho2023@gmail.com';
      const role = document.getElementById('authRole')?.value || 'Admin';
      const rawName = email.split('@')[0].replace(/[._-]/g, ' ').trim();
      const name = email === 'mohammedscho2023@gmail.com'
        ? 'Mohammed Sultan Tura'
        : rawName ? rawName.charAt(0).toUpperCase() + rawName.slice(1) : 'Consortium User';
      DB.meta.user = { name, email, role };
      logAudit(`Signed in as ${role} (${email})`, 'Auth');
      saveDB();
      updateUserUI();
      closeAuthGate();
      if (activeModule === 'users') renderView();
      showToast(`Signed in as ${role}`, 'success');
    }
    function updateUserUI() {
      const lbl = document.getElementById('currentUserLabel');
      if (lbl && DB.meta.user) {
        lbl.textContent = `${DB.meta.user.name} (${String(DB.meta.user.role || 'Admin').split(' ')[0]})`;
      }
    }

    /* =========================================================================
       5. MODALS & CONFIRMATION DIALOG
       ========================================================================= */
    function openModal(title, fields, onSave) {
      const modalTitle = document.getElementById('modalTitle');
      const form = document.getElementById('modalForm');
      const backdrop = document.getElementById('modalBackdrop');
      if (!modalTitle || !form || !backdrop) return;

      modalTitle.textContent = title;
      form.innerHTML = fields.map(f => `
        <div>
          <label class="block text-xs font-medium text-gray-700 mb-1">${esc(f.label)}</label>
          ${f.type === 'select'
            ? `<select name="${esc(f.name)}" class="w-full px-3 py-2 rounded-lg border border-gray-300 text-xs">${(f.options || []).map(o => `<option value="${esc(o)}" ${o === f.value ? 'selected' : ''}>${esc(o)}</option>`).join('')}</select>`
            : `<input name="${esc(f.name)}" type="${esc(f.type || 'text')}" value="${esc(f.value ?? '')}" ${f.step ? `step="${esc(f.step)}"` : ''} ${f.required ? 'required' : ''} class="w-full px-3 py-2 rounded-lg border border-gray-300 text-xs" />`
          }
        </div>
      `).join('');
      form.onsubmit = (e) => {
        e.preventDefault();
        const fd = new FormData(form);
        const data = {};
        fields.forEach(f => {
          const val = fd.get(f.name);
          data[f.name] = f.type === 'number' ? Number(val || 0) : String(val ?? '');
        });
        onSave(data);
        closeModal();
      };
      backdrop.classList.remove('hidden');
      backdrop.classList.add('flex');
      safeIcons();
    }
    function closeModal() {
      const backdrop = document.getElementById('modalBackdrop');
      if (!backdrop) return;
      backdrop.classList.add('hidden');
      backdrop.classList.remove('flex');
    }

    function openConfirm(title, message, onOk) {
      const titleEl = document.getElementById('confirmTitle');
      const msgEl = document.getElementById('confirmMessage');
      const backdrop = document.getElementById('confirmBackdrop');
      if (!titleEl || !msgEl || !backdrop) return;
      titleEl.textContent = title;
      msgEl.textContent = message;
      confirmCallback = onOk;
      backdrop.classList.remove('hidden');
      backdrop.classList.add('flex');
      safeIcons();
    }
    function closeConfirm() {
      const backdrop = document.getElementById('confirmBackdrop');
      if (!backdrop) return;
      backdrop.classList.add('hidden');
      backdrop.classList.remove('flex');
      confirmCallback = null;
    }

    /* =========================================================================
       6. NAVIGATION & RENDER DISPATCHER
       ========================================================================= */
    function renderNav() {
      const navList = document.getElementById('navList');
      if (!navList) return;
      const searchEl = document.getElementById('moduleSearch');
      if (searchEl) searchEl.placeholder = `Filter ${MODULES.length} modules...`;
      const q = (searchEl?.value || '').toLowerCase().trim();
      const filtered = MODULES.filter(m => !q || m.label.toLowerCase().includes(q) || m.cat.toLowerCase().includes(q));
      navList.innerHTML = filtered.map(m => `
        <button type="button" onclick="selectModule('${m.id}')"
          class="nav-item w-full flex items-center gap-2.5 px-3 py-2 rounded-lg text-xs font-medium text-left transition ${m.id === activeModule ? 'active' : ''}">
          <i data-lucide="${m.icon}" class="w-4 h-4 shrink-0 ${m.id === activeModule ? 'text-[#ff4f00]' : 'text-gray-400'}"></i>
          <span class="truncate flex-1">${esc(m.label)}</span>
        </button>
      `).join('');
      safeIcons();
    }

    function selectModule(id) {
      activeModule = id;
      tableFilter = '';
      toggleDrawer(false);
      renderNav();
      renderView();
    }

    function destroyCharts() {
      Object.values(charts).forEach(ch => {
        try { if (ch && typeof ch.destroy === 'function') ch.destroy(); } catch (_) {}
      });
      charts = {};
    }

    function renderAll() {
      updateUserUI();
      const sel = document.getElementById('reportingPeriodSelect');
      if (sel) sel.value = DB.meta.period || '2026-Q4';
      const badge = document.getElementById('periodBadge');
      if (badge) badge.textContent = DB.meta.period || '2026-Q4';
      renderNav();
      renderView();
    }

    function computeTotals() {
      const budgetTotal = DB.budgetLines.reduce((s, b) => s + Number(b.budget || 0), 0);
      const actualTotal = DB.budgetLines.reduce((s, b) => s + Number(b.actual || 0), 0);
      const committedTotal = DB.budgetLines.reduce((s, b) => s + Number(b.committed || 0), 0);
      const directTarget = DB.projects[0]?.directTargets || 28927;
      const indirectTarget = DB.projects[0]?.indirectTargets || 18700;
      const reached = DB.beneficiaries.reduce((s, b) => s + Number(b.reached || 0), 0);
      const avgIndPct = DB.indicators.length
        ? Math.round(DB.indicators.reduce((s, i) => s + Math.min(100, (Number(i.actual || 0) / Math.max(1, Number(i.target || 1))) * 100), 0) / DB.indicators.length)
        : 0;
      const avgActPct = DB.activities.length
        ? Math.round(DB.activities.reduce((s, a) => s + Number(a.progress || 0), 0) / DB.activities.length)
        : 0;
      return { budgetTotal, actualTotal, committedTotal, directTarget, indirectTarget, reached, avgIndPct, avgActPct };
    }

    function renderView() {
      destroyCharts();
      const mod = MODULES.find(m => m.id === activeModule) || MODULES[0];
      const titleEl = document.getElementById('pageTitle');
      const chipEl = document.getElementById('pageCategoryChip');
      if (titleEl) titleEl.textContent = mod.label;
      if (chipEl) chipEl.textContent = mod.cat;

      const container = document.getElementById('viewContainer');
      if (!container) return;
      const map = {
        dashboard: renderDashboard,
        projects: renderProjectsPartners,
        logframe: renderLogFrame,
        workplan: renderWorkplanGantt,
        milestones: renderMilestones,
        budget: renderBudgetBVA,
        sectors: renderSectors,
        beneficiaries: renderBeneficiaries,
        staff: renderStaff,
        inventory: renderInventory,
        cva_5w: renderCva5w,
        reports_periodic: renderPeriodicReports,
        distributions: renderDistributions,
        documents: renderDocuments,
        users: renderUsers,
        agile: renderAgile,
        analytics: renderAnalytics,
        report_builder: renderReportBuilder,
        import_excel: renderImportExcel,
        asr_students: renderStudents,
        emis: renderStudents,
        approvals: renderApprovals,
        procurement: renderProcurement,
        ai_assistant: renderAiAssistant,
        comms: renderComms,
        data_collection: renderDataCollectionHub,
        social_hub: renderSocialHub,
        support: renderSupport,
        backup_sync: renderBackupSync,
        cloud_deploy: renderCloudDeploy,
        audit: renderAudit
      };
      const fn = map[activeModule] || (() => renderGenericModule(mod));
      container.innerHTML = fn();
      safeIcons();
      afterRenderCharts(activeModule);
    }

    /* =========================================================================
       7. MODULE VIEWS
       ========================================================================= */
    function renderDashboard() {
      const t = computeTotals();
      const burnPct = ((t.actualTotal / Math.max(1, t.budgetTotal)) * 100).toFixed(1);
      return `
        <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
          <div class="card p-4">
            <div class="text-xs text-gray-500">Total Grant Budget</div>
            <div class="text-2xl font-semibold font-mono-tech mt-1">${fmtUSD(t.budgetTotal)}</div>
            <div class="text-[11px] text-emerald-600 mt-1">Burn: ${burnPct}% (${fmtUSD(t.actualTotal)})</div>
          </div>
          <div class="card p-4">
            <div class="text-xs text-gray-500">Direct / Indirect Targets</div>
            <div class="text-2xl font-semibold font-mono-tech mt-1">${fmtNum(t.directTarget)}</div>
            <div class="text-[11px] text-gray-500 mt-1">Indirect: ${fmtNum(t.indirectTarget)} · Reached: ${fmtNum(t.reached)}</div>
          </div>
          <div class="card p-4">
            <div class="text-xs text-gray-500">LogFrame Achievement</div>
            <div class="text-2xl font-semibold font-mono-tech mt-1">${t.avgIndPct}%</div>
            <div class="text-[11px] text-gray-500 mt-1">${DB.indicators.length} indicators across 6 sectors</div>
          </div>
          <div class="card p-4">
            <div class="text-xs text-gray-500">Workplan Progress</div>
            <div class="text-2xl font-semibold font-mono-tech mt-1">${t.avgActPct}%</div>
            <div class="text-[11px] text-gray-500 mt-1">${DB.activities.length} activities · ${DB.partners.length} partners</div>
          </div>
        </div>

        <div class="card p-4 flex flex-wrap items-center justify-between gap-2">
          <div class="text-xs font-medium text-gray-700">Quick Actions</div>
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="selectModule('projects')" class="px-3 py-1.5 rounded-lg border border-gray-200 text-xs font-medium hover:bg-gray-50">+ New Project</button>
            <button type="button" onclick="selectModule('data_collection')" class="px-3 py-1.5 rounded-lg border border-gray-200 text-xs font-medium hover:bg-gray-50">Kobo / Field Forms</button>
            <button type="button" onclick="selectModule('social_hub')" class="px-3 py-1.5 rounded-lg border border-gray-200 text-xs font-medium hover:bg-gray-50">Telegram &amp; WhatsApp</button>
            <button type="button" onclick="selectModule('import_excel')" class="px-3 py-1.5 rounded-lg border border-gray-200 text-xs font-medium hover:bg-gray-50">Import Excel</button>
            <button type="button" onclick="selectModule('distributions')" class="px-3 py-1.5 rounded-lg border border-gray-200 text-xs font-medium hover:bg-gray-50">Record Distribution</button>
            <button type="button" onclick="selectModule('report_builder')" class="px-3 py-1.5 rounded-lg border border-gray-200 text-xs font-medium hover:bg-gray-50">Export CBPF Report</button>
            <button type="button" onclick="selectModule('agile')" class="px-3 py-1.5 rounded-lg btn-accent text-xs font-medium">Open Agile Board</button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <div class="card p-4">
            <h3 class="text-sm font-semibold mb-3">Budget vs Actual by Category</h3>
            <div class="h-64 relative"><canvas id="dashBvaChart"></canvas></div>
          </div>
          <div class="card p-4">
            <h3 class="text-sm font-semibold mb-3">Sector Budget Allocation</h3>
            <div class="h-64 relative"><canvas id="dashSectorChart"></canvas></div>
          </div>
        </div>
      `;
    }

    function renderProjectsPartners() {
      return `
        <div class="card p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-sm font-semibold">Grant &amp; Projects Portfolio (${DB.projects.length})</h3>
            <div class="flex items-center gap-2">
              <span class="text-xs font-mono-tech px-2.5 py-1 rounded-full bg-orange-50 text-[#ff4f00]">Active</span>
              <button type="button" onclick="addProjectModal()" class="px-3 py-1.5 rounded-lg btn-accent text-xs font-medium">+ Add New Project</button>
            </div>
          </div>
          ${DB.projects.map(p => `
            <div class="grid grid-cols-1 md:grid-cols-5 gap-3 text-xs bg-gray-50 p-4 rounded-xl border border-gray-200">
              <div class="md:col-span-2">
                <div class="font-semibold text-gray-900">${esc(p.title)}</div>
                <div class="text-gray-500 mt-0.5"><span class="font-mono-tech font-medium">${esc(p.code)}</span> · ${esc(p.donor)}</div>
              </div>
              <div><span class="text-gray-500">Location:</span> <strong>${esc(p.woreda)}, ${esc(p.zone)}</strong></div>
              <div><span class="text-gray-500">Budget:</span> <strong class="font-mono-tech">${fmtUSD(p.budgetUsd)}</strong></div>
              <div class="flex items-center justify-between gap-2">
                <div><span class="text-gray-500">Targets:</span> <strong class="font-mono-tech">${fmtNum(p.directTargets)} / ${fmtNum(p.indirectTargets)}</strong></div>
                <span class="px-2 py-0.5 rounded-full text-[10px] ${p.status === 'Active' ? 'bg-emerald-100 text-emerald-700' : p.status === 'Completed' ? 'bg-gray-200 text-gray-700' : 'bg-amber-100 text-amber-700'}">${esc(p.status || 'Active')}</span>
              </div>
            </div>
          `).join('')}
        </div>
        <div class="card p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-semibold">Consortium Partners (${DB.partners.length})</h3>
            <button type="button" onclick="addPartnerModal()" class="px-3 py-1.5 rounded-lg btn-accent text-xs font-medium">+ Add Partner</button>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500"><tr><th class="py-2">Code</th><th>Partner</th><th>Role</th><th class="text-right">Allocation</th><th>Focal Point</th></tr></thead>
              <tbody class="divide-y">
                ${DB.partners.map(pt => `
                  <tr>
                    <td class="py-2.5 font-mono-tech">${esc(pt.code)}</td>
                    <td class="font-medium">${esc(pt.name)}</td>
                    <td>${esc(pt.role)}</td>
                    <td class="text-right font-mono-tech">${fmtUSD(pt.allocationUsd)}</td>
                    <td>${esc(pt.focal)}</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function addProjectModal() {
      openModal('Add New Project', [
        { name: 'code', label: 'Project Code', value: 'CBPF-ETH-26-S-INGO-', required: true },
        { name: 'title', label: 'Project Title', value: '', required: true },
        { name: 'donor', label: 'Donor / Fund', value: 'Ethiopia Humanitarian Fund (CBPF / OCHA)', required: true },
        { name: 'region', label: 'Region', value: 'Benishangul-Gumuz' },
        { name: 'zone', label: 'Zone', value: 'Kamashi Zone' },
        { name: 'woreda', label: 'Woreda', value: 'Zayi Woreda', required: true },
        { name: 'budgetUsd', label: 'Budget (USD)', type: 'number', step: '0.01', value: 100000, required: true },
        { name: 'directTargets', label: 'Direct Target Beneficiaries', type: 'number', value: 5000 },
        { name: 'indirectTargets', label: 'Indirect Target Beneficiaries', type: 'number', value: 3000 },
        { name: 'status', label: 'Status', type: 'select', options: ['Active', 'Planned', 'Completed'], value: 'Active' }
      ], (d) => {
        DB.projects.unshift({ id: 'PRJ-' + Date.now(), ...d });
        logAudit(`Added project ${d.code} — ${d.title}`, 'Projects');
        saveDB();
        renderView();
        showToast(`Project ${d.code} added.`, 'success');
      });
    }

    function addPartnerModal() {
      openModal('Add Consortium Partner', [
        { name: 'name', label: 'Partner Name', value: '', required: true },
        { name: 'role', label: 'Role', value: 'Implementing Partner' },
        { name: 'allocationUsd', label: 'Allocation (USD)', type: 'number', step: '0.01', value: 25000 },
        { name: 'focal', label: 'Focal Point', value: '' }
      ], (d) => {
        DB.partners.push({ id: 'PT-' + Date.now(), code: 'P-0' + (DB.partners.length + 1), ...d });
        logAudit(`Added partner ${d.name}`, 'Projects');
        saveDB(); renderView(); showToast('Partner added.', 'success');
      });
    }

    function renderLogFrame() {
      const q = tableFilter.toLowerCase();
      const rows = DB.indicators.map((ind, i) => ({ ind, i })).filter(({ ind }) =>
        !q || ind.code.toLowerCase().includes(q) || ind.title.toLowerCase().includes(q) || ind.sector.toLowerCase().includes(q)
      );
      return `
        <div class="card p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-sm font-semibold">LogFrame Indicators (${rows.length} / ${DB.indicators.length})</h3>
            <div class="flex gap-2">
              <input value="${esc(tableFilter)}" oninput="tableFilter=this.value;renderView()" placeholder="Filter indicators..." class="px-3 py-1.5 rounded-lg border border-gray-300 text-xs" />
              <button type="button" onclick="addIndicatorModal()" class="px-3 py-1.5 rounded-lg btn-accent text-xs font-medium">+ Add Indicator</button>
            </div>
          </div>
          <div class="overflow-x-auto max-h-[540px]">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500 sticky top-0 bg-white">
                <tr><th class="py-2">Code</th><th>Sector</th><th>Indicator</th><th>Partner</th><th class="text-right">Actual</th><th class="text-right">Target</th><th>%</th><th></th></tr>
              </thead>
              <tbody class="divide-y">
                ${rows.map(({ ind, i }) => {
                  const pct = Math.min(100, Math.round((ind.actual / Math.max(1, ind.target)) * 100));
                  return `
                    <tr>
                      <td class="py-2 font-mono-tech">${esc(ind.code)}</td>
                      <td>${esc(ind.sector)}</td>
                      <td class="font-medium">${esc(ind.title)}</td>
                      <td>${esc(ind.lead)}</td>
                      <td class="text-right font-mono-tech">${fmtNum(ind.actual)}</td>
                      <td class="text-right font-mono-tech">${fmtNum(ind.target)}</td>
                      <td class="font-mono-tech text-[#ff4f00] font-semibold">${pct}%</td>
                      <td><button type="button" onclick="editIndicatorActual(${i})" class="text-blue-600 hover:underline">Edit</button></td>
                    </tr>
                  `;
                }).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function addIndicatorModal() {
      openModal('Add LogFrame Indicator', [
        { name: 'code', label: 'Code', value: 'EiE.9', required: true },
        { name: 'sector', label: 'Sector', type: 'select', options: SECTORS, value: 'Education' },
        { name: 'title', label: 'Indicator Title', value: '', required: true },
        { name: 'actual', label: 'Actual', type: 'number', value: 0 },
        { name: 'target', label: 'Target', type: 'number', value: 500 },
        { name: 'lead', label: 'Lead Partner', type: 'select', options: ['Imagine1day', 'AISDA', 'NRC'], value: 'Imagine1day' }
      ], (d) => {
        DB.indicators.unshift({ id: 'IND-' + Date.now(), baseline: 0, unit: 'Individuals', verification: 'MEAL', ...d });
        logAudit(`Added indicator ${d.code}`, 'LogFrame');
        saveDB(); renderView(); showToast('Indicator added.', 'success');
      });
    }

    function editIndicatorActual(i) {
      const ind = DB.indicators[i];
      if (!ind) return;
      openModal(`Update ${ind.code}`, [
        { name: 'actual', label: 'Actual Reached', type: 'number', value: ind.actual },
        { name: 'target', label: 'Target', type: 'number', value: ind.target }
      ], (d) => {
        ind.actual = d.actual; ind.target = d.target;
        logAudit(`Updated indicator ${ind.code} (${d.actual}/${d.target})`, 'LogFrame');
        saveDB(); renderView(); showToast('Indicator updated.', 'success');
      });
    }

    function renderWorkplanGantt() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">Workplan &amp; Gantt Matrix (${DB.activities.length} Activities)</h3>
          <div class="overflow-x-auto max-h-[540px]">
            <table class="w-full text-[11px] text-left">
              <thead class="border-b text-gray-500 sticky top-0 bg-white">
                <tr>
                  <th class="py-2 pr-2">Code</th>
                  <th class="pr-3">Activity</th>
                  <th>Partner</th>
                  ${MONTHS.map(m => `<th class="px-1 text-center">${m}</th>`).join('')}
                  <th class="text-right pl-2">%</th>
                </tr>
              </thead>
              <tbody class="divide-y">
                ${DB.activities.map(a => `
                  <tr>
                    <td class="py-1.5 font-mono-tech pr-2">${esc(a.code)}</td>
                    <td class="pr-3 truncate max-w-[260px]">${esc(a.title)}</td>
                    <td>${esc(a.partner)}</td>
                    ${a.months.map(on => `<td class="px-1 text-center"><span class="inline-block w-3.5 h-3.5 rounded ${on ? 'bg-[#ff4f00]' : 'bg-gray-100'}"></span></td>`).join('')}
                    <td class="text-right font-mono-tech pl-2">${a.progress}%</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function renderBudgetBVA() {
      const t = computeTotals();
      const q = tableFilter.toLowerCase();
      const rows = DB.budgetLines.map((b, i) => ({ b, i })).filter(({ b }) =>
        !q || b.code.toLowerCase().includes(q) || b.category.toLowerCase().includes(q) || b.lineItem.toLowerCase().includes(q)
      );
      return `
        <div class="card p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-sm font-semibold">Budget vs Actual (${rows.length} / ${DB.budgetLines.length} Lines · Categories A–G + 7% PSC)</h3>
              <p class="text-xs text-gray-500 font-mono-tech">Budget: ${fmtUSD(t.budgetTotal)} · Actual: ${fmtUSD(t.actualTotal)} · Committed: ${fmtUSD(t.committedTotal)}</p>
            </div>
            <div class="flex gap-2">
              <input value="${esc(tableFilter)}" oninput="tableFilter=this.value;renderView()" placeholder="Filter budget lines..." class="px-3 py-1.5 rounded-lg border border-gray-300 text-xs" />
              <button type="button" onclick="exportBudgetCSV()" class="px-3 py-1.5 rounded-lg border border-gray-300 text-xs font-medium hover:bg-gray-50">Export CSV</button>
            </div>
          </div>
          <div class="overflow-x-auto max-h-[520px]">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500 sticky top-0 bg-white">
                <tr><th class="py-2">Code</th><th>Category</th><th>Line Item</th><th>Partner</th><th class="text-right">Budget</th><th class="text-right">Actual</th><th class="text-right">Variance</th><th></th></tr>
              </thead>
              <tbody class="divide-y">
                ${rows.map(({ b, i }) => {
                  const v = b.budget - b.actual;
                  return `
                    <tr>
                      <td class="py-2 font-mono-tech">${esc(b.code)}</td>
                      <td>${esc(b.category)}</td>
                      <td>${esc(b.lineItem)}</td>
                      <td>${esc(b.partner)}</td>
                      <td class="text-right font-mono-tech">${fmtUSD(b.budget)}</td>
                      <td class="text-right font-mono-tech">${fmtUSD(b.actual)}</td>
                      <td class="text-right font-mono-tech ${v < 0 ? 'text-red-600' : 'text-emerald-700'}">${fmtUSD(v)}</td>
                      <td><button type="button" onclick="editBudgetLine(${i})" class="text-blue-600 hover:underline">Edit</button></td>
                    </tr>
                  `;
                }).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function editBudgetLine(i) {
      const b = DB.budgetLines[i];
      if (!b) return;
      openModal(`Edit ${b.code} — ${b.lineItem}`, [
        { name: 'budget', label: 'Budget (USD)', type: 'number', step: '0.01', value: b.budget },
        { name: 'actual', label: 'Actual (USD)', type: 'number', step: '0.01', value: b.actual },
        { name: 'committed', label: 'Committed (USD)', type: 'number', step: '0.01', value: b.committed }
      ], (d) => {
        b.budget = d.budget; b.actual = d.actual; b.committed = d.committed;
        logAudit(`Updated budget line ${b.code}`, 'Budget');
        saveDB(); renderView(); showToast('Budget line updated.', 'success');
      });
    }

    function exportBudgetCSV() {
      const rows = [['Code', 'Category', 'Line Item', 'Partner', 'Budget', 'Actual', 'Committed']];
      DB.budgetLines.forEach(b => rows.push([b.code, b.category, b.lineItem, b.partner, b.budget, b.actual, b.committed]));
      downloadCSV(rows, 'CBPF_BVA_41155.csv');
    }

    function renderBeneficiaries() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">Beneficiary Targets &amp; Reach (Disaggregated)</h3>
          <div class="overflow-x-auto">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500">
                <tr><th class="py-2">Group</th><th>Sector</th><th class="text-right">Male</th><th class="text-right">Female</th><th class="text-right">PWD</th><th class="text-right">Target</th><th class="text-right">Reached</th></tr>
              </thead>
              <tbody class="divide-y">
                ${DB.beneficiaries.map(b => `
                  <tr>
                    <td class="py-2.5 font-medium">${esc(b.group)}</td>
                    <td>${esc(b.sector)}</td>
                    <td class="text-right font-mono-tech">${fmtNum(b.male)}</td>
                    <td class="text-right font-mono-tech">${fmtNum(b.female)}</td>
                    <td class="text-right font-mono-tech">${fmtNum(b.pwd)}</td>
                    <td class="text-right font-mono-tech">${fmtNum(b.target)}</td>
                    <td class="text-right font-mono-tech font-semibold text-[#ff4f00]">${fmtNum(b.reached)}</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function renderStaff() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">Staff Roster &amp; LOE (${DB.staff.length} Positions)</h3>
          <div class="overflow-x-auto">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500"><tr><th class="py-2">Code</th><th>Name</th><th>Role</th><th>Partner</th><th class="text-right">LOE %</th><th class="text-right">Monthly USD</th></tr></thead>
              <tbody class="divide-y">
                ${DB.staff.map(s => `
                  <tr>
                    <td class="py-2 font-mono-tech">${esc(s.code)}</td>
                    <td class="font-medium">${esc(s.name)}</td>
                    <td>${esc(s.role)}</td>
                    <td>${esc(s.partner)}</td>
                    <td class="text-right font-mono-tech">${s.loe}%</td>
                    <td class="text-right font-mono-tech">${fmtUSD(s.monthlyCost)}</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function renderInventory() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">Parts, Kits &amp; Inventory (${DB.inventory.length} Items)</h3>
          <div class="overflow-x-auto">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500"><tr><th class="py-2">SKU</th><th>Item</th><th>Partner</th><th class="text-right">Stock</th><th class="text-right">Distributed</th><th class="text-right">Unit USD</th></tr></thead>
              <tbody class="divide-y">
                ${DB.inventory.map(it => `
                  <tr>
                    <td class="py-2 font-mono-tech">${esc(it.sku)}</td>
                    <td class="font-medium">${esc(it.name)}</td>
                    <td>${esc(it.partner)}</td>
                    <td class="text-right font-mono-tech">${fmtNum(it.stock)}</td>
                    <td class="text-right font-mono-tech">${fmtNum(it.distributed)}</td>
                    <td class="text-right font-mono-tech">${fmtUSD(it.unitCost)}</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function renderDistributions() {
      return `
        <div class="card p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-sm font-semibold">Distributions Ledger</h3>
            <div class="flex gap-2">
              <button type="button" onclick="exportDistributionsCSV()" class="px-3 py-1.5 rounded-lg border border-gray-300 text-xs font-medium hover:bg-gray-50">Export CSV</button>
              <button type="button" onclick="recordDistributionModal()" class="px-3 py-1.5 rounded-lg btn-accent text-xs font-medium">+ Record Distribution</button>
            </div>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500"><tr><th class="py-2">Date</th><th>Kebele</th><th>Item</th><th>Partner</th><th class="text-right">Qty</th><th>Verified</th><th>Action</th></tr></thead>
              <tbody class="divide-y">
                ${DB.distributions.map((d, i) => `
                  <tr>
                    <td class="py-2 font-mono-tech">${esc(d.date)}</td>
                    <td>${esc(d.kebele)}</td>
                    <td class="font-medium">${esc(d.item)}</td>
                    <td>${esc(d.partner)}</td>
                    <td class="text-right font-mono-tech">${fmtNum(d.qty)}</td>
                    <td><span class="px-2 py-0.5 rounded-full text-[10px] ${d.verified ? 'bg-emerald-100 text-emerald-700' : 'bg-amber-100 text-amber-700'}">${d.verified ? 'Verified' : 'Pending'}</span></td>
                    <td><button type="button" onclick="toggleDistVerify(${i})" class="text-blue-600 hover:underline">Toggle</button></td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function recordDistributionModal() {
      openModal('Record Distribution', [
        { name: 'date', label: 'Date', type: 'date', value: '2026-12-22', required: true },
        { name: 'kebele', label: 'Kebele', value: 'Zayi 04', required: true },
        { name: 'item', label: 'Kit / Item', type: 'select', options: DB.inventory.map(i => i.name), value: DB.inventory[0]?.name || 'School-in-a-Box Kit' },
        { name: 'partner', label: 'Partner', type: 'select', options: ['Imagine1day', 'AISDA', 'NRC'], value: 'Imagine1day' },
        { name: 'qty', label: 'Quantity', type: 'number', value: 150 }
      ], (d) => {
        DB.distributions.unshift({ id: 'DST-' + Date.now(), verified: false, recipient: 'Field Cluster', ...d });
        logAudit(`Recorded distribution of ${d.qty} ${d.item}`, 'Distributions');
        saveDB(); renderView(); showToast('Distribution recorded.', 'success');
      });
    }

    function toggleDistVerify(i) {
      if (!DB.distributions[i]) return;
      DB.distributions[i].verified = !DB.distributions[i].verified;
      logAudit(`Toggled verification for ${DB.distributions[i].id}`, 'Distributions');
      saveDB(); renderView();
    }

    function exportDistributionsCSV() {
      const rows = [['ID', 'Date', 'Kebele', 'Item', 'Partner', 'Qty', 'Verified']];
      DB.distributions.forEach(d => rows.push([d.id, d.date, d.kebele, d.item, d.partner, d.qty, d.verified]));
      downloadCSV(rows, 'Distributions_41155.csv');
    }

    function renderDocuments() {
      return `
        <div class="card p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-semibold">Project Documents (${DB.documents.length})</h3>
            <button type="button" onclick="addDocumentModal()" class="px-3 py-1.5 rounded-lg btn-accent text-xs font-medium">+ Add Document</button>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
            ${DB.documents.map(doc => `
              <div class="p-4 rounded-xl border border-gray-200 bg-gray-50 space-y-1 text-xs">
                <div class="font-semibold text-gray-900 truncate">${esc(doc.name)}</div>
                <div class="text-gray-500">${esc(doc.category)} · ${esc(doc.owner)}</div>
                <div class="font-mono-tech text-[11px] text-gray-400">${esc(doc.updated)} · ${esc(doc.size)}</div>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function addDocumentModal() {
      openModal('Register Document', [
        { name: 'name', label: 'File Name', value: 'Zayi_Field_Report.pdf', required: true },
        { name: 'category', label: 'Category', type: 'select', options: ['Grant', 'MEAL', 'Finance', 'Accountability'], value: 'MEAL' },
        { name: 'owner', label: 'Owner', type: 'select', options: ['Imagine1day', 'AISDA', 'NRC'], value: 'Imagine1day' }
      ], (d) => {
        DB.documents.unshift({ id: 'DOC-' + Date.now(), updated: new Date().toISOString().slice(0, 10), size: '512 KB', ...d });
        logAudit(`Registered document ${d.name}`, 'Documents');
        saveDB(); renderView(); showToast('Document registered.', 'success');
      });
    }

    function renderAgile() {
      const cols = ['To Do', 'In Progress', 'Done'];
      return `
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
          ${cols.map(col => `
            <div class="card p-4 space-y-2.5">
              <div class="flex items-center justify-between">
                <h3 class="text-xs font-semibold uppercase tracking-wide text-gray-600">${col}</h3>
                <button type="button" onclick="addTaskModal('${col}')" class="text-xs text-[#ff4f00] font-medium">+ Add</button>
              </div>
              ${DB.agile.tasks.filter(t => t.col === col).map(t => `
                <div class="p-3 rounded-xl border border-gray-200 bg-gray-50 text-xs space-y-1.5">
                  <div class="font-medium text-gray-900">${esc(t.title)}</div>
                  <div class="flex items-center justify-between text-[11px] text-gray-500">
                    <span>${esc(t.assignee)} · ${esc(t.sprint)}</span>
                    <button type="button" onclick="cycleTaskCol('${t.id}')" class="text-[#ff4f00] hover:underline">Move →</button>
                  </div>
                </div>
              `).join('')}
            </div>
          `).join('')}
        </div>
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <div class="card p-4">
            <h3 class="text-sm font-semibold mb-3">Sprint Burndown</h3>
            <div class="h-56 relative"><canvas id="burndownChart"></canvas></div>
          </div>
          <div class="card p-4 space-y-2">
            <h3 class="text-sm font-semibold">RAID Log &amp; Risk Heatmap</h3>
            ${DB.agile.raid.map(r => {
              const score = r.prob * r.impact;
              return `
                <div class="p-3 rounded-xl border border-gray-200 flex items-center justify-between text-xs">
                  <div>
                    <span class="font-mono-tech text-[10px] px-1.5 py-0.5 rounded bg-gray-100 mr-1.5">${esc(r.type)}</span>
                    <span class="font-medium">${esc(r.title)}</span>
                  </div>
                  <span class="font-mono-tech px-2 py-0.5 rounded ${score >= 12 ? 'bg-red-100 text-red-700' : 'bg-amber-100 text-amber-700'}">Score ${score}</span>
                </div>
              `;
            }).join('')}
          </div>
        </div>
      `;
    }

    function addTaskModal(col) {
      openModal('Add Agile Task', [
        { name: 'title', label: 'Task Title', value: '', required: true },
        { name: 'assignee', label: 'Partner', type: 'select', options: ['Imagine1day', 'AISDA', 'NRC'], value: 'Imagine1day' },
        { name: 'sprint', label: 'Sprint', value: 'Sprint 5' }
      ], (d) => {
        DB.agile.tasks.push({ id: 'TSK-' + Date.now(), col, priority: 'Medium', ...d });
        saveDB(); renderView(); showToast('Task added.', 'success');
      });
    }

    function cycleTaskCol(id) {
      const order = ['To Do', 'In Progress', 'Done'];
      const task = DB.agile.tasks.find(t => t.id === id);
      if (!task) return;
      task.col = order[(order.indexOf(task.col) + 1) % order.length];
      saveDB(); renderView();
    }

    function renderAnalytics() {
      const t = computeTotals();
      const cpi = (t.avgActPct / 100) / Math.max(0.01, t.actualTotal / Math.max(1, t.budgetTotal));
      return `
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div class="card p-4"><div class="text-xs text-gray-500">SPI (Schedule Proxy)</div><div class="text-xl font-mono-tech font-semibold mt-1">${(t.avgActPct / 75).toFixed(2)}</div></div>
          <div class="card p-4"><div class="text-xs text-gray-500">CPI (Cost Proxy)</div><div class="text-xl font-mono-tech font-semibold mt-1">${Math.min(1.4, Math.max(0.6, cpi)).toFixed(2)}</div></div>
          <div class="card p-4"><div class="text-xs text-gray-500">EAC Estimate</div><div class="text-xl font-mono-tech font-semibold mt-1">${fmtUSD(t.budgetTotal * 1.02)}</div></div>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          ${[1,2,3,4,5,6].map(n => `<div class="card p-4"><h4 class="text-xs font-semibold mb-2">Analytics Chart #${n}</h4><div class="h-44 relative"><canvas id="anChart${n}"></canvas></div></div>`).join('')}
        </div>
      `;
    }

    function renderReportBuilder() {
      return `
        <div class="card p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-sm font-semibold">CBPF Report Builder</h3>
              <p class="text-xs text-gray-500">Generate Word (.doc), HTML, or plain-text narratives for ETH-26-S-INGO-41155.</p>
            </div>
            <div class="flex gap-2">
              <button type="button" onclick="downloadReport('doc')" class="px-3 py-1.5 rounded-lg btn-accent text-xs font-medium">Export Word (.doc)</button>
              <button type="button" onclick="downloadReport('html')" class="px-3 py-1.5 rounded-lg border border-gray-300 text-xs font-medium">Export HTML</button>
              <button type="button" onclick="downloadReport('txt')" class="px-3 py-1.5 rounded-lg border border-gray-300 text-xs font-medium">Export Text</button>
            </div>
          </div>
          <pre id="reportPreview" class="p-4 rounded-xl bg-gray-950 text-gray-100 text-xs font-mono-tech overflow-x-auto whitespace-pre-wrap">${esc(buildReportText())}</pre>
        </div>
      `;
    }

    function buildReportText() {
      const t = computeTotals();
      return [
        `CBPF PERIODIC REPORT — ${DB.meta.projectCode} (${DB.meta.period})`,
        `Consortium: Imagine1day (Lead), AISDA, NRC`,
        `Location: Zayi Woreda, Kamashi Zone, Benishangul-Gumuz, Ethiopia`,
        `Budget: ${fmtUSD(t.budgetTotal)} | Actual Spend: ${fmtUSD(t.actualTotal)}`,
        `Direct Targets: ${fmtNum(t.directTarget)} | Indirect Targets: ${fmtNum(t.indirectTarget)} | Reached: ${fmtNum(t.reached)}`,
        `Indicators: ${DB.indicators.length} (Avg ${t.avgIndPct}%) | Activities: ${DB.activities.length} (Avg ${t.avgActPct}%)`
      ].join('\n');
    }

    function downloadReport(ext) {
      const content = buildReportText();
      const mime = ext === 'html' ? 'text/html' : ext === 'doc' ? 'application/msword' : 'text/plain';
      const body = ext === 'html' ? `<pre>${esc(content)}</pre>` : content;
      const url = URL.createObjectURL(new Blob([body], { type: mime }));
      const a = document.createElement('a');
      a.href = url;
      a.download = `CBPF_Report_41155_${DB.meta.period}.${ext}`;
      a.click();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
      showToast(`Exported .${ext} report.`, 'success');
    }

    function renderImportExcel() {
      return `
        <div class="card p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-sm font-semibold">Import Projects from Excel (SheetJS)</h3>
              <p class="text-xs text-gray-500">Upload .xlsx / .csv workbooks supporting budget, logframe, beneficiaries, staff, or inventory sheets.</p>
            </div>
            <input type="file" id="excelFileInput" accept=".xlsx,.xls,.csv" onchange="handleExcelImport(event)" class="text-xs" />
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-3">
            ${IMPORT_TARGETS.map(it => `
              <div class="p-3.5 rounded-xl border border-gray-200 bg-gray-50 text-xs space-y-1">
                <div class="font-semibold">${esc(it.label)}</div>
                <div class="text-[11px] font-mono-tech text-gray-500">Hints: ${(SHEET_HINTS[it.key] || []).join(', ')}</div>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function handleExcelImport(ev) {
      const file = ev.target.files?.[0];
      if (!file) return;
      if (typeof window.XLSX === 'undefined') {
        showToast('SheetJS library is unavailable offline. Please check your connection.', 'error');
        return;
      }
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const wb = window.XLSX.read(new Uint8Array(e.target.result), { type: 'array' });
          let importedSheets = 0;
          wb.SheetNames.forEach(name => {
            const rows = window.XLSX.utils.sheet_to_json(wb.Sheets[name]);
            if (!rows.length) return;
            importedSheets++;
            const key = name.toLowerCase();
            if (key.includes('budget')) {
              rows.forEach((r, idx) => DB.budgetLines.push({
                id: 'IMP-B-' + Date.now() + '-' + idx,
                code: r.code || 'IMP',
                category: r.category || 'B. Supplies & Materials',
                lineItem: r.line_item || name,
                sector: r.sector || 'Education',
                partner: r.partner || 'Imagine1day',
                budget: Number(r.budget_usd || r.budget || 0),
                actual: Number(r.actual_usd || r.actual || 0),
                committed: Number(r.committed_usd || 0)
              }));
            } else if (key.includes('logframe') || key.includes('indicator')) {
              rows.forEach((r, idx) => DB.indicators.push({
                id: 'IMP-I-' + Date.now() + '-' + idx,
                code: r.code || `IMP.${idx + 1}`,
                sector: r.sector || 'Education',
                title: r.indicator || r.title || name,
                baseline: Number(r.baseline || 0),
                target: Number(r.target || 100),
                actual: Number(r.actual || 0),
                unit: r.unit || 'Individuals',
                verification: 'Excel Import',
                lead: r.lead || 'Imagine1day'
              }));
            } else if (key.includes('beneficiar')) {
              rows.forEach((r, idx) => DB.beneficiaries.push({
                id: 'IMP-BN-' + Date.now() + '-' + idx,
                group: r.group || name,
                sector: r.sector || 'Education',
                male: Number(r.male || 0),
                female: Number(r.female || 0),
                pwd: Number(r.pwd || 0),
                target: Number(r.target || 0),
                reached: Number(r.reached || 0)
              }));
            }
          });
          logAudit(`Imported ${importedSheets} Excel sheet(s) from ${file.name}`, 'Import');
          saveDB(); renderView();
          showToast(`Imported ${importedSheets} sheet(s) from ${file.name}.`, 'success');
        } catch (err) {
          showToast('Could not parse Excel file.', 'error');
        }
      };
      reader.readAsArrayBuffer(file);
    }

    function renderApprovals() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">Approvals Workflow</h3>
          <div class="space-y-2 text-xs">
            ${DB.approvals.map((a, i) => `
              <div class="p-3.5 rounded-xl border flex flex-wrap items-center justify-between gap-2 bg-gray-50">
                <div>
                  <div class="font-semibold">${esc(a.title)}</div>
                  <div class="text-gray-500 font-mono-tech">${esc(a.requester)} · ${fmtUSD(a.amountUsd)}</div>
                </div>
                <div class="flex items-center gap-2">
                  <span class="px-2 py-0.5 rounded-full text-[10px] ${a.status === 'Approved' ? 'bg-emerald-100 text-emerald-700' : 'bg-amber-100 text-amber-700'}">${esc(a.status)}</span>
                  <button type="button" onclick="approveItem(${i})" class="px-2.5 py-1 rounded bg-[#0f1012] text-white text-[11px]">Approve</button>
                </div>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function approveItem(i) {
      if (!DB.approvals[i]) return;
      DB.approvals[i].status = 'Approved';
      logAudit(`Approved ${DB.approvals[i].title}`, 'Approvals');
      saveDB(); renderView(); showToast('Approved.', 'success');
    }

    function renderProcurement() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">Procurement Tracker</h3>
          <div class="overflow-x-auto">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500"><tr><th class="py-2">PR #</th><th>Item</th><th>Partner</th><th class="text-right">Amount</th><th>Status</th></tr></thead>
              <tbody class="divide-y">
                ${DB.procurement.map(p => `
                  <tr>
                    <td class="py-2 font-mono-tech">${esc(p.id)}</td>
                    <td class="font-medium">${esc(p.item)}</td>
                    <td>${esc(p.partner)}</td>
                    <td class="text-right font-mono-tech">${fmtUSD(p.amountUsd)}</td>
                    <td>${esc(p.status)}</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function renderAiAssistant() {
      const t = computeTotals();
      const burn = ((t.actualTotal / Math.max(1, t.budgetTotal)) * 100).toFixed(1);
      return `
        <div class="card p-5 space-y-3 text-xs">
          <h3 class="text-sm font-semibold">MEAL &amp; Grants AI Assistant</h3>
          <p class="p-3.5 rounded-xl bg-orange-50 border border-orange-200 text-gray-800">
            <strong>Executive Brief (${esc(DB.meta.period)}):</strong> CBPF-ETH-26-S-INGO-41155 has a <strong>${burn}%</strong> financial burn rate against ${fmtUSD(t.budgetTotal)}, average LogFrame achievement of <strong>${t.avgIndPct}%</strong>, and ${fmtNum(t.reached)} beneficiaries reached.
          </p>
          <button type="button" onclick="addAuditNote('AI Assistant')" class="px-3 py-1.5 rounded-lg btn-accent font-medium">Save Briefing to Audit Log</button>
        </div>
      `;
    }

    function renderComms() {
      return `
        <div class="card p-5 space-y-3 text-xs">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-sm font-semibold">Consortium Communications Hub</h3>
            <div class="flex gap-2">
              <button type="button" onclick="selectModule('social_hub')" class="px-3 py-1.5 rounded-lg border border-gray-300 font-medium hover:bg-gray-50">Open Telegram &amp; WhatsApp Hub</button>
              <button type="button" onclick="addMessageModal()" class="px-3 py-1.5 rounded-lg btn-accent font-medium">+ Post Update</button>
            </div>
          </div>
          ${DB.messages.map(m => `
            <div class="p-3 rounded-xl border bg-gray-50 flex justify-between gap-2">
              <div><strong>${esc(m.from)}:</strong> ${esc(m.text)}</div>
              <span class="font-mono-tech text-gray-400 shrink-0">${esc(m.time)}</span>
            </div>
          `).join('')}
        </div>
      `;
    }

    let activeFormId = null;

    function ensureDataCollectionState() {
      if (!DB.dataCollection) DB.dataCollection = createInitialDatabase().dataCollection;
      if (!activeFormId || !DB.dataCollection.forms.some(f => f.id === activeFormId)) {
        activeFormId = DB.dataCollection.forms[0]?.id || '';
      }
    }

    function renderDataCollectionHub() {
      ensureDataCollectionState();
      const dc = DB.dataCollection;
      const form = dc.forms.find(f => f.id === activeFormId) || dc.forms[0];
      return `
        <div class="grid grid-cols-1 sm:grid-cols-4 gap-3">
          <div class="card p-4"><div class="text-xs text-gray-500">Active Forms</div><div class="text-2xl font-mono-tech font-semibold mt-1">${dc.forms.length}</div></div>
          <div class="card p-4"><div class="text-xs text-gray-500">Synced Submissions</div><div class="text-2xl font-mono-tech font-semibold mt-1">${dc.submissions.length}</div></div>
          <div class="card p-4"><div class="text-xs text-gray-500">Offline Queue</div><div class="text-2xl font-mono-tech font-semibold mt-1 text-[#ff4f00]">${dc.offlineQueue.length}</div></div>
          <div class="card p-4"><div class="text-xs text-gray-500">Free Connectors</div><div class="text-2xl font-mono-tech font-semibold mt-1">${dc.connectors.length}</div></div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
          <!-- KoboToolbox-Style Form Builder -->
          <div class="lg:col-span-5 card p-5 space-y-3 text-xs">
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-sm font-semibold">Kobo-Style Form Builder</h3>
              <button type="button" onclick="addFormFieldModal()" class="px-2.5 py-1 rounded-lg btn-accent font-medium">+ Add Field</button>
            </div>
            <select onchange="activeFormId=this.value;renderView()" class="w-full px-3 py-2 rounded-lg border border-gray-300 text-xs">
              ${dc.forms.map(f => `<option value="${esc(f.id)}" ${f.id === form.id ? 'selected' : ''}>${esc(f.title)} (${esc(f.source)})</option>`).join('')}
            </select>
            <div class="space-y-1.5 max-h-64 overflow-y-auto">
              ${(form?.fields || []).map(fld => `
                <div class="p-2.5 rounded-lg border bg-gray-50 flex items-center justify-between">
                  <div>
                    <div class="font-medium text-gray-900">${esc(fld.label)}</div>
                    <div class="font-mono-tech text-[10px] text-gray-500">type: ${esc(fld.type)} ${fld.required ? '· required' : ''}</div>
                  </div>
                  <button type="button" onclick="removeFormField('${esc(fld.id)}')" class="text-red-600 hover:underline text-[11px]">Remove</button>
                </div>
              `).join('')}
            </div>
          </div>

          <!-- Live Submission Runner -->
          <div class="lg:col-span-7 card p-5 space-y-3 text-xs">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h3 class="text-sm font-semibold">Live Field Submission Runner</h3>
                <p class="text-gray-500">Submit directly to DB.submissions or queue offline, and sync to LogFrame/Distributions.</p>
              </div>
              <div class="flex gap-2">
                <button type="button" onclick="syncOfflineQueue()" class="px-3 py-1.5 rounded-lg border border-gray-300 font-medium hover:bg-gray-50">Sync Queue (${dc.offlineQueue.length})</button>
                <button type="button" onclick="exportSubmissionsGeoJSON()" class="px-3 py-1.5 rounded-lg border border-gray-300 font-medium hover:bg-gray-50">Export GeoJSON</button>
              </div>
            </div>
            <form onsubmit="submitFieldForm(event, false)" class="grid grid-cols-1 sm:grid-cols-2 gap-3 bg-gray-50 p-4 rounded-xl border">
              <div>
                <label class="block font-medium text-gray-700 mb-1">Kebele</label>
                <input name="kebele" value="${esc(form?.kebeleDefault || 'Zayi 01')}" required class="w-full px-3 py-1.5 rounded-lg border bg-white" />
              </div>
              <div>
                <label class="block font-medium text-gray-700 mb-1">Sector</label>
                <select name="sector" class="w-full px-3 py-1.5 rounded-lg border bg-white">
                  ${SECTORS.map(s => `<option value="${esc(s)}">${esc(s)}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block font-medium text-gray-700 mb-1">Beneficiaries Reached</label>
                <input name="reached" type="number" min="1" value="75" required class="w-full px-3 py-1.5 rounded-lg border bg-white" />
              </div>
              <div>
                <label class="block font-medium text-gray-700 mb-1">GPS Coordinates</label>
                <div class="flex gap-1.5">
                  <input id="runnerGpsInput" name="gps" value="9.8450, 35.6210" class="flex-1 px-3 py-1.5 rounded-lg border bg-white font-mono-tech" />
                  <button type="button" onclick="captureRunnerGPS()" class="px-2.5 py-1.5 rounded-lg border bg-white hover:bg-gray-100">GPS</button>
                </div>
              </div>
              <div>
                <label class="block font-medium text-gray-700 mb-1">Date</label>
                <input name="date" type="date" value="2026-12-22" required class="w-full px-3 py-1.5 rounded-lg border bg-white" />
              </div>
              <div>
                <label class="block font-medium text-gray-700 mb-1">Photo / Receipt Ref</label>
                <input name="photoRef" value="KOBO_ZAYI_22.jpg" class="w-full px-3 py-1.5 rounded-lg border bg-white font-mono-tech" />
              </div>
              <div class="sm:col-span-2 flex flex-wrap gap-2 pt-1">
                <button type="submit" class="px-4 py-1.5 rounded-lg btn-accent font-medium">Submit &amp; Sync Now</button>
                <button type="button" onclick="queueRunnerOffline()" class="px-4 py-1.5 rounded-lg border border-gray-300 bg-white font-medium hover:bg-gray-100">Save to Offline Queue</button>
              </div>
            </form>
          </div>
        </div>

        <!-- Free / Open-Source Connectors -->
        <div class="card p-5 space-y-3 text-xs">
          <h3 class="text-sm font-semibold">Free &amp; Open-Source Data Collection Connectors</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-3">
            ${dc.connectors.map((c, idx) => `
              <div class="p-4 rounded-xl border bg-gray-50 space-y-2">
                <div class="flex items-center justify-between">
                  <div class="font-semibold text-gray-900">${esc(c.name)}</div>
                  <span class="px-2 py-0.5 rounded-full text-[10px] ${c.status === 'Connected' ? 'bg-emerald-100 text-emerald-700' : 'bg-gray-200 text-gray-700'}">${esc(c.status)}</span>
                </div>
                <div class="font-mono-tech text-[11px] text-gray-500 truncate">${esc(c.url)}</div>
                <div class="flex gap-2 pt-1">
                  <button type="button" onclick="toggleConnector(${idx})" class="px-2.5 py-1 rounded bg-[#0f1012] text-white text-[11px]">${c.status === 'Connected' ? 'Disconnect' : 'Connect'}</button>
                  <button type="button" onclick="downloadXLSFormTemplate('${esc(c.name)}')" class="px-2.5 py-1 rounded border border-gray-300 bg-white text-[11px]">XLSForm CSV</button>
                </div>
              </div>
            `).join('')}
          </div>
        </div>

        <!-- Submissions & Offline Queue -->
        <div class="card p-5 space-y-3 text-xs">
          <h3 class="text-sm font-semibold">Recent Submissions (${dc.submissions.length}) &amp; Offline Queue (${dc.offlineQueue.length})</h3>
          <div class="overflow-x-auto">
            <table class="w-full text-left">
              <thead class="border-b text-gray-500"><tr><th class="py-2">ID</th><th>Source</th><th>Kebele</th><th>Sector</th><th class="text-right">Reached</th><th>GPS</th><th>Status</th></tr></thead>
              <tbody class="divide-y">
                ${dc.offlineQueue.map(q => `
                  <tr class="bg-amber-50/50">
                    <td class="py-2 font-mono-tech">${esc(q.id)}</td>
                    <td>Offline Queue</td>
                    <td>${esc(q.kebele)}</td>
                    <td>${esc(q.sector)}</td>
                    <td class="text-right font-mono-tech">${fmtNum(q.reached)}</td>
                    <td class="font-mono-tech">${esc(q.gps)}</td>
                    <td><span class="px-2 py-0.5 rounded-full text-[10px] bg-amber-100 text-amber-700">Queued</span></td>
                  </tr>
                `).join('')}
                ${dc.submissions.map(s => `
                  <tr>
                    <td class="py-2 font-mono-tech">${esc(s.id)}</td>
                    <td>${esc(s.source)}</td>
                    <td>${esc(s.kebele)}</td>
                    <td>${esc(s.sector)}</td>
                    <td class="text-right font-mono-tech">${fmtNum(s.reached)}</td>
                    <td class="font-mono-tech">${esc(s.gps)}</td>
                    <td><span class="px-2 py-0.5 rounded-full text-[10px] bg-emerald-100 text-emerald-700">${esc(s.status)}</span></td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function addFormFieldModal() {
      ensureDataCollectionState();
      openModal('Add Kobo-Style Survey Field', [
        { name: 'label', label: 'Field Label', value: 'Verification Notes', required: true },
        { name: 'type', label: 'Field Type', type: 'select', options: ['text','number','select','gps','date','file_ref'], value: 'text' },
        { name: 'required', label: 'Required', type: 'select', options: ['Yes','No'], value: 'No' }
      ], (d) => {
        const form = DB.dataCollection.forms.find(f => f.id === activeFormId) || DB.dataCollection.forms[0];
        form.fields.push({ id: 'f_' + Date.now(), label: d.label, type: d.type, required: d.required === 'Yes' });
        logAudit(`Added survey field "${d.label}"`, 'DataCollection');
        saveDB(); renderView(); showToast('Survey field added.', 'success');
      });
    }

    function removeFormField(fieldId) {
      ensureDataCollectionState();
      const form = DB.dataCollection.forms.find(f => f.id === activeFormId) || DB.dataCollection.forms[0];
      form.fields = form.fields.filter(f => f.id !== fieldId);
      saveDB(); renderView();
    }

    function captureRunnerGPS() {
      const el = document.getElementById('runnerGpsInput');
      if (!el) return;
      if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(
          (pos) => { el.value = `${pos.coords.latitude.toFixed(4)}, ${pos.coords.longitude.toFixed(4)}`; showToast('GPS captured.', 'success'); },
          () => { el.value = '9.8482, 35.6315'; showToast('Using Zayi Woreda fallback GPS.', 'info'); }
        );
      } else {
        el.value = '9.8482, 35.6315';
      }
    }

    function readRunnerFormData() {
      const formEl = document.querySelector('#viewContainer form');
      if (!formEl) return null;
      const fd = new FormData(formEl);
      return {
        kebele: String(fd.get('kebele') || 'Zayi 01').trim(),
        sector: String(fd.get('sector') || 'Education'),
        reached: Math.max(1, Number(fd.get('reached') || 1)),
        gps: String(fd.get('gps') || '9.8450, 35.6210').trim(),
        date: String(fd.get('date') || '2026-12-22'),
        photoRef: String(fd.get('photoRef') || 'KOBO_REF.jpg').trim()
      };
    }

    function applySubmissionToIndicators(sector, reached) {
      const ind = DB.indicators.find(i => i.sector === sector);
      if (ind) ind.actual = Number(ind.actual || 0) + Number(reached || 0);
    }

    function submitFieldForm(e, queued) {
      if (e && e.preventDefault) e.preventDefault();
      ensureDataCollectionState();
      const data = readRunnerFormData();
      if (!data) return;
      const form = DB.dataCollection.forms.find(f => f.id === activeFormId) || DB.dataCollection.forms[0];
      const rec = {
        id: (queued ? 'Q-' : 'SUB-') + Date.now().toString().slice(-5),
        formId: form.id,
        formTitle: form.title,
        source: queued ? 'Offline Queue' : form.source,
        ...data,
        status: queued ? 'Queued' : 'Synced',
        retries: 0,
        lastError: ''
      };
      if (queued) {
        DB.dataCollection.offlineQueue.unshift(rec);
        logAudit(`Queued offline submission (${data.kebele}, ${data.reached} reached)`, 'DataCollection');
        showToast('Saved to offline queue.', 'info');
      } else {
        DB.dataCollection.submissions.unshift(rec);
        applySubmissionToIndicators(data.sector, data.reached);
        logAudit(`Synced field submission (${data.kebele}, ${data.reached} reached)`, 'DataCollection');
        showToast('Submission synced to LogFrame.', 'success');
      }
      saveDB(); renderView();
    }

    function queueRunnerOffline() {
      submitFieldForm(null, true);
    }

    function syncOfflineQueue() {
      ensureDataCollectionState();
      const q = DB.dataCollection.offlineQueue;
      if (!q.length) { showToast('Offline queue is already empty.', 'info'); return; }
      while (q.length) {
        const item = q.pop();
        item.status = 'Synced';
        item.source = 'KoboToolbox (Synced)';
        DB.dataCollection.submissions.unshift(item);
        applySubmissionToIndicators(item.sector, item.reached);
      }
      logAudit('Synced all queued offline submissions', 'DataCollection');
      saveDB(); renderView(); showToast('Offline queue synced.', 'success');
    }

    function toggleConnector(idx) {
      const c = DB.dataCollection?.connectors?.[idx];
      if (!c) return;
      c.status = c.status === 'Connected' ? 'Ready' : 'Connected';
      logAudit(`${c.status} connector ${c.name}`, 'DataCollection');
      saveDB(); renderView(); showToast(`${c.name}: ${c.status}`);
    }

    function downloadXLSFormTemplate(connectorName) {
      const rows = [
        ['type', 'name', 'label', 'required'],
        ['text', 'household_id', 'Household ID', 'yes'],
        ['integer', 'reached_count', 'Beneficiaries Reached', 'yes'],
        ['select_one sectors', 'sector', 'Sector', 'yes'],
        ['geopoint', 'gps_coords', 'GPS Coordinates', 'no'],
        ['image', 'receipt_photo', 'Receipt Photo', 'no']
      ];
      downloadCSV(rows, `XLSForm_${connectorName.replace(/\W+/g, '_')}.csv`);
      showToast('XLSForm template downloaded.', 'success');
    }

    function exportSubmissionsGeoJSON() {
      const subs = DB.dataCollection?.submissions || [];
      const features = subs.map(s => {
        const parts = String(s.gps || '').split(',').map(n => Number(n.trim()));
        const hasCoords = parts.length === 2 && !Number.isNaN(parts[0]) && !Number.isNaN(parts[1]);
        return {
          type: 'Feature',
          geometry: hasCoords ? { type: 'Point', coordinates: [parts[1], parts[0]] } : null,
          properties: { id: s.id, kebele: s.kebele, sector: s.sector, reached: s.reached, date: s.date, status: s.status }
        };
      });
      const url = URL.createObjectURL(new Blob([JSON.stringify({ type: 'FeatureCollection', features }, null, 2)], { type: 'application/geo+json' }));
      const a = document.createElement('a');
      a.href = url;
      a.download = `CBPF_Submissions_${DB.meta.projectCode}.geojson`;
      a.click();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
      showToast('GeoJSON exported.', 'success');
    }

    function renderSocialHub() {
      if (!DB.socialHub) DB.socialHub = createInitialDatabase().socialHub;
      const sh = DB.socialHub;
      return `
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <!-- Telegram Field Channel & Bot Bridge -->
          <div class="card p-5 space-y-3 text-xs">
            <div class="flex items-center justify-between">
              <div>
                <h3 class="text-sm font-semibold">Telegram Field Channel &amp; Bot Bridge</h3>
                <p class="text-gray-500 font-mono-tech">${esc(sh.telegram.channelHandle)} · ${esc(sh.telegram.botTokenMasked)}</p>
              </div>
              <a id="tgDeepLink" target="_blank" rel="noopener" href="${esc(buildTelegramShareUrl('CBPF-ETH-26-S-INGO-41155 field update ready.'))}" class="px-2.5 py-1 rounded-lg bg-sky-600 text-white font-medium">t.me Share</a>
            </div>
            <form onsubmit="postTelegramDispatch(event)" class="flex gap-2">
              <input id="tgDispatchInput" required placeholder="Compose Telegram field dispatch..." class="flex-1 px-3 py-1.5 rounded-lg border" />
              <button type="submit" class="px-3 py-1.5 rounded-lg btn-accent font-medium">Send</button>
            </form>
            <div class="space-y-2 max-h-56 overflow-y-auto">
              ${sh.telegram.posts.map(p => `
                <div class="p-3 rounded-xl border bg-gray-50 space-y-1">
                  <div class="flex justify-between font-mono-tech text-[10px] text-gray-500"><span>${esc(p.tag)}</span><span>${esc(p.time)} · ${p.views} views</span></div>
                  <div class="text-gray-900">${esc(p.text)}</div>
                </div>
              `).join('')}
            </div>
          </div>

          <!-- WhatsApp Field Desk -->
          <div class="card p-5 space-y-3 text-xs">
            <div class="flex items-center justify-between">
              <div>
                <h3 class="text-sm font-semibold">WhatsApp Field Desk &amp; Broadcast</h3>
                <p class="text-gray-500 font-mono-tech">${esc(sh.whatsapp.deskNumber)} · ${esc(sh.whatsapp.broadcastList)}</p>
              </div>
              <a target="_blank" rel="noopener" href="${esc(buildWhatsAppShareUrl('CBPF Zayi Woreda brief: PDM & distribution on track.'))}" class="px-2.5 py-1 rounded-lg bg-emerald-600 text-white font-medium">wa.me Link</a>
            </div>
            <form onsubmit="sendWhatsAppDesk(event)" class="flex gap-2">
              <input id="waDeskInput" required placeholder="Message Woreda focal points..." class="flex-1 px-3 py-1.5 rounded-lg border" />
              <button type="submit" class="px-3 py-1.5 rounded-lg bg-[#0f1012] text-white font-medium">Broadcast</button>
            </form>
            <div class="space-y-2 max-h-56 overflow-y-auto">
              ${sh.whatsapp.threads.map(m => `
                <div class="p-3 rounded-xl border ${m.direction === 'out' ? 'bg-emerald-50/60 border-emerald-200' : 'bg-gray-50'} space-y-1">
                  <div class="flex justify-between text-[10px] text-gray-500 font-mono-tech"><span>${esc(m.contact)} (${esc(m.kebele)})</span><span>${esc(m.receipt)} · ${esc(m.time)}</span></div>
                  <div class="text-gray-900">${esc(m.text)}</div>
                </div>
              `).join('')}
            </div>
          </div>
        </div>

        <!-- Unified Cross-Post Feed -->
        <div class="card p-5 space-y-3 text-xs">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-sm font-semibold">Unified Consortium Feed &amp; Cross-Post Bar</h3>
            <div class="flex flex-wrap gap-2">
              <button type="button" onclick="crossPostBrief(['Telegram','WhatsApp'])" class="px-3 py-1.5 rounded-lg btn-accent font-medium">Cross-Post Brief (TG + WA)</button>
              <button type="button" onclick="copyBriefText()" class="px-3 py-1.5 rounded-lg border border-gray-300 font-medium hover:bg-gray-50">Copy Brief</button>
            </div>
          </div>
          <div class="space-y-2">
            ${sh.unifiedFeed.map(f => `
              <div class="p-3.5 rounded-xl border bg-gray-50 flex flex-wrap items-center justify-between gap-2">
                <div>
                  <div class="font-semibold text-gray-900">${esc(f.title)}</div>
                  <div class="text-gray-600">${esc(f.summary)}</div>
                </div>
                <div class="font-mono-tech text-[11px] text-[#ff4f00]">${esc((f.channels || []).join(' · '))} · ${esc(f.time)}</div>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function buildTelegramShareUrl(text) {
      return `https://t.me/share/url?url=${encodeURIComponent(window.location.href)}&text=${encodeURIComponent(text)}`;
    }
    function buildWhatsAppShareUrl(text) {
      return `https://wa.me/?text=${encodeURIComponent(text)}`;
    }

    function postTelegramDispatch(e) {
      e.preventDefault();
      const input = document.getElementById('tgDispatchInput');
      const text = (input?.value || '').trim();
      if (!text) return;
      DB.socialHub.telegram.posts.unshift({ id: 'TG-' + Date.now(), tag: `${DB.meta.period} · Field`, text, time: 'Just now', views: 1 });
      logAudit(`Posted Telegram dispatch: ${text.slice(0, 60)}`, 'SocialHub');
      saveDB(); renderView(); showToast('Telegram dispatch posted.', 'success');
    }

    function sendWhatsAppDesk(e) {
      e.preventDefault();
      const input = document.getElementById('waDeskInput');
      const text = (input?.value || '').trim();
      if (!text) return;
      DB.socialHub.whatsapp.threads.unshift({ id: 'WA-' + Date.now(), contact: 'Zayi Broadcast', kebele: 'All Kebeles', direction: 'out', text, receipt: 'Sent', time: 'Just now' });
      logAudit(`Broadcast WhatsApp brief: ${text.slice(0, 60)}`, 'SocialHub');
      saveDB(); renderView(); showToast('WhatsApp broadcast sent.', 'success');
    }

    function crossPostBrief(channels) {
      const t = computeTotals();
      const summary = `${DB.meta.projectCode} (${DB.meta.period}): ${fmtNum(t.reached)} reached, ${t.avgIndPct}% LogFrame avg.`;
      DB.socialHub.unifiedFeed.unshift({ id: 'FED-' + Date.now(), title: 'CBPF Consortium Brief', channels, summary, time: 'Just now' });
      DB.socialHub.telegram.posts.unshift({ id: 'TG-' + Date.now(), tag: 'Cross-Post', text: summary, time: 'Just now', views: 12 });
      logAudit(`Cross-posted brief to ${channels.join(', ')}`, 'SocialHub');
      saveDB(); renderView(); showToast(`Cross-posted to ${channels.join(' & ')}.`, 'success');
    }

    function copyBriefText() {
      const text = buildReportText();
      try {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(text).catch(() => {});
        }
      } catch (_) {}
      showToast('Formatted brief ready to paste.', 'success');
    }

    function addMessageModal() {
      openModal('Post Consortium Update', [
        { name: 'from', label: 'Sender / Partner', value: DB.meta.user?.name || 'Mohammed Sultan Tura' },
        { name: 'text', label: 'Message', value: '', required: true }
      ], (d) => {
        DB.messages.unshift({ id: 'MSG-' + Date.now(), from: d.from, text: d.text, time: 'Just now' });
        saveDB(); renderView(); showToast('Update posted.', 'success');
      });
    }

    function renderSupport() {
      return `
        <div class="card p-5 space-y-3 text-xs">
          <h3 class="text-sm font-semibold">Support Desk</h3>
          ${DB.tickets.map(tk => `
            <div class="p-3 rounded-xl border bg-gray-50 flex justify-between">
              <span><strong>${esc(tk.id)}:</strong> ${esc(tk.subject)}</span>
              <span class="font-mono-tech text-emerald-700">${esc(tk.status)}</span>
            </div>
          `).join('')}
        </div>
      `;
    }

    function renderBackupSync() {
      return `
        <div class="card p-5 space-y-4 text-xs">
          <h3 class="text-sm font-semibold">Backup &amp; Sync</h3>
          <p class="text-gray-500">Last local save: <span class="font-mono-tech">${esc(DB.meta.lastUpdated)}</span></p>
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="exportBackupJSON()" class="px-3 py-1.5 rounded-lg btn-accent font-medium">Download JSON Backup</button>
            <label class="px-3 py-1.5 rounded-lg border border-gray-300 font-medium cursor-pointer hover:bg-gray-50">
              Restore JSON Backup
              <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden" />
            </label>
          </div>
        </div>
      `;
    }

    function importBackupJSON(ev) {
      const file = ev.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          if (!parsed.projects || !parsed.budgetLines) throw new Error('Invalid backup');
          DB = { ...createInitialDatabase(), ...parsed };
          logAudit(`Restored JSON backup from ${file.name}`, 'Backup');
          saveDB(); renderAll(); showToast('Backup restored.', 'success');
        } catch (err) {
          showToast('Invalid JSON backup file.', 'error');
        }
      };
      reader.readAsText(file);
    }

    function ensureCloudConfig() {
      if (!DB.cloudConfig) {
        DB.cloudConfig = {
          provider: 'cloudflare_r2',
          endpoint: '',
          bucket: 'cbpf-41155-backups',
          deployTarget: 'github_pages',
          repoUrl: 'https://github.com/org/mpms-cbpf',
          deployHookUrl: '',
          autoSyncOnSave: false,
          lastCloudSync: null
        };
      }
      return DB.cloudConfig;
    }

    function renderCloudDeploy() {
      const cfg = ensureCloudConfig();
      const snapshotKB = (new Blob([JSON.stringify(DB)]).size / 1024).toFixed(1);
      return `
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
          <div class="card p-5 space-y-3 text-xs">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-semibold">Free Cloud Storage</h3>
              <span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-mono-tech text-[10px]">Ready</span>
            </div>
            <p class="text-gray-500">Connect Cloudflare R2, Supabase Storage, or GitHub Releases snapshots without embedding secret keys in client HTML.</p>
            <div class="space-y-2">
              <label class="block font-medium text-gray-700">Storage Provider</label>
              <select id="cloudProvider" class="w-full px-3 py-2 rounded-lg border border-gray-300">
                <option value="cloudflare_r2" ${cfg.provider === 'cloudflare_r2' ? 'selected' : ''}>Cloudflare R2 (10 GB/mo free, zero egress)</option>
                <option value="supabase_storage" ${cfg.provider === 'supabase_storage' ? 'selected' : ''}>Supabase Storage (1 GB free tier)</option>
                <option value="github_releases" ${cfg.provider === 'github_releases' ? 'selected' : ''}>GitHub Repo / Releases Snapshot</option>
              </select>
              <label class="block font-medium text-gray-700">Presigned Upload / Bucket Endpoint</label>
              <input id="cloudEndpoint" value="${esc(cfg.endpoint || '')}" placeholder="https://your-worker.workers.dev/upload" class="w-full px-3 py-2 rounded-lg border border-gray-300 font-mono-tech" />
              <label class="block font-medium text-gray-700">Bucket / Prefix</label>
              <input id="cloudBucket" value="${esc(cfg.bucket || 'cbpf-41155-backups')}" class="w-full px-3 py-2 rounded-lg border border-gray-300 font-mono-tech" />
              <label class="flex items-center gap-2 pt-1 text-gray-700">
                <input id="cloudAutoSync" type="checkbox" ${cfg.autoSyncOnSave ? 'checked' : ''} />
                <span>Queue cloud sync reminder on save</span>
              </label>
            </div>
            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="saveCloudConfig()" class="px-3 py-1.5 rounded-lg btn-accent font-medium">Save Storage Config</button>
              <button type="button" onclick="pushCloudSnapshot()" class="px-3 py-1.5 rounded-lg border border-gray-300 font-medium hover:bg-gray-50">Push Snapshot</button>
            </div>
            <div class="text-[11px] font-mono-tech text-gray-500 pt-1">
              Payload: ${snapshotKB} KB · Last sync: ${esc(cfg.lastCloudSync || 'Not yet synced')}
            </div>
          </div>

          <div class="card p-5 space-y-3 text-xs">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-semibold">Free Static Deployments</h3>
              <span class="px-2 py-0.5 rounded-full bg-orange-50 text-[#ff4f00] font-mono-tech text-[10px]">Single-File</span>
            </div>
            <p class="text-gray-500">Deploy this standalone HTML app to free static hosts with CI/CD or deploy hooks.</p>
            <div class="space-y-2">
              <label class="block font-medium text-gray-700">Deployment Target</label>
              <select id="deployTarget" class="w-full px-3 py-2 rounded-lg border border-gray-300">
                <option value="github_pages" ${cfg.deployTarget === 'github_pages' ? 'selected' : ''}>GitHub Pages (Actions workflow)</option>
                <option value="cloudflare_pages" ${cfg.deployTarget === 'cloudflare_pages' ? 'selected' : ''}>Cloudflare Pages (Unlimited bandwidth free tier)</option>
                <option value="netlify" ${cfg.deployTarget === 'netlify' ? 'selected' : ''}>Netlify (Build hook / CLI)</option>
                <option value="vercel" ${cfg.deployTarget === 'vercel' ? 'selected' : ''}>Vercel (Static deploy)</option>
              </select>
              <label class="block font-medium text-gray-700">Repository / Live Site URL</label>
              <input id="deployRepoUrl" value="${esc(cfg.repoUrl || '')}" placeholder="https://username.github.io/mpms-cbpf/" class="w-full px-3 py-2 rounded-lg border border-gray-300 font-mono-tech" />
              <label class="block font-medium text-gray-700">Deploy Hook URL (Optional)</label>
              <input id="deployHookUrl" value="${esc(cfg.deployHookUrl || '')}" placeholder="https://api.netlify.com/build_hooks/..." class="w-full px-3 py-2 rounded-lg border border-gray-300 font-mono-tech" />
            </div>
            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="saveCloudConfig()" class="px-3 py-1.5 rounded-lg btn-accent font-medium">Save Deploy Target</button>
              <button type="button" onclick="triggerDeployHook()" class="px-3 py-1.5 rounded-lg border border-gray-300 font-medium hover:bg-gray-50">Trigger Deploy Hook</button>
            </div>
          </div>

          <div class="card p-5 space-y-3 text-xs">
            <h3 class="text-sm font-semibold">GitHub Actions Workflow</h3>
            <p class="text-gray-500">Drop this workflow into <code class="font-mono-tech">.github/workflows/deploy.yml</code> to auto-publish on push.</p>
            <pre class="p-3 rounded-xl bg-gray-950 text-gray-100 text-[11px] font-mono-tech overflow-x-auto">${esc(buildDeployWorkflow())}</pre>
            <button type="button" onclick="downloadDeployWorkflow()" class="px-3 py-1.5 rounded-lg border border-gray-300 font-medium hover:bg-gray-50">Download deploy.yml</button>
          </div>
        </div>
      `;
    }

    function buildDeployWorkflow() {
      return [
        'name: Deploy MPMS CBPF',
        'on:',
        '  push:',
        '    branches: [main]',
        'permissions:',
        '  pages: write',
        '  id-token: write',
        'jobs:',
        '  deploy:',
        '    environment:',
        '      name: github-pages',
        '    runs-on: ubuntu-latest',
        '    steps:',
        '      - uses: actions/checkout@v4',
        '      - uses: actions/upload-pages-artifact@v3',
        '        with:',
        '          path: .',
        '      - uses: actions/deploy-pages@v4'
      ].join('\n');
    }

    function saveCloudConfig() {
      const cfg = ensureCloudConfig();
      const el = (id) => document.getElementById(id);
      if (el('cloudProvider')) cfg.provider = el('cloudProvider').value;
      if (el('cloudEndpoint')) cfg.endpoint = el('cloudEndpoint').value.trim();
      if (el('cloudBucket')) cfg.bucket = el('cloudBucket').value.trim() || 'cbpf-41155-backups';
      if (el('cloudAutoSync')) cfg.autoSyncOnSave = !!el('cloudAutoSync').checked;
      if (el('deployTarget')) cfg.deployTarget = el('deployTarget').value;
      if (el('deployRepoUrl')) cfg.repoUrl = el('deployRepoUrl').value.trim();
      if (el('deployHookUrl')) cfg.deployHookUrl = el('deployHookUrl').value.trim();
      logAudit(`Updated cloud storage (${cfg.provider}) & deploy (${cfg.deployTarget}) settings`, 'Cloud & Deploy');
      saveDB();
      showToast('Cloud & deployment settings saved.', 'success');
    }

    async function pushCloudSnapshot() {
      saveCloudConfig();
      const cfg = ensureCloudConfig();
      const payload = {
        projectCode: DB.meta.projectCode,
        period: DB.meta.period,
        bucket: cfg.bucket,
        exportedAt: new Date().toISOString(),
        data: DB
      };
      if (!cfg.endpoint) {
        exportBackupJSON();
        cfg.lastCloudSync = new Date().toISOString().slice(0, 16).replace('T', ' ') + ' (Local JSON)';
        saveDB();
        renderView();
        showToast('No endpoint set — downloaded local JSON snapshot instead.', 'info');
        return;
      }
      try {
        const res = await fetch(cfg.endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });
        if (!res.ok) throw new Error('HTTP ' + res.status);
        cfg.lastCloudSync = new Date().toISOString().slice(0, 16).replace('T', ' ');
        logAudit(`Pushed snapshot to ${cfg.provider}`, 'Cloud & Deploy');
        saveDB();
        renderView();
        showToast('Cloud snapshot uploaded.', 'success');
      } catch (err) {
        showToast(`Cloud upload failed (${err.message}). Local backup remains saved.`, 'error');
      }
    }

    async function triggerDeployHook() {
      saveCloudConfig();
      const cfg = ensureCloudConfig();
      if (!cfg.deployHookUrl) {
        downloadDeployWorkflow();
        showToast('No deploy hook URL set — downloaded deploy.yml instead.', 'info');
        return;
      }
      try {
        const res = await fetch(cfg.deployHookUrl, { method: 'POST' });
        if (!res.ok) throw new Error('HTTP ' + res.status);
        logAudit(`Triggered deploy hook for ${cfg.deployTarget}`, 'Cloud & Deploy');
        saveDB();
        showToast('Deploy hook triggered.', 'success');
      } catch (err) {
        showToast(`Deploy hook failed (${err.message}).`, 'error');
      }
    }

    function downloadDeployWorkflow() {
      const url = URL.createObjectURL(new Blob([buildDeployWorkflow()], { type: 'text/yaml' }));
      const a = document.createElement('a');
      a.href = url;
      a.download = 'deploy.yml';
      a.click();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
      showToast('Downloaded deploy.yml.', 'success');
    }

    function renderAudit() {
      return `
        <div class="card p-5 space-y-3 text-xs">
          <h3 class="text-sm font-semibold">Audit &amp; Compliance Log (${DB.auditLog.length})</h3>
          <div class="space-y-2 max-h-[500px] overflow-y-auto">
            ${DB.auditLog.map(a => `
              <div class="p-3 rounded-xl border flex justify-between gap-2 bg-gray-50">
                <div><strong>${esc(a.module)}</strong> · ${esc(a.action)} <span class="text-gray-400">(${esc(a.user)})</span></div>
                <span class="font-mono-tech text-gray-400 shrink-0">${esc(a.time)}</span>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function renderCva5w() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">5W, CVA Tranches &amp; PDM</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
            ${DB.cvaTranches.map(c => `
              <div class="p-4 rounded-xl border border-gray-200 bg-gray-50 text-xs space-y-1">
                <div class="font-semibold text-gray-900">${esc(c.tranche)}</div>
                <div class="text-gray-600">Households: <span class="font-mono-tech">${fmtNum(c.households)}</span> · Kebeles: ${esc(c.kebeles)}</div>
                <div class="font-mono-tech text-[#ff4f00] font-semibold">Disbursed: ${fmtUSD(c.disbursedUsd)} · ${esc(c.status)}</div>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function renderSectors() {
      return `
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          ${SECTORS.map(s => {
            const count = DB.indicators.filter(i => i.sector === s).length;
            const sum = DB.budgetLines.filter(b => b.sector === s).reduce((acc, b) => acc + b.budget, 0);
            return `
              <div class="card p-4 space-y-1.5">
                <div class="text-sm font-semibold">${esc(s)}</div>
                <div class="text-xs text-gray-500">${count} LogFrame indicators</div>
                <div class="text-sm font-mono-tech text-[#ff4f00] font-semibold">${fmtUSD(sum)}</div>
              </div>
            `;
          }).join('')}
        </div>
      `;
    }

    function renderStudents() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">Education EMIS &amp; ASR Student Profiles</h3>
          <div class="overflow-x-auto">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500"><tr><th class="py-2">Student</th><th>Grade</th><th>School</th><th>Gender</th><th>PWD</th><th class="text-right">Attendance</th></tr></thead>
              <tbody class="divide-y">
                ${DB.students.map(st => `
                  <tr>
                    <td class="py-2 font-medium">${esc(st.name)}</td>
                    <td>${esc(st.grade)}</td>
                    <td>${esc(st.school)}</td>
                    <td>${esc(st.gender)}</td>
                    <td>${st.pwd ? 'Yes' : 'No'}</td>
                    <td class="text-right font-mono-tech">${st.attendance}%</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function renderUsers() {
      const roster = [
        { name: 'Mohammed Sultan Tura', email: 'mohammedscho2023@gmail.com', role: 'Admin (Owner)', status: 'Primary' },
        { name: 'Mohammed Sultan Tura (Alt)', email: 'mstbedpm5402@gmail.com', role: 'Admin (Backup)', status: 'Secondary' },
        { name: 'MEAL Coordinator', email: 'me-lead@imagine1day.org', role: 'MEAL Lead', status: 'Active' }
      ];
      return `
        <div class="card p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-sm font-semibold">Users &amp; RBAC Access</h3>
              <p class="text-xs text-gray-600">Current session: <strong class="font-mono-tech">${esc(DB.meta.user?.email)}</strong> (${esc(DB.meta.user?.role)})</p>
            </div>
            <button type="button" onclick="openAuthGate()" class="px-3 py-1.5 rounded-lg btn-accent text-xs font-medium">Switch User / Role</button>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-xs text-left">
              <thead class="border-b text-gray-500"><tr><th class="py-2">Name</th><th>Email</th><th>Role</th><th>Status</th></tr></thead>
              <tbody class="divide-y">
                ${roster.map(r => `
                  <tr>
                    <td class="py-2 font-medium">${esc(r.name)}</td>
                    <td class="font-mono-tech">${esc(r.email)}</td>
                    <td>${esc(r.role)}</td>
                    <td><span class="px-2 py-0.5 rounded-full text-[10px] bg-orange-50 text-[#ff4f00] font-medium">${esc(r.status)}</span></td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function renderPeriodicReports() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">Periodic CBPF Submissions</h3>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-xs">
            <div class="p-4 rounded-xl border bg-gray-50"><div class="font-semibold">2026-Q1 Interim</div><div class="text-emerald-700 mt-1">Submitted</div></div>
            <div class="p-4 rounded-xl border bg-gray-50"><div class="font-semibold">2026-Q2 Mid-Term</div><div class="text-emerald-700 mt-1">Submitted</div></div>
            <div class="p-4 rounded-xl border bg-gray-50"><div class="font-semibold">2026-Q4 Final</div><div class="text-[#ff4f00] mt-1">Draft Ready</div></div>
          </div>
        </div>
      `;
    }

    function renderMilestones() {
      return `
        <div class="card p-5 space-y-3">
          <h3 class="text-sm font-semibold">Key Grant Milestones</h3>
          <ul class="space-y-2 text-xs">
            <li class="p-3 rounded-xl border flex justify-between"><span>Consortium Inception &amp; Woreda Entry</span><span class="font-mono-tech text-emerald-700">100%</span></li>
            <li class="p-3 rounded-xl border flex justify-between"><span>CVA Tranche 1 &amp; EiE Kit Rollout</span><span class="font-mono-tech text-[#ff4f00]">84%</span></li>
            <li class="p-3 rounded-xl border flex justify-between"><span>Endline PDM &amp; Financial Closure</span><span class="font-mono-tech text-gray-500">Scheduled</span></li>
          </ul>
        </div>
      `;
    }

    function renderGenericModule(mod) {
      return `
        <div class="card p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-sm font-semibold">${esc(mod.label)}</h3>
              <p class="text-xs text-gray-500">Category: ${esc(mod.cat)} · Workspace bound to ${esc(DB.meta.projectCode)} (${esc(DB.meta.period)})</p>
            </div>
            <button type="button" onclick="addAuditNote('${esc(mod.label)}')" class="px-3 py-1.5 rounded-lg btn-accent text-xs font-medium">+ Log Activity Note</button>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-xs">
            <div class="p-4 rounded-xl border bg-gray-50">
              <div class="text-gray-500">Audit Entries</div>
              <div class="text-xl font-mono-tech font-semibold mt-1">${DB.auditLog.length}</div>
            </div>
            <div class="p-4 rounded-xl border bg-gray-50">
              <div class="text-gray-500">Pending Approvals</div>
              <div class="text-xl font-mono-tech font-semibold mt-1">${DB.approvals.filter(a => a.status === 'Pending').length}</div>
            </div>
            <div class="p-4 rounded-xl border bg-gray-50">
              <div class="text-gray-500">Messages</div>
              <div class="text-xl font-mono-tech font-semibold mt-1">${DB.messages.length}</div>
            </div>
          </div>
          <div class="space-y-2 text-xs">
            <div class="font-semibold text-gray-700">Recent Compliance &amp; Activity Log</div>
            ${DB.auditLog.slice(0, 8).map(a => `
              <div class="p-3 rounded-xl border border-gray-200 flex items-center justify-between gap-2">
                <span><strong>${esc(a.module)}:</strong> ${esc(a.action)}</span>
                <span class="font-mono-tech text-[11px] text-gray-400 shrink-0">${esc(a.time)}</span>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function addAuditNote(moduleLabel) {
      openModal(`Log Note — ${moduleLabel}`, [
        { name: 'action', label: 'Note / Action', value: '', required: true }
      ], (d) => {
        if (!d.action.trim()) return;
        logAudit(d.action.trim(), moduleLabel);
        saveDB(); renderView(); showToast('Note logged.', 'success');
      });
    }

    /* =========================================================================
       8. CHARTS & EXPORTS (SAFE GUARDED)
       ========================================================================= */
    function afterRenderCharts(id) {
      if (typeof window.Chart === 'undefined') return;
      try {
        if (id === 'dashboard') {
          const cats = [...new Set(DB.budgetLines.map(b => b.category))];
          const budgets = cats.map(c => DB.budgetLines.filter(b => b.category === c).reduce((s, b) => s + b.budget, 0));
          const actuals = cats.map(c => DB.budgetLines.filter(b => b.category === c).reduce((s, b) => s + b.actual, 0));
          const ctx1 = document.getElementById('dashBvaChart');
          if (ctx1) {
            charts.bva = new window.Chart(ctx1, {
              type: 'bar',
              data: {
                labels: cats.map(c => c.split(' ')[0]),
                datasets: [
                  { label: 'Budget', data: budgets, backgroundColor: '#111827', borderRadius: 6 },
                  { label: 'Actual', data: actuals, backgroundColor: '#ff4f00', borderRadius: 6 }
                ]
              },
              options: { responsive: true, maintainAspectRatio: false }
            });
          }
          const ctx2 = document.getElementById('dashSectorChart');
          if (ctx2) {
            charts.sec = new window.Chart(ctx2, {
              type: 'doughnut',
              data: {
                labels: SECTORS,
                datasets: [{
                  data: SECTORS.map(s => DB.budgetLines.filter(b => b.sector === s).reduce((acc, b) => acc + b.budget, 0)),
                  backgroundColor: ['#ff4f00', '#111827', '#2563eb', '#059669', '#d97706', '#7c3aed']
                }]
              },
              options: { responsive: true, maintainAspectRatio: false }
            });
          }
        } else if (id === 'agile') {
          const ctx = document.getElementById('burndownChart');
          if (ctx) {
            charts.bd = new window.Chart(ctx, {
              type: 'line',
              data: {
                labels: ['D1', 'D2', 'D3', 'D4', 'D5', 'D6', 'D7'],
                datasets: [
                  { label: 'Ideal', data: [40, 33, 27, 20, 13, 7, 0], borderColor: '#9ca3af', borderDash: [4, 4] },
                  { label: 'Actual', data: [40, 35, 29, 24, 18, 14, 11], borderColor: '#ff4f00', fill: false }
                ]
              },
              options: { responsive: true, maintainAspectRatio: false }
            });
          }
        } else if (id === 'analytics') {
          for (let n = 1; n <= 6; n++) {
            const el = document.getElementById(`anChart${n}`);
            if (!el) continue;
            charts['an' + n] = new window.Chart(el, {
              type: n % 2 === 0 ? 'bar' : 'line',
              data: {
                labels: ['Q1', 'Q2', 'Q3', 'Q4'],
                datasets: [{
                  label: 'Index',
                  data: [22 + n * 4, 45 + n * 3, 68 + n * 2, 82 + n],
                  borderColor: '#ff4f00',
                  backgroundColor: 'rgba(255,79,0,0.22)',
                  borderRadius: 4
                }]
              },
              options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } } }
            });
          }
        }
      } catch (err) {
        console.warn('Chart rendering skipped:', err);
      }
    }

    function downloadCSV(rows, filename) {
      const csv = rows.map(r => r.map(v => `"${String(v ?? '').replace(/"/g, '""')}"`).join(',')).join('\n');
      const url = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' }));
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      a.click();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    function exportBackupJSON() {
      const url = URL.createObjectURL(new Blob([JSON.stringify(DB, null, 2)], { type: 'application/json' }));
      const a = document.createElement('a');
      a.href = url;
      a.download = `MPMS_Backup_${DB.meta.projectCode}.json`;
      a.click();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
      showToast('JSON backup exported.', 'success');
    }

    /* =========================================================================
       9. SAFE BOOTSTRAP
       ========================================================================= */
    window.addEventListener('DOMContentLoaded', () => {
      try {
        const cancelBtn = document.getElementById('confirmCancelBtn');
        const okBtn = document.getElementById('confirmOkBtn');
        if (cancelBtn) cancelBtn.onclick = closeConfirm;
        if (okBtn) okBtn.onclick = () => {
          const cb = confirmCallback;
          closeConfirm();
          if (typeof cb === 'function') cb();
        };

        saveDB(true);
        renderAll();
        safeIcons();
      } catch (err) {
        console.error('MPMS boot error:', err);
        const el = document.getElementById('viewContainer');
        if (el) {
          el.innerHTML = `<div class="card p-5 text-xs text-red-700 border-red-200 bg-red-50"><strong>MPMS Boot Error:</strong> ${esc(err.message || err)}</div>`;
        }
      }
    });
  </script>
</body>
</html>
