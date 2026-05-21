<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Probation Tracker — Netcracker Technology</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<!-- EmailJS SDK -->
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --nc-navy:#0A1628; --nc-blue:#1A3A6B; --nc-accent:#1E6FD9; --nc-bright:#3B9EFF;
  --nc-teal:#00C5A1; --nc-amber:#F59E0B; --nc-red:#EF4444; --nc-green:#10B981;
  --nc-bg:#F0F4FB; --nc-card:#FFFFFF; --nc-text:#0A1628; --nc-muted:#64748B;
  --nc-border:#DDE4EF; --nc-hover:#EAF1FB;
  --radius:12px; --radius-sm:8px;
  --shadow:0 1px 3px rgba(10,22,40,.08),0 4px 16px rgba(10,22,40,.06);
  --shadow-lg:0 8px 32px rgba(10,22,40,.14);
}
body { font-family:'Sora',sans-serif; background:var(--nc-bg); color:var(--nc-text); min-height:100vh; font-size:14px; line-height:1.6; }

/* ── LOGIN SCREEN ── */
#login-screen {
  position:fixed; inset:0; z-index:9000;
  background:linear-gradient(135deg,#0A1628 0%,#1A3A6B 50%,#0D2347 100%);
  display:flex; align-items:center; justify-content:center;
  flex-direction:column;
}
#login-screen.hidden { display:none; }
.login-card {
  background:#fff; border-radius:20px; padding:40px 44px;
  width:100%; max-width:420px; box-shadow:var(--shadow-lg);
  text-align:center;
}
.login-logo { font-size:11px; font-weight:700; letter-spacing:.14em; text-transform:uppercase; color:var(--nc-accent); margin-bottom:6px; }
.login-title { font-size:22px; font-weight:700; color:var(--nc-navy); margin-bottom:4px; }
.login-sub { font-size:13px; color:var(--nc-muted); margin-bottom:28px; }
.login-step { display:none; flex-direction:column; gap:14px; }
.login-step.active { display:flex; }
.login-input {
  width:100%; padding:12px 16px; border:1.5px solid var(--nc-border);
  border-radius:var(--radius-sm); font-family:'Sora',sans-serif; font-size:14px;
  color:var(--nc-text); outline:none; transition:border-color .15s; text-align:center;
  letter-spacing:.08em;
}
.login-input:focus { border-color:var(--nc-accent); }
.login-btn {
  width:100%; padding:12px; border:none; border-radius:var(--radius-sm);
  background:var(--nc-accent); color:#fff; font-family:'Sora',sans-serif;
  font-size:14px; font-weight:600; cursor:pointer; transition:background .15s;
}
.login-btn:hover { background:#1558b8; }
.login-btn:disabled { background:#94a3b8; cursor:not-allowed; }
.login-hint { font-size:12px; color:var(--nc-muted); margin-top:4px; }
.login-back { background:none; border:none; color:var(--nc-accent); font-size:13px; cursor:pointer; margin-top:4px; }
.otp-boxes { display:flex; gap:10px; justify-content:center; }
.otp-box {
  width:48px; height:56px; border:2px solid var(--nc-border); border-radius:10px;
  font-size:22px; font-weight:700; text-align:center; color:var(--nc-navy);
  font-family:'JetBrains Mono',monospace; outline:none; transition:border-color .15s;
}
.otp-box:focus { border-color:var(--nc-accent); }
.login-role-grid { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
.role-card {
  border:2px solid var(--nc-border); border-radius:var(--radius-sm); padding:14px;
  cursor:pointer; transition:all .15s; background:var(--nc-bg);
}
.role-card:hover { border-color:var(--nc-accent); background:#EBF4FF; }
.role-card.selected { border-color:var(--nc-accent); background:#DBEAFE; }
.role-card-icon { font-size:22px; margin-bottom:6px; }
.role-card-label { font-size:13px; font-weight:600; color:var(--nc-text); }
.role-card-sub { font-size:11px; color:var(--nc-muted); }
.email-demo-note {
  background:#FEF3C7; border:1px solid #FDE68A; border-radius:8px;
  padding:10px 14px; font-size:11px; color:#92400E; margin-top:8px;
  text-align:left; line-height:1.6;
}

/* ── LAYOUT ── */
#app { display:none; }
#app.visible { display:flex; min-height:100vh; }

/* ── SIDEBAR ── */
.sidebar {
  width:240px; flex-shrink:0; background:var(--nc-navy);
  display:flex; flex-direction:column;
  position:fixed; top:0; left:0; bottom:0; z-index:100;
}
.sidebar-logo { padding:22px 20px 14px; border-bottom:1px solid rgba(255,255,255,.08); }
.logo-mark { font-size:10px; font-weight:700; letter-spacing:.14em; color:var(--nc-bright); text-transform:uppercase; margin-bottom:3px; }
.logo-title { font-size:15px; font-weight:700; color:#fff; line-height:1.25; }
.sidebar-nav { flex:1; padding:12px 10px; overflow-y:auto; }
.nav-section { margin-bottom:22px; }
.nav-label { font-size:10px; font-weight:600; letter-spacing:.12em; text-transform:uppercase; color:rgba(255,255,255,.3); padding:0 10px 8px; }
.nav-item {
  display:flex; align-items:center; gap:10px;
  padding:9px 10px; border-radius:var(--radius-sm);
  color:rgba(255,255,255,.6); cursor:pointer;
  transition:all .15s; font-size:13px; font-weight:400;
  margin-bottom:2px; border:none; background:none; width:100%; text-align:left;
}
.nav-item:hover { background:rgba(255,255,255,.07); color:#fff; }
.nav-item.active { background:rgba(59,158,255,.18); color:var(--nc-bright); font-weight:500; }
.nav-item .ni-icon { width:16px; height:16px; flex-shrink:0; }
.nav-badge { margin-left:auto; background:var(--nc-accent); color:#fff; font-size:10px; font-weight:600; padding:1px 6px; border-radius:10px; }
.nav-badge.warn { background:var(--nc-amber); color:#1a1a1a; }
.sidebar-footer { padding:14px 20px; border-top:1px solid rgba(255,255,255,.08); }
.user-pill { display:flex; align-items:center; gap:10px; }
.user-avatar {
  width:32px; height:32px; border-radius:50%;
  background:linear-gradient(135deg,var(--nc-accent),var(--nc-teal));
  display:flex; align-items:center; justify-content:center;
  font-size:10px; font-weight:700; color:#fff; flex-shrink:0; cursor:pointer;
}
.user-name { font-size:12px; font-weight:500; color:rgba(255,255,255,.85); }
.user-role { font-size:10px; color:rgba(255,255,255,.4); }
.logout-btn { margin-left:auto; background:none; border:none; cursor:pointer; color:rgba(255,255,255,.4); font-size:16px; transition:color .15s; }
.logout-btn:hover { color:#fff; }

/* ── MAIN ── */
.main { margin-left:240px; flex:1; display:flex; flex-direction:column; }
.topbar {
  background:#fff; border-bottom:1px solid var(--nc-border);
  padding:0 28px; height:56px;
  display:flex; align-items:center; justify-content:space-between;
  position:sticky; top:0; z-index:50;
}
.topbar-title { font-size:15px; font-weight:600; }
.topbar-actions { display:flex; align-items:center; gap:10px; }
.btn {
  display:inline-flex; align-items:center; gap:7px;
  padding:8px 16px; border-radius:var(--radius-sm);
  font-family:'Sora',sans-serif; font-size:13px; font-weight:500;
  cursor:pointer; transition:all .15s; border:none;
}
.btn-primary { background:var(--nc-accent); color:#fff; }
.btn-primary:hover { background:#1558b8; }
.btn-outline { background:#fff; color:var(--nc-text); border:1px solid var(--nc-border); }
.btn-outline:hover { background:var(--nc-hover); }
.btn-danger { background:#FEE2E2; color:#991B1B; border:1px solid #FECACA; }
.btn-danger:hover { background:#FECACA; }
.btn-sm { padding:5px 12px; font-size:12px; }

/* ── PAGES ── */
.page { display:none; padding:28px; }
.page.active { display:block; }

/* ── STAT CARDS ── */
.stats-row { display:grid; grid-template-columns:repeat(4,1fr); gap:16px; margin-bottom:24px; }
.stat-card { background:var(--nc-card); border-radius:var(--radius); border:1px solid var(--nc-border); padding:20px; box-shadow:var(--shadow); }
.stat-label { font-size:11px; font-weight:600; letter-spacing:.08em; text-transform:uppercase; color:var(--nc-muted); margin-bottom:8px; }
.stat-value { font-size:28px; font-weight:700; line-height:1; margin-bottom:4px; }
.stat-sub { font-size:11px; color:var(--nc-muted); }
.stat-dot { display:inline-block; width:8px; height:8px; border-radius:50%; margin-right:5px; }

/* ── SECTION HEADER ── */
.section-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:16px; }
.section-title { font-size:15px; font-weight:600; }
.section-sub { font-size:12px; color:var(--nc-muted); margin-top:2px; }

/* ── FILTERS ── */
.filters {
  display:flex; align-items:center; gap:10px;
  background:var(--nc-card); border:1px solid var(--nc-border);
  border-radius:var(--radius); padding:14px 18px;
  margin-bottom:16px; flex-wrap:wrap;
}
.filter-label { font-size:12px; font-weight:500; color:var(--nc-muted); }
.filter-select,.filter-input {
  padding:6px 12px; border-radius:var(--radius-sm);
  border:1px solid var(--nc-border); font-family:'Sora',sans-serif;
  font-size:12px; color:var(--nc-text); background:var(--nc-bg); outline:none;
}
.filter-select:focus,.filter-input:focus { border-color:var(--nc-accent); }
.filter-chip {
  display:inline-flex; align-items:center; gap:5px;
  padding:4px 10px; border-radius:20px; font-size:11px; font-weight:600;
  cursor:pointer; border:2px solid transparent; transition:all .15s; user-select:none;
}
.filter-chip.chip-selected { outline:2px solid var(--nc-navy); }
.chip-all { background:var(--nc-navy); color:#fff; }
.chip-active { background:#DBEAFE; color:#1D4ED8; border-color:#BFDBFE; }
.chip-completed { background:#D1FAE5; color:#065F46; border-color:#A7F3D0; }
.chip-extended { background:#FEF3C7; color:#92400E; border-color:#FDE68A; }
.chip-overdue { background:#FEE2E2; color:#991B1B; border-color:#FECACA; }

/* ── TABLE ── */
.table-wrap { background:var(--nc-card); border-radius:var(--radius); border:1px solid var(--nc-border); box-shadow:var(--shadow); overflow:hidden; }
table { width:100%; border-collapse:collapse; }
thead { background:#F8FAFC; }
th { text-align:left; padding:10px 16px; font-size:11px; font-weight:600; letter-spacing:.07em; text-transform:uppercase; color:var(--nc-muted); border-bottom:1px solid var(--nc-border); white-space:nowrap; }
td { padding:12px 16px; border-bottom:1px solid var(--nc-border); font-size:13px; vertical-align:middle; }
tr:last-child td { border-bottom:none; }
tbody tr { transition:background .1s; }
tbody tr:hover { background:#F8FAFC; }

/* ── BADGES ── */
.badge { display:inline-flex; align-items:center; gap:5px; padding:3px 9px; border-radius:20px; font-size:11px; font-weight:600; }
.badge-active { background:#DBEAFE; color:#1D4ED8; }
.badge-completed { background:#D1FAE5; color:#065F46; }
.badge-extended { background:#FEF3C7; color:#92400E; }
.badge-overdue { background:#FEE2E2; color:#991B1B; }
.badge-pending { background:#F3F4F6; color:#374151; }
.badge-referral { background:#EDE9FE; color:#5B21B6; }
.badge-admin { background:linear-gradient(135deg,#1E6FD9,#00C5A1); color:#fff; }
.badge-hr { background:#DBEAFE; color:#1D4ED8; }
.badge-manager { background:#F3E8FF; color:#6B21A8; }
.badge-viewer { background:#F1F5F9; color:#475569; }

/* ── PROGRESS ── */
.progress-wrap { display:flex; align-items:center; gap:10px; }
.progress-bar { flex:1; height:6px; background:var(--nc-border); border-radius:3px; overflow:hidden; min-width:70px; }
.progress-fill { height:100%; border-radius:3px; transition:width .5s; }
.progress-label { font-size:11px; font-weight:500; color:var(--nc-muted); min-width:28px; text-align:right; font-family:'JetBrains Mono',monospace; }

/* ── AVATARS ── */
.avatar-stack { display:flex; align-items:center; gap:8px; }
.avatar { width:30px; height:30px; border-radius:50%; display:flex; align-items:center; justify-content:center; font-size:10px; font-weight:700; color:#fff; flex-shrink:0; border:2px solid #fff; }
.av-blue{background:linear-gradient(135deg,#3B82F6,#1D4ED8)}
.av-teal{background:linear-gradient(135deg,#14B8A6,#0D9488)}
.av-purple{background:linear-gradient(135deg,#8B5CF6,#6D28D9)}
.av-amber{background:linear-gradient(135deg,#F59E0B,#D97706)}
.av-rose{background:linear-gradient(135deg,#F43F5E,#BE123C)}
.av-green{background:linear-gradient(135deg,#10B981,#059669)}
.av-navy{background:linear-gradient(135deg,#1A3A6B,#0A1628)}
.av-orange{background:linear-gradient(135deg,#F97316,#EA580C)}
.av-red{background:linear-gradient(135deg,#EF4444,#DC2626)}
.avatar-name { font-size:13px; font-weight:500; }
.avatar-dept { font-size:11px; color:var(--nc-muted); }
.avatar-empid { font-size:10px; color:var(--nc-accent); font-family:'JetBrains Mono',monospace; }

/* ── MODALS ── */
.modal-overlay {
  display:none; position:fixed; inset:0;
  background:rgba(10,22,40,.55); backdrop-filter:blur(4px);
  z-index:1000; justify-content:center; align-items:center; padding:20px;
}
.modal-overlay.open { display:flex; }
.modal { background:var(--nc-card); border-radius:16px; box-shadow:var(--shadow-lg); width:100%; max-width:640px; max-height:90vh; overflow-y:auto; animation:fadeUp .2s ease; }
.modal-lg { max-width:800px; }
.modal-xl { max-width:960px; }
@keyframes fadeUp { from{opacity:0;transform:translateY(12px)} to{opacity:1;transform:translateY(0)} }
.modal-header { padding:22px 24px 16px; border-bottom:1px solid var(--nc-border); display:flex; align-items:flex-start; justify-content:space-between; }
.modal-title { font-size:16px; font-weight:700; margin-bottom:3px; }
.modal-sub { font-size:12px; color:var(--nc-muted); }
.modal-body { padding:24px; }
.modal-footer { padding:16px 24px; border-top:1px solid var(--nc-border); display:flex; gap:10px; justify-content:flex-end; }
.close-btn { background:none; border:none; cursor:pointer; color:var(--nc-muted); padding:4px; border-radius:6px; font-size:18px; line-height:1; transition:color .15s; }
.close-btn:hover { color:var(--nc-text); }

/* ── FORMS ── */
.form-grid { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
.form-group { display:flex; flex-direction:column; gap:6px; }
.form-group.span-2 { grid-column:1/-1; }
label { font-size:12px; font-weight:600; color:var(--nc-text); }
.form-hint { font-size:11px; color:var(--nc-muted); margin-top:2px; }
input[type=text],input[type=email],input[type=date],input[type=number],select,textarea {
  padding:9px 12px; border-radius:var(--radius-sm);
  border:1px solid var(--nc-border); font-family:'Sora',sans-serif;
  font-size:13px; color:var(--nc-text); background:var(--nc-bg);
  outline:none; transition:border-color .15s; width:100%;
}
input:focus,select:focus,textarea:focus { border-color:var(--nc-accent); background:#fff; }
textarea { resize:vertical; min-height:80px; }
.radio-group { display:flex; gap:10px; flex-wrap:wrap; }
.radio-btn {
  display:flex; align-items:center; gap:7px;
  padding:8px 14px; border-radius:var(--radius-sm);
  border:1.5px solid var(--nc-border); cursor:pointer;
  font-size:12px; font-weight:500; transition:all .15s; background:var(--nc-bg);
}
.radio-btn.selected-green { border-color:var(--nc-green); background:#D1FAE5; color:#065F46; }
.radio-btn.selected-amber { border-color:var(--nc-amber); background:#FEF3C7; color:#92400E; }
.section-divider { border:none; border-top:1px solid var(--nc-border); margin:20px 0; }

/* ── NOTIF PREVIEW ── */
.notif-preview {
  background:#F8FAFC; border-radius:var(--radius-sm);
  border:1px solid var(--nc-border); padding:14px;
  font-size:12px; color:var(--nc-muted);
  font-family:'JetBrains Mono',monospace; line-height:1.7;
}
.notif-preview strong { color:var(--nc-text); font-weight:600; }

/* ── ATS BANNER ── */
.ats-banner {
  background:linear-gradient(135deg,var(--nc-navy),var(--nc-blue));
  border-radius:var(--radius); padding:18px 22px;
  display:flex; align-items:center; gap:16px; color:#fff; margin-bottom:24px;
}
.ats-icon { font-size:28px; flex-shrink:0; }
.ats-text { flex:1; }
.ats-title { font-size:14px; font-weight:700; margin-bottom:3px; }
.ats-sub { font-size:12px; opacity:.7; }
.ats-status { display:flex; align-items:center; gap:6px; font-size:12px; font-weight:600; color:var(--nc-teal); background:rgba(0,197,161,.12); padding:6px 12px; border-radius:20px; }
.pulse { width:8px; height:8px; border-radius:50%; background:var(--nc-teal); animation:pulse 2s infinite; }
@keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.5;transform:scale(.85)} }

/* ── MISC ── */
.overdue-row { background:#FFF9F9 !important; }
.overdue-row td:first-child { border-left:3px solid var(--nc-red); }
.search-wrap { position:relative; flex:1; max-width:240px; }
.search-icon { position:absolute; left:10px; top:50%; transform:translateY(-50%); font-size:13px; color:var(--nc-muted); pointer-events:none; }
.search-input { padding-left:32px !important; width:100%; }
.days-left { font-family:'JetBrains Mono',monospace; font-size:12px; }
.days-left.urgent { color:var(--nc-red); font-weight:700; }
.days-left.warn { color:var(--nc-amber); font-weight:700; }
.days-left.ok { color:var(--nc-green); }
.reminder-chip { background:#EFF6FF; border:1px solid #BFDBFE; color:#1D4ED8; font-size:11px; font-weight:600; padding:3px 10px; border-radius:20px; display:inline-flex; align-items:center; gap:5px; }
.notif-list { display:flex; flex-direction:column; gap:10px; }
.notif-card { background:var(--nc-card); border:1px solid var(--nc-border); border-radius:var(--radius); padding:16px 18px; display:flex; gap:14px; align-items:flex-start; box-shadow:var(--shadow); }
.notif-card.unread { border-left:3px solid var(--nc-accent); }
.notif-icon { width:36px; height:36px; border-radius:10px; flex-shrink:0; display:flex; align-items:center; justify-content:center; font-size:16px; }
.ni-reminder{background:#DBEAFE} .ni-form{background:#D1FAE5} .ni-overdue{background:#FEE2E2} .ni-completed{background:#EDE9FE}
.notif-text { flex:1; }
.notif-title { font-size:13px; font-weight:600; margin-bottom:3px; }
.notif-body { font-size:12px; color:var(--nc-muted); line-height:1.5; }
.notif-time { font-size:11px; color:var(--nc-muted); margin-top:5px; }
.notif-actions { display:flex; gap:8px; margin-top:10px; }
.tabs { display:flex; border-bottom:1px solid var(--nc-border); margin-bottom:20px; }
.tab-btn { padding:10px 18px; font-size:13px; font-weight:500; color:var(--nc-muted); border:none; background:none; cursor:pointer; border-bottom:2px solid transparent; margin-bottom:-1px; transition:all .15s; font-family:'Sora',sans-serif; }
.tab-btn.active { color:var(--nc-accent); border-bottom-color:var(--nc-accent); }
.tab-panel { display:none; }
.tab-panel.active { display:block; }
.detail-card { background:var(--nc-card); border:1px solid var(--nc-border); border-radius:var(--radius); padding:20px; box-shadow:var(--shadow); margin-bottom:16px; }
.detail-card-title { font-size:13px; font-weight:700; margin-bottom:14px; display:flex; align-items:center; gap:8px; }
.dl-grid { display:grid; grid-template-columns:1fr 1fr; gap:14px; }
.dl-item dt { font-size:11px; font-weight:600; text-transform:uppercase; letter-spacing:.07em; color:var(--nc-muted); margin-bottom:3px; }
.dl-item dd { font-size:13px; font-weight:500; }
.notif-section-header { display:flex; align-items:center; gap:10px; margin:20px 0 12px; font-size:12px; font-weight:700; text-transform:uppercase; letter-spacing:.08em; color:var(--nc-muted); }
.notif-section-line { flex:1; height:1px; background:var(--nc-border); }
.form-toggle { display:flex; align-items:center; justify-content:space-between; padding:10px 14px; border-radius:var(--radius-sm); border:1px solid var(--nc-border); background:var(--nc-bg); cursor:pointer; transition:border-color .15s; margin-bottom:10px; }
.form-toggle:hover { border-color:var(--nc-accent); }
.toggle-switch { width:36px; height:20px; border-radius:10px; background:var(--nc-border); position:relative; transition:background .2s; flex-shrink:0; }
.toggle-switch.on { background:var(--nc-green); }
.toggle-switch::after { content:''; position:absolute; width:14px; height:14px; background:#fff; border-radius:50%; top:3px; left:3px; transition:left .2s; }
.toggle-switch.on::after { left:19px; }

/* ── USER MANAGEMENT ── */
.user-table-wrap { overflow-x:auto; }
.role-select { padding:4px 10px; border-radius:6px; border:1px solid var(--nc-border); font-size:12px; font-family:'Sora',sans-serif; background:var(--nc-bg); cursor:pointer; }

/* ── TOAST ── */
.toast-wrap { position:fixed; bottom:24px; right:24px; z-index:9999; display:flex; flex-direction:column; gap:10px; }
.toast { background:var(--nc-navy); color:#fff; padding:12px 18px; border-radius:var(--radius-sm); font-size:13px; box-shadow:var(--shadow-lg); display:flex; align-items:center; gap:10px; animation:slideIn .25s ease; max-width:340px; }
.toast.success { background:#065F46; border-left:3px solid var(--nc-teal); }
.toast.warn { background:#78350F; border-left:3px solid var(--nc-amber); }
.toast.info { background:#1E3A5F; border-left:3px solid var(--nc-bright); }
.toast.error { background:#7F1D1D; border-left:3px solid var(--nc-red); }
@keyframes slideIn { from{opacity:0;transform:translateX(20px)} to{opacity:1;transform:translateX(0)} }

@media(max-width:1024px){ .stats-row{grid-template-columns:repeat(2,1fr)} }
</style>
</head>
<body>

<!-- ══════════════ LOGIN SCREEN ══════════════ -->
<div id="login-screen">
  <div class="login-card">
    <div class="login-logo">Netcracker Technology</div>
    <div class="login-title">Probation Tracker</div>
    <div class="login-sub">Secure Single Sign-On · OTP Verified</div>

    <!-- Step 1: Role + Email -->
    <div class="login-step active" id="step-1">
      <div>
        <label style="font-size:12px;font-weight:600;text-align:left;display:block;margin-bottom:8px;">Select your role</label>
        <div class="login-role-grid">
          <div class="role-card" onclick="selectRole('admin',this)">
            <div class="role-card-icon">🛡️</div>
            <div class="role-card-label">Admin Access</div>
            <div class="role-card-sub">Full control</div>
          </div>
          <div class="role-card" onclick="selectRole('hr',this)">
            <div class="role-card-icon">👩‍💼</div>
            <div class="role-card-label">HR Recruiter</div>
            <div class="role-card-sub">Manage joiners</div>
          </div>
          <div class="role-card" onclick="selectRole('hrbp',this)">
            <div class="role-card-icon">📋</div>
            <div class="role-card-label">HRBP</div>
            <div class="role-card-sub">View & approve</div>
          </div>
          <div class="role-card" onclick="selectRole('manager',this)">
            <div class="role-card-icon">👔</div>
            <div class="role-card-label">Hiring Manager</div>
            <div class="role-card-sub">Submit forms</div>
          </div>
        </div>
      </div>
      <input type="email" class="login-input" id="login-email" placeholder="Enter your company email" style="letter-spacing:0">
      <button class="login-btn" id="send-otp-btn" onclick="sendOTP()">Send OTP to Email</button>
      <div class="email-demo-note">
        ℹ️ <strong>Demo mode:</strong> OTP will appear in a toast notification since this is a static GitHub Pages deployment. In production, connect your SMTP/EmailJS service ID in the config section.
      </div>
    </div>

    <!-- Step 2: OTP -->
    <div class="login-step" id="step-2">
      <div style="text-align:center">
        <div style="font-size:13px;font-weight:600;margin-bottom:4px;">Enter the 6-digit OTP</div>
        <div id="otp-sent-to" style="font-size:12px;color:var(--nc-muted);margin-bottom:16px;"></div>
        <div class="otp-boxes" id="otp-boxes">
          <input class="otp-box" maxlength="1" inputmode="numeric" oninput="otpInput(this,0)">
          <input class="otp-box" maxlength="1" inputmode="numeric" oninput="otpInput(this,1)">
          <input class="otp-box" maxlength="1" inputmode="numeric" oninput="otpInput(this,2)">
          <input class="otp-box" maxlength="1" inputmode="numeric" oninput="otpInput(this,3)">
          <input class="otp-box" maxlength="1" inputmode="numeric" oninput="otpInput(this,4)">
          <input class="otp-box" maxlength="1" inputmode="numeric" oninput="otpInput(this,5)">
        </div>
      </div>
      <button class="login-btn" onclick="verifyOTP()">Verify & Sign In</button>
      <button class="login-back" onclick="backToStep1()">← Back / Resend OTP</button>
    </div>
  </div>
</div>

<!-- ══════════════ APP ══════════════ -->
<div id="app">

<!-- SIDEBAR -->
<aside class="sidebar">
  <div class="sidebar-logo">
    <div class="logo-mark">Netcracker Technology</div>
    <div class="logo-title">Probation Tracker</div>
  </div>
  <nav class="sidebar-nav">
    <div class="nav-section">
      <div class="nav-label">Overview</div>
      <button class="nav-item active" onclick="navigate('dashboard')">
        <svg class="ni-icon" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>
        Dashboard
      </button>
      <button class="nav-item" onclick="navigate('joiners')">
        <svg class="ni-icon" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="9" cy="7" r="4"/><path d="M3 21v-2a4 4 0 0 1 4-4h4a4 4 0 0 1 4 4v2"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/><path d="M21 21v-2a4 4 0 0 0-3-3.87"/></svg>
        New Joiners
        <span class="nav-badge" id="sidebar-count">0</span>
      </button>
    </div>
    <div class="nav-section">
      <div class="nav-label">Actions</div>
      <button class="nav-item" onclick="navigate('notifications')">
        <svg class="ni-icon" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M18 8a6 6 0 0 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
        Notifications
        <span class="nav-badge warn">5</span>
      </button>
      <button class="nav-item" onclick="navigate('forms')">
        <svg class="ni-icon" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>
        Probation Forms
      </button>
      <button class="nav-item" onclick="navigate('ats')">
        <svg class="ni-icon" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M12 1v4M12 19v4M4.22 4.22l2.83 2.83M16.95 16.95l2.83 2.83M1 12h4M19 12h4M4.22 19.78l2.83-2.83M16.95 7.05l2.83-2.83"/></svg>
        ATS Sync
      </button>
    </div>
    <div class="nav-section">
      <div class="nav-label">Reports</div>
      <button class="nav-item" onclick="navigate('reports')">
        <svg class="ni-icon" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>
        Analytics & Reports
      </button>
      <button class="nav-item" id="nav-users" onclick="navigate('users')" style="display:none">
        <svg class="ni-icon" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
        User Management
      </button>
    </div>
  </nav>
  <div class="sidebar-footer">
    <div class="user-pill">
      <div class="user-avatar" id="sidebar-avatar" title="Logged in user">A</div>
      <div>
        <div class="user-name" id="sidebar-name">Admin Access</div>
        <div class="user-role" id="sidebar-role">Administrator</div>
      </div>
      <button class="logout-btn" onclick="logout()" title="Logout">⏻</button>
    </div>
  </div>
</aside>

<!-- MAIN -->
<main class="main">
<div class="topbar">
  <div class="topbar-title" id="topbar-title">Dashboard</div>
  <div class="topbar-actions">
    <button class="btn btn-outline btn-sm" onclick="sendRemindersAll()">📨 Send All Reminders</button>
    <button class="btn btn-primary btn-sm" id="btn-add-joiner" onclick="openModal('add-modal')">
      <svg width="13" height="13" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
      Add New Joiner
    </button>
  </div>
</div>

<!-- DASHBOARD -->
<section class="page active" id="page-dashboard">
  <div class="stats-row">
    <div class="stat-card"><div class="stat-label">Total Tracked</div><div class="stat-value" id="sc-total">0</div><div class="stat-sub"><span class="stat-dot" style="background:#3B9EFF"></span>All probation periods</div></div>
    <div class="stat-card"><div class="stat-label">Completed</div><div class="stat-value" id="sc-completed" style="color:#10B981">0</div><div class="stat-sub"><span class="stat-dot" style="background:#10B981"></span>Successfully cleared</div></div>
    <div class="stat-card"><div class="stat-label">Extended</div><div class="stat-value" id="sc-extended" style="color:#F59E0B">0</div><div class="stat-sub"><span class="stat-dot" style="background:#F59E0B"></span>Awaiting reassessment</div></div>
    <div class="stat-card"><div class="stat-label">Overdue / At Risk</div><div class="stat-value" id="sc-overdue" style="color:#EF4444">0</div><div class="stat-sub"><span class="stat-dot" style="background:#EF4444"></span>Require immediate action</div></div>
  </div>
  <div class="ats-banner">
    <div class="ats-icon">🔗</div>
    <div class="ats-text"><div class="ats-title">ATS Integration Active</div><div class="ats-sub">Probation status updates sync automatically to your company ATS. Last synced 2 min ago.</div></div>
    <div class="ats-status"><div class="pulse"></div>Live Sync</div>
  </div>
  <div class="section-header">
    <div><div class="section-title">At-Risk & Overdue</div><div class="section-sub">Joiners nearing 180-day deadline without a manager response</div></div>
    <button class="btn btn-outline btn-sm" onclick="navigate('joiners')">View all →</button>
  </div>
  <div class="table-wrap" style="margin-bottom:28px">
    <table><thead><tr><th>Employee</th><th>Emp ID</th><th>Joining Date</th><th>Days Left</th><th>Manager</th><th>Reminders</th><th>Status</th><th></th></tr></thead>
    <tbody id="dash-overdue-tbody"><tr><td colspan="8" style="text-align:center;color:var(--nc-muted);padding:24px">No overdue records 🎉</td></tr></tbody></table>
  </div>
  <div class="section-header"><div><div class="section-title">Upcoming Deadlines (Next 30 Days)</div></div></div>
  <div class="table-wrap">
    <table><thead><tr><th>Employee</th><th>Emp ID</th><th>Deadline</th><th>Days Left</th><th>Manager</th><th>Referral</th><th>Status</th></tr></thead>
    <tbody id="dash-upcoming-tbody"><tr><td colspan="7" style="text-align:center;color:var(--nc-muted);padding:24px">No upcoming deadlines</td></tr></tbody></table>
  </div>
</section>

<!-- JOINERS -->
<section class="page" id="page-joiners">
  <div class="filters">
    <span class="filter-label">Filter:</span>
    <span class="filter-chip chip-all chip-selected" id="fc-all"    onclick="setFilter('all')">All (<span id="fc-all-n">0</span>)</span>
    <span class="filter-chip chip-active"            id="fc-active" onclick="setFilter('active')">Active (<span id="fc-active-n">0</span>)</span>
    <span class="filter-chip chip-completed"         id="fc-completed" onclick="setFilter('completed')">Completed (<span id="fc-completed-n">0</span>)</span>
    <span class="filter-chip chip-extended"          id="fc-extended" onclick="setFilter('extended')">Extended (<span id="fc-extended-n">0</span>)</span>
    <span class="filter-chip chip-overdue"           id="fc-overdue" onclick="setFilter('overdue')">Overdue (<span id="fc-overdue-n">0</span>)</span>
    <div style="flex:1"></div>
    <div class="search-wrap">
      <span class="search-icon">🔍</span>
      <input class="filter-input search-input" type="text" id="search-box" placeholder="Search name, ID, manager…" oninput="applyFilters()">
    </div>
    <select class="filter-select" id="dept-filter" onchange="applyFilters()">
      <option value="">All Departments</option>
      <option>Engineering</option><option>Product</option><option>Cloud</option>
      <option>QA</option><option>HR</option><option>Finance</option><option>Sales</option>
    </select>
    <select class="filter-select" id="location-filter" onchange="applyFilters()">
      <option value="">All Locations</option>
      <option>Hyderabad</option><option>Bengaluru</option><option>Pune</option>
      <option>Mumbai</option><option>Chennai</option><option>Delhi NCR</option><option>Remote</option>
    </select>
  </div>
  <div class="table-wrap">
    <table>
      <thead><tr>
        <th>Employee</th><th>Emp ID</th><th>Location</th>
        <th>Joining Date</th><th>Deadline</th><th>Progress</th>
        <th>Days Left</th><th>Manager</th><th>Referral</th>
        <th>Reminders</th><th>Status</th><th>Actions</th>
      </tr></thead>
      <tbody id="joiners-tbody"></tbody>
    </table>
  </div>
</section>

<!-- NOTIFICATIONS -->
<section class="page" id="page-notifications">
  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab('pending')">Pending Actions</button>
    <button class="tab-btn" onclick="switchTab('sent')">Sent Log</button>
    <button class="tab-btn" onclick="switchTab('reminders')">Reminder Config</button>
    <button class="tab-btn" onclick="switchTab('email-config')">Email Config</button>
  </div>
  <div class="tab-panel active" id="tab-pending">
    <div class="notif-section-header"><span>Overdue — Requires Immediate Action</span><div class="notif-section-line"></div></div>
    <div id="pending-notifs-list" class="notif-list"></div>
  </div>
  <div class="tab-panel" id="tab-sent">
    <div class="notif-list">
      <div class="notif-card"><div class="notif-icon ni-completed">✅</div><div class="notif-text"><div class="notif-title">Probation Completed — Priyanka Das</div><div class="notif-body">Employee notified · HR Recruiter & HRBP report sent · ATS updated to "Probation Cleared".</div><div class="notif-time">✔ Sent May 15, 2025 at 10:22 AM</div></div></div>
      <div class="notif-card"><div class="notif-icon ni-completed">🎉</div><div class="notif-text"><div class="notif-title">Referral Notification — Arjun Verma</div><div class="notif-body">"Thanks for referring Karan Malhotra, he has successfully completed the probation period with Netcracker Technology."</div><div class="notif-time">✔ Sent May 8, 2025</div></div></div>
    </div>
  </div>
  <div class="tab-panel" id="tab-reminders">
    <div class="detail-card">
      <div class="detail-card-title">🔁 Weekly Reminder Configuration</div>
      <div class="dl-grid">
        <div class="dl-item"><dt>First Reminder</dt><dd>Day 150 (30 days before deadline)</dd></div>
        <div class="dl-item"><dt>Frequency</dt><dd>Every 7 days until submitted</dd></div>
        <div class="dl-item"><dt>Escalation</dt><dd>After 3 missed → HRBP notified</dd></div>
        <div class="dl-item"><dt>Overdue</dt><dd>After deadline → daily reminders</dd></div>
      </div>
      <hr class="section-divider">
      <div class="form-toggle" onclick="this.querySelector('.toggle-switch').classList.toggle('on')"><div><div style="font-size:13px;font-weight:600">Send Day-150 Kickoff Email</div><div style="font-size:11px;color:var(--nc-muted)">Notify Hiring Manager when window is approaching</div></div><div class="toggle-switch on"></div></div>
      <div class="form-toggle" onclick="this.querySelector('.toggle-switch').classList.toggle('on')"><div><div style="font-size:13px;font-weight:600">Escalate After 3 Missed Reminders</div><div style="font-size:11px;color:var(--nc-muted)">Notify HRBP and copy Head of HR</div></div><div class="toggle-switch on"></div></div>
      <div class="form-toggle" onclick="this.querySelector('.toggle-switch').classList.toggle('on')"><div><div style="font-size:13px;font-weight:600">CC HR Recruiter on All Reminders</div></div><div class="toggle-switch"></div></div>
    </div>
  </div>
  <div class="tab-panel" id="tab-email-config">
    <div class="detail-card">
      <div class="detail-card-title">📧 EmailJS Configuration</div>
      <p style="font-size:13px;color:var(--nc-muted);margin-bottom:18px">Configure your EmailJS credentials to send real emails from this static app. <a href="https://www.emailjs.com" target="_blank" style="color:var(--nc-accent)">Sign up free at emailjs.com</a> — 200 emails/month free.</p>
      <div class="form-grid">
        <div class="form-group"><label>EmailJS Public Key</label><input type="text" id="cfg-pubkey" placeholder="e.g. user_xxxxxxxxxxxxxx"><div class="form-hint">Found in EmailJS → Account → API Keys</div></div>
        <div class="form-group"><label>Service ID</label><input type="text" id="cfg-service" placeholder="e.g. service_xxxxxxx"><div class="form-hint">Found in EmailJS → Email Services</div></div>
        <div class="form-group"><label>Template ID — Reminder</label><input type="text" id="cfg-tpl-reminder" placeholder="e.g. template_xxxxxxx"></div>
        <div class="form-group"><label>Template ID — Completion</label><input type="text" id="cfg-tpl-complete" placeholder="e.g. template_xxxxxxx"></div>
        <div class="form-group"><label>HR Recruiter Email</label><input type="email" id="cfg-hr-email" placeholder="hr@netcracker.com"></div>
        <div class="form-group"><label>HRBP Email</label><input type="email" id="cfg-hrbp-email" placeholder="hrbp@netcracker.com"></div>
      </div>
      <div style="display:flex;gap:10px;margin-top:16px">
        <button class="btn btn-primary" onclick="saveEmailConfig()">💾 Save Config</button>
        <button class="btn btn-outline" onclick="testEmail()">🧪 Send Test Email</button>
      </div>
    </div>
  </div>
</section>

<!-- FORMS -->
<section class="page" id="page-forms">
  <div class="stats-row" style="grid-template-columns:repeat(3,1fr)">
    <div class="stat-card"><div class="stat-label">Forms Pending</div><div class="stat-value" id="forms-pending" style="color:#F59E0B">0</div></div>
    <div class="stat-card"><div class="stat-label">Submitted This Month</div><div class="stat-value" style="color:#10B981">5</div></div>
    <div class="stat-card"><div class="stat-label">Overdue Forms</div><div class="stat-value" id="forms-overdue-count" style="color:#EF4444">0</div></div>
  </div>
  <div class="table-wrap"><table><thead><tr><th>Employee</th><th>Emp ID</th><th>Location</th><th>Manager</th><th>Deadline</th><th>Status</th><th></th></tr></thead><tbody id="forms-tbody"></tbody></table></div>
</section>

<!-- ATS -->
<section class="page" id="page-ats">
  <div class="ats-banner"><div class="ats-icon">🔗</div><div class="ats-text"><div class="ats-title">ATS Integration — Netcracker HireSync</div><div class="ats-sub">All probation status changes are pushed to ATS in real time.</div></div><div class="ats-status"><div class="pulse"></div>Connected</div></div>
  <div class="detail-card"><div class="detail-card-title">📋 Recent ATS Updates</div>
    <table><thead><tr><th>Employee</th><th>Status Pushed</th><th>ATS Record ID</th><th>Synced At</th><th>By</th></tr></thead>
    <tbody>
      <tr><td>Priyanka Das</td><td><span class="badge badge-completed">Probation Cleared</span></td><td style="font-family:monospace;font-size:11px">ATS-2025-00182</td><td>May 15, 2025</td><td>Auto-sync</td></tr>
      <tr><td>Karan Malhotra</td><td><span class="badge badge-completed">Probation Cleared</span></td><td style="font-family:monospace;font-size:11px">ATS-2025-00174</td><td>May 8, 2025</td><td>Auto-sync</td></tr>
    </tbody></table>
  </div>
  <div class="detail-card"><div class="detail-card-title">⚙️ ATS Configuration</div>
    <div class="dl-grid">
      <div class="dl-item"><dt>ATS System</dt><dd>Netcracker HireSync v4.2</dd></div>
      <div class="dl-item"><dt>Sync Mode</dt><dd>Real-time webhook + daily batch</dd></div>
      <div class="dl-item"><dt>Fields Synced</dt><dd>Status, Extension Days, Completion Date, Notes</dd></div>
      <div class="dl-item"><dt>Auth Method</dt><dd>OAuth 2.0 · Token valid</dd></div>
    </div>
    <button class="btn btn-primary" style="margin-top:16px" onclick="showToast('Manual sync triggered — records pushed to ATS','success')">🔄 Trigger Manual Sync</button>
  </div>
</section>

<!-- REPORTS -->
<section class="page" id="page-reports">
  <div class="stats-row">
    <div class="stat-card"><div class="stat-label">Pass Rate</div><div class="stat-value" style="color:#10B981" id="rpt-pass">—</div><div class="stat-sub">Completed on time</div></div>
    <div class="stat-card"><div class="stat-label">Avg Days to Complete</div><div class="stat-value" id="rpt-avg">—</div><div class="stat-sub">Out of 180 days</div></div>
    <div class="stat-card"><div class="stat-label">Referral Completion Rate</div><div class="stat-value" style="color:#8B5CF6">91%</div><div class="stat-sub">Higher than non-referral</div></div>
    <div class="stat-card"><div class="stat-label">Forms Overdue (YTD)</div><div class="stat-value" id="rpt-overdue" style="color:#EF4444">0</div></div>
  </div>
  <div class="detail-card">
    <div class="detail-card-title">📤 Export & Share Report</div>
    <div class="form-grid">
      <div class="form-group"><label>HR Recruiter Email</label><input type="email" id="rpt-hr-email" placeholder="hr@netcracker.com"></div>
      <div class="form-group"><label>HRBP Email</label><input type="email" id="rpt-hrbp-email" placeholder="hrbp@netcracker.com"></div>
      <div class="form-group"><label>Period</label><select><option>May 2025</option><option>Apr 2025</option><option>Q1 2025</option></select></div>
      <div class="form-group"><label>Format</label><select><option>PDF Summary</option><option>Excel Sheet</option><option>Email Digest</option></select></div>
    </div>
    <button class="btn btn-primary" style="margin-top:16px" onclick="sendReport()">📨 Send Report</button>
  </div>
</section>

<!-- USER MANAGEMENT (Admin only) -->
<section class="page" id="page-users">
  <div class="section-header">
    <div><div class="section-title">User Management & Access Control</div><div class="section-sub">Manage who can access the Probation Tracker. SSO with OTP is enforced for all users.</div></div>
    <button class="btn btn-primary btn-sm" onclick="openModal('invite-modal')">+ Invite User</button>
  </div>
  <div class="detail-card">
    <div class="detail-card-title">🔐 Single Sign-On Settings</div>
    <div class="dl-grid">
      <div class="dl-item"><dt>Auth Method</dt><dd>Email OTP (6-digit)</dd></div>
      <div class="dl-item"><dt>OTP Expiry</dt><dd>10 minutes</dd></div>
      <div class="dl-item"><dt>Session Duration</dt><dd>8 hours</dd></div>
      <div class="dl-item"><dt>Email Domain Restriction</dt><dd>@netcracker.com</dd></div>
    </div>
    <hr class="section-divider">
    <div class="form-toggle" onclick="this.querySelector('.toggle-switch').classList.toggle('on')"><div><div style="font-size:13px;font-weight:600">Restrict to @netcracker.com emails only</div></div><div class="toggle-switch on"></div></div>
    <div class="form-toggle" onclick="this.querySelector('.toggle-switch').classList.toggle('on')"><div><div style="font-size:13px;font-weight:600">Log all login attempts</div></div><div class="toggle-switch on"></div></div>
  </div>
  <div class="table-wrap">
    <table><thead><tr><th>User</th><th>Email</th><th>Role</th><th>Last Login</th><th>Status</th><th>Actions</th></tr></thead>
    <tbody id="users-tbody"></tbody></table>
  </div>
</section>

</main>
</div><!-- end #app -->

<!-- ══════════════ MODALS ══════════════ -->

<!-- ADD / EDIT JOINER -->
<div class="modal-overlay" id="add-modal">
  <div class="modal modal-lg">
    <div class="modal-header">
      <div><div class="modal-title" id="add-modal-title">Add New Joiner</div><div class="modal-sub">Register employee for probation tracking (180 days)</div></div>
      <button class="close-btn" onclick="closeModal('add-modal')">✕</button>
    </div>
    <div class="modal-body">
      <input type="hidden" id="edit-id">
      <div class="form-grid">
        <div class="form-group"><label>Full Name *</label><input type="text" id="add-name" placeholder="e.g. Riya Nair"></div>
        <div class="form-group"><label>Employee ID *</label><input type="text" id="add-empid" placeholder="EMP-XXXX"></div>
        <div class="form-group"><label>Department *</label>
          <select id="add-dept"><option value="">Select</option><option>Engineering</option><option>Product</option><option>Cloud</option><option>QA</option><option>HR</option><option>Finance</option><option>Sales</option></select>
        </div>
        <div class="form-group"><label>Designation</label><input type="text" id="add-desig" placeholder="e.g. Senior Developer"></div>
        <div class="form-group"><label>Work Location *</label>
          <select id="add-location"><option value="">Select</option><option>Hyderabad</option><option>Bengaluru</option><option>Pune</option><option>Mumbai</option><option>Chennai</option><option>Delhi NCR</option><option>Remote</option></select>
        </div>
        <div class="form-group"><label>Date of Joining *</label><input type="date" id="add-doj"></div>
        <div class="form-group"><label>Official Email *</label><input type="email" id="add-email" placeholder="employee@netcracker.com"></div>
        <div class="form-group"><label>Hiring Manager *</label>
          <select id="add-manager"><option value="">Select</option><option>Arjun Mehta</option><option>Deepak Rao</option><option>Neha Joshi</option><option>Priya Nair</option><option>Sunil Verma</option></select>
        </div>
        <div class="form-group"><label>Manager Email *</label><input type="email" id="add-manager-email" placeholder="manager@netcracker.com"></div>
        <div class="form-group"><label>HR Recruiter</label>
          <select id="add-recruiter"><option>Priya Sharma</option><option>Ankita Das</option><option>Rohan Singh</option></select>
        </div>
        <div class="form-group"><label>HRBP</label>
          <select id="add-hrbp"><option>Ritu Nair</option><option>Sonal Mehta</option></select>
        </div>
        <div class="form-group"><label>Is Employee Referral?</label>
          <select id="add-referral" onchange="toggleReferralField(this.value)"><option value="no">No</option><option value="yes">Yes</option></select>
        </div>
        <div class="form-group span-2" id="referrer-field" style="display:none">
          <label>Referred By (Name & Employee ID)</label>
          <input type="text" id="add-referrer" placeholder="e.g. Vikram Singh (EMP-0021)">
          <div class="form-hint">A congratulatory notification is sent to this employee on probation completion.</div>
        </div>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-outline" onclick="closeModal('add-modal')">Cancel</button>
      <button class="btn btn-primary" id="add-modal-submit" onclick="submitJoiner()">Add & Start Tracking</button>
    </div>
  </div>
</div>

<!-- PROBATION FORM -->
<div class="modal-overlay" id="form-modal">
  <div class="modal modal-lg">
    <div class="modal-header">
      <div><div class="modal-title" id="form-modal-title">Probation Assessment Form</div><div class="modal-sub" id="form-modal-sub"></div></div>
      <button class="close-btn" onclick="closeModal('form-modal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="form-group" style="margin-bottom:18px">
        <label>Probation Outcome *</label>
        <div class="radio-group">
          <label class="radio-btn selected-green" id="rb-completed" onclick="selectStatus('completed')">✅ Completed — Cleared</label>
          <label class="radio-btn" id="rb-extended" onclick="selectStatus('extended')">🔄 Extended</label>
        </div>
      </div>
      <div id="extension-opts" style="display:none;margin-bottom:18px">
        <label style="font-size:12px;font-weight:600;margin-bottom:8px;display:block">Extension Duration *</label>
        <div class="radio-group">
          <label class="radio-btn" id="ext-30" onclick="selectExt('30')">30 Days</label>
          <label class="radio-btn" id="ext-60" onclick="selectExt('60')">60 Days</label>
          <label class="radio-btn" id="ext-90" onclick="selectExt('90')">90 Days</label>
        </div>
      </div>
      <div class="form-grid">
        <div class="form-group"><label>Performance Rating</label>
          <select id="form-rating"><option>Exceeds Expectations</option><option>Meets Expectations</option><option>Below Expectations</option><option>Needs Improvement</option></select>
        </div>
        <div class="form-group"><label>Assessment Date</label><input type="date" id="form-date"></div>
        <div class="form-group span-2"><label>Hiring Manager Comments</label><textarea id="form-comments" placeholder="Summarize performance, strengths, and concerns…"></textarea></div>
      </div>
      <hr class="section-divider">
      <label style="font-size:12px;font-weight:600">📨 Notifications triggered on submission</label>
      <div class="notif-preview" id="notif-preview" style="margin-top:8px"></div>
      <div id="referral-notif-preview" style="display:none;margin-top:10px">
        <div class="notif-preview" style="border-left:3px solid #8B5CF6">
          <strong>→ To Referrer:</strong><br>"Thanks for referring <strong id="referral-name-preview"></strong>, they have successfully completed the probation period with Netcracker Technology."
        </div>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-outline" onclick="closeModal('form-modal')">Cancel</button>
      <button class="btn btn-primary" onclick="submitForm()">Submit & Send Notifications</button>
    </div>
  </div>
</div>

<!-- INVITE USER -->
<div class="modal-overlay" id="invite-modal">
  <div class="modal">
    <div class="modal-header">
      <div><div class="modal-title">Invite New User</div><div class="modal-sub">They will receive an OTP on first login</div></div>
      <button class="close-btn" onclick="closeModal('invite-modal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="form-grid">
        <div class="form-group"><label>Full Name *</label><input type="text" id="inv-name" placeholder="User's full name"></div>
        <div class="form-group"><label>Email *</label><input type="email" id="inv-email" placeholder="user@netcracker.com"></div>
        <div class="form-group span-2"><label>Role *</label>
          <select id="inv-role"><option value="hr">HR Recruiter</option><option value="hrbp">HRBP</option><option value="manager">Hiring Manager</option><option value="admin">Admin Access</option></select>
        </div>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-outline" onclick="closeModal('invite-modal')">Cancel</button>
      <button class="btn btn-primary" onclick="inviteUser()">Send Invite</button>
    </div>
  </div>
</div>

<!-- TOAST -->
<div class="toast-wrap" id="toast-wrap"></div>

<script>
// ─────────────────────────────────────────
// EMAIL CONFIG
// ─────────────────────────────────────────
const EMAIL_CFG_KEY = 'nc_email_cfg';
let emailCfg = { pubkey:'', service:'', tplReminder:'', tplComplete:'', hrEmail:'', hrbpEmail:'' };

function loadEmailCfg() {
  try { const s = localStorage.getItem(EMAIL_CFG_KEY); if(s) emailCfg = JSON.parse(s); } catch(e){}
  document.getElementById('cfg-pubkey').value = emailCfg.pubkey||'';
  document.getElementById('cfg-service').value = emailCfg.service||'';
  document.getElementById('cfg-tpl-reminder').value = emailCfg.tplReminder||'';
  document.getElementById('cfg-tpl-complete').value = emailCfg.tplComplete||'';
  document.getElementById('cfg-hr-email').value = emailCfg.hrEmail||'';
  document.getElementById('cfg-hrbp-email').value = emailCfg.hrbpEmail||'';
}
function saveEmailConfig() {
  emailCfg = {
    pubkey: document.getElementById('cfg-pubkey').value.trim(),
    service: document.getElementById('cfg-service').value.trim(),
    tplReminder: document.getElementById('cfg-tpl-reminder').value.trim(),
    tplComplete: document.getElementById('cfg-tpl-complete').value.trim(),
    hrEmail: document.getElementById('cfg-hr-email').value.trim(),
    hrbpEmail: document.getElementById('cfg-hrbp-email').value.trim()
  };
  localStorage.setItem(EMAIL_CFG_KEY, JSON.stringify(emailCfg));
  if(emailCfg.pubkey) emailjs.init(emailCfg.pubkey);
  showToast('✅ Email config saved','success');
}
async function sendEmail(templateId, params) {
  if(!emailCfg.pubkey || !emailCfg.service || !templateId) {
    showToast('⚠️ EmailJS not configured. Go to Notifications → Email Config','warn');
    return false;
  }
  try {
    await emailjs.send(emailCfg.service, templateId, params);
    return true;
  } catch(e) {
    showToast('❌ Email failed: ' + (e.text||e.message||'Unknown error'),'error');
    return false;
  }
}
async function testEmail() {
  const ok = await sendEmail(emailCfg.tplReminder || emailCfg.tplComplete, {
    to_email: emailCfg.hrEmail || 'test@netcracker.com',
    subject: 'Probation Tracker — Test Email',
    message: 'This is a test email from Netcracker Probation Tracker.'
  });
  if(ok) showToast('✅ Test email sent successfully','success');
}
async function sendReport() {
  const hrEmail = document.getElementById('rpt-hr-email').value.trim();
  const hrbpEmail = document.getElementById('rpt-hrbp-email').value.trim();
  if(!hrEmail && !hrbpEmail) { showToast('Please enter at least one recipient email','warn'); return; }
  const ok = await sendEmail(emailCfg.tplComplete, {
    to_email: hrEmail || hrbpEmail,
    subject: 'Probation Status Report — Netcracker Technology',
    message: `Probation Report:\nTotal: ${joiners.length}\nCompleted: ${joiners.filter(j=>j.status==='completed').length}\nExtended: ${joiners.filter(j=>j.status==='extended').length}\nOverdue: ${joiners.filter(j=>j.status==='overdue').length}`
  });
  if(ok) showToast('📨 Report sent to HR Recruiter & HRBP','success');
  else showToast('📋 Report prepared (configure EmailJS to send)','info');
}

// ─────────────────────────────────────────
// SSO / LOGIN
// ─────────────────────────────────────────
let selectedRole = '';
let generatedOTP = '';
let currentUser = null;
const SESSION_KEY = 'nc_session';

function selectRole(role, el) {
  selectedRole = role;
  document.querySelectorAll('.role-card').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
}
async function sendOTP() {
  const email = document.getElementById('login-email').value.trim();
  if(!selectedRole) { showToastLogin('Please select your role'); return; }
  if(!email || !email.includes('@')) { showToastLogin('Please enter a valid email'); return; }
  generatedOTP = Math.floor(100000 + Math.random() * 900000).toString();
  document.getElementById('otp-sent-to').textContent = 'OTP sent to: ' + email;
  document.getElementById('step-1').classList.remove('active');
  document.getElementById('step-2').classList.add('active');
  document.querySelectorAll('.otp-box').forEach(b => b.value = '');
  document.querySelectorAll('.otp-box')[0].focus();
  // Try real email via EmailJS; fallback to demo toast
  const sent = await sendEmail(emailCfg.tplReminder, { to_email: email, subject:'Your OTP — Netcracker Probation Tracker', message:`Your OTP is: ${generatedOTP}\nValid for 10 minutes.` });
  if(!sent) showToastLogin('Demo OTP: ' + generatedOTP + ' (configure EmailJS to send real emails)');
}
function otpInput(el, idx) {
  el.value = el.value.replace(/\D/g,'').slice(-1);
  if(el.value && idx < 5) document.querySelectorAll('.otp-box')[idx+1].focus();
}
function verifyOTP() {
  const entered = Array.from(document.querySelectorAll('.otp-box')).map(b=>b.value).join('');
  if(entered.length !== 6) { showToastLogin('Please enter all 6 digits'); return; }
  if(entered !== generatedOTP) { showToastLogin('Incorrect OTP. Please try again.'); return; }
  const email = document.getElementById('login-email').value.trim();
  currentUser = { email, role: selectedRole, name: roleDisplayName(selectedRole) };
  localStorage.setItem(SESSION_KEY, JSON.stringify(currentUser));
  startApp();
}
function backToStep1() {
  document.getElementById('step-2').classList.remove('active');
  document.getElementById('step-1').classList.add('active');
}
function roleDisplayName(r) {
  return { admin:'Admin Access', hr:'HR Recruiter', hrbp:'HRBP', manager:'Hiring Manager' }[r] || r;
}
function showToastLogin(msg) {
  const t = document.createElement('div');
  t.style.cssText = 'position:fixed;bottom:24px;left:50%;transform:translateX(-50%);background:#0A1628;color:#fff;padding:12px 20px;border-radius:10px;font-size:13px;z-index:99999;font-family:Sora,sans-serif;box-shadow:0 4px 20px rgba(0,0,0,.3)';
  t.textContent = msg; document.body.appendChild(t);
  setTimeout(()=>t.remove(), 5000);
}
function startApp() {
  document.getElementById('login-screen').classList.add('hidden');
  document.getElementById('app').classList.add('visible');
  // Set sidebar user info
  document.getElementById('sidebar-name').textContent = currentUser.name;
  document.getElementById('sidebar-role').textContent = currentUser.email;
  document.getElementById('sidebar-avatar').textContent = currentUser.name.slice(0,2).toUpperCase();
  // Role-based access
  if(currentUser.role === 'admin') {
    document.getElementById('nav-users').style.display = 'flex';
  }
  if(currentUser.role === 'manager') {
    document.getElementById('btn-add-joiner').style.display = 'none';
  }
  init();
}
function logout() {
  localStorage.removeItem(SESSION_KEY);
  currentUser = null;
  document.getElementById('app').classList.remove('visible');
  document.getElementById('login-screen').classList.remove('hidden');
  document.getElementById('step-2').classList.remove('active');
  document.getElementById('step-1').classList.add('active');
  document.getElementById('login-email').value = '';
  selectedRole = ''; generatedOTP = '';
  document.querySelectorAll('.role-card').forEach(c=>c.classList.remove('selected'));
}
// Check existing session
(function checkSession(){
  try {
    const s = JSON.parse(localStorage.getItem(SESSION_KEY));
    if(s && s.email && s.role) { currentUser = s; selectedRole = s.role; startApp(); }
  } catch(e){}
})();

// ─────────────────────────────────────────
// DATA
// ─────────────────────────────────────────
const STORAGE_KEY = 'nc_probation_v2';
const today = new Date();
today.setHours(0,0,0,0);

const seedData = [
  { id:1, name:'Rahul Kapoor',   empid:'EMP-1001', initials:'RK', color:'av-red',    dept:'Engineering', desig:'Java Developer',     location:'Hyderabad',  doj:'2024-11-12', email:'rahul.k@netcracker.com',   managerEmail:'arjun.m@netcracker.com', manager:'Arjun Mehta',  recruiter:'Priya Sharma', hrbp:'Ritu Nair',   referral:false, referrer:'', reminders:6, status:'overdue'   },
  { id:2, name:'Sneha Tiwari',   empid:'EMP-1002', initials:'ST', color:'av-orange', dept:'Product',      desig:'Business Analyst',   location:'Bengaluru',  doj:'2024-11-18', email:'sneha.t@netcracker.com',   managerEmail:'deepak.r@netcracker.com',manager:'Deepak Rao',   recruiter:'Priya Sharma', hrbp:'Ritu Nair',   referral:false, referrer:'', reminders:4, status:'active'    },
  { id:3, name:'Anika Patel',    empid:'EMP-1003', initials:'AP', color:'av-purple', dept:'Cloud',        desig:'DevOps Engineer',    location:'Pune',       doj:'2024-12-07', email:'anika.p@netcracker.com',   managerEmail:'neha.j@netcracker.com',  manager:'Neha Joshi',   recruiter:'Ankita Das',   hrbp:'Sonal Mehta',referral:true,  referrer:'Vikram Singh', reminders:2, status:'active'    },
  { id:4, name:'Mohit Sharma',   empid:'EMP-1004', initials:'MS', color:'av-teal',   dept:'QA',           desig:'QA Automation Engr', location:'Hyderabad',  doj:'2024-12-14', email:'mohit.s@netcracker.com',   managerEmail:'arjun.m@netcracker.com', manager:'Arjun Mehta',  recruiter:'Priya Sharma', hrbp:'Ritu Nair',   referral:false, referrer:'', reminders:1, status:'active'    },
  { id:5, name:'Priyanka Das',   empid:'EMP-1005', initials:'PD', color:'av-green',  dept:'Engineering',  desig:'Full Stack Dev',     location:'Bengaluru',  doj:'2024-11-15', email:'priyanka.d@netcracker.com',managerEmail:'sunil.v@netcracker.com', manager:'Sunil Verma',  recruiter:'Rohan Singh',  hrbp:'Ritu Nair',   referral:false, referrer:'', reminders:0, status:'completed' },
  { id:6, name:'Karan Malhotra', empid:'EMP-1006', initials:'KM', color:'av-blue',   dept:'Cloud',        desig:'Cloud Architect',    location:'Mumbai',     doj:'2024-11-08', email:'karan.m@netcracker.com',   managerEmail:'deepak.r@netcracker.com',manager:'Deepak Rao',   recruiter:'Priya Sharma', hrbp:'Sonal Mehta',referral:true,  referrer:'Arjun Verma',  reminders:0, status:'completed' },
  { id:7, name:'Rohit Gupta',    empid:'EMP-1007', initials:'RG', color:'av-amber',  dept:'Finance',      desig:'Financial Analyst',  location:'Delhi NCR',  doj:'2024-12-01', email:'rohit.g@netcracker.com',   managerEmail:'priya.n@netcracker.com', manager:'Priya Nair',   recruiter:'Ankita Das',   hrbp:'Ritu Nair',   referral:false, referrer:'', reminders:3, status:'extended'  },
  { id:8, name:'Divya Menon',    empid:'EMP-1008', initials:'DM', color:'av-rose',   dept:'HR',           desig:'HR Generalist',      location:'Chennai',    doj:'2024-12-20', email:'divya.m@netcracker.com',   managerEmail:'sunil.v@netcracker.com', manager:'Sunil Verma',  recruiter:'Priya Sharma', hrbp:'Sonal Mehta',referral:true,  referrer:'Neha Joshi',   reminders:1, status:'active'    },
  { id:9, name:'Aman Tiwari',    empid:'EMP-1009', initials:'AT', color:'av-navy',   dept:'Engineering',  desig:'Backend Developer',  location:'Pune',       doj:'2025-01-06', email:'aman.t@netcracker.com',    managerEmail:'arjun.m@netcracker.com', manager:'Arjun Mehta',  recruiter:'Rohan Singh',  hrbp:'Ritu Nair',   referral:false, referrer:'', reminders:0, status:'active'    },
  { id:10,name:'Sana Sheikh',    empid:'EMP-1010', initials:'SS', color:'av-teal',   dept:'Product',      desig:'Product Manager',    location:'Bengaluru',  doj:'2025-01-13', email:'sana.s@netcracker.com',    managerEmail:'neha.j@netcracker.com',  manager:'Neha Joshi',   recruiter:'Ankita Das',   hrbp:'Sonal Mehta',referral:false, referrer:'', reminders:0, status:'active'    },
  { id:11,name:'Vikas Nair',     empid:'EMP-1011', initials:'VN', color:'av-purple', dept:'QA',           desig:'Manual Tester',      location:'Hyderabad',  doj:'2024-11-25', email:'vikas.n@netcracker.com',   managerEmail:'deepak.r@netcracker.com',manager:'Deepak Rao',   recruiter:'Priya Sharma', hrbp:'Ritu Nair',   referral:false, referrer:'', reminders:0, status:'extended'  },
  { id:12,name:'Pooja Rao',      empid:'EMP-1012', initials:'PR', color:'av-green',  dept:'Engineering',  desig:'DevOps Engineer',    location:'Remote',     doj:'2024-10-20', email:'pooja.r@netcracker.com',   managerEmail:'sunil.v@netcracker.com', manager:'Sunil Verma',  recruiter:'Rohan Singh',  hrbp:'Sonal Mehta',referral:true,  referrer:'Karan Bhat',   reminders:0, status:'completed' },
];

let joiners = [];

function loadJoiners() {
  try {
    const s = localStorage.getItem(STORAGE_KEY);
    joiners = s ? JSON.parse(s) : JSON.parse(JSON.stringify(seedData));
  } catch(e) { joiners = JSON.parse(JSON.stringify(seedData)); }
}
function saveJoiners() {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(joiners)); } catch(e){}
}

// ─────────────────────────────────────────
// HELPERS
// ─────────────────────────────────────────
function deadline(doj) { const d=new Date(doj); d.setDate(d.getDate()+180); return d; }
function daysLeft(doj) { return Math.floor((deadline(doj)-today)/86400000); }
function progressPct(doj) { const d=Math.floor((today-new Date(doj))/86400000); return Math.min(100,Math.max(0,Math.round(d/180*100))); }
function progressColor(status,pct) {
  if(status==='completed') return '#10B981';
  if(status==='extended')  return '#F59E0B';
  if(status==='overdue')   return '#EF4444';
  if(pct>=90) return '#EF4444'; if(pct>=80) return '#F59E0B'; return '#3B9EFF';
}
function fmtDate(d) { return new Date(d).toLocaleDateString('en-IN',{day:'numeric',month:'short',year:'numeric'}); }
function daysLeft(doj) { return Math.floor((deadline(doj)-today)/86400000); }
function deadline(doj) { const d=new Date(doj); d.setDate(d.getDate()+180); return d; }
function progressPct(doj) { const d=Math.floor((today-new Date(doj))/86400000); return Math.min(100,Math.max(0,Math.round(d/180*100))); }
function daysLeftHtml(j) {
  if(j.status==='completed') return '<span class="badge badge-completed">Cleared</span>';
  if(j.status==='extended')  return '<span class="badge badge-extended">Extended</span>';
  const dl=daysLeft(j.doj);
  if(dl<0) return '<span class="days-left urgent">OVERDUE</span>';
  if(dl<=7) return `<span class="days-left urgent">${dl}d</span>`;
  if(dl<=30) return `<span class="days-left warn">${dl}d</span>`;
  return `<span class="days-left ok">${dl}d</span>`;
}
function statusBadge(s) {
  const m={active:'badge-active',completed:'badge-completed',extended:'badge-extended',overdue:'badge-overdue'};
  const l={active:'Active',completed:'Completed',extended:'Extended',overdue:'Overdue'};
  return `<span class="badge ${m[s]||'badge-active'}">${l[s]||s}</span>`;
}
function effectiveStatus(j) {
  if(j.status==='completed'||j.status==='extended') return j.status;
  if(daysLeft(j.doj)<0) return 'overdue';
  return 'active';
}
const AVATAR_COLORS=['av-blue','av-teal','av-purple','av-amber','av-rose','av-green','av-navy','av-orange','av-red'];
</script>
</body>
</html>
