<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0f766e" />
  <title>My Personal Finance</title>
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Cpath fill='%23232e63' d='M42 4 16 17l3 7 26-13z'/%3E%3Cpath fill='%23232e63' d='M55 10 24 23l3 7 31-13z'/%3E%3Crect x='4' y='20' width='56' height='40' rx='6' fill='%232bc5f5'/%3E%3Crect x='44' y='32' width='18' height='16' rx='4' fill='%23232e63' stroke='%23ffffff' stroke-width='3'/%3E%3Ccircle cx='51' cy='40' r='3.5' fill='%23ffffff'/%3E%3C/svg%3E" />
  <!-- Chart.js for interactive visualizations -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --bg: #f1f5f9;
      --surface: #ffffff;
      --surface-2: #f8fafc;
      --ink: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --brand: #0f766e;
      --brand-dark: #115e59;
      --brand-soft: #ccfbf1;
      --accent: #0d9488;
      --danger: #b91c1c;
      --danger-soft: #fee2e2;
      --warn: #b45309;
      --warn-soft: #fef3c7;
      --radius-md: 12px;
      --shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
      --header-h: 66px;
      --bottom-h: 64px;
    }

    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      background: var(--bg);
      color: var(--ink);
      font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    /* Top Header */
    .topbar {
      height: var(--header-h);
      background: linear-gradient(125deg, #0f172a 0%, #134e4a 100%);
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 0 18px;
      position: sticky;
      top: 0;
      z-index: 60;
      box-shadow: 0 2px 12px rgba(15, 23, 42, 0.18);
    }
    .topbar-left { display: flex; align-items: center; gap: 11px; min-width: 0; }
    .app-logo {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      display: grid;
      place-items: center;
      padding: 3px;
      flex-shrink: 0;
      box-shadow: 0 2px 8px rgba(2, 6, 23, 0.25);
    }
    .app-logo svg {
      width: 100%;
      height: 100%;
      display: block;
    }
    .entry-logo-wrap {
      width: 68px;
      height: 68px;
      border-radius: 16px;
      background: #ffffff;
      border: 2px solid rgba(255, 255, 255, 0.35);
      display: grid;
      place-items: center;
      padding: 6px;
      margin-bottom: 14px;
      box-shadow: 0 10px 26px rgba(2, 6, 23, 0.35);
    }
    .entry-logo-wrap svg {
      width: 100%;
      height: 100%;
      display: block;
    }
    .brand-title { font-size: 1rem; font-weight: 700; line-height: 1.15; white-space: nowrap; }
    .brand-sub {
      font-size: 0.72rem;
      color: #cbd5e1;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 360px;
    }

    .topbar-controls {
      display: flex;
      align-items: center;
      gap: 7px;
      overflow-x: auto;
      padding: 4px 0;
      scrollbar-width: none;
    }
    .topbar-controls::-webkit-scrollbar { display: none; }

    .pill-status {
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
      white-space: nowrap;
      background: rgba(255, 255, 255, 0.16);
      color: #ecfdf5;
    }
    .pill-status.online { background: #dcfce7; color: #166534; }
    .pill-status.offline { background: var(--warn-soft); color: var(--warn); }
    .pill-status.auth { background: #e0f2fe; color: #075985; }

    .hdr-input {
      height: 32px;
      border-radius: 8px;
      border: 1px solid rgba(255, 255, 255, 0.25);
      background: rgba(255, 255, 255, 0.95);
      color: var(--ink);
      font-size: 0.8rem;
      padding: 0 9px;
    }
    .hdr-input.owner { width: 145px; font-weight: 600; }
    .hdr-input.year { width: 76px; text-align: center; font-weight: 700; }

    button, .btn-like {
      height: 32px;
      padding: 0 10px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--ink);
      font-size: 0.78rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      white-space: nowrap;
      transition: transform 0.08s ease, background 0.15s ease;
    }
    button:active, .btn-like:active { transform: scale(0.98); }
    .topbar button, .topbar .btn-like {
      background: rgba(255, 255, 255, 0.12);
      color: #fff;
      border-color: rgba(255, 255, 255, 0.22);
    }
    .topbar button:hover, .topbar .btn-like:hover { background: rgba(255, 255, 255, 0.22); }
    button.primary { background: #14b8a6; color: #042f2e; border-color: #14b8a6; }
    button.primary:hover { background: #2dd4bf; }
    button.danger { background: var(--danger-soft); color: var(--danger); border-color: #fecaca; }
    button.mini { height: 26px; padding: 0 8px; font-size: 0.72rem; }

    /* Desktop Tab Bar */
    .tabbar-wrap {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 0 18px;
      position: sticky;
      top: var(--header-h);
      z-index: 50;
      overflow-x: auto;
      scrollbar-width: thin;
    }
    .tabbar {
      max-width: 1520px;
      margin: 0 auto;
      display: flex;
      gap: 4px;
    }
    .tab-btn {
      height: 44px;
      border: none;
      background: transparent;
      color: var(--muted);
      border-radius: 0;
      border-bottom: 2.5px solid transparent;
      padding: 0 13px;
      font-size: 0.84rem;
      font-weight: 600;
    }
    .tab-btn:hover { color: var(--ink); background: var(--surface-2); }
    .tab-btn.active { color: var(--brand); border-bottom-color: var(--brand); font-weight: 700; }

    /* Main Content */
    .content {
      max-width: 1520px;
      margin: 0 auto;
      padding: 18px 20px 88px;
    }

    .month-bar {
      display: flex;
      align-items: center;
      gap: 6px;
      overflow-x: auto;
      padding: 2px 2px 12px;
    }
    .month-pill {
      height: 32px;
      padding: 0 13px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--muted);
      font-size: 0.8rem;
      font-weight: 700;
      flex-shrink: 0;
    }
    .month-pill.active { background: var(--brand); color: #fff; border-color: var(--brand); }
    .cycle-chip {
      margin-left: auto;
      font-size: 0.76rem;
      color: var(--muted);
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 6px 12px;
      border-radius: 999px;
      white-space: nowrap;
      flex-shrink: 0;
    }

    /* KPIs */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(215px, 1fr));
      gap: 12px;
      margin-bottom: 16px;
    }
    .kpi {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 15px 16px;
      box-shadow: var(--shadow);
    }
    .kpi-label { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.05em; color: var(--muted); font-weight: 700; }
    .kpi-value { font-size: 1.45rem; font-weight: 800; margin-top: 6px; font-variant-numeric: tabular-nums; }
    .kpi-sub { font-size: 0.76rem; color: var(--muted); margin-top: 4px; }
    .pos { color: var(--brand); }
    .neg { color: var(--danger); }

    /* Cards & Grids */
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
      gap: 14px;
      margin-bottom: 16px;
    }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 16px;
      box-shadow: var(--shadow);
      margin-bottom: 16px;
    }
    .card-head {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 10px;
    }
    .card h2 { margin: 0; font-size: 0.98rem; }
    .card p.desc { margin: 2px 0 0; font-size: 0.79rem; color: var(--muted); }

    .badge {
      display: inline-flex;
      align-items: center;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.73rem;
      font-weight: 700;
      background: var(--brand-soft);
      color: var(--brand-dark);
    }
    .badge.warn { background: var(--warn-soft); color: var(--warn); }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      padding: 10px;
      border-radius: 10px;
      background: var(--surface-2);
      border: 1px solid var(--border);
      margin-bottom: 12px;
    }

    .table-wrap {
      overflow: auto;
      max-height: 500px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: var(--surface);
    }
    table { width: 100%; border-collapse: collapse; font-size: 0.8rem; font-variant-numeric: tabular-nums; }
    th, td {
      border-bottom: 1px solid var(--border);
      border-right: 1px solid #f1f5f9;
      padding: 6px 8px;
      text-align: left;
      white-space: nowrap;
    }
    th { position: sticky; top: 0; z-index: 5; background: var(--surface-2); color: #334155; font-weight: 700; }
    td.num, th.num { text-align: right; }
    tr.group-row td { background: #f0fdfa; color: var(--brand-dark); font-weight: 700; }
    tr.total-row td { background: var(--surface-2); font-weight: 800; }
    .sticky-col { position: sticky; left: 0; z-index: 3; background: var(--surface); }
    th.sticky-col { z-index: 8; background: var(--surface-2); }
    tr.group-row .sticky-col { background: #f0fdfa; }

    input.inp, select.inp {
      height: 30px;
      padding: 0 7px;
      border-radius: 7px;
      border: 1px solid #cbd5e1;
      background: #fff;
      color: var(--ink);
      font-size: 0.78rem;
    }
    input.inp.num { width: 84px; text-align: right; font-variant-numeric: tabular-nums; }
    input.inp.pct { width: 70px; text-align: right; }
    input.inp.day { width: 62px; text-align: right; }
    input.inp.text { width: 155px; }
    input.inp:focus, select.inp:focus { outline: 2px solid var(--accent); border-color: var(--accent); }

    .chart-box { position: relative; height: 265px; }
    .hidden { display: none !important; }

    /* Auth Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.58);
      z-index: 120;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-card {
      width: 100%;
      max-width: 420px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 20px 50px rgba(15, 23, 42, 0.3);
    }
    .modal-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin: 12px 0 14px; }
    .modal-tab { justify-content: center; height: 36px; border-radius: 9px; }
    .modal-tab.active { background: var(--brand-soft); color: var(--brand-dark); border-color: #99f6e4; font-weight: 700; }
    .field { display: flex; flex-direction: column; gap: 4px; margin-bottom: 12px; }
    .field label { font-size: 0.78rem; font-weight: 700; color: #334155; }
    .field input { height: 38px; width: 100%; }
    .auth-error {
      background: var(--danger-soft);
      color: var(--danger);
      border: 1px solid #fecaca;
      border-radius: 8px;
      padding: 8px 10px;
      font-size: 0.8rem;
      margin-bottom: 10px;
    }

    /* Entry Gate Screen */
    .entry-gate {
      position: fixed;
      inset: 0;
      z-index: 200;
      background: linear-gradient(135deg, #0f172a 0%, #115e59 55%, #0f766e 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      color: #fff;
    }
    .entry-card {
      width: 100%;
      max-width: 480px;
      background: rgba(15, 23, 42, 0.78);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 20px;
      padding: 28px;
      box-shadow: 0 24px 60px rgba(2, 6, 23, 0.45);
    }
    .entry-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
      background: rgba(20, 184, 166, 0.2);
      border: 1px solid rgba(94, 234, 212, 0.45);
      color: #99f6e4;
      margin-bottom: 14px;
    }
    .entry-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: #2dd4bf;
      box-shadow: 0 0 10px #2dd4bf;
    }
    .entry-dot.offline {
      background: #fbbf24;
      box-shadow: 0 0 10px #fbbf24;
    }
    .entry-title {
      margin: 0 0 8px;
      font-size: 1.65rem;
      font-weight: 800;
      letter-spacing: -0.02em;
    }
    .entry-desc {
      margin: 0 0 18px;
      font-size: 0.9rem;
      line-height: 1.5;
      color: #cbd5e1;
    }
    .entry-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }
    .entry-btn-primary {
      flex: 1 1 200px;
      height: 44px;
      border-radius: 12px;
      border: none;
      background: #14b8a6;
      color: #042f2e;
      font-size: 0.92rem;
      font-weight: 800;
      cursor: pointer;
      justify-content: center;
    }
    .entry-btn-primary:hover { background: #2dd4bf; }
    .entry-btn-secondary {
      height: 44px;
      padding: 0 16px;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.25);
      background: rgba(255, 255, 255, 0.1);
      color: #fff;
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
      justify-content: center;
    }
    .entry-btn-secondary:hover { background: rgba(255, 255, 255, 0.18); }

    /* Toast */
    .toast {
      position: fixed;
      right: 18px;
      bottom: 82px;
      z-index: 130;
      background: #0f172a;
      color: #fff;
      padding: 10px 14px;
      border-radius: 10px;
      font-size: 0.8rem;
      font-weight: 600;
      box-shadow: 0 8px 24px rgba(15, 23, 42, 0.28);
      opacity: 0;
      transform: translateY(8px);
      transition: opacity 0.2s ease, transform 0.2s ease;
      pointer-events: none;
    }
    .toast.show { opacity: 1; transform: translateY(0); }

    /* Mobile Bottom Navigation */
    .bottom-nav {
      display: none;
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      height: var(--bottom-h);
      background: var(--surface);
      border-top: 1px solid var(--border);
      z-index: 70;
      padding: 4px 4px;
      justify-content: space-around;
      align-items: center;
      overflow-x: auto;
      box-shadow: 0 -4px 14px rgba(15, 23, 42, 0.08);
    }
    .bottom-btn {
      flex: 1 0 auto;
      min-width: 56px;
      height: 54px;
      border: none;
      background: transparent;
      color: var(--muted);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      font-size: 0.64rem;
      font-weight: 700;
      border-radius: 10px;
      padding: 0 4px;
    }
    .bottom-btn.active { color: var(--brand); background: var(--brand-soft); }

    body.read-only .content input,
    body.read-only .content select,
    body.read-only .content button[type="submit"],
    body.read-only .content button.danger {
      pointer-events: none;
      opacity: 0.65;
    }

    @media (max-width: 900px) {
      .tabbar-wrap { display: none; }
      .bottom-nav { display: flex; }
      .content { padding: 14px 12px 84px; }
      .grid-2 { grid-template-columns: 1fr; }
      .brand-sub { display: none; }
    }
  </style>
</head>
<body>
  <!-- Login Gate Screen -->
  <div id="entryGate" class="entry-gate" role="dialog" aria-modal="true" aria-labelledby="entryTitle">
    <div class="entry-card">
      <div class="entry-logo-wrap" aria-hidden="true">
        <svg viewBox="0 0 64 64" role="img" aria-label="Wallet logo">
          <path fill="#232e63" d="M42 4 16 17l3 7 26-13z" />
          <path fill="#232e63" d="M55 10 24 23l3 7 31-13z" />
          <rect x="4" y="20" width="56" height="40" rx="6" fill="#2bc5f5" />
          <rect x="44" y="32" width="18" height="16" rx="4" fill="#232e63" stroke="#ffffff" stroke-width="3" />
          <circle cx="51" cy="40" r="3.5" fill="#ffffff" />
        </svg>
      </div>
      <div class="entry-badge" id="entryStatusBadge">
        <span class="entry-dot" id="entryDot"></span>
        <span id="entryStatusText">Checking connection...</span>
      </div>
      <h1 class="entry-title" id="entryTitle">My Personal Finance</h1>
      <p class="entry-desc" id="entryDesc">
        Log in or register anytime — even offline. Your account and finance data are stored locally on this device.
      </p>

      <div class="modal-tabs" style="margin:0 0 12px;">
        <button type="button" id="gateTabLogin" class="modal-tab active" onclick="setGateAuthTab('login')">Log In</button>
        <button type="button" id="gateTabRegister" class="modal-tab" onclick="setGateAuthTab('register')">Register</button>
      </div>

      <div id="gateAuthError" class="auth-error hidden"></div>

      <form id="gateAuthForm" onsubmit="handleGateAuthSubmit(event)">
        <div class="field">
          <label for="gateUsername" style="color:#e2e8f0;">Username or Email</label>
          <input id="gateUsername" class="inp" type="text" autocomplete="username" required placeholder="e.g. maria@example.com" />
        </div>
        <div class="field">
          <label for="gatePassword" style="color:#e2e8f0;">PIN or Password (min 4 chars)</label>
          <input id="gatePassword" class="inp" type="password" autocomplete="current-password" minlength="4" required placeholder="Enter PIN or password" />
        </div>
        <div id="gateConfirmWrap" class="field hidden">
          <label for="gateConfirm" style="color:#e2e8f0;">Confirm PIN or Password</label>
          <input id="gateConfirm" class="inp" type="password" autocomplete="new-password" minlength="4" placeholder="Repeat PIN or password" />
        </div>
        <div class="entry-actions" style="margin-top:14px;">
          <button type="submit" id="gateSubmitBtn" class="entry-btn-primary">Log In &amp; Continue</button>
          <button type="button" class="entry-btn-secondary" onclick="recheckOnlineGate()">Recheck Online</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Sticky Topbar -->
  <header class="topbar">
    <div class="topbar-left">
      <div class="app-logo" aria-hidden="true">
        <svg viewBox="0 0 64 64" role="img" aria-label="My Personal Finance wallet logo">
          <path fill="#232e63" d="M42 4 16 17l3 7 26-13z" />
          <path fill="#232e63" d="M55 10 24 23l3 7 31-13z" />
          <rect x="4" y="20" width="56" height="40" rx="6" fill="#2bc5f5" />
          <rect x="44" y="32" width="18" height="16" rx="4" fill="#232e63" stroke="#ffffff" stroke-width="3" />
          <circle cx="51" cy="40" r="3.5" fill="#ffffff" />
        </svg>
      </div>
      <div>
        <div class="brand-title">My Personal Finance</div>
        <div class="brand-sub" id="ownerSubtitle">28th–27th Cycle • Category % Budgets • Offline Ready</div>
      </div>
    </div>

    <div class="topbar-controls">
      <input id="ownerNameInput" class="hdr-input owner" type="text" placeholder="Owner name" oninput="onOwnerNameChange(this.value)" />
      <input id="yearInput" class="hdr-input year" type="number" min="1900" max="2100" step="1" oninput="onYearChange(this.value)" title="Finance Year" />
      <span id="offlineBadge" class="pill-status online">Offline Ready</span>
      <span id="saveStatus" class="pill-status">Saved</span>
      <button id="editModeBtn" onclick="toggleEditMode()">Edit: ON</button>
      <button onclick="undoState()" title="Undo (Ctrl+Z)">Undo</button>
      <button onclick="redoState()" title="Redo (Ctrl+Y)">Redo</button>
      <button class="primary" onclick="saveNow(true)">Save</button>
      <button onclick="saveBackupJSON()">Backup JSON</button>
      <label class="btn-like" style="margin:0;">
        Restore <input type="file" accept=".json" style="display:none" onchange="importBackupJSON(event)" />
      </label>
      <button onclick="downloadCSV()">CSV</button>
      <button onclick="downloadSummaryHTML()">Report</button>
      <button id="logoutBtn" onclick="logoutOfflineUser()">Log Out</button>
      <button class="danger" onclick="resetAllData()">Reset</button>
    </div>
  </header>

  <!-- Desktop Tab Bar -->
  <nav class="tabbar-wrap" aria-label="Desktop Navigation">
    <div class="tabbar" id="tabBar">
      <button class="tab-btn active" data-view="monthly">📊 Monthly Budget</button>
      <button class="tab-btn" data-view="annual">📅 Annual Overview</button>
      <button class="tab-btn" data-view="utilities">⚡ Utilities &amp; Logs</button>
      <button class="tab-btn" data-view="food">🥗 Food</button>
      <button class="tab-btn" data-view="nonfood">🧴 Non-Food</button>
      <button class="tab-btn" data-view="loans">💳 Loans</button>
      <button class="tab-btn" data-view="savings">🏦 Savings</button>
      <button class="tab-btn" data-view="archive">🗂️ Archive</button>
    </div>
  </nav>

  <!-- Main Content -->
  <main class="content">
    <div id="monthBarWrap" class="month-bar"></div>

    <!-- 1. MONTHLY BUDGET -->
    <section id="view-monthly">
      <div class="kpi-grid">
        <div class="kpi">
          <div class="kpi-label">Total Monthly Income</div>
          <div class="kpi-value pos" id="kpiIncome">₱0.00</div>
          <div class="kpi-sub">Manual income sources</div>
        </div>
        <div class="kpi">
          <div class="kpi-label">Computed Category Budget</div>
          <div class="kpi-value" id="kpiComputedBudget">₱0.00</div>
          <div class="kpi-sub" id="kpiItemBudgetSub">Item budgets sum: ₱0.00</div>
        </div>
        <div class="kpi">
          <div class="kpi-label">Total Monthly Expenses</div>
          <div class="kpi-value" id="kpiExpenses">₱0.00</div>
          <div class="kpi-sub" id="kpiBudgetVariance">Variance: ₱0.00</div>
        </div>
        <div class="kpi">
          <div class="kpi-label">Cash Balance</div>
          <div class="kpi-value" id="kpiBalance">₱0.00</div>
          <div class="kpi-sub" id="kpiSavingsSub">Savings logged: ₱0.00</div>
        </div>
      </div>

      <div class="grid-2">
        <div class="card">
          <div class="card-head">
            <div>
              <h2>Category % &amp; Computed Budget</h2>
              <p class="desc">Budgets compute from Total Income × Category %.</p>
            </div>
            <div style="display:flex;gap:6px;align-items:center;flex-wrap:wrap;">
              <span class="badge" id="pctSumBadge">Total: 100.0%</span>
              <button class="mini" onclick="normalizePercentages()">Normalize 100%</button>
            </div>
          </div>
          <div style="display:flex;align-items:center;gap:8px;margin-bottom:8px;font-size:0.78rem;color:var(--muted);">
            <span>Split inside category:</span>
            <select id="splitMode" class="inp" onchange="onSplitModeChange()">
              <option value="equal">Equal across items</option>
              <option value="manual">Keep manual item budgets</option>
            </select>
          </div>
          <div class="table-wrap" style="max-height:320px;">
            <table>
              <thead>
                <tr>
                  <th>Category</th>
                  <th class="num">%</th>
                  <th class="num">Budget</th>
                  <th class="num">Actual</th>
                  <th class="num">Remaining</th>
                </tr>
              </thead>
              <tbody id="pctTableBody"></tbody>
              <tfoot>
                <tr class="total-row">
                  <td>TOTAL</td>
                  <td class="num" id="pctFooterSum">100.0%</td>
                  <td class="num" id="pctFooterBudget">₱0.00</td>
                  <td class="num" id="pctFooterActual">₱0.00</td>
                  <td class="num" id="pctFooterRem">₱0.00</td>
                </tr>
              </tfoot>
            </table>
          </div>
        </div>

        <div class="card">
          <div class="card-head">
            <div>
              <h2>Income &amp; Savings Deposits</h2>
              <p class="desc">Editable notes on every income source and savings tranche.</p>
            </div>
            <button class="mini" onclick="saveNow(true)">Save</button>
          </div>
          <div class="table-wrap" style="max-height:175px;margin-bottom:10px;">
            <table>
              <thead><tr><th>Income Source</th><th>Note</th><th class="num">Amount</th></tr></thead>
              <tbody id="incomeTableBody"></tbody>
            </table>
          </div>
          <div class="table-wrap" style="max-height:175px;">
            <table>
              <thead><tr><th>Tranche</th><th>Date</th><th>Note</th><th class="num">Amount</th></tr></thead>
              <tbody id="savingsLogBody"></tbody>
            </table>
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-head">
          <div>
            <h2>Manual Expense Entry</h2>
            <p class="desc">Add dated expenses, filter by day, edit inline, or remove.</p>
          </div>
          <div style="display:flex;gap:6px;align-items:center;">
            <input id="filterDate" class="inp" type="date" onchange="renderLedger()" />
            <button class="mini" onclick="clearDateFilter()">All Dates</button>
          </div>
        </div>
        <form class="toolbar" onsubmit="addExpenseEntry(event)">
          <input id="expDate" class="inp" type="date" required />
          <select id="expGroup" class="inp" onchange="populateItemSelect()"></select>
          <select id="expItem" class="inp"></select>
          <input id="expNote" class="inp text" type="text" placeholder="Note / receipt" />
          <input id="expAmount" class="inp num" type="number" step="0.01" min="0.01" placeholder="Amount" required />
          <button type="submit" class="primary">+ Add Expense</button>
        </form>
        <div class="table-wrap" style="max-height:250px;">
          <table>
            <thead><tr><th>Date</th><th>Group</th><th>Item</th><th>Note</th><th class="num">Amount</th><th>Actions</th></tr></thead>
            <tbody id="ledgerBody"></tbody>
          </table>
        </div>
      </div>

      <div class="grid-2">
        <div class="card">
          <h2>Computed Budget vs. Actual Spend</h2>
          <div class="chart-box"><canvas id="catChart"></canvas></div>
        </div>
        <div class="card">
          <h2>Daily Spend Trend (28th–27th)</h2>
          <div class="chart-box"><canvas id="dailyChart"></canvas></div>
        </div>
      </div>

      <div class="card">
        <div class="card-head">
          <div>
            <h2>Daily Expense Matrix (28th–27th)</h2>
            <p class="desc">Add items per category, rename items inline, set budgets, or override daily cells.</p>
          </div>
          <div style="display:flex;gap:6px;align-items:center;flex-wrap:wrap;">
            <select id="newItemGroup" class="inp"></select>
            <input id="newItemName" class="inp text" type="text" placeholder="New item name" />
            <button class="mini" onclick="addCustomItem()">+ Add Item</button>
          </div>
        </div>
        <div class="table-wrap">
          <table id="dailyMatrixTable"></table>
        </div>
      </div>
    </section>

    <!-- 2. ANNUAL OVERVIEW -->
    <section id="view-annual" class="hidden">
      <div class="card">
        <h2 id="annualHeading">Annual Cycle Comparison</h2>
        <div class="chart-box" style="height:310px;"><canvas id="annualChart"></canvas></div>
      </div>
      <div class="card">
        <div class="table-wrap">
          <table>
            <thead>
              <tr><th>Month</th><th>Cycle</th><th class="num">Income</th><th class="num">Budget</th><th class="num">Expenses</th><th class="num">Savings</th><th class="num">Balance</th></tr>
            </thead>
            <tbody id="annualTableBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- 3. UTILITIES & LOGS -->
    <section id="view-utilities" class="hidden">
      <div class="card">
        <div class="card-head">
          <div>
            <h2>Utilities &amp; Logs Categories</h2>
            <p class="desc">Add, rename, or delete categories, customize column headers, and record monthly notes.</p>
          </div>
        </div>
        <form class="toolbar" style="margin-bottom:0;" onsubmit="addUtilityCategory(event)">
          <input id="newUtilName" class="inp text" type="text" placeholder="Category name (e.g., Trash Fee)" required />
          <input id="newUtilColA" class="inp" type="text" placeholder="Col 1 label" style="width:120px;" />
          <input id="newUtilColB" class="inp" type="text" placeholder="Col 2 label" style="width:120px;" />
          <button type="submit" class="primary">+ Add Category</button>
        </form>
      </div>
      <div class="grid-2" id="utilitiesGrid"></div>
    </section>

    <!-- 4. FOOD TRACKER -->
    <section id="view-food" class="hidden">
      <div class="card">
        <h2 id="foodHeading">Food Tracker — Manual Entry</h2>
        <p class="desc">Entries roll directly into the Grocery Store / Wet Market matrix below.</p>
        <form class="toolbar" onsubmit="addStoreEntry(event, 'food')">
          <input id="foodDate" class="inp" type="date" required />
          <select id="foodMonth" class="inp"></select>
          <select id="foodStore" class="inp">
            <option value="gs">Grocery Store</option>
            <option value="wm">Wet Market</option>
          </select>
          <select id="foodItem" class="inp"></select>
          <input id="foodNote" class="inp text" type="text" placeholder="Note / qty" />
          <input id="foodAmount" class="inp num" type="number" step="0.01" min="0.01" placeholder="Amount" required />
          <button type="submit" class="primary">+ Add Food</button>
        </form>
        <div class="table-wrap" style="max-height:220px;">
          <table>
            <thead><tr><th>Date</th><th>Month</th><th>Store</th><th>Item</th><th>Note</th><th class="num">Amount</th><th>Actions</th></tr></thead>
            <tbody id="foodLedgerBody"></tbody>
          </table>
        </div>
      </div>
      <div class="card">
        <h2>Food Matrix</h2>
        <div class="table-wrap"><table id="foodTable"></table></div>
      </div>
    </section>

    <!-- 5. NON-FOOD TRACKER -->
    <section id="view-nonfood" class="hidden">
      <div class="card">
        <h2 id="nonfoodHeading">Non-Food Tracker — Manual Entry</h2>
        <p class="desc">Entries roll directly into the Grocery Store / Wet Market matrix below.</p>
        <form class="toolbar" onsubmit="addStoreEntry(event, 'nonfood')">
          <input id="nonfoodDate" class="inp" type="date" required />
          <select id="nonfoodMonth" class="inp"></select>
          <select id="nonfoodStore" class="inp">
            <option value="gs">Grocery Store</option>
            <option value="wm">Wet Market</option>
          </select>
          <select id="nonfoodItem" class="inp"></select>
          <input id="nonfoodNote" class="inp text" type="text" placeholder="Note / qty" />
          <input id="nonfoodAmount" class="inp num" type="number" step="0.01" min="0.01" placeholder="Amount" required />
          <button type="submit" class="primary">+ Add Non-Food</button>
        </form>
        <div class="table-wrap" style="max-height:220px;">
          <table>
            <thead><tr><th>Date</th><th>Month</th><th>Store</th><th>Item</th><th>Note</th><th class="num">Amount</th><th>Actions</th></tr></thead>
            <tbody id="nonfoodLedgerBody"></tbody>
          </table>
        </div>
      </div>
      <div class="card">
        <h2>Non-Food Matrix</h2>
        <div class="table-wrap"><table id="nonfoodTable"></table></div>
      </div>
    </section>

    <!-- 6. LOANS -->
    <section id="view-loans" class="hidden">
      <div class="card">
        <div class="card-head">
          <div>
            <h2>Annual Loan Monitoring</h2>
            <p class="desc">Edit loan names, starting balances, monthly payments, and notes.</p>
          </div>
          <form class="toolbar" style="margin:0;" onsubmit="addAccount('loans', event)">
            <input id="newLoanName" class="inp text" type="text" placeholder="New loan account name" required />
            <input id="newLoanBalance" class="inp num" type="number" step="0.01" value="0" placeholder="Starting balance" />
            <button type="submit" class="primary">+ Add Loan</button>
          </form>
        </div>
      </div>
      <div class="grid-2" id="loansGrid"></div>
    </section>

    <!-- 7. SAVINGS -->
    <section id="view-savings" class="hidden">
      <div class="card">
        <div class="card-head">
          <div>
            <h2>Annual Savings Monitoring</h2>
            <p class="desc">Edit account names, base balances, monthly deposits, and notes.</p>
          </div>
          <form class="toolbar" style="margin:0;" onsubmit="addAccount('savings', event)">
            <input id="newSavingsName" class="inp text" type="text" placeholder="New savings account name" required />
            <input id="newSavingsBalance" class="inp num" type="number" step="0.01" value="0" placeholder="Base balance" />
            <button type="submit" class="primary">+ Add Savings</button>
          </form>
        </div>
      </div>
      <div class="grid-2" id="savingsGrid"></div>
    </section>

    <!-- 8. ARCHIVE -->
    <section id="view-archive" class="hidden">
      <div class="card">
        <div class="card-head">
          <div>
            <h2>Yearly Finance Archive</h2>
            <p class="desc">Previous years are automatically saved when you switch years. Open any year to review or export.</p>
          </div>
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <button type="button" class="mini primary" onclick="snapshotCurrentYearToArchive(); renderArchiveView(); showToast('Current year archived');">Snapshot Now</button>
            <button type="button" class="mini" onclick="exportAllArchivesJSON()">Export All Years</button>
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Year</th>
                <th>Status</th>
                <th class="num">Income</th>
                <th class="num">Expenses</th>
                <th class="num">Savings</th>
                <th class="num">Balance</th>
                <th class="num">Entries</th>
                <th>Actions</th>
              </tr>
            </thead>
            <tbody id="archiveTableBody"></tbody>
          </table>
        </div>
      </div>
    </section>
  </main>

  <!-- Mobile Bottom Navigation -->
  <nav class="bottom-nav" id="mobileAppNav" aria-label="Mobile Navigation">
    <button class="bottom-btn active" data-view="monthly">📊<span>Budget</span></button>
    <button class="bottom-btn" data-view="annual">📅<span>Annual</span></button>
    <button class="bottom-btn" data-view="utilities">⚡<span>Utils</span></button>
    <button class="bottom-btn" data-view="food">🥗<span>Food</span></button>
    <button class="bottom-btn" data-view="nonfood">🧴<span>Non-Food</span></button>
    <button class="bottom-btn" data-view="loans">💳<span>Loans</span></button>
    <button class="bottom-btn" data-view="savings">🏦<span>Savings</span></button>
    <button class="bottom-btn" data-view="archive">🗂️<span>Archive</span></button>
  </nav>

  <!-- Offline Log In / Register Modal -->
  <div id="authModal" class="modal-backdrop hidden" role="dialog" aria-modal="true" aria-labelledby="authModalTitle">
    <div class="modal-card">
      <div class="card-head" style="margin-bottom:4px;">
        <div>
          <h2 id="authModalTitle">Offline Account</h2>
          <p class="desc">Stored locally in your browser using PBKDF2-SHA256.</p>
        </div>
        <button type="button" class="mini" onclick="closeAuthModal()">✕</button>
      </div>

      <div class="modal-tabs">
        <button type="button" id="tabLogin" class="modal-tab active" onclick="setAuthTab('login')">Log In</button>
        <button type="button" id="tabRegister" class="modal-tab" onclick="setAuthTab('register')">Register</button>
      </div>

      <div id="authError" class="auth-error hidden"></div>

      <form id="authForm" onsubmit="handleAuthSubmit(event)">
        <div class="field">
          <label for="authUsername">Username or Email</label>
          <input id="authUsername" class="inp" type="text" autocomplete="username" required placeholder="e.g. maria@example.com" />
        </div>
        <div class="field">
          <label for="authPassword">PIN or Password (min 4 chars)</label>
          <input id="authPassword" class="inp" type="password" autocomplete="current-password" minlength="4" required placeholder="Enter PIN or password" />
        </div>
        <div id="authConfirmWrap" class="field hidden">
          <label for="authConfirm">Confirm PIN or Password</label>
          <input id="authConfirm" class="inp" type="password" autocomplete="new-password" minlength="4" placeholder="Repeat PIN or password" />
        </div>
        <div style="display:flex;gap:8px;justify-content:flex-end;margin-top:6px;">
          <button type="button" onclick="closeAuthModal()">Cancel</button>
          <button type="submit" id="authSubmitBtn" class="primary">Log In</button>
        </div>
      </form>
    </div>
  </div>

  <div id="toast" class="toast">Saved</div>

  <script>
    const SPEC = {
      months: [
        { sheet: "Jan", title: "DEC. 28 - JAN. 27 (JANUARY)" },
        { sheet: "Feb", title: "JAN. 28 - FEB. 27 (FEBRUARY)" },
        { sheet: "Mar", title: "FEB. 28 - MAR. 27 (MARCH)" },
        { sheet: "Apr", title: "MAR. 28 - APR. 27 (APRIL)" },
        { sheet: "May", title: "APR. 28 - MAY. 27 (MAY)" },
        { sheet: "Jun", title: "MAY. 28 - JUN. 27 (JUNE)" },
        { sheet: "Jul", title: "JUN. 28 - JUL. 27 (JULY)" },
        { sheet: "Aug", title: "JUL. 28 - AUG. 27 (AUGUST)" },
        { sheet: "Sep", title: "AUG. 28 - SEP. 27 (SEPTEMBER)" },
        { sheet: "Oct", title: "SEP. 28 - OCT. 27 (OCTOBER)" },
        { sheet: "Nov", title: "OCT. 28 - NOV. 27 (NOVEMBER)" },
        { sheet: "Dec", title: "NOV. 28 - DEC. 27 (DECEMBER)" }
      ],
      categories_pct: [
        { category: "Work", pct: 0.0 },
        { category: "Household", pct: 36.0 },
        { category: "Personal", pct: 15.0 },
        { category: "Utility", pct: 7.0 },
        { category: "Health", pct: 10.0 },
        { category: "Transactional", pct: 7.0 },
        { category: "Education", pct: 10.0 },
        { category: "Savings", pct: 15.0 }
      ],
      income_sources: ["Salary 1", "Salary 2", "13th Month / Bonus", "Side Hustle", "Other Income"],
      expense_groups: [
        { group: "WORK", item: "Commute / Transport" },
        { group: "WORK", item: "Meals / Supplies" },
        { group: "HOUSEHOLD", item: "Groceries/Food" },
        { group: "HOUSEHOLD", item: "Groceries/NonFood" },
        { group: "HOUSEHOLD", item: "House Repair" },
        { group: "PERSONAL", item: "Load" },
        { group: "PERSONAL", item: "Grooming" },
        { group: "PERSONAL", item: "Clothes/Shoes" },
        { group: "PERSONAL", item: "Entertainment & Recreation" },
        { group: "UTILITY", item: "Electric Bill" },
        { group: "UTILITY", item: "Water" },
        { group: "UTILITY", item: "Gas" },
        { group: "UTILITY", item: "Internet" },
        { group: "HEALTH", item: "Medicine / Check-ups" },
        { group: "TRANSACTIONAL", item: "Service Fees" },
        { group: "TRANSACTIONAL", item: "Loans" },
        { group: "TRANSACTIONAL", item: "Gift" },
        { group: "TRANSACTIONAL", item: "Padala" },
        { group: "TRANSACTIONAL", item: "Charity" },
        { group: "EDUCATION", item: "Tuition / Books" },
        { group: "EDUCATION", item: "School Allowance" }
      ],
      daily_dates: [28,29,30,31,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27],
      food_items: ["RICE","OIL","SOY SAUCE","VINEGAR","FISH SAUCE","CANNED/ MEAT LOAF","CANNED/SARDINES","CANNED/GRINDPORK","SEASONING/MAGIC SARAP","SINIGANG MIX / KNORR","BREEDING MIX","SUGAR","COFFEE","MILO","MILK","CREAMER","BREAD","NOODLES / PASTA","YAKULT / YOGURT","SNACKS","WINE /ALCOHOL DRINKS","JUICES / SODA","CONDENSE / EVAP","MARGARINE / BUTTER","FLOUR / CORNSTARCH","GINGER","PEPPER / SPICE","GARLICS","ONIONS","LUMPIA WRAPPER","EGGS","BEEF MEAT","CHICKEN MEAT","PORK MEAT","FISH / SEAFOODS","VEGATABLES","SALT"],
      nonfood_items: ["DISWASHING LIQUID","DISWASHING SPONGE","TOOTHPASTE","TOOTHBRUSH","FLOORWAX","ALCOHOL","SKIN CARE","HAIRWAX","LOTION","EFFICASCENT","APPLIANCES","KITCHEN UTENSILS","CLEANING AGENT/ZONROX","FACIAL WASH","SHAMPOO","CONDITIONER","BODY SOAP","BAR SOAP","POWDER SOAP","FAB CON","COTTON","ALBATROS","APPLIANCES-ELECTRIC FAN","APPLIANCES-REF","APPLIANCES-KETTLE","FURNITURE-CHAIRS","FURNITURE-TABLE","OTHERS","REPAIR & CONSTRUCTIONS","BULB","WIRING","ROOFING","TSHIRT / PANTS","CURTAIN"]
    };

    const STORAGE_KEY = "pf_web_v1";
    const ARCHIVE_KEY_PREFIX = "pf_web_year_archives_v1";
    const AUTH_USERS_KEY = "pf_offline_users_v1";
    const AUTH_SESSION_KEY = "pf_offline_session_v1";
    function userStorageKey(username) {
      const u = (username || "").trim().toLowerCase();
      return u ? `${STORAGE_KEY}__user__${u}` : STORAGE_KEY;
    }
    function userArchiveKey(username) {
      const u = (username || "").trim().toLowerCase();
      return u ? `${ARCHIVE_KEY_PREFIX}__user__${u}` : ARCHIVE_KEY_PREFIX;
    }
    function getActiveStorageKey() {
      return userStorageKey(getSessionUser());
    }
    function getActiveArchiveKey() {
      return userArchiveKey(getSessionUser());
    }
    const DB_NAME = "pf_web_offline_db";
    const DB_STORE = "snapshots";
    const MONTHS = SPEC.months.map(m => m.sheet);
    const MONTH_INDEX = Object.fromEntries(MONTHS.map((m, i) => [m, i + 1]));
    const DATES = SPEC.daily_dates;
    const SAVINGS_TRANCHES = ["13th", "28th", "Extra 1", "Extra 2"];
    const GROUP_TO_CAT = {
      WORK: "Work", HOUSEHOLD: "Household", PERSONAL: "Personal",
      UTILITY: "Utility", HEALTH: "Health", TRANSACTIONAL: "Transactional", EDUCATION: "Education"
    };

    function esc(s) {
      return String(s ?? "")
        .replace(/&/g, "&amp;")
        .replace(/"/g, "&quot;")
        .replace(/</g, "&lt;");
    }
    function fmt(n) {
      return "₱" + (Number(n) || 0).toLocaleString("en-PH", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    }
    function defaultDateForMonth(m) {
      const idx = MONTH_INDEX[m] || 1;
      const y = idx === 1 ? 2026 : 2027;
      const mo = String(idx === 1 ? 12 : idx - 1).padStart(2, "0");
      return `${y}-${mo}-28`;
    }

    function defaultState() {
      const pctMap = Object.fromEntries(SPEC.categories_pct.map(c => [c.category, Number(c.pct) || 0]));
      const monthly = {};
      for (const m of MONTHS) {
        const budgets = {}, daily = {};
        for (const r of SPEC.expense_groups) {
          budgets[r.item] = 0;
          daily[r.item] = Object.fromEntries(DATES.map(d => [d, 0]));
        }
        monthly[m] = {
          percentages: { ...pctMap },
          splitMode: "equal",
          income: Object.fromEntries(SPEC.income_sources.map(s => [s, 0])),
          incomeNotes: Object.fromEntries(SPEC.income_sources.map(s => [s, ""])),
          savingsLog: Object.fromEntries(SAVINGS_TRANCHES.map(t => [t, { date: defaultDateForMonth(m), amount: 0, note: "" }])),
          budgets, daily, customItems: [], itemRenames: {}, ledger: []
        };
      }
      const mkStore = (items) => Object.fromEntries(items.map(it => [it, Object.fromEntries(MONTHS.map(m => [m, { gs: 0, wm: 0 }]))]));
      const utilNames = ["Electric","Gas Stove","Food & Groceries","Health","Water","Internet & Load","Non-Food & Household","Educational"];
      const utilityMeta = {
        Electric: ["Total","kWh"], "Gas Stove": ["Total","kg"], "Food & Groceries": ["Supermarket","Wet Market"],
        Health: ["Medicine","Check-ups"], Water: ["Total","cu/m"], "Internet & Load": ["Internet","Load"],
        "Non-Food & Household": ["Supermarket","Wet Market"], Educational: ["Child 1","Child 2"]
      };
      const utilities = Object.fromEntries(utilNames.map(u => [u, Object.fromEntries(MONTHS.map(m => [m, { a: 0, b: 0, note: "" }]))]));
      const loans = Object.fromEntries(["BPI Credit Card","Loan Slot 2","Loan Slot 3","BPI Loan","Loan Slot 5","Loan Slot 6"].map(l => [l, { balance: 0, payments: Object.fromEntries(MONTHS.map(m => [m, 0])), notes: {} }]));
      const savings = Object.fromEntries(["BPI","MAYA","MARIBANK","GOTYME","CASH ON HAND","GCASH"].map(s => [s, { balance: 0, deposits: Object.fromEntries(MONTHS.map(m => [m, 0])), withdrawals: Object.fromEntries(MONTHS.map(m => [m, 0])), notes: {} }]));
      return {
        ownerName: "", year: 2027, activeMonth: "Jan", activeView: "monthly",
        monthly, food: mkStore(SPEC.food_items), nonfood: mkStore(SPEC.nonfood_items),
        foodLedger: [], nonfoodLedger: [], utilities, utilityMeta, loans, savings
      };
    }

    function loadState(username) {
      try {
        const u = username !== undefined ? username : (localStorage.getItem(AUTH_SESSION_KEY) || "");
        const key = userStorageKey(u);
        const raw = localStorage.getItem(key);
        if (!raw) return defaultState();
        const parsed = JSON.parse(raw);
        const base = defaultState();
        base.ownerName = parsed.ownerName || "";
        base.year = Number(parsed.year) || 2027;
        base.activeMonth = MONTHS.includes(parsed.activeMonth) ? parsed.activeMonth : "Jan";
        base.activeView = parsed.activeView || "monthly";
        for (const m of MONTHS) {
          if (parsed.monthly?.[m]) base.monthly[m] = Object.assign(base.monthly[m], parsed.monthly[m]);
        }
        return Object.assign(base, {
          food: parsed.food || base.food,
          nonfood: parsed.nonfood || base.nonfood,
          foodLedger: parsed.foodLedger || [],
          nonfoodLedger: parsed.nonfoodLedger || [],
          utilities: parsed.utilities || base.utilities,
          utilityMeta: parsed.utilityMeta || base.utilityMeta,
          loans: parsed.loans || base.loans,
          savings: parsed.savings || base.savings
        });
      } catch { return defaultState(); }
    }

    let state = loadState();
    let undoStack = [], redoStack = [], editMode = true, saveTimer = null, editingLedgerId = null;
    let catChart = null, dailyChart = null, annualChart = null;
    let authTab = "login";

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.add("show");
      clearTimeout(t._timer);
      t._timer = setTimeout(() => t.classList.remove("show"), 1900);
    }

    /* Offline IndexedDB Persistence */
    function openDB() {
      return new Promise(res => {
        if (!("indexedDB" in window)) return res(null);
        const req = indexedDB.open(DB_NAME, 1);
        req.onupgradeneeded = () => {
          if (!req.result.objectStoreNames.contains(DB_STORE)) req.result.createObjectStore(DB_STORE);
        };
        req.onsuccess = () => res(req.result);
        req.onerror = () => res(null);
      });
    }
    async function writeDB(val, username) {
      const db = await openDB();
      if (!db) return;
      const u = username !== undefined ? username : getSessionUser();
      const dbKey = u ? `latest__user__${u}` : "latest";
      try { db.transaction(DB_STORE, "readwrite").objectStore(DB_STORE).put(val, dbKey); } catch {}
    }
    async function readDB(username) {
      const db = await openDB();
      if (!db) return null;
      const u = username !== undefined ? username : getSessionUser();
      const dbKey = u ? `latest__user__${u}` : "latest";
      return new Promise(res => {
        try {
          const req = db.transaction(DB_STORE, "readonly").objectStore(DB_STORE).get(dbKey);
          req.onsuccess = () => res(req.result || null);
          req.onerror = () => res(null);
        } catch { res(null); }
      });
    }

    function updateNetworkBadge() {
      const el = document.getElementById("offlineBadge");
      if (!el) return;
      el.textContent = navigator.onLine ? "Offline Ready" : "Offline Mode";
      el.className = "pill-status " + (navigator.onLine ? "online" : "offline");
    }
    window.addEventListener("online", updateNetworkBadge);
    window.addEventListener("offline", updateNetworkBadge);

    /* Offline PBKDF2-SHA256 Auth */
    let memUsers = {};
    let memSessionUser = "";
    function getOfflineUsers() {
      try {
        const raw = localStorage.getItem(AUTH_USERS_KEY);
        if (raw) { memUsers = JSON.parse(raw); return memUsers; }
      } catch {}
      return memUsers || {};
    }
    function saveOfflineUsers(users) {
      memUsers = users || {};
      try { localStorage.setItem(AUTH_USERS_KEY, JSON.stringify(memUsers)); } catch {}
      writeAuthDB("users", memUsers);
    }
    function getSessionUser() {
      try {
        const s = localStorage.getItem(AUTH_SESSION_KEY);
        if (s !== null) { memSessionUser = s; return s; }
      } catch {}
      return memSessionUser || "";
    }
    function setSessionUser(username) {
      const clean = username || "";
      memSessionUser = clean;
      try {
        if (clean) localStorage.setItem(AUTH_SESSION_KEY, clean);
        else localStorage.removeItem(AUTH_SESSION_KEY);
      } catch {}
      writeAuthDB("session", clean);
      renderAuthBadge();
    }
    async function writeAuthDB(key, val) {
      const db = await openDB();
      if (!db) return;
      try { db.transaction(DB_STORE, "readwrite").objectStore(DB_STORE).put(val, "auth_" + key); } catch {}
    }
    async function readAuthDB(key) {
      const db = await openDB();
      if (!db) return null;
      return new Promise(res => {
        try {
          const req = db.transaction(DB_STORE, "readonly").objectStore(DB_STORE).get("auth_" + key);
          req.onsuccess = () => res(req.result ?? null);
          req.onerror = () => res(null);
        } catch { res(null); }
      });
    }
    function renderAuthBadge() {
      const gate = document.getElementById("entryGate");
      if (gate) gate.classList.toggle("hidden", !!getSessionUser());
    }
    let gateAuthTab = "login";
    function setGateAuthTab(tab) {
      gateAuthTab = tab;
      const isReg = tab === "register";
      document.getElementById("gateTabLogin").classList.toggle("active", !isReg);
      document.getElementById("gateTabRegister").classList.toggle("active", isReg);
      document.getElementById("gateConfirmWrap").classList.toggle("hidden", !isReg);
      document.getElementById("gateConfirm").required = isReg;
      document.getElementById("gateSubmitBtn").textContent = isReg ? "Register & Continue" : "Log In & Continue";
      document.getElementById("gateAuthError").classList.add("hidden");
    }
    function showGateAuthError(msg) {
      const el = document.getElementById("gateAuthError");
      el.textContent = msg;
      el.classList.remove("hidden");
    }
    async function handleGateAuthSubmit(e) {
      e.preventDefault();
      const username = document.getElementById("gateUsername").value.trim().toLowerCase();
      const password = document.getElementById("gatePassword").value;
      const confirm = document.getElementById("gateConfirm").value;
      if (!username || password.length < 4) return showGateAuthError("Enter a username and at least 4 characters.");
      const users = getOfflineUsers();
      if (gateAuthTab === "register") {
        if (password !== confirm) return showGateAuthError("Passwords / PINs do not match.");
        if (users[username]) return showGateAuthError("Account already exists. Switch to Log In.");
        const salt = bytesToHex(crypto.getRandomValues ? crypto.getRandomValues(new Uint8Array(12)) : [1,2,3,4,5,6,7,8,9,10,11,12]);
        const hash = await derivePasswordHash(password, salt);
        users[username] = { salt, hash, createdAt: new Date().toISOString() };
        saveOfflineUsers(users);
        setSessionUser(username);
        state = defaultState();
        state.ownerName = username;
        undoStack = [];
        redoStack = [];
        editingLedgerId = null;
        saveState();
        initExpenseForm();
        initStoreForms();
        renderAll();
        enterMainApp();
        showToast(`Personal workspace created for ${username}`);
      } else {
        const rec = users[username];
        if (!rec) return showGateAuthError("No account found. Please Register first.");
        const hash = await derivePasswordHash(password, rec.salt);
        if (hash !== rec.hash) return showGateAuthError("Invalid PIN or password.");
        setSessionUser(username);
        state = loadState(username);
        if (!state.ownerName.trim()) state.ownerName = username;
        undoStack = [];
        redoStack = [];
        editingLedgerId = null;
        initExpenseForm();
        initStoreForms();
        renderAll();
        enterMainApp();
        showToast(`Loaded personal page for ${username}`);
      }
    }
    function bytesToHex(buf) {
      return Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2, "0")).join("");
    }
    function fallbackHash(password, salt) {
      let h = 2166136261;
      const str = salt + ":" + password;
      for (let i = 0; i < str.length; i++) {
        h ^= str.charCodeAt(i);
        h = Math.imul(h, 16777619);
      }
      return "fnv1a:" + (h >>> 0).toString(16);
    }
    async function derivePasswordHash(password, saltHex) {
      if (window.crypto?.subtle) {
        try {
          const enc = new TextEncoder();
          const key = await crypto.subtle.importKey("raw", enc.encode(password), "PBKDF2", false, ["deriveBits"]);
          const bits = await crypto.subtle.deriveBits(
            { name: "PBKDF2", hash: "SHA-256", salt: enc.encode(saltHex), iterations: 100000 },
            key,
            256
          );
          return "pbkdf2:" + bytesToHex(bits);
        } catch {
          return fallbackHash(password, saltHex);
        }
      }
      return fallbackHash(password, saltHex);
    }
    function openAuthModal(tab = "login") {
      setAuthTab(tab);
      document.getElementById("authError").classList.add("hidden");
      document.getElementById("authModal").classList.remove("hidden");
      document.getElementById("authUsername").focus();
    }
    function closeAuthModal() {
      document.getElementById("authModal").classList.add("hidden");
    }
    function setAuthTab(tab) {
      authTab = tab;
      const isReg = tab === "register";
      document.getElementById("tabLogin").classList.toggle("active", !isReg);
      document.getElementById("tabRegister").classList.toggle("active", isReg);
      document.getElementById("authConfirmWrap").classList.toggle("hidden", !isReg);
      document.getElementById("authConfirm").required = isReg;
      document.getElementById("authSubmitBtn").textContent = isReg ? "Create Offline Account" : "Log In";
      document.getElementById("authError").classList.add("hidden");
    }
    function showAuthError(msg) {
      const el = document.getElementById("authError");
      el.textContent = msg;
      el.classList.remove("hidden");
    }
    async function handleAuthSubmit(e) {
      e.preventDefault();
      const username = document.getElementById("authUsername").value.trim().toLowerCase();
      const password = document.getElementById("authPassword").value;
      const confirm = document.getElementById("authConfirm").value;
      if (!username || password.length < 4) return showAuthError("Enter a username and at least 4 characters.");

      const users = getOfflineUsers();
      if (authTab === "register") {
        if (password !== confirm) return showAuthError("Passwords / PINs do not match.");
        if (users[username]) return showAuthError("Account already exists on this device. Switch to Log In.");
        const salt = bytesToHex(crypto.getRandomValues ? crypto.getRandomValues(new Uint8Array(12)) : [1,2,3,4,5,6,7,8,9,10,11,12]);
        const hash = await derivePasswordHash(password, salt);
        users[username] = { salt, hash, createdAt: new Date().toISOString() };
        saveOfflineUsers(users);
        setSessionUser(username);
        if (!state.ownerName.trim()) {
          state.ownerName = username;
          document.getElementById("ownerNameInput").value = username;
          renderSubtitle();
          saveState();
        }
        closeAuthModal();
        showToast(`Registered & signed in as ${username}`);
      } else {
        const rec = users[username];
        if (!rec) return showAuthError("No local account found. Please Register first.");
        const hash = await derivePasswordHash(password, rec.salt);
        if (hash !== rec.hash) return showAuthError("Invalid PIN or password.");
        setSessionUser(username);
        closeAuthModal();
        showToast(`Signed in offline as ${username}`);
      }
    }
    function logoutOfflineUser() {
      saveState();
      setSessionUser("");
      state = defaultState();
      undoStack = [];
      redoStack = [];
      editingLedgerId = null;
      const pass = document.getElementById("gatePassword");
      if (pass) pass.value = "";
      setGateAuthTab("login");
      syncEntryGate();
      showToast("Logged out");
    }

    /* Undo / Redo & Save */
    function pushUndo() {
      undoStack.push(JSON.stringify(state));
      if (undoStack.length > 35) undoStack.shift();
      redoStack = [];
    }
    function undoState() {
      if (!undoStack.length) return showToast("Nothing to undo");
      redoStack.push(JSON.stringify(state));
      state = JSON.parse(undoStack.pop());
      localStorage.setItem(getActiveStorageKey(), JSON.stringify(state));
      writeDB(state);
      renderAll();
      showToast("Undone");
    }
    function redoState() {
      if (!redoStack.length) return showToast("Nothing to redo");
      undoStack.push(JSON.stringify(state));
      state = JSON.parse(redoStack.pop());
      localStorage.setItem(getActiveStorageKey(), JSON.stringify(state));
      writeDB(state);
      renderAll();
      showToast("Redone");
    }
    function setSaveStatus(txt, busy = false) {
      const el = document.getElementById("saveStatus");
      el.textContent = txt;
      el.className = "pill-status " + (busy ? "offline" : "");
    }
    function saveState() {
      setSaveStatus("Saving...", true);
      const raw = JSON.stringify(state);
      localStorage.setItem(getActiveStorageKey(), raw);
      writeDB(state);
      clearTimeout(saveTimer);
      saveTimer = setTimeout(() => {
        const t = new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" });
        setSaveStatus("Saved " + t, false);
      }, 120);
    }
    function saveNow(toast = false) { saveState(); if (toast) showToast("Saved locally"); }

    function toggleEditMode() {
      editMode = !editMode;
      document.body.classList.toggle("read-only", !editMode);
      document.getElementById("editModeBtn").textContent = editMode ? "Edit: ON" : "Edit: LOCKED";
      showToast(editMode ? "Edit mode enabled" : "Edit mode locked");
    }

    /* Navigation */
    function switchView(v) {
      state.activeView = v;
      saveState();
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.toggle("active", b.dataset.view === v));
      document.querySelectorAll(".bottom-btn").forEach(b => b.classList.toggle("active", b.dataset.view === v));
      document.querySelectorAll("main > section").forEach(s => s.classList.add("hidden"));
      document.getElementById("view-" + v).classList.remove("hidden");
      document.getElementById("monthBarWrap").classList.toggle("hidden", v !== "monthly");
      if (v === "monthly") renderMonthlyView();
      if (v === "annual") renderAnnualView();
      if (v === "utilities") renderUtilitiesView();
      if (v === "food") { initStoreForms(); renderStoreLedger("food"); renderStoreMatrix("foodTable", SPEC.food_items, state.food); }
      if (v === "nonfood") { initStoreForms(); renderStoreLedger("nonfood"); renderStoreMatrix("nonfoodTable", SPEC.nonfood_items, state.nonfood); }
      if (v === "loans") renderLoansView();
      if (v === "savings") renderSavingsView();
      if (v === "archive") renderArchiveView();
    }
    document.querySelectorAll(".tab-btn, .bottom-btn").forEach(btn => {
      btn.addEventListener("click", () => switchView(btn.dataset.view));
    });

    function onOwnerNameChange(val) { state.ownerName = val; renderSubtitle(); saveState(); }

    /* Archive helpers */
    function loadArchives() {
      try { return JSON.parse(localStorage.getItem(getActiveArchiveKey()) || "{}"); } catch { return {}; }
    }
    function saveArchives(arch) {
      localStorage.setItem(getActiveArchiveKey(), JSON.stringify(arch));
    }
    function cloneYearPayload(src) {
      return {
        ownerName: src.ownerName || "",
        year: Number(src.year) || 2027,
        activeMonth: "Jan",
        monthly: JSON.parse(JSON.stringify(src.monthly)),
        food: JSON.parse(JSON.stringify(src.food)),
        nonfood: JSON.parse(JSON.stringify(src.nonfood)),
        foodLedger: JSON.parse(JSON.stringify(src.foodLedger || [])),
        nonfoodLedger: JSON.parse(JSON.stringify(src.nonfoodLedger || [])),
        utilities: JSON.parse(JSON.stringify(src.utilities)),
        utilityMeta: JSON.parse(JSON.stringify(src.utilityMeta || {})),
        loans: JSON.parse(JSON.stringify(src.loans)),
        savings: JSON.parse(JSON.stringify(src.savings))
      };
    }
    function snapshotCurrentYearToArchive() {
      const y = String(Number(state.year) || 2027);
      const arch = loadArchives();
      arch[y] = cloneYearPayload(state);
      saveArchives(arch);
    }
    function buildFreshYearState(targetYear, prevState) {
      const fresh = defaultState();
      const pctTemplate = JSON.parse(JSON.stringify(prevState.monthly?.Jan?.percentages || fresh.monthly.Jan.percentages));
      const splitTemplate = prevState.monthly?.Jan?.splitMode || "equal";
      fresh.ownerName = prevState.ownerName || "";
      fresh.year = targetYear;
      fresh.activeMonth = "Jan";
      fresh.activeView = "monthly";
      for (const m of MONTHS) {
        fresh.monthly[m].percentages = { ...pctTemplate };
        fresh.monthly[m].splitMode = splitTemplate;
      }
      return fresh;
    }
    function switchFinanceYear(newYear) {
      const targetYear = parseInt(newYear, 10);
      if (!targetYear || targetYear < 1900 || targetYear > 2100) return;
      const curYear = Number(state.year) || 2027;
      if (targetYear === curYear) return;

      pushUndo();
      snapshotCurrentYearToArchive();

      const arch = loadArchives();
      const existing = arch[String(targetYear)];
      if (existing) {
        const base = defaultState();
        state = Object.assign(base, JSON.parse(JSON.stringify(existing)), {
          ownerName: state.ownerName || existing.ownerName || "",
          year: targetYear,
          activeMonth: "Jan",
          activeView: "monthly"
        });
        showToast(`Archived ${curYear} • Opened ${targetYear}`);
      } else {
        state = buildFreshYearState(targetYear, state);
        arch[String(targetYear)] = cloneYearPayload(state);
        saveArchives(arch);
        showToast(`Archived ${curYear} • Started fresh ${targetYear}`);
      }
      editingLedgerId = null;
      saveState();
      initExpenseForm();
      initStoreForms();
      renderAll();
    }
    function summarizeYearPayload(p) {
      let income = 0, expenses = 0, savings = 0, entries = 0;
      for (const m of MONTHS) {
        const md = p?.monthly?.[m];
        if (!md) continue;
        income += Object.values(md.income || {}).reduce((a, b) => a + (Number(b) || 0), 0);
        savings += Object.values(md.savingsLog || {}).reduce((a, v) => a + (Number(v?.amount ?? v) || 0), 0);
        const led = md.ledger || [];
        entries += led.length;
        expenses += led.reduce((a, e) => a + (Number(e.amount) || 0), 0);
        for (const itemDaily of Object.values(md.daily || {})) {
          expenses += Object.values(itemDaily || {}).reduce((a, v) => a + (Number(v) || 0), 0);
        }
      }
      return { income, expenses, savings, balance: income - expenses - savings, entries };
    }
    function renderArchiveView() {
      const tbody = document.getElementById("archiveTableBody");
      if (!tbody) return;
      const arch = loadArchives();
      const curY = String(Number(state.year) || 2027);
      const years = [...new Set([...Object.keys(arch), curY])].sort((a, b) => Number(b) - Number(a));
      tbody.innerHTML = years.map(y => {
        const isCur = y === curY;
        const payload = isCur ? state : arch[y];
        const s = summarizeYearPayload(payload);
        return `<tr>
          <td><strong>${y}</strong></td>
          <td>${isCur ? '<span class="badge">Active</span>' : '<span class="badge" style="background:#e2e8f0;color:#334155;">Archived</span>'}</td>
          <td class="num">${fmt(s.income)}</td>
          <td class="num">${fmt(s.expenses)}</td>
          <td class="num">${fmt(s.savings)}</td>
          <td class="num ${s.balance < 0 ? 'neg' : 'pos'}">${fmt(s.balance)}</td>
          <td class="num">${s.entries}</td>
          <td style="white-space:nowrap;">
            ${isCur
              ? `<button type="button" class="mini" onclick="switchView('annual')">Annual</button>`
              : `<button type="button" class="mini primary" onclick="switchFinanceYear(${y})">Open ${y}</button>`
            }
            <button type="button" class="mini" onclick="exportYearArchiveJSON('${y}')">Export</button>
            ${isCur ? '' : `<button type="button" class="mini danger" onclick="deleteYearArchive('${y}')">Delete</button>`}
          </td>
        </tr>`;
      }).join("");
    }
    function exportYearArchiveJSON(year) {
      const y = String(year);
      const arch = loadArchives();
      const data = y === String(Number(state.year) || 2027) ? state : arch[y];
      if (!data) return;
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([JSON.stringify(data, null, 2)], { type: "application/json" }));
      a.download = `my-personal-finance-${y}.json`;
      a.click();
    }
    function exportAllArchivesJSON() {
      snapshotCurrentYearToArchive();
      const arch = loadArchives();
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([JSON.stringify(arch, null, 2)], { type: "application/json" }));
      a.download = `my-personal-finance-all-years-${new Date().toISOString().slice(0,10)}.json`;
      a.click();
    }
    function deleteYearArchive(year) {
      const y = String(year);
      if (y === String(Number(state.year) || 2027)) return;
      const arch = loadArchives();
      delete arch[y];
      saveArchives(arch);
      renderArchiveView();
      showToast(`Deleted ${y} archive`);
    }

    function onYearChange(val) { const y = parseInt(val, 10); if (!y || String(val).length < 4) return; switchFinanceYear(y); }
    function renderSubtitle() {
      const nm = (state.ownerName || "").trim();
      const user = getSessionUser();
      const label = user ? `${nm || user} (@${user})` : nm;
      document.getElementById("ownerSubtitle").textContent = label
        ? `${label} • ${state.year} • 28th–27th Cycle`
        : `${state.year} • 28th–27th Cycle • Offline Ready`;
    }
    function renderYearLabels() {
      document.getElementById("annualHeading").textContent = `${state.year} Annual Cycle Comparison`;
      document.getElementById("foodHeading").textContent = `${state.year} Food Tracker — Manual Entry`;
      document.getElementById("nonfoodHeading").textContent = `${state.year} Non-Food Tracker — Manual Entry`;
      renderSubtitle();
    }

    function getMonthItems(md) {
      const renames = md.itemRenames || {};
      const base = SPEC.expense_groups.map(r => ({ group: r.group, item: renames[r.item] || r.item }));
      const all = [...base, ...(md.customItems || [])];
      const order = [...new Set(SPEC.expense_groups.map(r => r.group))];
      return all.slice().sort((a, b) => order.indexOf(a.group) - order.indexOf(b.group));
    }
    function dateToCycleDay(dStr) {
      if (!dStr) return 28;
      const day = parseInt(dStr.split("-")[2], 10);
      return DATES.includes(day) ? day : 27;
    }

    function initExpenseForm() {
      const groups = [...new Set(SPEC.expense_groups.map(r => r.group))];
      document.getElementById("expGroup").innerHTML = groups.map(g => `<option value="${g}">${g}</option>`).join("");
      document.getElementById("newItemGroup").innerHTML = groups.map(g => `<option value="${g}">${g}</option>`).join("");
      document.getElementById("expDate").value = defaultDateForMonth(state.activeMonth);
      populateItemSelect();
    }
    function populateItemSelect() {
      const md = state.monthly[state.activeMonth];
      const g = document.getElementById("expGroup").value;
      const items = getMonthItems(md).filter(r => r.group === g).map(r => r.item);
      document.getElementById("expItem").innerHTML = items.map(it => `<option value="${esc(it)}">${esc(it)}</option>`).join("");
    }
    function addCustomItemToGroup(group, rawName) {
      const md = state.monthly[state.activeMonth];
      const item = String(rawName || "").trim();
      if (!item) return;
      if (getMonthItems(md).some(r => r.item.toLowerCase() === item.toLowerCase())) return showToast("Item already exists");
      pushUndo();
      md.customItems = md.customItems || [];
      md.customItems.push({ group, item });
      md.budgets[item] = 0;
      md.daily[item] = Object.fromEntries(DATES.map(d => [d, 0]));
      saveState(); populateItemSelect(); renderMonthlyView(); showToast(`Added ${item}`);
    }
    function addCustomItem() {
      const g = document.getElementById("newItemGroup").value;
      const inp = document.getElementById("newItemName");
      addCustomItemToGroup(g, inp.value);
      inp.value = "";
    }
    function renameExpenseItem(group, oldName, newName) {
      const md = state.monthly[state.activeMonth];
      const trimmed = String(newName || "").trim();
      if (!trimmed || trimmed === oldName) return;
      if (getMonthItems(md).some(r => r.item.toLowerCase() === trimmed.toLowerCase() && r.item !== oldName)) {
        showToast("Duplicate item name"); renderMonthlyView(); return;
      }
      pushUndo();
      const cIdx = (md.customItems || []).findIndex(r => r.item === oldName);
      if (cIdx !== -1) md.customItems[cIdx].item = trimmed;
      else {
        md.itemRenames = md.itemRenames || {};
        const origKey = Object.keys(md.itemRenames).find(k => md.itemRenames[k] === oldName) || oldName;
        md.itemRenames[origKey] = trimmed;
      }
      md.budgets[trimmed] = md.budgets[oldName] ?? 0; delete md.budgets[oldName];
      md.daily[trimmed] = md.daily[oldName] || Object.fromEntries(DATES.map(d => [d, 0])); delete md.daily[oldName];
      for (const e of (md.ledger || [])) if (e.item === oldName) e.item = trimmed;
      saveState(); populateItemSelect(); renderMonthlyView(); showToast("Item renamed");
    }

    function addExpenseEntry(e) {
      e.preventDefault();
      const md = state.monthly[state.activeMonth];
      const date = document.getElementById("expDate").value;
      const group = document.getElementById("expGroup").value;
      const item = document.getElementById("expItem").value;
      const note = document.getElementById("expNote").value.trim();
      const amount = Number(document.getElementById("expAmount").value) || 0;
      if (!date || amount <= 0) return;
      pushUndo();
      md.ledger.unshift({ id: Date.now() + Math.random(), date, group, item, note, amount });
      document.getElementById("expNote").value = "";
      document.getElementById("expAmount").value = "";
      saveState(); renderMonthlyView(); showToast("Expense added");
    }
    function startEditLedger(id) { editingLedgerId = id; renderLedger(); }
    function cancelEditLedger() { editingLedgerId = null; renderLedger(); }
    function saveEditLedger(id) {
      const md = state.monthly[state.activeMonth];
      const entry = md.ledger.find(x => x.id === id);
      if (!entry) return;
      const date = document.getElementById("editDate_" + id).value;
      const note = document.getElementById("editNote_" + id).value.trim();
      const amount = Number(document.getElementById("editAmt_" + id).value) || 0;
      if (!date || amount <= 0) return;
      pushUndo();
      entry.date = date; entry.note = note; entry.amount = amount;
      editingLedgerId = null;
      saveState(); renderMonthlyView(); showToast("Expense updated");
    }
    function removeLedgerEntry(id) {
      const md = state.monthly[state.activeMonth];
      pushUndo();
      md.ledger = md.ledger.filter(x => x.id !== id);
      saveState(); renderMonthlyView(); showToast("Expense deleted");
    }
    function clearDateFilter() { document.getElementById("filterDate").value = ""; renderLedger(); }

    function onSplitModeChange() {
      const md = state.monthly[state.activeMonth];
      md.splitMode = document.getElementById("splitMode").value;
      saveState();
      if (md.splitMode === "equal") computeBudgetsFromPercentages();
    }
    function normalizePercentages() {
      const md = state.monthly[state.activeMonth];
      const cats = SPEC.categories_pct.map(c => c.category);
      const sum = cats.reduce((a, c) => a + (Number(md.percentages[c]) || 0), 0);
      if (sum <= 0) return;
      pushUndo();
      let running = 0;
      cats.forEach((c, i) => {
        if (i === cats.length - 1) md.percentages[c] = Number((100 - running).toFixed(2));
        else { const v = Number((((Number(md.percentages[c]) || 0) / sum) * 100).toFixed(2)); md.percentages[c] = v; running += v; }
      });
      saveState(); computeBudgetsFromPercentages(); showToast("Normalized to 100%");
    }
    function computeBudgetsFromPercentages() {
      const md = state.monthly[state.activeMonth];
      const income = Object.values(md.income).reduce((a, b) => a + (Number(b) || 0), 0);
      const items = getMonthItems(md);
      const counts = {};
      for (const r of items) { const c = GROUP_TO_CAT[r.group]; if (c) counts[c] = (counts[c] || 0) + 1; }
      if ((md.splitMode || "equal") === "equal") {
        for (const r of items) {
          const c = GROUP_TO_CAT[r.group];
          const pct = (Number(md.percentages[c]) || 0) / 100;
          if (c && counts[c]) md.budgets[r.item] = Number(((income * pct) / counts[c]).toFixed(2));
        }
      }
      saveState(); renderMonthlyView(); showToast("Budgets computed");
    }

    function computeMonthMetrics(m) {
      const md = state.monthly[m];
      const items = getMonthItems(md);
      const income = Object.values(md.income).reduce((a, b) => a + (Number(b) || 0), 0);
      const savings = Object.values(md.savingsLog).reduce((a, v) => a + (Number(v?.amount ?? v) || 0), 0);
      const catComputedBudget = {};
      let computedBudgetTotal = 0;
      for (const c of SPEC.categories_pct) {
        const b = income * ((Number(md.percentages[c.category]) || 0) / 100);
        catComputedBudget[c.category] = b; computedBudgetTotal += b;
      }
      const ledgerByItemDay = {}, ledgerByItem = {}, ledgerByDay = {};
      for (const e of (md.ledger || [])) {
        const d = dateToCycleDay(e.date), amt = Number(e.amount) || 0;
        ledgerByItem[e.item] = (ledgerByItem[e.item] || 0) + amt;
        ledgerByDay[d] = (ledgerByDay[d] || 0) + amt;
        ledgerByItemDay[e.item] = ledgerByItemDay[e.item] || {};
        ledgerByItemDay[e.item][d] = (ledgerByItemDay[e.item][d] || 0) + amt;
      }
      const itemTotals = {}, catSpend = {};
      let expenses = 0, itemBudgetTotal = 0;
      for (const r of items) {
        const ov = DATES.reduce((a, d) => a + (Number(md.daily[r.item]?.[d]) || 0), 0);
        const sum = (ledgerByItem[r.item] || 0) + ov;
        itemTotals[r.item] = sum; expenses += sum;
        itemBudgetTotal += Number(md.budgets[r.item]) || 0;
        const c = GROUP_TO_CAT[r.group];
        if (c) catSpend[c] = (catSpend[c] || 0) + sum;
      }
      const dailyTotals = DATES.map(d => (ledgerByDay[d] || 0) + items.reduce((a, r) => a + (Number(md.daily[r.item]?.[d]) || 0), 0));
      return { income, expenses, savings, balance: income - expenses - savings, computedBudgetTotal, itemBudgetTotal, catComputedBudget, itemTotals, catSpend, ledgerByItemDay, dailyTotals };
    }

    function renderMonthBar() {
      const wrap = document.getElementById("monthBarWrap");
      wrap.innerHTML = "";
      MONTHS.forEach(m => {
        const btn = document.createElement("button");
        btn.className = "month-pill" + (state.activeMonth === m ? " active" : "");
        btn.textContent = m;
        btn.onclick = () => {
          state.activeMonth = m; editingLedgerId = null;
          document.getElementById("expDate").value = defaultDateForMonth(m);
          saveState(); renderAll();
        };
        wrap.appendChild(btn);
      });
      const info = SPEC.months.find(x => x.sheet === state.activeMonth);
      const chip = document.createElement("div");
      chip.className = "cycle-chip";
      chip.textContent = info ? info.title : "";
      wrap.appendChild(chip);
    }

    function renderLedger() {
      const md = state.monthly[state.activeMonth];
      const fDate = document.getElementById("filterDate").value;
      const rows = (md.ledger || []).filter(e => !fDate || e.date === fDate);
      const body = document.getElementById("ledgerBody");
      if (!rows.length) {
        body.innerHTML = `<tr><td colspan="6" style="color:var(--muted);">No expenses for ${state.activeMonth}${fDate ? " on " + fDate : ""}.</td></tr>`;
        return;
      }
      body.innerHTML = rows.map(e => editingLedgerId === e.id
        ? `<tr>
            <td><input id="editDate_${e.id}" class="inp" type="date" value="${e.date}" /></td>
            <td>${esc(e.group)}</td><td>${esc(e.item)}</td>
            <td><input id="editNote_${e.id}" class="inp text" type="text" value="${esc(e.note)}" /></td>
            <td class="num"><input id="editAmt_${e.id}" class="inp num" type="number" step="0.01" value="${e.amount}" /></td>
            <td><button class="mini" onclick="saveEditLedger(${e.id})">Save</button> <button class="mini" onclick="cancelEditLedger()">Cancel</button></td>
          </tr>`
        : `<tr>
            <td><strong>${e.date}</strong></td><td>${esc(e.group)}</td><td>${esc(e.item)}</td><td>${esc(e.note)}</td>
            <td class="num">${fmt(e.amount)}</td>
            <td><button class="mini" onclick="startEditLedger(${e.id})">Edit</button> <button class="mini" onclick="removeLedgerEntry(${e.id})">✕</button></td>
          </tr>`
      ).join("");
    }

    function renderMonthlyView() {
      const m = state.activeMonth, md = state.monthly[m], met = computeMonthMetrics(m);
      document.getElementById("splitMode").value = md.splitMode || "equal";
      document.getElementById("kpiIncome").textContent = fmt(met.income);
      document.getElementById("kpiComputedBudget").textContent = fmt(met.computedBudgetTotal);
      document.getElementById("kpiItemBudgetSub").textContent = "Item budgets sum: " + fmt(met.itemBudgetTotal);
      document.getElementById("kpiExpenses").textContent = fmt(met.expenses);
      const diff = met.computedBudgetTotal - met.expenses;
      document.getElementById("kpiBudgetVariance").textContent = (diff >= 0 ? "Under budget: " : "Over budget: ") + fmt(Math.abs(diff));
      const balEl = document.getElementById("kpiBalance");
      balEl.textContent = fmt(met.balance);
      balEl.className = "kpi-value " + (met.balance < 0 ? "neg" : "pos");
      document.getElementById("kpiSavingsSub").textContent = "Savings logged: " + fmt(met.savings);

      let pctSum = 0, sumBud = 0, sumAct = 0, sumRem = 0;
      const pctBody = document.getElementById("pctTableBody");
      pctBody.innerHTML = "";
      for (const c of SPEC.categories_pct) {
        const cat = c.category, pct = Number(md.percentages[cat]) || 0;
        pctSum += pct;
        const bud = met.catComputedBudget[cat] || 0;
        const act = cat === "Savings" ? met.savings : (met.catSpend[cat] || 0);
        const rem = bud - act;
        sumBud += bud; sumAct += act; sumRem += rem;
        const tr = document.createElement("tr");
        tr.innerHTML = `<td>${cat}</td>
          <td class="num"><input class="inp pct" type="number" step="0.5" value="${pct}" />%</td>
          <td class="num"><strong>${fmt(bud)}</strong></td><td class="num">${fmt(act)}</td>
          <td class="num ${rem < 0 ? "neg" : "pos"}">${fmt(rem)}</td>`;
        tr.querySelector("input").onchange = e => {
          md.percentages[cat] = Number(e.target.value) || 0;
          if ((md.splitMode || "equal") === "equal") computeBudgetsFromPercentages();
          else { saveState(); renderMonthlyView(); }
        };
        pctBody.appendChild(tr);
      }
      document.getElementById("pctFooterSum").textContent = pctSum.toFixed(1) + "%";
      document.getElementById("pctFooterBudget").textContent = fmt(sumBud);
      document.getElementById("pctFooterActual").textContent = fmt(sumAct);
      document.getElementById("pctFooterRem").textContent = fmt(sumRem);
      const badge = document.getElementById("pctSumBadge");
      badge.textContent = `Total: ${pctSum.toFixed(1)}%`;
      badge.className = "badge" + (Math.abs(pctSum - 100) > 0.01 ? " warn" : "");

      md.incomeNotes = md.incomeNotes || {};
      const incBody = document.getElementById("incomeTableBody");
      incBody.innerHTML = SPEC.income_sources.map(src => `<tr>
        <td>${src}</td>
        <td><input class="inp text inc-note" data-src="${esc(src)}" value="${esc(md.incomeNotes[src])}" placeholder="Note..." style="width:125px;" /></td>
        <td class="num"><input class="inp num inc-amt" type="number" step="0.01" data-src="${esc(src)}" value="${md.income[src] ?? 0}" /></td>
      </tr>`).join("");
      incBody.querySelectorAll(".inc-note").forEach(i => i.onchange = () => { md.incomeNotes[i.dataset.src] = i.value.trim(); saveState(); });
      incBody.querySelectorAll(".inc-amt").forEach(i => i.onchange = () => {
        md.income[i.dataset.src] = Number(i.value) || 0;
        if ((md.splitMode || "equal") === "equal") computeBudgetsFromPercentages();
        else { saveState(); renderMonthlyView(); }
      });

      const savBody = document.getElementById("savingsLogBody");
      savBody.innerHTML = SAVINGS_TRANCHES.map(t => {
        const entry = md.savingsLog[t] || { date: defaultDateForMonth(m), amount: 0, note: "" };
        return `<tr>
          <td>${t}</td>
          <td><input class="inp" type="date" data-t="${t}" data-k="date" value="${entry.date || ""}" /></td>
          <td><input class="inp text" data-t="${t}" data-k="note" value="${esc(entry.note)}" placeholder="Note..." style="width:120px;" /></td>
          <td class="num"><input class="inp num" type="number" step="0.01" data-t="${t}" data-k="amount" value="${entry.amount ?? 0}" /></td>
        </tr>`;
      }).join("");
      savBody.querySelectorAll("input").forEach(i => i.onchange = () => {
        const t = i.dataset.t;
        md.savingsLog[t] = md.savingsLog[t] || { date: defaultDateForMonth(m), amount: 0, note: "" };
        md.savingsLog[t][i.dataset.k] = i.dataset.k === "amount" ? (Number(i.value) || 0) : i.value;
        saveState();
        if (i.dataset.k === "amount") renderMonthlyView();
      });

      renderLedger();

      const tbl = document.getElementById("dailyMatrixTable");
      const items = getMonthItems(md);
      let html = "<thead><tr><th class='sticky-col'>Group / Item</th><th class='num'>Budget</th><th class='num'>Total</th>" + DATES.map(d => `<th class='num'>${d}</th>`).join("") + "</tr></thead><tbody>";
      let lastGroup = null;
      for (const r of items) {
        if (r.group !== lastGroup) {
          lastGroup = r.group;
          html += `<tr class="group-row"><td class="sticky-col" colspan="${DATES.length + 3}">
            <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
              <span>${r.group}</span>
              <input class="inp group-add-inp" data-group="${r.group}" placeholder="Add to ${r.group}..." style="width:155px;height:26px;" />
              <button type="button" class="mini group-add-btn" data-group="${r.group}">+ Add</button>
            </div>
          </td></tr>`;
        }
        const tot = met.itemTotals[r.item] || 0;
        html += `<tr data-item="${esc(r.item)}" data-group="${r.group}">
          <td class="sticky-col"><input class="inp item-name" value="${esc(r.item)}" style="width:155px;height:26px;" /></td>
          <td class="num"><input class="inp num bud-inp" type="number" step="0.01" value="${md.budgets[r.item] ?? 0}" /></td>
          <td class="num"><strong>${tot.toFixed(2)}</strong></td>` +
          DATES.map(d => {
            const led = met.ledgerByItemDay[r.item]?.[d] || 0;
            const ov = Number(md.daily[r.item]?.[d]) || 0;
            return `<td class="num"><input class="inp day" type="number" step="0.01" data-day="${d}" data-led="${led}" value="${led + ov}" /></td>`;
          }).join("") + "</tr>";
      }
      html += "</tbody>";
      tbl.innerHTML = html;

      tbl.querySelectorAll("tr[data-item]").forEach(tr => {
        const item = tr.dataset.item, group = tr.dataset.group;
        tr.querySelector(".item-name").onchange = e => renameExpenseItem(group, item, e.target.value);
        tr.querySelector(".bud-inp").onchange = e => { md.splitMode = "manual"; md.budgets[item] = Number(e.target.value) || 0; saveState(); renderMonthlyView(); };
        tr.querySelectorAll("input.day").forEach(inp => inp.onchange = () => {
          const d = Number(inp.dataset.day), led = Number(inp.dataset.led) || 0;
          md.daily[item][d] = Math.max(0, (Number(inp.value) || 0) - led);
          saveState(); renderMonthlyView();
        });
      });
      tbl.querySelectorAll(".group-add-btn").forEach(b => b.onclick = () => {
        const inp = tbl.querySelector(`.group-add-inp[data-group="${b.dataset.group}"]`);
        if (inp?.value.trim()) { addCustomItemToGroup(b.dataset.group, inp.value); inp.value = ""; }
      });
      tbl.querySelectorAll(".group-add-inp").forEach(inp => inp.onkeydown = e => {
        if (e.key === "Enter") { e.preventDefault(); if (inp.value.trim()) { addCustomItemToGroup(inp.dataset.group, inp.value); inp.value = ""; } }
      });

      renderCharts(met);
    }

    function renderCharts(met) {
      if (typeof Chart === "undefined") return;
      const labels = SPEC.categories_pct.map(c => c.category);
      if (catChart) catChart.destroy();
      catChart = new Chart(document.getElementById("catChart"), {
        type: "bar",
        data: {
          labels,
          datasets: [
            { label: "Budget", data: labels.map(c => met.catComputedBudget[c] || 0), backgroundColor: "#99f6e4" },
            { label: "Actual", data: labels.map(c => c === "Savings" ? met.savings : (met.catSpend[c] || 0)), backgroundColor: "#0f766e" }
          ]
        },
        options: { responsive: true, maintainAspectRatio: false }
      });
      if (dailyChart) dailyChart.destroy();
      dailyChart = new Chart(document.getElementById("dailyChart"), {
        type: "line",
        data: { labels: DATES.map(String), datasets: [{ label: "Daily Spend", data: met.dailyTotals, borderColor: "#0f766e", backgroundColor: "rgba(15,118,110,0.12)", fill: true, tension: 0.25 }] },
        options: { responsive: true, maintainAspectRatio: false }
      });
    }

    function renderAnnualView() {
      const inc = [], exp = [], sav = [];
      document.getElementById("annualTableBody").innerHTML = SPEC.months.map(info => {
        const met = computeMonthMetrics(info.sheet);
        inc.push(met.income); exp.push(met.expenses); sav.push(met.savings);
        return `<tr><td><strong>${info.sheet}</strong></td><td>${esc(info.title)}</td>
          <td class="num">${fmt(met.income)}</td><td class="num">${fmt(met.computedBudgetTotal)}</td>
          <td class="num">${fmt(met.expenses)}</td><td class="num">${fmt(met.savings)}</td>
          <td class="num ${met.balance < 0 ? "neg" : "pos"}">${fmt(met.balance)}</td></tr>`;
      }).join("");
      if (typeof Chart === "undefined") return;
      if (annualChart) annualChart.destroy();
      annualChart = new Chart(document.getElementById("annualChart"), {
        type: "line",
        data: {
          labels: MONTHS,
          datasets: [
            { label: "Income", data: inc, borderColor: "#0f766e" },
            { label: "Expenses", data: exp, borderColor: "#1d4ed8" },
            { label: "Savings", data: sav, borderColor: "#d97706" }
          ]
        },
        options: { responsive: true, maintainAspectRatio: false }
      });
    }

    function addUtilityCategory(e) {
      e.preventDefault();
      const name = document.getElementById("newUtilName").value.trim();
      if (!name) return;
      if (state.utilities[name]) return showToast("Category exists");
      pushUndo();
      state.utilities[name] = Object.fromEntries(MONTHS.map(m => [m, { a: 0, b: 0, note: "" }]));
      state.utilityMeta[name] = [document.getElementById("newUtilColA").value.trim() || "Col A", document.getElementById("newUtilColB").value.trim() || "Col B"];
      document.getElementById("newUtilName").value = "";
      document.getElementById("newUtilColA").value = "";
      document.getElementById("newUtilColB").value = "";
      saveState(); renderUtilitiesView(); showToast("Category added");
    }
    function renderUtilitiesView() {
      const grid = document.getElementById("utilitiesGrid");
      grid.innerHTML = Object.entries(state.utilities).map(([name, map]) => {
        const cols = state.utilityMeta[name] || ["Col A", "Col B"];
        let sumA = 0, sumB = 0;
        const rows = MONTHS.map(m => {
          const d = map[m] || { a: 0, b: 0, note: "" };
          sumA += Number(d.a) || 0; sumB += Number(d.b) || 0;
          return `<tr><td>${m}</td>
            <td class="num"><input class="inp num" type="number" step="0.01" data-u="${esc(name)}" data-m="${m}" data-f="a" value="${d.a ?? 0}" /></td>
            <td class="num"><input class="inp num" type="number" step="0.01" data-u="${esc(name)}" data-m="${m}" data-f="b" value="${d.b ?? 0}" /></td>
            <td><input class="inp text" data-u="${esc(name)}" data-m="${m}" data-f="note" value="${esc(d.note)}" placeholder="Note..." style="width:120px;" /></td></tr>`;
        }).join("");
        return `<div class="card">
          <div class="card-head">
            <input class="inp text util-name" data-u="${esc(name)}" value="${esc(name)}" style="font-weight:700;width:190px;" />
            <button type="button" class="mini danger util-del" data-u="${esc(name)}">✕</button>
          </div>
          <div class="table-wrap" style="max-height:250px;"><table>
            <thead><tr><th>Month</th>
              <th class="num"><input class="inp util-col" data-u="${esc(name)}" data-ci="0" value="${esc(cols[0])}" style="width:82px;height:24px;text-align:right;" /></th>
              <th class="num"><input class="inp util-col" data-u="${esc(name)}" data-ci="1" value="${esc(cols[1])}" style="width:82px;height:24px;text-align:right;" /></th>
              <th>Note</th></tr></thead>
            <tbody>${rows}</tbody>
            <tfoot><tr class="total-row"><td>TOTAL</td><td class="num">${sumA.toFixed(2)}</td><td class="num">${sumB.toFixed(2)}</td><td></td></tr></tfoot>
          </table></div></div>`;
      }).join("");
      grid.querySelectorAll(".util-del").forEach(b => b.onclick = () => {
        pushUndo(); delete state.utilities[b.dataset.u]; delete state.utilityMeta[b.dataset.u];
        saveState(); renderUtilitiesView(); showToast("Removed");
      });
      grid.querySelectorAll(".util-name").forEach(i => i.onchange = () => {
        const oldN = i.dataset.u, newN = i.value.trim();
        if (!newN || newN === oldN || state.utilities[newN]) return renderUtilitiesView();
        pushUndo();
        const nu = {}, nm = {};
        for (const [k, v] of Object.entries(state.utilities)) { nu[k === oldN ? newN : k] = v; nm[k === oldN ? newN : k] = state.utilityMeta[k]; }
        state.utilities = nu; state.utilityMeta = nm; saveState(); renderUtilitiesView();
      });
      grid.querySelectorAll(".util-col").forEach(i => i.onchange = () => {
        pushUndo(); state.utilityMeta[i.dataset.u][Number(i.dataset.ci)] = i.value.trim() || "Col";
        saveState(); renderUtilitiesView();
      });
      grid.querySelectorAll("tbody input").forEach(i => i.onchange = () => {
        const d = state.utilities[i.dataset.u][i.dataset.m];
        d[i.dataset.f] = i.dataset.f === "note" ? i.value.trim() : (Number(i.value) || 0);
        saveState(); if (i.dataset.f !== "note") renderUtilitiesView();
      });
    }

    function initStoreForms() {
      for (const kind of ["food", "nonfood"]) {
        const dEl = document.getElementById(kind + "Date");
        if (!dEl.value) dEl.value = defaultDateForMonth(state.activeMonth);
        const mSel = document.getElementById(kind + "Month");
        mSel.innerHTML = MONTHS.map(m => `<option value="${m}">${m}</option>`).join("");
        mSel.value = state.activeMonth;
        const items = [...new Set(kind === "food" ? SPEC.food_items : SPEC.nonfood_items)];
        document.getElementById(kind + "Item").innerHTML = items.map(it => `<option value="${esc(it)}">${esc(it)}</option>`).join("");
      }
    }
    function addStoreEntry(e, kind) {
      e.preventDefault();
      const date = document.getElementById(kind + "Date").value;
      const month = document.getElementById(kind + "Month").value;
      const store = document.getElementById(kind + "Store").value;
      const item = document.getElementById(kind + "Item").value;
      const note = document.getElementById(kind + "Note").value.trim();
      const amount = Number(document.getElementById(kind + "Amount").value) || 0;
      if (!date || amount <= 0) return;
      pushUndo();
      state[kind + "Ledger"].unshift({ id: Date.now() + Math.random(), date, month, store, item, note, amount });
      state[kind][item][month][store] = Number(((Number(state[kind][item][month][store]) || 0) + amount).toFixed(2));
      document.getElementById(kind + "Note").value = "";
      document.getElementById(kind + "Amount").value = "";
      saveState(); renderStoreLedger(kind);
      renderStoreMatrix(kind === "food" ? "foodTable" : "nonfoodTable", kind === "food" ? SPEC.food_items : SPEC.nonfood_items, state[kind]);
      showToast("Entry added");
    }
    function removeStoreEntry(kind, id) {
      const list = state[kind + "Ledger"];
      const entry = list.find(x => x.id === id);
      if (!entry) return;
      pushUndo();
      state[kind][entry.item][entry.month][entry.store] = Math.max(0, Number(((Number(state[kind][entry.item][entry.month][entry.store]) || 0) - Number(entry.amount)).toFixed(2)));
      state[kind + "Ledger"] = list.filter(x => x.id !== id);
      saveState(); renderStoreLedger(kind);
      renderStoreMatrix(kind === "food" ? "foodTable" : "nonfoodTable", kind === "food" ? SPEC.food_items : SPEC.nonfood_items, state[kind]);
      showToast("Entry deleted");
    }
    function renderStoreLedger(kind) {
      const body = document.getElementById(kind + "LedgerBody");
      const rows = state[kind + "Ledger"] || [];
      if (!rows.length) { body.innerHTML = `<tr><td colspan="7" style="color:var(--muted);">No entries yet.</td></tr>`; return; }
      body.innerHTML = rows.map(r => `<tr>
        <td>${r.date}</td><td>${r.month}</td><td>${r.store === "gs" ? "Grocery Store" : "Wet Market"}</td>
        <td>${esc(r.item)}</td><td>${esc(r.note)}</td><td class="num">${fmt(r.amount)}</td>
        <td><button class="mini" onclick="removeStoreEntry('${kind}', ${r.id})">✕</button></td>
      </tr>`).join("");
    }
    function renderStoreMatrix(tableId, items, obj) {
      const h1 = "<thead><tr><th class='sticky-col'>Item</th>" + MONTHS.map(m => `<th colspan="2" style="text-align:center;">${m}</th>`).join("") + "<th class='num'>TOTAL</th></tr>";
      const h2 = "<tr><th class='sticky-col'></th>" + MONTHS.map(() => "<th class='num'>GS</th><th class='num'>Wet</th>").join("") + "<th class='num'>Year</th></tr></thead>";
      const body = "<tbody>" + items.map(it => {
        let tot = 0;
        const cells = MONTHS.map(m => {
          const gs = Number(obj[it][m].gs) || 0, wm = Number(obj[it][m].wm) || 0; tot += gs + wm;
          return `<td><input class="inp day" type="number" step="0.01" data-it="${esc(it)}" data-m="${m}" data-k="gs" value="${gs}" /></td>
                  <td><input class="inp day" type="number" step="0.01" data-it="${esc(it)}" data-m="${m}" data-k="wm" value="${wm}" /></td>`;
        }).join("");
        return `<tr><td class="sticky-col">${esc(it)}</td>${cells}<td class="num"><strong>${tot.toFixed(2)}</strong></td></tr>`;
      }).join("") + "</tbody>";
      const tbl = document.getElementById(tableId);
      tbl.innerHTML = h1 + h2 + body;
      tbl.querySelectorAll("input").forEach(i => i.onchange = () => {
        obj[i.dataset.it][i.dataset.m][i.dataset.k] = Number(i.value) || 0;
        saveState(); renderStoreMatrix(tableId, items, obj);
      });
    }

    function addAccount(storeKey, e) {
      if (e) e.preventDefault();
      const isLoan = storeKey === "loans";
      const nameInp = document.getElementById(isLoan ? "newLoanName" : "newSavingsName");
      const balInp = document.getElementById(isLoan ? "newLoanBalance" : "newSavingsBalance");
      const name = (nameInp?.value || "").trim();
      if (!name) return;
      if (state[storeKey][name]) return showToast("Account already exists");
      pushUndo();
      const fieldKey = isLoan ? "payments" : "deposits";
      state[storeKey][name] = {
        balance: Number(balInp?.value) || 0,
        [fieldKey]: Object.fromEntries(MONTHS.map(m => [m, 0])),
        ...(isLoan ? {} : { withdrawals: Object.fromEntries(MONTHS.map(m => [m, 0])) }),
        notes: {}
      };
      if (nameInp) nameInp.value = "";
      if (balInp) balInp.value = "0";
      saveState();
      if (isLoan) renderLoansView(); else renderSavingsView();
      showToast(`Added ${name}`);
    }
    function deleteAccount(storeKey, name) {
      if (!state[storeKey][name]) return;
      pushUndo();
      delete state[storeKey][name];
      saveState();
      if (storeKey === "loans") renderLoansView(); else renderSavingsView();
      showToast(`Removed ${name}`);
    }
    function renderAccountCards(storeKey, gridId, fieldKey, totalMode) {
      const grid = document.getElementById(gridId);
      const isLoan = totalMode === "loan";
      grid.innerHTML = Object.entries(state[storeKey]).map(([name, obj]) => {
        obj.notes = obj.notes || {};
        obj.monthlyBase = obj.monthlyBase || {};
        obj.withdrawals = obj.withdrawals || {};
        const sum = MONTHS.reduce((a, m) => a + (Number(obj[fieldKey][m]) || 0), 0);
        const sumW = isLoan ? 0 : MONTHS.reduce((a, m) => a + (Number(obj.withdrawals[m]) || 0), 0);
        const bal = Number(obj.balance) || 0;
        let runningRem = bal;
        let totalBase = 0;
        const rows = MONTHS.map(m => {
          const paid = Number(obj[fieldKey][m]) || 0;
          if (isLoan) {
            const mBase = obj.monthlyBase[m] !== undefined ? (Number(obj.monthlyBase[m]) || 0) : 0;
            totalBase += mBase;
            const rem = mBase - paid;
            runningRem = rem;
            return `<tr>
              <td>${m}</td>
              <td class="num"><input class="inp num mbase" type="number" step="0.01" data-k="${esc(name)}" data-m="${m}" value="${mBase}" /></td>
              <td class="num"><input class="inp num amt" type="number" step="0.01" data-k="${esc(name)}" data-m="${m}" value="${paid}" /></td>
              <td class="num ${rem > 0 ? 'neg' : 'pos'}"><strong>${fmt(rem)}</strong></td>
              <td><input class="inp text note" data-k="${esc(name)}" data-m="${m}" value="${esc(obj.notes[m])}" placeholder="Note..." style="width:120px;" /></td>
            </tr>`;
          }
          const wd = Number(obj.withdrawals[m]) || 0;
          return `<tr>
            <td>${m}</td>
            <td class="num"><input class="inp num amt" type="number" step="0.01" data-k="${esc(name)}" data-m="${m}" value="${paid}" /></td>
            <td class="num"><input class="inp num wd" type="number" step="0.01" data-k="${esc(name)}" data-m="${m}" value="${wd}" /></td>
            <td><input class="inp text note" data-k="${esc(name)}" data-m="${m}" value="${esc(obj.notes[m])}" placeholder="Note..." style="width:135px;" /></td>
          </tr>`;
        }).join("");

        const thead = isLoan
          ? `<thead><tr><th>Month</th><th class="num">Monthly Base</th><th class="num">Paid Amount</th><th class="num">Remaining Balance</th><th>Note</th></tr></thead>`
          : `<thead><tr><th>Month</th><th class="num">Deposit</th><th class="num">Withdrawal</th><th>Note</th></tr></thead>`;
        const tfoot = isLoan
          ? `<tfoot><tr class="total-row"><td>TOTAL</td><td class="num">${fmt(totalBase)}</td><td class="num">${fmt(sum)}</td><td class="num">${fmt(runningRem)}</td><td></td></tr></tfoot>`
          : `<tfoot><tr class="total-row"><td>TOTAL</td><td class="num">${fmt(sum)}</td><td class="num neg">${fmt(sumW)}</td><td></td></tr></tfoot>`;
        const descLine = isLoan
          ? `<p class="desc">Total Amount Paid: <strong class="pos">${fmt(sum)}</strong></p>`
          : `<p class="desc">Base: <input class="inp num bal" type="number" step="0.01" data-k="${esc(name)}" value="${bal}" /> • Deposits: <strong>${fmt(sum)}</strong> • Withdrawals: <strong class="neg">${fmt(sumW)}</strong> • Total: <strong class="${(bal + sum - sumW) < 0 ? 'neg' : 'pos'}">${fmt(bal + sum - sumW)}</strong></p>`;

        return `<div class="card">
          <div class="card-head">
            <input class="inp text acc-name" data-k="${esc(name)}" value="${esc(name)}" style="font-weight:700;width:210px;" />
            <button type="button" class="mini danger acc-del" data-k="${esc(name)}">✕</button>
          </div>
          ${descLine}
          <div class="table-wrap" style="max-height:280px;"><table>
            ${thead}
            <tbody>${rows}</tbody>
            ${tfoot}
          </table></div></div>`;
      }).join("");
      grid.querySelectorAll(".acc-del").forEach(b => b.onclick = () => deleteAccount(storeKey, b.dataset.k));
      grid.querySelectorAll(".acc-name").forEach(i => i.onchange = () => {
        const oldN = i.dataset.k, newN = i.value.trim();
        if (!newN || newN === oldN || state[storeKey][newN]) return renderAccountCards(storeKey, gridId, fieldKey, totalMode);
        pushUndo();
        const next = {};
        for (const [k, v] of Object.entries(state[storeKey])) next[k === oldN ? newN : k] = v;
        state[storeKey] = next; saveState(); renderAccountCards(storeKey, gridId, fieldKey, totalMode);
      });
      grid.querySelectorAll(".bal").forEach(i => i.onchange = () => { state[storeKey][i.dataset.k].balance = Number(i.value) || 0; saveState(); renderAccountCards(storeKey, gridId, fieldKey, totalMode); });
      grid.querySelectorAll(".mbase").forEach(i => i.onchange = () => {
        const obj = state[storeKey][i.dataset.k];
        obj.monthlyBase = obj.monthlyBase || {};
        obj.monthlyBase[i.dataset.m] = Number(i.value) || 0;
        saveState();
        renderAccountCards(storeKey, gridId, fieldKey, totalMode);
      });
      grid.querySelectorAll(".amt").forEach(i => i.onchange = () => { state[storeKey][i.dataset.k][fieldKey][i.dataset.m] = Number(i.value) || 0; saveState(); renderAccountCards(storeKey, gridId, fieldKey, totalMode); });
      grid.querySelectorAll(".wd").forEach(i => i.onchange = () => {
        const obj = state[storeKey][i.dataset.k];
        obj.withdrawals = obj.withdrawals || {};
        obj.withdrawals[i.dataset.m] = Number(i.value) || 0;
        saveState();
        renderAccountCards(storeKey, gridId, fieldKey, totalMode);
      });
      grid.querySelectorAll(".note").forEach(i => {
        const obj = state[storeKey][i.dataset.k];
        i.onchange = () => { obj.notes = obj.notes || {}; obj.notes[i.dataset.m] = i.value.trim(); saveState(); };
      });
    }
    function renderLoansView() { renderAccountCards("loans", "loansGrid", "payments", "loan"); }
    function renderSavingsView() { renderAccountCards("savings", "savingsGrid", "deposits", "savings"); }

    /* Exports & Reset */
    function saveBackupJSON() {
      saveNow(false);
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([JSON.stringify(state, null, 2)], { type: "application/json" }));
      a.download = `my-personal-finance-${state.year}-${new Date().toISOString().slice(0,10)}.json`;
      a.click();
    }
    function importBackupJSON(e) {
      const f = e.target.files[0]; if (!f) return;
      const r = new FileReader();
      r.onload = () => {
        try { pushUndo(); state = Object.assign(defaultState(), JSON.parse(r.result)); saveState(); renderAll(); showToast("Backup restored"); }
        catch { showToast("Invalid JSON backup"); }
      };
      r.readAsText(f);
    }
    function csvEsc(v) { const s = String(v ?? ""); return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s; }
    function downloadCSV() {
      const lines = [["Section","Month","Group/Cat","Item/Source","Date","Note","Amount"].map(csvEsc).join(",")];
      for (const m of MONTHS) {
        const met = computeMonthMetrics(m), md = state.monthly[m];
        lines.push(["Summary",m,"ALL","Income","","",met.income.toFixed(2)].map(csvEsc).join(","));
        lines.push(["Summary",m,"ALL","Expenses","","",met.expenses.toFixed(2)].map(csvEsc).join(","));
        lines.push(["Summary",m,"ALL","Savings","","",met.savings.toFixed(2)].map(csvEsc).join(","));
        for (const e of (md.ledger || [])) lines.push(["Ledger",m,e.group,e.item,e.date,e.note,Number(e.amount||0).toFixed(2)].map(csvEsc).join(","));
      }
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([lines.join("\n")], { type: "text/csv;charset=utf-8;" }));
      a.download = `my-personal-finance-${state.year}.csv`;
      a.click();
    }
    function downloadSummaryHTML() {
      const rows = MONTHS.map(m => {
        const met = computeMonthMetrics(m);
        return `<tr><td>${m}</td><td>${fmt(met.income)}</td><td>${fmt(met.computedBudgetTotal)}</td><td>${fmt(met.expenses)}</td><td>${fmt(met.savings)}</td><td>${fmt(met.balance)}</td></tr>`;
      }).join("");
      const html = `<!DOCTYPE html><html><head><meta charset="utf-8"><title>Finance Report ${state.year}</title><style>body{font-family:Arial,sans-serif;margin:24px}table{width:100%;border-collapse:collapse}th,td{border:1px solid #cbd5e1;padding:6px 8px;text-align:right}th:first-child,td:first-child{text-align:left}</style></head><body><h1>My Personal Finance (${state.year})</h1><p>${esc(state.ownerName || "Personal Summary")}</p><table><thead><tr><th>Month</th><th>Income</th><th>Budget</th><th>Expenses</th><th>Savings</th><th>Balance</th></tr></thead><tbody>${rows}</tbody></table></body></html>`;
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([html], { type: "text/html;charset=utf-8;" }));
      a.download = `finance-summary-${state.year}.html`;
      a.click();
    }
    function resetAllData() {
      pushUndo();
      localStorage.removeItem(getActiveStorageKey());
      state = defaultState();
      saveState(); initExpenseForm(); initStoreForms(); renderAll();
      showToast("Reset complete (Undo available)");
    }

    window.addEventListener("keydown", e => {
      if (e.key === "Escape") closeAuthModal();
      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "s") { e.preventDefault(); saveNow(true); }
      else if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "z" && !e.shiftKey) { e.preventDefault(); undoState(); }
      else if ((e.ctrlKey || e.metaKey) && (e.key.toLowerCase() === "y" || (e.key.toLowerCase() === "z" && e.shiftKey))) { e.preventDefault(); redoState(); }
    });

    function renderAll() {
      document.getElementById("ownerNameInput").value = state.ownerName || "";
      document.getElementById("yearInput").value = state.year || 2027;
      renderAuthBadge();
      renderYearLabels();
      renderMonthBar();
      switchView(state.activeView || "monthly");
    }

    /* Safely guarded syncEntryGate */
    function syncEntryGate() {
      const online = navigator.onLine;
      const dot = document.getElementById("entryDot");
      const badgeText = document.getElementById("entryStatusText");
      const detail = document.getElementById("entryConnDetail");
      const desc = document.getElementById("entryDesc");
      if (!dot) return;

      const gate = document.getElementById("entryGate");
      if (gate) gate.classList.toggle("hidden", !!getSessionUser());

      if (online) {
        dot.classList.remove("offline");
        if (badgeText) badgeText.textContent = "Online";
        if (detail) detail.textContent = "Connected — ready to open main dashboard.";
        if (desc) desc.textContent = "Log in or register anytime — even offline. Your account and finance data are stored locally on this device.";
      } else {
        dot.classList.add("offline");
        if (badgeText) badgeText.textContent = "Offline";
        if (detail) detail.textContent = "No internet detected — local/cached mode available.";
        if (desc) desc.textContent = "You appear to be offline. You can recheck your connection or still log in using your local account.";
      }
    }

    async function recheckOnlineGate() {
      updateNetworkBadge();
      syncEntryGate();
      if (!navigator.onLine) {
        showToast("Still offline");
        return;
      }
      try {
        await fetch("https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js", { method: "HEAD", mode: "no-cors", cache: "no-store" });
        showToast("Online check passed");
      } catch {
        showToast("Network check finished");
      }
      syncEntryGate();
    }

    function enterMainApp() {
      if (!getSessionUser()) return;
      const gate = document.getElementById("entryGate");
      if (gate) gate.classList.add("hidden");
      showToast(navigator.onLine ? "Online • Welcome to My Personal Finance" : "Offline mode • Welcome");
    }

    window.addEventListener("online", syncEntryGate);
    window.addEventListener("offline", syncEntryGate);

    updateNetworkBadge();
    initExpenseForm();
    initStoreForms();
    renderAll();
    syncEntryGate();

    (async () => {
      const [dbUsers, dbSession, dbData] = await Promise.all([
        readAuthDB("users"),
        readAuthDB("session"),
        readDB()
      ]);
      if (dbUsers && Object.keys(getOfflineUsers()).length === 0) {
        memUsers = dbUsers;
        try { localStorage.setItem(AUTH_USERS_KEY, JSON.stringify(dbUsers)); } catch {}
      }
      if (dbSession && !getSessionUser()) {
        memSessionUser = dbSession;
        try { localStorage.setItem(AUTH_SESSION_KEY, dbSession); } catch {}
      }
      if (!localStorage.getItem(getActiveStorageKey()) && dbData) {
        state = Object.assign(defaultState(), dbData);
        try { localStorage.setItem(getActiveStorageKey(), JSON.stringify(state)); } catch {}
        renderAll();
        showToast("Restored offline DB");
      }
      renderAuthBadge();
      syncEntryGate();
    })();
  </script>
</body>
</html>
