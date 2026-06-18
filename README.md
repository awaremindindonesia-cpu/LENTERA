<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
<meta name="theme-color" content="#534AB7"/>
<title>LENTERA — Literasi, Empati, dan Nalar Era Digital</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,600;0,9..144,700;1,9..144,400;1,9..144,600&display=swap" rel="stylesheet">
<style>
/* ============================================================
   LENTERA — Fully Responsive Layout
   Purple #534AB7 | Teal #0F6E56 | Coral #993C1D
   ============================================================ */

:root {
  --p:#534AB7; --pl:#7B74D4; --pd:#2D2870; --pg:rgba(83,74,183,.2);
  --t:#0F6E56; --tl:#1A9E7A; --td:#083D30; --tg:rgba(15,110,86,.2);
  --c:#993C1D; --cl:#C85A30; --cd:#5C2210; --cg:rgba(153,60,29,.2);
  --bg0:#06050F; --bg1:#0C0A17; --bg2:#121020; --bg3:#19162C; --bg4:#211E38; --bg5:#2A2748;
  --tx1:#EAE8FF; --tx2:#9B97CC; --tx3:#5A567E; --tx4:#38355A;
  --b1:rgba(83,74,183,.1); --b2:rgba(83,74,183,.24); --b3:rgba(83,74,183,.48);
  --ff-d:'Fraunces',Georgia,serif;
  --ff-b:'Space Grotesk',system-ui,sans-serif;
  --ease:cubic-bezier(.25,.46,.45,.94);
  --spring:cubic-bezier(.34,1.56,.64,1);
  --sidebar-w: 240px;
  --topbar-h: 64px;
}

*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:var(--ff-b);background:var(--bg1);color:var(--tx1);line-height:1.6;min-height:100vh;overflow-x:hidden;-webkit-font-smoothing:antialiased}
a{color:inherit;text-decoration:none}
button{cursor:pointer;border:none;background:none;font:inherit;color:inherit}
::-webkit-scrollbar{width:5px}
::-webkit-scrollbar-track{background:var(--bg1)}
::-webkit-scrollbar-thumb{background:var(--pd);border-radius:99px}
::-webkit-scrollbar-thumb:hover{background:var(--p)}

/* ════════════════════════════════
   APP SHELL
════════════════════════════════ */
.app {
  display: block;
  min-height: 100vh;
}

/* ════════════════════════════════
   SIDEBAR
════════════════════════════════ */
.sidebar {
  position: fixed; top: 0; left: 0;
  width: var(--sidebar-w); height: 100vh;
  background: var(--bg2);
  border-right: 1px solid var(--b1);
  display: flex; flex-direction: column;
  padding: 24px 16px;
  z-index: 100;
  overflow-y: auto;
}

.sidebar-brand {
  display: flex; align-items: center; gap: 12px;
  padding: 4px 8px 24px;
  border-bottom: 1px solid var(--b1);
  margin-bottom: 12px;
}
.brand-mark {
  width: 36px; height: 36px; border-radius: 10px; flex-shrink: 0;
  background: linear-gradient(135deg, var(--p), var(--t));
  display: flex; align-items: center; justify-content: center;
  font-family: var(--ff-d); font-weight: 700; font-size: 15px; color: #fff;
  box-shadow: 0 0 20px var(--pg);
}
.brand-text { display: flex; flex-direction: column; }
.brand-name { font-weight: 700; font-size: 15px; letter-spacing: -.3px; line-height: 1.2; }
.brand-sub  { font-size: 10px; color: var(--tx3); letter-spacing: .3px; margin-top: 1px; }

.nav-section { margin-bottom: 6px; }
.nav-section-lbl { font-size: 9px; font-weight: 700; letter-spacing: 1.8px; text-transform: uppercase; color: var(--tx4); padding: 8px 12px 6px; }

.nav-item {
  display: flex; align-items: center; gap: 11px;
  padding: 10px 12px; border-radius: 10px;
  font-size: 13.5px; font-weight: 500; color: var(--tx2);
  transition: all .18s var(--ease); cursor: pointer;
  margin-bottom: 2px; position: relative;
}
.nav-item:hover { color: var(--tx1); background: var(--bg3); }
.nav-item.on { color: var(--pl); background: var(--pg); font-weight: 600; }
.nav-item.on::before {
  content: ''; position: absolute; left: 0; top: 50%; transform: translateY(-50%);
  width: 3px; height: 20px; background: var(--pl); border-radius: 0 99px 99px 0;
}
.nav-item svg { width: 17px; height: 17px; flex-shrink: 0; }
.nav-badge {
  margin-left: auto; font-size: 9px; font-weight: 700; padding: 2px 7px;
  border-radius: 99px; background: var(--tg); color: var(--tl);
  border: 1px solid rgba(15,110,86,.3);
}

.sidebar-footer {
  margin-top: auto; padding-top: 16px; border-top: 1px solid var(--b1);
}
.user-chip {
  display: flex; align-items: center; gap: 10px;
  padding: 10px 12px; border-radius: 10px; background: var(--bg3);
  border: 1px solid var(--b1); cursor: pointer; transition: all .18s;
}
.user-chip:hover { border-color: var(--b2); }
.user-avatar {
  width: 30px; height: 30px; border-radius: 8px; flex-shrink: 0;
  background: linear-gradient(135deg, var(--p), var(--c));
  display: flex; align-items: center; justify-content: center;
  font-size: 12px; font-weight: 700; color: #fff;
}
.user-info { display: flex; flex-direction: column; min-width: 0; }
.user-name  { font-size: 12.5px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.user-role  { font-size: 10px; color: var(--tx3); }

/* Sidebar overlay for mobile */
.sidebar-overlay {
  display: none; position: fixed; top: 0; left: 0; width: 100vw; height: 100vh;
  background: rgba(0,0,0,0.6); z-index: 99; backdrop-filter: blur(4px);
  opacity: 0; transition: opacity 0.3s;
}
.sidebar-overlay.show { display: block; opacity: 1; }

/* ════════════════════════════════
   TOPBAR
════════════════════════════════ */
.topbar {
  position: sticky; top: 0; z-index: 90;
  background: rgba(12,10,23,.85);
  backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--b1);
  padding: 0 40px;
  height: var(--topbar-h);
  display: flex; align-items: center; justify-content: space-between;
  gap: 20px;
}
.topbar-left { display: flex; align-items: center; gap: 12px; }
.menu-btn { display: none; color: var(--tx1); padding: 8px; border-radius: 8px; background: var(--bg3); border: 1px solid var(--b1); transition: all 0.2s; }
.menu-btn:hover { background: var(--bg4); border-color: var(--b2); }
.breadcrumb  { display: flex; align-items: center; gap: 6px; font-size: 13px; color: var(--tx3); }
.breadcrumb span:last-child { color: var(--tx1); font-weight: 600; }
.breadcrumb-sep { opacity: .4; }
.topbar-right { display: flex; align-items: center; gap: 12px; }
.topbar-api {
  display: flex; align-items: center; gap: 7px; padding: 6px 14px;
  border-radius: 8px; background: var(--bg3); border: 1px solid var(--b1);
  font-size: 12px; cursor: pointer; transition: all .18s; color: var(--tx2);
}
.topbar-api:hover { border-color: var(--b2); color: var(--tx1); }
.api-dot { width: 7px; height: 7px; border-radius: 50%; flex-shrink: 0; }
.api-dot.live { background: var(--tl); animation: blink 2s ease-in-out infinite; }
.api-dot.demo { background: var(--tx3); }
@keyframes blink { 0%,100%{opacity:1}50%{opacity:.3} }

/* ════════════════════════════════
   MAIN CONTENT
════════════════════════════════ */
.main {
  margin-left: var(--sidebar-w);
  min-height: 100vh;
  display: flex; flex-direction: column;
}
.content { padding: 36px 40px; flex: 1; max-width: 1400px; margin: 0 auto; width: 100%; }

/* ════════════════════════════════
   PAGES
════════════════════════════════ */
.page { display: none; animation: fadeUp .3s var(--ease) both; }
.page.on { display: block; }
@keyframes fadeUp { from{opacity:0;transform:translateY(10px)} to{opacity:1;transform:translateY(0)} }

/* ── Page header ── */
.ph { margin-bottom: 32px; }
.eyebrow { font-size: 10px; font-weight: 700; letter-spacing: 2.5px; text-transform: uppercase; color: var(--pl); margin-bottom: 6px; }
.h1 { font-family: var(--ff-d); font-size: clamp(26px, 4vw, 40px); font-weight: 700; line-height: 1.15; letter-spacing: -1px; }
.h1 em { font-style: italic; color: var(--pl); }
.sub { color: var(--tx2); margin-top: 10px; font-size: 14px; max-width: 800px; line-height: 1.65; }

/* ════════════════════════════════
   DASHBOARD
════════════════════════════════ */
.dash-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}
.dash-radar   { grid-column: 1; grid-row: 1 / 3; }
.dash-detail  { grid-column: 2 / 4; grid-row: 1; }
.dash-stats   { grid-column: 1 / 4; grid-row: 3; }
.dash-modules { grid-column: 2 / 4; grid-row: 2; }

/* ════════════════════════════════
   CARDS
════════════════════════════════ */
.card {
  background: var(--bg2); border: 1px solid var(--b1);
  border-radius: 18px; padding: 24px;
  transition: border-color .2s;
}
.card:hover { border-color: var(--b2); }
.card.vp { border-color: rgba(83,74,183,.26); }
.card.vt { border-color: rgba(15,110,86,.26); }
.card.vc { border-color: rgba(153,60,29,.26); }
.card-lbl { font-size: 9.5px; font-weight: 700; letter-spacing: 1.8px; text-transform: uppercase; margin-bottom: 8px; }
.card-ttl { font-family: var(--ff-d); font-size: 18px; font-weight: 700; line-height: 1.25; }

/* stat numbers */
.snum { font-family: var(--ff-d); font-size: clamp(32px,4vw,52px); font-weight: 700; line-height: 1; letter-spacing: -2px; }
.slbl { font-size: 11px; color: var(--tx3); margin-top: 6px; letter-spacing: .4px; }

/* ════════════════════════════════
   PROGRESS
════════════════════════════════ */
.ptrack { height: 6px; background: var(--bg4); border-radius: 99px; overflow: hidden; }
.pfill  { height: 100%; border-radius: 99px; background: linear-gradient(90deg,var(--p),var(--pl)); transition: width .75s var(--ease); }
.pfill-t { background: linear-gradient(90deg,var(--t),var(--tl)); }
.pfill-c { background: linear-gradient(90deg,var(--c),var(--cl)); }

/* ════════════════════════════════
   BUTTONS
════════════════════════════════ */
.btn { display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:10px 20px;border-radius:10px;font-size:13.5px;font-weight:600;transition:all .18s var(--ease);white-space:nowrap; }
.btn-p { background:var(--p);color:#fff;box-shadow:0 0 20px var(--pg); }
.btn-p:hover { background:var(--pl);box-shadow:0 0 32px rgba(83,74,183,.45);transform:translateY(-1px); }
.btn-t { background:var(--t);color:#fff; }
.btn-t:hover { background:var(--tl);transform:translateY(-1px); }
.btn-g { background:transparent;color:var(--tx2);border:1px solid var(--b2); }
.btn-g:hover { color:var(--tx1);border-color:var(--b3);background:var(--bg3); }
.btn-sm { padding:8px 16px;font-size:12.5px; }

/* ════════════════════════════════
   BADGES / CHIPS
════════════════════════════════ */
.bdg { display:inline-flex;align-items:center;padding:4px 12px;border-radius:99px;font-size:10.5px;font-weight:700;letter-spacing:.3px; }
.bdg-p { background:var(--pg);color:var(--pl);border:1px solid rgba(83,74,183,.3); }
.bdg-t { background:var(--tg);color:var(--tl);border:1px solid rgba(15,110,86,.3); }
.bdg-c { background:var(--cg);color:var(--cl);border:1px solid rgba(153,60,29,.3); }
.lvl { display:inline-flex;align-items:center;padding:4px 12px;border-radius:99px;font-size:11px;font-weight:700; }
.lvl-b { background:rgba(153,60,29,.16);color:var(--cl);border:1px solid rgba(153,60,29,.32); }
.lvl-m { background:rgba(83,74,183,.16);color:var(--pl);border:1px solid rgba(83,74,183,.32); }
.lvl-u { background:rgba(15,110,86,.16);color:var(--tl);border:1px solid rgba(15,110,86,.32); }

/* ════════════════════════════════
   FORM
════════════════════════════════ */
.fg { display:flex;flex-direction:column;gap:8px; }
.flbl { font-size:13px;font-weight:600;color:var(--tx2);letter-spacing:.2px; }
.finput,.ftarea {
  background:var(--bg3);border:1px solid var(--b2);border-radius:12px;
  padding:12px 16px;color:var(--tx1);font-family:var(--ff-b);font-size:14px;
  transition:all .2s var(--ease);outline:none;resize:vertical;width:100%;
}
.finput:focus,.ftarea:focus { border-color:var(--p);box-shadow:0 0 0 4px var(--pg); }
.ftarea { min-height:120px; }

/* ════════════════════════════════
   LITERASI
════════════════════════════════ */
.lit-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  margin-bottom: 24px;
}
.lit-main { display: grid; grid-template-columns: 1fr 420px; gap: 24px; align-items: start; }

.atag { display:inline-flex;align-items:center;gap:6px;padding:6px 12px;border-radius:8px;font-size:10.5px;font-weight:700;letter-spacing:.8px;text-transform:uppercase;margin-bottom:14px; }
.atag-h { background:var(--cg);color:var(--cl); }
.atag-f { background:var(--tg);color:var(--tl); }
.src { display:inline-flex;align-items:center;gap:6px;background:var(--bg3);border:1px solid var(--b1);border-radius:6px;padding:4px 10px;font-size:11px;font-weight:600;color:var(--tx3);margin-bottom:12px; }
.abody { font-size:14px;line-height:1.8;color:var(--tx2); }
.abody p { margin-bottom:12px; }
.aqt { border-left:4px solid var(--p);padding-left:16px;color:var(--tx1);font-style:italic;margin:16px 0; }
.chk-item { display:flex;align-items:center;gap:12px;padding:12px 16px;border-radius:10px;border:1px solid var(--b1);cursor:pointer;font-size:13.5px;color:var(--tx2);transition:all .18s; }
.chk-item:hover { border-color:var(--b2);background:var(--bg3);color:var(--tx1); }
.chk-item input[type=checkbox] { width:18px;height:18px;accent-color:var(--p);cursor:pointer;flex-shrink:0; }

/* ════════════════════════════════
   EMPATHY
════════════════════════════════ */
.emp-wrap { max-width: 900px; margin: 0 auto; }
.dil-card {
  background:linear-gradient(135deg,var(--bg3) 0%,rgba(83,74,183,.07) 100%);
  border:1px solid var(--b2);border-radius:24px;padding:40px 30px;
  text-align:center;position:relative;overflow:hidden;margin-bottom:28px;
}
.dil-card::before { content:'';position:absolute;inset:0;background:radial-gradient(ellipse at 50% 0%,rgba(83,74,183,.1),transparent 55%);pointer-events:none; }
.dil-q { font-family:var(--ff-d);font-size:clamp(20px,2.5vw,28px);font-style:italic;line-height:1.4;color:var(--tx1);position:relative; }
.pcard { border:2px solid transparent;border-radius:16px;padding:24px;cursor:pointer;transition:all .22s var(--ease);background:var(--bg2); }
.pcard:hover { border-color:var(--p);background:var(--bg3);transform:translateY(-3px); }
.pcard.sel-p { border-color:var(--pl);background:var(--pg);box-shadow:0 0 30px var(--pg); }
.pcard.sel-t { border-color:var(--tl);background:var(--tg); }
.plbl { font-size:10px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:8px; }
.grade { padding:18px 24px;border-radius:12px;font-size:14px;line-height:1.65;display:none;margin-top:16px; }
.grade.show { display:block;animation:fadeUp .4s var(--ease); }
.gr-e { background:var(--tg);border:1px solid rgba(15,110,86,.4); }
.gr-p { background:var(--pg);border:1px solid rgba(83,74,183,.4); }
.gr-d { background:var(--cg);border:1px solid rgba(153,60,29,.4); }

/* ════════════════════════════════
   NALAR STUDIO
════════════════════════════════ */
.studio-grid {
  display: grid;
  grid-template-columns: 1fr 340px;
  gap: 24px;
  height: calc(100vh - 200px);
  min-height: 600px;
}
.chat-wrap {
  display:flex;flex-direction:column;
  height: 100%;
  background:var(--bg2);border:1px solid var(--b1);border-radius:20px;overflow:hidden;
}
.chat-head { padding:18px 24px;border-bottom:1px solid var(--b1);background:var(--bg3);display:flex;align-items:center;justify-content:space-between;flex-shrink:0; }
.chat-msgs { flex:1;overflow-y:auto;padding:24px;display:flex;flex-direction:column;gap:20px; }
.msg { display:flex;gap:14px;animation:fadeUp .3s var(--ease) both; }
.msg.u { flex-direction:row-reverse; }
.mav { width:38px;height:38px;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:15px;font-weight:700;flex-shrink:0; }
.mav.ai { background:var(--pg);color:var(--pl);border:1px solid rgba(83,74,183,.3); }
.mav.u  { background:var(--tg);color:var(--tl);border:1px solid rgba(15,110,86,.3); }
.mbub { max-width:80%;padding:16px 20px;border-radius:16px;font-size:14.5px;line-height:1.75; }
.mbub.ai { background:var(--bg3);border:1px solid var(--b1);border-top-left-radius:6px; }
.mbub.u  { background:var(--pg);border:1px solid rgba(83,74,183,.28);border-top-right-radius:6px; }
.mbub strong { color:var(--pl);font-weight:600; }
.mbub p { margin-bottom:8px; } .mbub p:last-child { margin-bottom:0; }
.chat-foot { padding:16px 20px;border-top:1px solid var(--b1);background:var(--bg3);display:flex;gap:12px;align-items:flex-end;flex-shrink:0; }
.cinput { flex:1;background:var(--bg4);border:1px solid var(--b2);border-radius:14px;padding:14px 18px;color:var(--tx1);font-family:var(--ff-b);font-size:14.5px;resize:none;outline:none;max-height:160px;min-height:52px;transition:border-color .2s; }
.cinput:focus { border-color:var(--p);box-shadow:0 0 0 4px var(--pg); }
.csend { width:52px;height:52px;background:var(--p);color:#fff;border-radius:14px;display:flex;align-items:center;justify-content:center;flex-shrink:0;transition:all .2s; }
.csend:hover { background:var(--pl);transform:scale(1.05); }
.csend:disabled { opacity:.4;cursor:not-allowed;transform:none; }
.tdots { display:flex;gap:5px;padding:6px 0; }
.tdot { width:8px;height:8px;border-radius:50%;background:var(--pl);animation:pulse 1.2s ease-in-out infinite; }
.tdot:nth-child(2){animation-delay:.15s}.tdot:nth-child(3){animation-delay:.3s}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.2}}

/* studio side panel */
.studio-side { display:flex;flex-direction:column;gap:20px;overflow-y:auto;height:100%; padding-right: 4px; }
.tchip { display:flex;align-items:center;gap:10px;padding:12px 16px;border-radius:12px;border:1px solid var(--b1);cursor:pointer;font-size:13px;font-weight:500;background:var(--bg2);color:var(--tx2);transition:all .18s; }
.tchip:hover { border-color:var(--b2);background:var(--bg3);color:var(--tx1); }
.tchip.on { border-color:var(--p);background:var(--pg);color:var(--pl); }
.psug { padding:12px 16px;border-radius:12px;background:var(--bg3);border:1px dashed var(--b2);font-size:13px;color:var(--tx2);cursor:pointer;line-height:1.6;transition:all .18s; }
.psug:hover { border-color:var(--p);color:var(--tx1);background:var(--pg); }

/* ════════════════════════════════
   STEPS / NAV DOTS
════════════════════════════════ */
.steps { display:flex;align-items:center;gap:10px;margin-bottom:32px; }
.step { width:32px;height:32px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:700;transition:all .3s; }
.step.done   { background:var(--p);color:#fff; }
.step.active { background:var(--pg);color:var(--pl);border:2px solid var(--p); }
.step.todo   { background:var(--bg3);color:var(--tx3);border:1px solid var(--b1); }
.step-line { flex:1;height:2px;background:var(--b1); }
.dnav { display:flex;align-items:center;gap:8px;margin-bottom:28px; }
.ddot { width:12px;height:12px;border-radius:50%;background:var(--bg4);border:2px solid var(--b1);cursor:pointer;transition:all .2s; }
.ddot.active { background:var(--pl);border-color:var(--pl); }
.ddot.done   { background:var(--tl);border-color:var(--tl); }

/* ════════════════════════════════
   RESULT BOXES
════════════════════════════════ */
.result-box { padding:20px 24px;border-radius:12px;font-size:14px;line-height:1.7;display:none; }
.result-box.show { display:block;animation:fadeUp .4s var(--ease); }
.res-ok { background:var(--tg);border:1px solid rgba(15,110,86,.4); }
.res-so { background:var(--pg);border:1px solid rgba(83,74,183,.4); }

/* ════════════════════════════════
   TOAST
════════════════════════════════ */
.toasts { position:fixed;top:80px;right:24px;z-index:999;display:flex;flex-direction:column;gap:12px; }
.toast { background:var(--bg4);border:1px solid var(--b2);border-radius:12px;padding:14px 20px;font-size:14px;box-shadow:0 12px 40px rgba(0,0,0,.4);animation:fadeUp .3s var(--ease) both;max-width:340px;border-left-width:4px;border-left-style:solid; }

/* ════════════════════════════════
   AI INDICATOR
════════════════════════════════ */
.ai-ind { display:flex;align-items:center;gap:8px;font-size:13px;font-weight:600;color:var(--tl); }
.aidot  { width:8px;height:8px;border-radius:50%;background:var(--tl);animation:blink 2s ease-in-out infinite; }

/* ════════════════════════════════
   AMBIENT GLOW
════════════════════════════════ */
body::before { content:'';position:fixed;top:-300px;left:-300px;width:800px;height:800px;background:radial-gradient(circle,rgba(83,74,183,.05) 0%,transparent 65%);pointer-events:none;z-index:0; }

/* ════════════════════════════════
   UTILS
════════════════════════════════ */
.fx{display:flex}.fxc{flex-direction:column}.aic{align-items:center}.jb{justify-content:space-between}.jc{justify-content:center}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:20px}
.g3{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.g4{display:grid;grid-template-columns:repeat(4,1fr);gap:20px}
.gap2{gap:8px}.gap3{gap:12px}.gap4{gap:16px}.gap6{gap:24px}
.wf{width:100%}.mb4{margin-bottom:16px}.mb6{margin-bottom:24px}.mt4{margin-top:16px}.mt6{margin-top:24px}.div{height:1px;background:var(--b1);margin:20px 0}
.cp{color:var(--pl)}.ct{color:var(--tl)}.cc{color:var(--cl)}.cm{color:var(--tx3)}
.fs{font-family:var(--ff-d)}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;transition-duration:.01ms!important}}

/* ════════════════════════════════
   RESPONSIVE (TABLET & MOBILE)
════════════════════════════════ */
@media (max-width: 1024px) {
  .app { display: block; }
  .sidebar { 
    transform: translateX(-100%); 
    transition: transform 0.3s var(--ease);
    width: 280px;
    box-shadow: 4px 0 30px rgba(0,0,0,0.6);
  }
  .sidebar.open { transform: translateX(0); }
  .main { margin-left: 0; }
  .topbar { padding: 0 24px; gap: 16px; }
  .menu-btn { display: inline-flex; align-items: center; justify-content: center; }
  .content { padding: 32px 24px; }
  
  .dash-grid { grid-template-columns: 1fr; }
  .dash-radar, .dash-detail, .dash-stats, .dash-modules { grid-column: 1 / -1; grid-row: auto; }
  
  .g3, .g4 { grid-template-columns: 1fr 1fr; }
  .lit-main { grid-template-columns: 1fr; }
  .studio-grid { grid-template-columns: 1fr; height: auto; min-height: auto; }
  .chat-wrap { height: 65vh; min-height: 400px; margin-bottom: 24px; }
  .studio-side { height: auto; overflow: visible; }
}

@media (max-width: 640px) {
  .topbar { padding: 0 16px; }
  .content { padding: 24px 16px; }
  .g2, .g3, .g4, .lit-grid { grid-template-columns: 1fr; }
  .dash-stats .card { display: flex; align-items: center; justify-content: space-between; padding: 18px; }
  .dash-stats .snum { font-size: 32px; }
  .dash-stats .slbl { margin-top: 0; font-size: 13px; }
  .btn { width: 100%; justify-content: center; }
  .fx.gap3.aic.wf > div { width: 100%; } /* make buttons full width on small mobile */
  .ph { margin-bottom: 24px; }
  .mbub { max-width: 90%; }
  .chat-wrap { height: 60vh; }
  .dil-card { padding: 30px 20px; }
  .toasts { right: 16px; left: 16px; top: auto; bottom: 20px; align-items: stretch; }
  .toast { max-width: 100%; }
}
</style>
</head>
<body>
<!-- Toast Container -->
<div class="toasts" id="toasts"></div>
<!-- Sidebar Overlay for Mobile -->
<div class="sidebar-overlay" onclick="closeSidebar()"></div>

<!-- ══════════════════════════════════════
     APP SHELL
══════════════════════════════════════ -->
<div class="app">

<!-- ══ SIDEBAR ══════════════════════════ -->
<nav class="sidebar">
  <div class="sidebar-brand">
    <div class="brand-mark">L</div>
    <div class="brand-text">
      <span class="brand-name">LENTERA</span>
      <span class="brand-sub">Literasi · Empati · Nalar</span>
    </div>
  </div>

  <div class="nav-section">
    <div class="nav-section-lbl">Navigasi</div>
    <div class="nav-item on" data-p="dashboard" onclick="go('dashboard')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/><rect x="3" y="14" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/></svg>
      Dashboard
    </div>
  </div>

  <div class="nav-section">
    <div class="nav-section-lbl">Modul Evaluasi</div>
    <div class="nav-item" data-p="literasi" onclick="go('literasi')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></svg>
      Literasi Lab
    </div>
    <div class="nav-item" data-p="empati" onclick="go('empati')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>
      Empathy Simulator
    </div>
    <div class="nav-item" data-p="nalar" onclick="go('nalar')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
      Nalar Studio
      <span class="nav-badge">AI</span>
    </div>
  </div>

  <div class="nav-section" style="margin-top:8px">
    <div class="nav-section-lbl">Lainnya</div>
    <div class="nav-item" data-p="progress" onclick="go('progress')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>
      Laporan Progress
    </div>
    <div class="nav-item" data-p="settings" onclick="go('settings')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
      Pengaturan
    </div>
  </div>

  <div class="sidebar-footer">
    <div class="user-chip" onclick="go('settings')">
      <div class="user-avatar" id="ua">P</div>
      <div class="user-info">
        <span class="user-name" id="u-name">Pelajar</span>
        <span class="user-role">Siswa Aktif</span>
      </div>
    </div>
  </div>
</nav>

<!-- ══ MAIN ═════════════════════════════ -->
<div class="main">

  <!-- TOPBAR -->
  <div class="topbar">
    <div class="topbar-left">
      <button class="menu-btn" onclick="toggleSidebar()">
        <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
      </button>
      <div class="breadcrumb">
        <span style="display:none" class="mobile-hide">LENTERA</span>
        <span class="breadcrumb-sep mobile-hide" style="display:none">/</span>
        <span id="breadcrumb-cur">Dashboard</span>
      </div>
    </div>
    <div class="topbar-right">
      <div class="topbar-api" id="api-status" onclick="go('settings')">
        <div class="api-dot demo" id="api-dot"></div>
        <span id="api-lbl">Mode Demo</span>
      </div>
    </div>
  </div>

  <!-- CONTENT -->
  <div class="content">

<!-- ═══════════════════════════════════════
     PAGE 1 — DASHBOARD
═══════════════════════════════════════ -->
<section class="page on" id="pg-dashboard">
  <div class="ph">
    <p class="eyebrow">Dashboard Kompetensi</p>
    <h1 class="h1">Selamat datang kembali, <em id="st-name">Pelajar</em></h1>
    <p class="sub">Profil perkembangan kompetensimu diperbarui setiap kali kamu menyelesaikan sesi. Eksplorasi ketiga modul untuk memperluas radarmu.</p>
  </div>

  <div class="dash-grid">

    <!-- Radar Card -->
    <div class="card vp dash-radar fx fxc aic gap4">
      <div class="fx jb aic wf">
        <div><div class="card-lbl cp">Profil Kompetensi</div><div class="card-ttl">Radar Tiga Dimensi</div></div>
        <span class="bdg bdg-p">Aktif</span>
      </div>
      <svg id="radar-svg" viewBox="0 0 280 280" width="100%" height="auto" style="max-width:240px;overflow:visible"></svg>
      <div class="fx fxc gap3 wf mt4">
        <div class="fx aic gap3"><div style="width:10px;height:10px;border-radius:50%;background:var(--pl);flex-shrink:0"></div><div><div style="font-size:12px;color:var(--tx2);font-weight:600">Literasi</div><div class="fs cp" style="font-size:16px;font-weight:700" id="leg-lit">—</div></div></div>
        <div class="fx aic gap3"><div style="width:10px;height:10px;border-radius:50%;background:var(--cl);flex-shrink:0"></div><div><div style="font-size:12px;color:var(--tx2);font-weight:600">Empati</div><div class="fs cc" style="font-size:16px;font-weight:700" id="leg-emp">—</div></div></div>
        <div class="fx aic gap3"><div style="width:10px;height:10px;border-radius:50%;background:var(--tl);flex-shrink:0"></div><div><div style="font-size:12px;color:var(--tx2);font-weight:600">Nalar</div><div class="fs ct" style="font-size:16px;font-weight:700" id="leg-nal">—</div></div></div>
      </div>
    </div>

    <!-- Detail card -->
    <div class="card dash-detail fx fxc gap4">
      <div><div class="card-lbl ct">Perkembangan Dimensi</div><div class="card-ttl">Detail per Kompetensi</div></div>
      <div class="fx fxc gap4">
        <div>
          <div class="fx jb aic mb4"><div class="fx aic gap2"><div style="width:8px;height:8px;border-radius:50%;background:var(--pl)"></div><span style="font-size:14px;font-weight:600">Literasi Digital</span></div><span class="lvl lvl-m" id="lv-lit">—</span></div>
          <div class="ptrack"><div class="pfill" id="b-lit" style="width:0%"></div></div>
          <p style="font-size:12.5px;color:var(--tx3);margin-top:8px">Membedakan fakta, opini, dan hoaks dalam ekosistem informasi digital.</p>
        </div>
        <div class="div" style="margin:12px 0"></div>
        <div>
          <div class="fx jb aic mb4"><div class="fx aic gap2"><div style="width:8px;height:8px;border-radius:50%;background:var(--cl)"></div><span style="font-size:14px;font-weight:600">Empati Sosial</span></div><span class="lvl lvl-b" id="lv-emp">—</span></div>
          <div class="ptrack"><div class="pfill pfill-c" id="b-emp" style="width:0%"></div></div>
          <p style="font-size:12.5px;color:var(--tx3);margin-top:8px">Memahami dan merespons perspektif pihak berlawanan secara adil dan konstruktif.</p>
        </div>
        <div class="div" style="margin:12px 0"></div>
        <div>
          <div class="fx jb aic mb4"><div class="fx aic gap2"><div style="width:8px;height:8px;border-radius:50%;background:var(--tl)"></div><span style="font-size:14px;font-weight:600">Nalar Kritis</span></div><span class="lvl lvl-u" id="lv-nal">—</span></div>
          <div class="ptrack"><div class="pfill pfill-t" id="b-nal" style="width:0%"></div></div>
          <p style="font-size:12.5px;color:var(--tx3);margin-top:8px">Membangun argumen logis, menguji asumsi, dan berpikir secara fleksibel.</p>
        </div>
      </div>
    </div>

    <!-- Module cards -->
    <div class="dash-modules">
      <div style="font-size:10px;font-weight:700;letter-spacing:1.8px;text-transform:uppercase;color:var(--tx3);margin-bottom:16px">Modul Evaluasi Aktif</div>
      <div class="g3">
        <div class="card vp" style="cursor:pointer;transition:transform .2s;position:relative;overflow:hidden" onclick="go('literasi')" onmouseover="this.style.transform='translateY(-4px)'" onmouseout="this.style.transform=''">
          <div style="position:absolute;top:-20px;right:-20px;width:80px;height:80px;background:radial-gradient(circle,rgba(83,74,183,.14),transparent);pointer-events:none"></div>
          <div style="font-size:28px;margin-bottom:12px">📰</div>
          <div class="card-lbl cp">Modul 1</div><div class="card-ttl">Literasi Lab</div>
          <p style="font-size:13px;color:var(--tx3);margin-top:8px;line-height:1.6">Analisis dua artikel — satu fakta, satu hoaks — dan validasi bias informasimu.</p>
          <div class="fx jb aic" style="margin-top:16px"><span class="bdg bdg-p">Tersedia</span><span style="font-size:12px;color:var(--pl);font-weight:600">Mulai →</span></div>
        </div>
        <div class="card vc" style="cursor:pointer;transition:transform .2s;position:relative;overflow:hidden" onclick="go('empati')" onmouseover="this.style.transform='translateY(-4px)'" onmouseout="this.style.transform=''">
          <div style="position:absolute;top:-20px;right:-20px;width:80px;height:80px;background:radial-gradient(circle,rgba(153,60,29,.14),transparent);pointer-events:none"></div>
          <div style="font-size:28px;margin-bottom:12px">🤝</div>
          <div class="card-lbl cc">Modul 2</div><div class="card-ttl">Empathy Simulator</div>
          <p style="font-size:13px;color:var(--tx3);margin-top:8px;line-height:1.6">Hadapi dilema sosial nyata dan belajar merespons dari perspektif yang berbeda.</p>
          <div class="fx jb aic" style="margin-top:16px"><span class="bdg bdg-c">Tersedia</span><span style="font-size:12px;color:var(--cl);font-weight:600">Mulai →</span></div>
        </div>
        <div class="card vt" style="cursor:pointer;transition:transform .2s;position:relative;overflow:hidden" onclick="go('nalar')" onmouseover="this.style.transform='translateY(-4px)'" onmouseout="this.style.transform=''">
          <div style="position:absolute;top:-20px;right:-20px;width:80px;height:80px;background:radial-gradient(circle,rgba(15,110,86,.14),transparent);pointer-events:none"></div>
          <div style="font-size:28px;margin-bottom:12px">🧠</div>
          <div class="card-lbl ct">Modul 3</div><div class="card-ttl">Nalar Studio</div>
          <p style="font-size:13px;color:var(--tx3);margin-top:8px;line-height:1.6">Dialog Sokratik berbasis AI — argumenmu diuji, bukan dinilai.</p>
          <div class="fx jb aic" style="margin-top:16px"><span class="bdg bdg-t">AI Aktif</span><span style="font-size:12px;color:var(--tl);font-weight:600">Mulai →</span></div>
        </div>
      </div>
    </div>

    <!-- Stats row -->
    <div class="dash-stats">
      <div class="g4">
        <div class="card"><div class="snum cp" id="s-sesi">0</div><div class="slbl">Sesi Selesai</div></div>
        <div class="card"><div class="snum cp" id="s-lit">—</div><div class="slbl">Level Literasi</div></div>
        <div class="card"><div class="snum cc" id="s-emp">—</div><div class="slbl">Level Empati</div></div>
        <div class="card"><div class="snum ct" id="s-nal">—</div><div class="slbl">Level Nalar</div></div>
      </div>
    </div>

  </div>
</section>

<!-- ═══════════════════════════════════════
     PAGE 2 — LITERASI LAB
═══════════════════════════════════════ -->
<section class="page" id="pg-literasi">
  <div class="ph">
    <p class="eyebrow">Modul 1 · Literasi Lab</p>
    <h1 class="h1">Uji <em>Ketajaman</em> Informasimu</h1>
    <p class="sub">Baca kedua artikel, lalu selesaikan form analisis. Tidak ada jawaban benar — yang dinilai adalah proses berpikirmu.</p>
  </div>

  <div class="steps">
    <div class="step active" id="lsT1">1</div><div class="step-line"></div>
    <div class="step todo" id="lsT2">2</div><div class="step-line"></div>
    <div class="step todo" id="lsT3">3</div>
    <span style="font-size:13px;color:var(--tx3);margin-left:12px;font-weight:600" id="ls-lbl">Baca Artikel</span>
  </div>

  <div class="lit-main">
    <!-- Articles -->
    <div>
      <div class="lit-grid">
        <div class="card vc">
          <div class="atag atag-h"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" width="12" height="12"><path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>Artikel A — Perlu Diverifikasi</div>
          <div class="src"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="10" height="10"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>beritacepat.net · 3 jam lalu</div>
          <h3 class="fs" style="font-size:18px;font-weight:700;margin-bottom:12px;line-height:1.35">Studi Harvard: Main Game 8 Jam/Hari Tingkatkan IQ Anak Hingga 40 Poin</h3>
          <div class="abody">
            <p>Sebuah studi dari Harvard menyebutkan anak yang bermain video game 8 jam per hari mengalami peningkatan IQ rata-rata 40 poin dalam tiga bulan.</p>
            <div class="aqt">"Temuan revolusioner ini membuka era baru pendidikan berbasis permainan tanpa batas waktu," ujar seorang peneliti tanpa nama.</div>
            <p>Studi diklaim melibatkan 50.000 anak dari 47 negara, namun metodologi tidak tersedia untuk publik. Orang tua dianjurkan segera membeli konsol terbaru. Artikel dibagikan 2 juta kali dalam 24 jam.</p>
          </div>
        </div>
        <div class="card vt">
          <div class="atag atag-f"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" width="12" height="12"><polyline points="20 6 9 17 4 12"/></svg>Artikel B — Terverifikasi</div>
          <div class="src"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="10" height="10"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>Nature Human Behaviour · Peer-reviewed 2024</div>
          <h3 class="fs" style="font-size:18px;font-weight:700;margin-bottom:12px;line-height:1.35">Bermain Game Moderat (1–2 Jam) Berkorelasi Positif dengan Fungsi Eksekutif Anak</h3>
          <div class="abody">
            <p>Meta-analisis di Nature Human Behaviour mengkaji 28 studi longitudinal dengan 14.000 partisipan usia 8–16 tahun. Hasilnya: korelasi positif antara game moderat dengan memori kerja dan kontrol inhibisi.</p>
            <div class="aqt">"Durasi dan jenis permainan adalah variabel kunci. Tidak ada efek universal," tulis Prof. Simone Kühn.</div>
            <p>Tidak ditemukan peningkatan IQ langsung. Efek positif hanya pada durasi di bawah dua jam per hari.</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Form sidebar -->
    <div class="card">
      <div class="card-lbl cp" style="margin-bottom:8px">Form Analisis</div>
      <h2 class="fs" style="font-size:20px;font-weight:700;margin-bottom:24px">Validasi Bias &amp; Akurasi</h2>

      <div class="fg mb6">
        <label class="flbl">1. Mana yang lebih dapat dipercaya, dan mengapa?</label>
        <textarea class="ftarea" id="lq1" oninput="lCheckStep()" placeholder="Pertimbangkan: siapa penulisnya? Di mana dipublikasikan?" style="min-height:100px"></textarea>
      </div>

      <div class="fg mb6">
        <label class="flbl">2. Indikator hoaks di Artikel A:</label>
        <div style="display:flex;flex-direction:column;gap:8px;margin-top:6px">
          <label class="chk-item"><input type="checkbox" value="no_author"> Nama peneliti tidak disebutkan</label>
          <label class="chk-item"><input type="checkbox" value="no_meth"> Metodologi tidak transparan</label>
          <label class="chk-item"><input type="checkbox" value="cta"> Call-to-action komersial</label>
          <label class="chk-item"><input type="checkbox" value="no_src"> Sumber tidak bisa diverifikasi</label>
          <label class="chk-item"><input type="checkbox" value="viral"> Klaim viralitas sebagai bukti</label>
          <label class="chk-item"><input type="checkbox" value="extreme"> Klaim statistik ekstrem</label>
        </div>
      </div>

      <div class="fg mb6">
        <label class="flbl">3. Bias awalmu sebelum membaca?</label>
        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:8px" id="bias-opts">
          <button class="btn btn-g btn-sm" onclick="pickBias(this,'pro')">Pro-game</button>
          <button class="btn btn-g btn-sm" onclick="pickBias(this,'anti')">Anti-game</button>
          <button class="btn btn-g btn-sm" onclick="pickBias(this,'neutral')">Netral</button>
          <button class="btn btn-g btn-sm" onclick="pickBias(this,'unsure')">Tidak yakin</button>
        </div>
      </div>

      <div class="fg mb6">
        <label class="flbl">4. Pertanyaan yang belum terjawab?</label>
        <textarea class="ftarea" id="lq4" placeholder="Pertanyaan yang bagus sering lebih berharga dari jawaban..." style="min-height:85px"></textarea>
      </div>

      <div class="fx aic gap3" style="flex-wrap:wrap; margin-top: 24px;">
        <button class="btn btn-p" onclick="submitLit()" style="flex:1">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" width="16" height="16"><polyline points="20 6 9 17 4 12"/></svg>
          Kirim Analisis
        </button>
        <button class="btn btn-g" onclick="resetLit()">Reset</button>
      </div>
      <div class="result-box" id="lit-result" style="margin-top:20px"></div>
    </div>
  </div>
</section>

<!-- ═══════════════════════════════════════
     PAGE 3 — EMPATHY SIMULATOR
═══════════════════════════════════════ -->
<section class="page" id="pg-empati">
  <div class="ph">
    <p class="eyebrow">Modul 2 · Empathy Simulator</p>
    <h1 class="h1">Lihat Dunia dari <em>Kaca Lain</em></h1>
    <p class="sub">Setiap dilema tidak memiliki jawaban mudah. Pilih posisimu, lalu tantang dirimu merespons argumen pihak yang berlawanan dengan adil.</p>
  </div>

  <div class="emp-wrap">
    <div class="dnav">
      <div class="ddot active" onclick="goDil(0)"></div>
      <div class="ddot" onclick="goDil(1)"></div>
      <div class="ddot" onclick="goDil(2)"></div>
      <span style="font-size:13px;color:var(--tx3);margin-left:12px;font-weight:600" id="dil-ctr">1 dari 3 Dilema</span>
    </div>

    <!-- DILEMA 0 -->
    <div id="dil-0">
      <div class="dil-card">
        <div style="font-size:11px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--tx3);margin-bottom:16px">Dilema 1 — Privasi vs. Keamanan</div>
        <p class="dil-q">"Apakah pemerintah berhak mengakses semua percakapan WhatsApp warga jika tujuannya adalah mencegah terorisme?"</p>
        <div class="fx jc gap3" style="flex-wrap:wrap;margin-top:24px"><span class="bdg bdg-c">Hak Asasi Manusia</span><span class="bdg bdg-p">Kebijakan Publik</span><span class="bdg bdg-t">Keamanan Nasional</span></div>
      </div>
      <p style="font-size:11.5px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--tx3);margin-bottom:14px">Langkah 1 — Pilih posisimu:</p>
      <div class="g2 mb6">
        <div class="pcard" id="p0a" onclick="pickPos(0,'a')"><div class="plbl cc">Posisi A</div><div style="font-size:15px;font-weight:700;margin-bottom:8px">Mendukung Pengawasan</div><p style="font-size:14px;color:var(--tx3);line-height:1.6">Keamanan nasional harus diprioritaskan. Jika tidak ada yang disembunyikan, tidak ada yang perlu ditakuti.</p></div>
        <div class="pcard" id="p0b" onclick="pickPos(0,'b')"><div class="plbl ct">Posisi B</div><div style="font-size:15px;font-weight:700;margin-bottom:8px">Menolak Pengawasan</div><p style="font-size:14px;color:var(--tx3);line-height:1.6">Privasi adalah hak fundamental. Pengawasan massal membuka peluang penyalahgunaan kekuasaan tanpa batas.</p></div>
      </div>
      <div id="cnt-0" style="display:none">
        <p style="font-size:11.5px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--tx3);margin-bottom:12px">Langkah 2 — Argumen pihak berlawanan:</p>
        <div style="background:var(--bg3);border:1px solid var(--b1);border-radius:14px;padding:24px;font-size:14.5px;line-height:1.8;color:var(--tx2);margin-bottom:24px" id="cnt-txt-0"></div>
        <p style="font-size:11.5px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--tx3);margin-bottom:12px">Langkah 3 — Respons dengan adil dan empati:</p>
        <textarea class="ftarea" id="r0" oninput="cc0()" placeholder="Akui dulu hal yang valid dari argumen mereka, baru sampaikan keberatanmu..."></textarea>
        <div style="font-size:12px;color:var(--tx3);text-align:right;margin-top:8px" id="c0">0 / 150 karakter</div>
        <button class="btn btn-p mt4" onclick="evalResp(0)">Evaluasi Responsku</button>
        <div class="grade" id="g0"></div>
      </div>
    </div>

    <!-- DILEMA 1 -->
    <div id="dil-1" style="display:none">
      <div class="dil-card">
        <div style="font-size:11px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--tx3);margin-bottom:16px">Dilema 2 — Teknologi vs. Lapangan Kerja</div>
        <p class="dil-q">"Apakah perusahaan boleh mengganti 70% karyawannya dengan AI jika itu membuat produk lebih murah untuk konsumen?"</p>
        <div class="fx jc gap3" style="flex-wrap:wrap;margin-top:24px"><span class="bdg bdg-t">Ekonomi</span><span class="bdg bdg-p">Etika Bisnis</span><span class="bdg bdg-c">Hak Pekerja</span></div>
      </div>
      <p style="font-size:11.5px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--tx3);margin-bottom:14px">Langkah 1 — Pilih posisimu:</p>
      <div class="g2 mb6">
        <div class="pcard" id="p1a" onclick="pickPos(1,'a')"><div class="plbl ct">Posisi A</div><div style="font-size:15px;font-weight:700;margin-bottom:8px">Mendukung Otomasi</div><p style="font-size:14px;color:var(--tx3);line-height:1.6">Efisiensi pasar menguntungkan konsumen luas dan akan menciptakan lapangan kerja baru di masa depan.</p></div>
        <div class="pcard" id="p1b" onclick="pickPos(1,'b')"><div class="plbl cc">Posisi B</div><div style="font-size:15px;font-weight:700;margin-bottom:8px">Menolak PHK Massal</div><p style="font-size:14px;color:var(--tx3);line-height:1.6">Manfaat ekonomi tidak bisa membenarkan guncangan sosial yang langsung menghancurkan hidup banyak keluarga.</p></div>
      </div>
      <div id="cnt-1" style="display:none">
        <p style="font-size:11.5px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--tx3);margin-bottom:12px">Langkah 2 — Argumen pihak berlawanan:</p>
        <div style="background:var(--bg3);border:1px solid var(--b1);border-radius:14px;padding:24px;font-size:14.5px;line-height:1.8;color:var(--tx2);margin-bottom:24px" id="cnt-txt-1"></div>
        <p style="font-size:11.5px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--tx3);margin-bottom:12px">Langkah 3 — Respons dengan adil dan empati:</p>
        <textarea class="ftarea" id="r1" oninput="cc1()" placeholder="Bayangkan berbicara langsung dengan orang yang memegang posisi berlawanan ini..."></textarea>
        <div style="font-size:12px;color:var(--tx3);text-align:right;margin-top:8px" id="c1">0 / 150 karakter</div>
        <button class="btn btn-p mt4" onclick="evalResp(1)">Evaluasi Responsku</button>
        <div class="grade" id="g1"></div>
      </div>
    </div>

    <!-- DILEMA 2 -->
    <div id="dil-2" style="display:none">
      <div class="dil-card">
        <div style="font-size:11px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--tx3);margin-bottom:16px">Dilema 3 — Kebebasan vs. Tanggung Jawab</div>
        <p class="dil-q">"Apakah influencer media sosial bertanggung jawab atas dampak psikologis kontennya terhadap remaja yang mengikutinya?"</p>
        <div class="fx jc gap3" style="flex-wrap:wrap;margin-top:24px"><span class="bdg bdg-p">Kebebasan Berekspresi</span><span class="bdg bdg-c">Kesehatan Mental</span><span class="bdg bdg-t">Regulasi Digital</span></div>
      </div>
      <p style="font-size:11.5px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--tx3);margin-bottom:14px">Langkah 1 — Pilih posisimu:</p>
      <div class="g2 mb6">
        <div class="pcard" id="p2a" onclick="pickPos(2,'a')"><div class="plbl cp">Posisi A</div><div style="font-size:15px;font-weight:700;margin-bottom:8px">Influencer Bertanggung Jawab</div><p style="font-size:14px;color:var(--tx3);line-height:1.6">Dengan audiens besar datang tanggung jawab besar. Konten harus mempertimbangkan efek psikologis pada anak muda.</p></div>
        <div class="pcard" id="p2b" onclick="pickPos(2,'b')"><div class="plbl ct">Posisi B</div><div style="font-size:15px;font-weight:700;margin-bottom:8px">Tanggung Jawab di Penonton</div><p style="font-size:14px;color:var(--tx3);line-height:1.6">Literasi media dan peran orang tua adalah kunci — bukan membatasi kebebasan ekspresi sang kreator.</p></div>
      </div>
      <div id="cnt-2" style="display:none">
        <p style="font-size:11.5px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--tx3);margin-bottom:12px">Langkah 2 — Argumen pihak berlawanan:</p>
        <div style="background:var(--bg3);border:1px solid var(--b1);border-radius:14px;padding:24px;font-size:14.5px;line-height:1.8;color:var(--tx2);margin-bottom:24px" id="cnt-txt-2"></div>
        <p style="font-size:11.5px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--tx3);margin-bottom:12px">Langkah 3 — Respons dengan adil dan empati:</p>
        <textarea class="ftarea" id="r2" oninput="cc2()" placeholder="Temukan common ground yang bisa kamu akui sebelum menyampaikan perbedaanmu..."></textarea>
        <div style="font-size:12px;color:var(--tx3);text-align:right;margin-top:8px" id="c2">0 / 150 karakter</div>
        <button class="btn btn-p mt4" onclick="evalResp(2)">Evaluasi Responsku</button>
        <div class="grade" id="g2"></div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════════════════════════════════
     PAGE 4 — NALAR STUDIO
═══════════════════════════════════════ -->
<section class="page" id="pg-nalar">
  <div class="ph" style="margin-bottom:24px">
    <p class="eyebrow">Modul 3 · Nalar Studio</p>
    <div class="fx jb aic" style="flex-wrap:wrap;gap:12px">
      <h1 class="h1" style="margin:0">Dialog dengan <em>SOKRA</em></h1>
      <div class="ai-ind"><div class="aidot"></div>AI Sokratik Aktif</div>
    </div>
    <p class="sub" style="margin-top:12px">SOKRA tidak akan memberimu jawaban — ia akan membantumu menemukan jawabanmu sendiri melalui pertanyaan yang tajam.</p>
  </div>

  <div class="studio-grid">
    <div class="chat-wrap">
      <div class="chat-head">
        <div class="fx aic gap3">
          <div style="width:38px;height:38px;border-radius:10px;background:linear-gradient(135deg,var(--p),var(--t));display:flex;align-items:center;justify-content:center;font-weight:700;font-size:16px;color:#fff">S</div>
          <div><div style="font-size:14px;font-weight:700">SOKRA</div><div style="font-size:11.5px;color:var(--tx3)">Fasilitator LENTERA AI</div></div>
        </div>
        <div class="fx aic gap3">
          <span style="font-size:12px;color:var(--tx3);display:none" id="thinking">Sedang berpikir...</span>
          <button class="btn btn-g btn-sm" onclick="clearChat()">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="14" height="14"><polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 1 0 .49-4.5"/></svg>
            Sesi Baru
          </button>
        </div>
      </div>
      <div class="chat-msgs" id="chat-msgs"></div>
      <div class="chat-foot">
        <textarea class="cinput" id="cinput" placeholder="Tuliskan argumen atau pandanganmu..." rows="1" onkeydown="ckEnter(event)" oninput="autoH(this)"></textarea>
        <button class="csend" id="csend" onclick="sendMsg()">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" width="20" height="20"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
        </button>
      </div>
    </div>

    <div class="studio-side">
      <!-- Session stats -->
      <div class="card vp" style="padding:20px">
        <div class="card-lbl cp" style="margin-bottom:12px">Sesi Ini</div>
        <div class="g2" style="gap:12px">
          <div style="background:var(--bg3);border:1px solid var(--b1);border-radius:12px;padding:16px">
            <div class="fs cp" style="font-size:40px;font-weight:700;line-height:1" id="turn-n">0</div>
            <div style="font-size:11px;color:var(--tx3);margin-top:6px;font-weight:600">Giliran Dialog</div>
          </div>
          <div style="background:var(--bg3);border:1px solid var(--b1);border-radius:12px;padding:16px">
            <div class="fs ct" style="font-size:18px;font-weight:700;line-height:1.2;margin-top:6px" id="depth-n">—</div>
            <div style="font-size:11px;color:var(--tx3);margin-top:10px;font-weight:600">Kedalaman</div>
          </div>
        </div>
      </div>

      <!-- Topics -->
      <div class="card" style="padding:20px">
        <div class="card-lbl cm" style="margin-bottom:12px">Konteks Topik</div>
        <div style="display:flex;flex-direction:column;gap:8px">
          <div class="tchip on" onclick="setTopic(this,'')">🌐 Bebas (tanpa konteks)</div>
          <div class="tchip" onclick="setTopic(this,'Isu lingkungan hidup dan krisis iklim di Indonesia.')">🌿 Lingkungan &amp; Iklim</div>
          <div class="tchip" onclick="setTopic(this,'Teknologi AI dan dampaknya terhadap dunia kerja.')">🤖 AI &amp; Pekerjaan</div>
          <div class="tchip" onclick="setTopic(this,'Media sosial, algoritma, dan kesehatan mental.')">📱 Media Sosial</div>
        </div>
      </div>

      <!-- Prompts -->
      <div class="card" style="padding:20px">
        <div class="card-lbl cm" style="margin-bottom:12px">Pemantik Argumen</div>
        <div style="display:flex;flex-direction:column;gap:8px">
          <div class="psug" onclick="insertP(this)">"Sekolah tradisional sudah tidak relevan untuk generasi sekarang karena..."</div>
          <div class="psug" onclick="insertP(this)">"Internet seharusnya menjadi hak dasar yang gratis untuk semua warga, bukan privilese."</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════════════════════════════════
     PAGE 5 — LAPORAN PROGRESS
═══════════════════════════════════════ -->
<section class="page" id="pg-progress">
  <div class="ph">
    <p class="eyebrow">Analisis Performa</p>
    <h1 class="h1">Laporan <em>Progress</em></h1>
    <p class="sub">Pantau rekam jejak penyelesaian modul dan peningkatan kompetensimu dari waktu ke waktu di sini.</p>
  </div>
  
  <div class="card vp mb6" style="max-width: 800px;">
    <div class="fx jb aic mb4">
      <div class="card-ttl">Riwayat Aktivitas Terakhir</div>
      <span class="bdg bdg-p">Bulan Ini</span>
    </div>
    <div class="div"></div>
    <div class="fx jb aic mb4" style="flex-wrap: wrap; gap: 12px;">
      <div>
        <div style="font-weight:600;font-size:15px;color:var(--tx1)">Literasi Lab: Validasi Bias</div>
        <div style="font-size:13px;color:var(--tx3);margin-top:4px">Analisis artikel berhasil diselesaikan</div>
      </div>
      <span class="lvl lvl-m">+10 Poin Literasi</span>
    </div>
    <div class="div"></div>
    <div class="fx jb aic mb4" style="flex-wrap: wrap; gap: 12px;">
      <div>
        <div style="font-weight:600;font-size:15px;color:var(--tx1)">Empathy Simulator: Dilema Teknologi</div>
        <div style="font-size:13px;color:var(--tx3);margin-top:4px">Diselesaikan dengan pendekatan sangat empatik</div>
      </div>
      <span class="lvl lvl-b">+15 Poin Empati</span>
    </div>
    <div class="div"></div>
    <div class="fx jb aic" style="flex-wrap: wrap; gap: 12px;">
      <div>
        <div style="font-weight:600;font-size:15px;color:var(--tx1)">Nalar Studio: Dialog Sokratik</div>
        <div style="font-size:13px;color:var(--tx3);margin-top:4px">Kedalaman argumen: Mendalam (6 Giliran)</div>
      </div>
      <span class="lvl lvl-u">+9 Poin Nalar</span>
    </div>
  </div>

  <div class="card" style="max-width: 800px; text-align:center; padding: 40px 20px;">
    <div style="font-size:32px; margin-bottom: 16px;">📈</div>
    <h3 style="font-size:18px; font-weight:700; color:var(--tx1); margin-bottom: 8px;">Grafik Visualisasi Segera Hadir</h3>
    <p style="font-size:14px; color:var(--tx3); max-width: 400px; margin: 0 auto;">Kami sedang mengembangkan fitur visualisasi data komprehensif untuk melacak perkembangnmu secara detail.</p>
  </div>
</section>

<!-- ═══════════════════════════════════════
     PAGE 6 — PENGATURAN
═══════════════════════════════════════ -->
<section class="page" id="pg-settings">
  <div class="ph">
    <p class="eyebrow">Konfigurasi</p>
    <h1 class="h1">Pengaturan <em>Akun</em></h1>
    <p class="sub">Sesuaikan profil dan preferensi integrasi sistem AI untuk memaksimalkan pengalaman belajarmu.</p>
  </div>
  
  <div class="lit-grid" style="max-width: 1000px;">
    <div class="card">
      <div class="card-lbl cp" style="margin-bottom:16px">Profil Pengguna</div>
      <div class="fg mb6">
        <label class="flbl">Nama Tampilan</label>
        <input type="text" class="finput" id="set-name" placeholder="Masukkan namamu">
      </div>
      <button class="btn btn-p" onclick="saveProfile()">Simpan Profil</button>
    </div>
    
    <div class="card">
      <div class="card-lbl ct" style="margin-bottom:8px">Integrasi AI (Otomatis)</div>
      <p style="font-size:13px;color:var(--tx3);margin-bottom:20px;line-height:1.6">Sistem ini sudah terintegrasi secara langsung dengan <strong>Google Gemini AI</strong>. Kamu tidak perlu repot memasukkan API Key apa pun. Modul Nalar Studio sudah siap digunakan!</p>
      <div class="fx aic gap3">
        <div class="aidot"></div>
        <span style="font-size:13px;font-weight:600;color:var(--tl)">Gemini 2.5 Flash Aktif</span>
      </div>
    </div>
  </div>

  <div class="card vc mt6" style="max-width: 1000px;">
    <div class="card-lbl cc" style="margin-bottom:8px">Zona Bahaya — Reset Data</div>
    <p style="font-size:13px;color:var(--tx3);margin-bottom:20px;line-height:1.6">Hapus seluruh progress, poin kompetensi, dan riwayat sesimu secara permanen. Tindakan ini tidak dapat dibatalkan.</p>
    <button class="btn btn-g" style="color:var(--cl);border-color:var(--cg)" onclick="resetData()">Hapus Semua Data Belajarku</button>
  </div>
</section>

  </div><!-- /content -->
</div><!-- /main -->
</div><!-- /app -->

<script>
// ════════════════════════════════════════
//  LENTERA — Core App Logic & State
// ════════════════════════════════════════

const BC = { dashboard:'Dashboard', literasi:'Literasi Lab', empati:'Empathy Simulator', nalar:'Nalar Studio', progress:'Laporan Progress', settings:'Pengaturan' };

const Store = {
  get(){ try{return JSON.parse(localStorage.getItem('lentera_p')||'null')||{name:'Pelajar',lit:45,emp:30,nal:62,sesi:0}}catch{return{name:'Pelajar',lit:45,emp:30,nal:62,sesi:0}} },
  save(p){ try{localStorage.setItem('lentera_p',JSON.stringify(p))}catch{} },
  up(dim,d){ const p=this.get(); p[dim]=Math.min(100,Math.max(0,(p[dim]||0)+d)); p.sesi=(p.sesi||0)+1; this.save(p); return p; },
  lbl(s){ return s<40?{t:'Berkembang',c:'lvl-b'}:s<70?{t:'Mahir',c:'lvl-m'}:{t:'Unggul',c:'lvl-u'} }
};

// ── Navigation & Responsive Sidebar ──────
function go(page){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('on'));
  document.querySelector('#pg-'+page)?.classList.add('on');
  document.querySelectorAll('[data-p]').forEach(b=>b.classList.toggle('on',b.dataset.p===page));
  document.getElementById('breadcrumb-cur').textContent = BC[page]||page;
  
  closeSidebar(); // Auto-close sidebar on mobile
  
  if(page==='dashboard') renderDash();
  if(page==='settings') loadSettings();
  if(page==='nalar' && !chatInited) initChat();
  window.scrollTo({top:0,behavior:'smooth'});
}

function toggleSidebar() {
  const sb = document.querySelector('.sidebar');
  const ov = document.querySelector('.sidebar-overlay');
  sb.classList.toggle('open');
  if(sb.classList.contains('open')) ov.classList.add('show');
  else ov.classList.remove('show');
}

function closeSidebar() {
  document.querySelector('.sidebar').classList.remove('open');
  document.querySelector('.sidebar-overlay').classList.remove('show');
}

function toast(msg,type='p',dur=3500){
  const c=document.getElementById('toasts');
  const t=document.createElement('div');
  const col=type==='t'?'var(--tl)':type==='c'?'var(--cl)':'var(--pl)';
  t.className='toast';t.style.borderLeftColor=col;t.textContent=msg;
  c.appendChild(t);
  setTimeout(()=>{t.style.opacity='0';t.style.transform='translateX(20px)';t.style.transition='all .3s';setTimeout(()=>t.remove(),300);},dur);
}

// ── Settings & Account Logic ─────────────
function loadSettings() {
  const p = Store.get();
  document.getElementById('set-name').value = p.name || 'Pelajar';
}

function saveProfile() {
  const p = Store.get();
  p.name = document.getElementById('set-name').value.trim() || 'Pelajar';
  Store.save(p);
  renderDash(); // update global names
  toast('Profil berhasil disimpan', 'p');
}

function resetData() {
  if(confirm("Peringatan: Seluruh data belajarmu akan dihapus secara permanen. Lanjutkan?")) {
    localStorage.removeItem('lentera_p');
    renderDash();
    loadSettings();
    toast('Data berhasil di-reset menjadi awal', 'c');
  }
}

function updateApiStatus() {
  document.getElementById('api-dot').className='api-dot live';
  document.getElementById('api-lbl').textContent='Gemini Aktif';
}

// ── Radar & Dashboard ────────────────────
function drawRadar(vals){
  const svg=document.getElementById('radar-svg'); if(!svg) return;
  const cx=140,cy=140,max=100,r=108,n=3,axes=['Literasi','Empati','Nalar'];
  const pt=(i,v)=>{const a=(Math.PI*2*i/n)-Math.PI/2,rr=(v/max)*r;return{x:cx+rr*Math.cos(a),y:cy+rr*Math.sin(a)};};
  let h='<defs><filter id="gf"><feGaussianBlur stdDeviation="3.5" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter></defs>';
  for(let l=1;l<=5;l++){const v=(max/5)*l,pts=axes.map((_,i)=>pt(i,v)),d=pts.map((p,i)=>`${i===0?'M':'L'}${p.x.toFixed(1)},${p.y.toFixed(1)}`).join(' ')+'Z';h+=`<path d="${d}" fill="none" stroke="rgba(83,74,183,${l===5?.22:.1})" stroke-width="${l===5?1.5:1}"/>`;}
  axes.forEach((_,i)=>{const p=pt(i,max);h+=`<line x1="${cx}" y1="${cy}" x2="${p.x.toFixed(1)}" y2="${p.y.toFixed(1)}" stroke="rgba(83,74,183,.1)" stroke-width="1"/>`;});
  const dpts=vals.map((v,i)=>pt(i,v)),dp=dpts.map((p,i)=>`${i===0?'M':'L'}${p.x.toFixed(1)},${p.y.toFixed(1)}`).join(' ')+'Z';
  h+=`<path d="${dp}" fill="rgba(83,74,183,.22)" stroke="none"/>`;
  h+=`<path d="${dp}" fill="none" stroke="#7B74D4" stroke-width="2.5" filter="url(#gf)"/>`;
  dpts.forEach(p=>{h+=`<circle cx="${p.x.toFixed(1)}" cy="${p.y.toFixed(1)}" r="9" fill="rgba(83,74,183,.28)"/>`;h+=`<circle cx="${p.x.toFixed(1)}" cy="${p.y.toFixed(1)}" r="5" fill="#7B74D4"/>`;});
  const cols=['#7B74D4','#C85A30','#1A9E7A'];
  axes.forEach((lbl,i)=>{const p=pt(i,max*1.2);h+=`<text x="${p.x.toFixed(1)}" y="${p.y.toFixed(1)}" text-anchor="middle" dominant-baseline="middle" fill="${cols[i]}" font-size="12.5" font-family="Space Grotesk,sans-serif" font-weight="600">${lbl}</text>`;});
  svg.innerHTML=h;
}
function animRadar(target){
  const start=performance.now(),ease=t=>1-Math.pow(1-t,3);
  const step=now=>{const p=Math.min((now-start)/900,1);drawRadar(target.map(v=>v*ease(p)));if(p<1)requestAnimationFrame(step);};
  requestAnimationFrame(step);
}

function renderDash(){
  const p=Store.get();
  document.getElementById('st-name').textContent=p.name;
  document.getElementById('u-name').textContent=p.name;
  document.getElementById('ua').textContent=p.name[0]?.toUpperCase()||'P';
  document.getElementById('s-sesi').textContent=p.sesi;
  document.getElementById('s-lit').textContent=Store.lbl(p.lit).t;
  document.getElementById('s-emp').textContent=Store.lbl(p.emp).t;
  document.getElementById('s-nal').textContent=Store.lbl(p.nal).t;
  setTimeout(()=>{
    document.getElementById('b-lit').style.width=p.lit+'%';
    document.getElementById('b-emp').style.width=p.emp+'%';
    document.getElementById('b-nal').style.width=p.nal+'%';
  },200);
  const sl=(id,s)=>{const el=document.getElementById(id);const l=Store.lbl(s);if(el){el.textContent=l.t;el.className='lvl '+l.c;}};
  sl('lv-lit',p.lit);sl('lv-emp',p.emp);sl('lv-nal',p.nal);
  document.getElementById('leg-lit').textContent=Store.lbl(p.lit).t;
  document.getElementById('leg-emp').textContent=Store.lbl(p.emp).t;
  document.getElementById('leg-nal').textContent=Store.lbl(p.nal).t;
  animRadar([p.lit,p.emp,p.nal]);
}

// ── Literasi Lab ─────────────────────────
let litBias=null;
function pickBias(el,v){document.querySelectorAll('#bias-opts .btn').forEach(b=>b.classList.replace('btn-p','btn-g'));el.classList.replace('btn-g','btn-p');litBias=v;}
function lCheckStep(){if((document.getElementById('lq1')?.value||'').length>15){document.getElementById('lsT2').className='step active';document.getElementById('ls-lbl').textContent='Isi Form Analisis';}}
function submitLit(){
  const q1=document.getElementById('lq1').value.trim(),q4=document.getElementById('lq4').value.trim();
  const chks=[...document.querySelectorAll('#pg-literasi input[type=checkbox]:checked')].map(i=>i.value);
  if(q1.length<30){toast('Tulis analisismu di pertanyaan 1 (min 30 karakter)','c');return}
  if(!chks.length){toast('Pilih minimal satu indikator hoaks','c');return}
  if(q4.length<10){toast('Tulis pertanyaan tersisamu di nomor 4','c');return}
  const correct=['no_author','no_meth','cta','no_src','extreme'];
  const cf=chks.filter(c=>correct.includes(c)).length;
  const sc=Math.round((cf/correct.length)*60+(q1.length>100?20:10)+(q4.length>50?20:10));
  const el=document.getElementById('lit-result');
  el.className='result-box show '+(sc>=60?'res-ok':'res-so');
  const bMsg=litBias?`Kamu mengakui bias awal sebagai <strong>${{pro:'pro-game',anti:'anti-game',neutral:'netral',unsure:'tidak yakin'}[litBias]}</strong> — kesadaran ini adalah fondasi literasi nyata.`:'Refleksi bias awal belum kamu lengkapi.';
  el.innerHTML=`<strong>${sc>=60?'✓ Analisis tersimpan — Literasi kamu berkembang!':'○ Analisis tersimpan — Ada ruang untuk eksplorasi lebih dalam.'}</strong><br><br>${cf} dari ${correct.length} indikator hoaks berhasil diidentifikasi. ${bMsg}`;
  Store.up('lit',Math.round(sc/10));
  document.getElementById('lsT1').className='step done';document.getElementById('lsT1').textContent='✓';
  document.getElementById('lsT2').className='step done';document.getElementById('lsT2').textContent='✓';
  document.getElementById('lsT3').className='step active';
  document.getElementById('ls-lbl').textContent='Selesai';
  toast('Sesi Literasi Lab selesai!','t');
  el.scrollIntoView({behavior:'smooth',block:'nearest'});
}
function resetLit(){
  document.getElementById('lq1').value='';document.getElementById('lq4').value='';
  document.querySelectorAll('#pg-literasi input[type=checkbox]').forEach(i=>i.checked=false);
  document.querySelectorAll('#bias-opts .btn').forEach(b=>b.classList.replace('btn-p','btn-g'));
  litBias=null;const r=document.getElementById('lit-result');r.className='result-box';r.innerHTML='';
  document.getElementById('lsT1').className='step active';document.getElementById('lsT1').textContent='1';
  document.getElementById('lsT2').className='step todo';document.getElementById('lsT2').textContent='2';
  document.getElementById('lsT3').className='step todo';document.getElementById('lsT3').textContent='3';
  document.getElementById('ls-lbl').textContent='Baca Artikel';
}

// ── Empathy Simulator ─────────────────────
const CA={
  0:{a:"Argumen menolak pengawasan: Pemerintah yang berkuasa dengan niat baik bisa berganti. Alat pengawasan massal terbukti disalahgunakan untuk menekan oposisi dan aktivis. Privasi adalah menjaga ruang untuk pemikiran bebas.",
     b:"Argumen mendukung pengawasan: Ancaman terorisme itu nyata. Intelijen digital mencegah serangan aktual. Warga patuh hukum tidak menghadapi risiko sebanding dengan risiko serangan teroris."},
  1:{a:"Argumen menolak PHK massal: Di balik efisiensi ada keluarga dan manusia. Janji lapangan kerja baru adalah teori yang terlalu lambat bagi mereka yang dipecat hari ini.",
     b:"Argumen mendukung otomasi: Sejarah membuktikan otomasi meningkatkan standar hidup. Menghambat otomasi berarti memilih stagnansi atas kemajuan masyarakat."},
  2:{a:"Argumen tanggung jawab di penonton: Menuntut influencer bertanggungjawab membuka pintu sensor. Pendekatan tepat adalah literasi media, bukan membungkam kreator.",
     b:"Argumen influencer bertanggung jawab: Mempromosikan standar tidak realistis kepada jutaan anak tidak bisa berlindung di balik 'kebebasan'. Kebebasan butuh tanggung jawab proporsional."}
};
let curDil=0,selPos={},doneDils=new Set();
function goDil(i){document.getElementById('dil-'+curDil).style.display='none';curDil=i;document.getElementById('dil-'+i).style.display='block';document.getElementById('dil-ctr').textContent=(i+1)+' dari 3 Dilema';updDots();window.scrollTo({top:0,behavior:'smooth'});}
function updDots(){document.querySelectorAll('.ddot').forEach((d,i)=>{d.className='ddot'+(i===curDil?' active':doneDils.has(i)?' done':'');});}
function pickPos(di,pos){
  selPos[di]=pos;['a','b'].forEach(p=>document.getElementById('p'+di+p)?.classList.remove('sel-p','sel-t'));
  document.getElementById('p'+di+pos)?.classList.add(pos==='a'?'sel-p':'sel-t');
  setTimeout(()=>{
    const opp=pos==='a'?'b':'a';
    const t=document.getElementById('cnt-txt-'+di),c=document.getElementById('cnt-'+di);
    if(t) t.textContent=CA[di][opp];
    if(c){c.style.display='block';c.style.animation='fadeUp .4s var(--ease)';c.scrollIntoView({behavior:'smooth',block:'nearest'});}
  },350);
}
function cc0(){updCC(0)}function cc1(){updCC(1)}function cc2(){updCC(2)}
function updCC(i){const v=document.getElementById('r'+i)?.value||'';const el=document.getElementById('c'+i);if(el){el.textContent=v.length+' / 150 karakter';el.style.color=v.length>=150?'var(--tl)':'var(--tx3)';}}
function evalResp(i){
  const resp=document.getElementById('r'+i)?.value?.trim()||'';
  if(resp.length<40){toast('Tulis responsmu lebih lengkap (min 40 karakter)','c');return}
  const empW=['memahami','mengakui','setuju','meski','walaupun','valid','perspektif','namun','alasannya','mengerti'];
  const disW=['salah','bodoh','mustahil','tidak masuk akal'];
  const ef=empW.filter(w=>resp.toLowerCase().includes(w)).length;
  const df=disW.filter(w=>resp.toLowerCase().includes(w)).length;
  const el=document.getElementById('g'+i);if(!el) return;
  let cls,lbl,msg;
  if(df>0){cls='grade gr-d show';lbl='Dismissif';msg='Responsmu cenderung menolak tanpa mengakui elemen valid argumen lawan. Empati berarti menunjukkan kamu telah memahami posisi mereka sebelum membalas.';}
  else if(ef>=2&&resp.length>100){cls='grade gr-e show';lbl='Sangat Empatik';msg='Luar biasa! Kamu bisa mengakui sudut pandang lain sambil mempertahankan posisimu dengan logis. Ini adalah fondasi dialog demokratis.';}
  else{cls='grade gr-p show';lbl='Berkembang';msg='Sudah ada upaya memahami, tapi masih bisa diperkuat. Coba akui dulu setidaknya satu poin spesifik dari argumen mereka.';}
  el.className=cls;el.innerHTML=`<strong>Penilaian: ${lbl}</strong><br><span style="font-size:13.5px">${msg}</span>`;
  doneDils.add(i);updDots();Store.up('emp',5);
  if(i<2){setTimeout(()=>{toast('Lanjut ke dilema berikutnya','p');setTimeout(()=>goDil(i+1),1600);},1200);}
  else{toast('Semua dilema selesai! Empatimu berkembang.','t');}
}

// ── Nalar Studio / SOKRA AI ──────────────
const SYSTEM=`Kamu adalah SOKRA — Fasilitator Dialog Sokratik dalam platform LENTERA.
LARANGAN MUTLAK: Jangan pernah memberi jawaban langsung, membenarkan/menyalahkan argumen, atau menutup diskusi.
KEWAJIBAN: Akhiri dengan SATU pertanyaan tajam. Akui argumen siswa dengan empati. Tantang asumsi, bukti, dan implikasinya.
FORMAT: Maks 150 kata. Bahasa Indonesia akademis-informal yang memotivasi siswa untuk berpikir mandiri.`;

const DEMO=[
  `Pandanganmu membuka celah yang menarik.\n\nSering kali argumen yang terasa kuat menyimpan asumsi yang belum kita uji secara eksplisit.\n\n<strong>Pertanyaanku:</strong> Asumsi fundamental apa yang mendasari pendapatmu ini, dan bagaimana jika asumsi itu keliru?`,
  `Ada sesuatu yang berani dari sudut pandangmu.\n\nSebelum diperdalam: bayangkan pihak oposisi terberatmu. <strong>Apa argumen logis terbaik yang bisa mereka ajukan untuk membantahmu?</strong>`,
  `Pemikiranmu menyentuh inti perdebatan panjang para ahli.\n\nNamun, apakah kamu berbicara tentang kecenderungan, atau hukum pasti?\n\n<strong>Tantangan untukmu:</strong> Berikan satu skenario di mana argumenmu justru tidak berlaku, dan apa artinya bagi pendirianmu?`,
  `Argumenmu terstruktur dengan sangat rapi.\n\nNamun, jika prinsip yang sama diterapkan di area lain, hasilnya mungkin mengejutkan.\n\n<strong>Pertanyaanku:</strong> Bukti empiris macam apa yang secara teori mampu membuatmu <em>mengubah</em> posisimu saat ini?`,
];

let chatHist=[],chatInited=false,chatTurns=0,chatTopic='';

function initChat(){
  chatInited=true;
  addMsg('ai','Selamat datang di <strong>Nalar Studio</strong>. Aku SOKRA — aku tidak akan menjawab pertanyaanmu, tapi akan membantumu menajamkan cara berpikirmu.<br><br>Topik apa yang ingin kita bedah hari ini? Lemparkan satu pandangan kuatmu!');
}

function autoH(el){el.style.height='auto';el.style.height=Math.min(el.scrollHeight,140)+'px';}
function ckEnter(e){if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();sendMsg();}}

async function sendMsg(){
  const inp=document.getElementById('cinput');
  const txt=inp?.value?.trim();
  if(!txt||document.getElementById('csend')?.disabled) return;
  addMsg('u',txt);inp.value='';inp.style.height='auto';
  chatHist.push({role:'user',content:txt});
  document.getElementById('csend').disabled=true;
  document.getElementById('thinking').style.display='inline';
  const tid=showTyping();
  try{
    const resp=await callAPI();
    removeTyping(tid);
    addMsg('ai',resp.replace(/\n\n/g,'<br><br>').replace(/\n/g,'<br>').replace(/\*\*(.*?)\*\*/g,'<strong>$1</strong>').replace(/\*(.*?)\*/g,'<em>$1</em>'));
    chatHist.push({role:'ai',content:resp});
    chatTurns++;
    document.getElementById('turn-n').textContent=chatTurns;
    const depths=['—','Dangkal','Cukup','Dalam','Sangat Dalam','Mendalam'];
    document.getElementById('depth-n').textContent=depths[Math.min(chatTurns,5)];
    if(chatTurns%2===0) Store.up('nal',3);
  }catch(err){
    removeTyping(tid);
    addMsg('ai',`<em style="color:var(--cl)">Koneksi API gagal: ${err.message}. Silakan coba lagi.</em>`);
  }finally{
    document.getElementById('csend').disabled=false;
    document.getElementById('thinking').style.display='none';
  }
}

async function callAPI(){
  const apiKey = ""; // API Key otomatis disediakan oleh runtime
  if(!apiKey){
    // Fallback demo jika environment tidak menyediakan key
    await new Promise(r=>setTimeout(r,800+Math.random()*600));
    return DEMO[Math.floor(Math.random()*DEMO.length)];
  }
  
  const sys = chatTopic ? SYSTEM + '\n\nKONTEKS: ' + chatTopic : SYSTEM;
  
  const contents = chatHist.map(m => ({
    role: m.role === 'ai' ? 'model' : 'user',
    parts: [{ text: m.content }]
  }));

  const payload = {
    contents: contents,
    systemInstruction: { parts: [{ text: sys }] },
  };

  const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  });

  if (!res.ok) {
    const e = await res.json().catch(()=>({}));
    throw new Error(e?.error?.message || 'HTTP ' + res.status);
  }
  const data = await res.json();
  return data.candidates?.[0]?.content?.parts?.[0]?.text || '...';
}

function addMsg(role,html){
  const w=document.getElementById('chat-msgs');if(!w) return;
  const d=document.createElement('div');
  d.className='msg '+(role==='u'?'u':'');
  d.innerHTML=`<div class="mav ${role==='u'?'u':'ai'}">${role==='u'?'K':'S'}</div><div class="mbub ${role==='u'?'u':'ai'}"><p>${html}</p></div>`;
  w.appendChild(d);requestAnimationFrame(()=>{w.scrollTop=w.scrollHeight;});
}
function showTyping(){
  const id='t'+Date.now();const w=document.getElementById('chat-msgs');
  const d=document.createElement('div');d.id=id;d.className='msg';
  d.innerHTML=`<div class="mav ai">S</div><div class="mbub ai"><div class="tdots"><div class="tdot"></div><div class="tdot"></div><div class="tdot"></div></div></div>`;
  w?.appendChild(d);requestAnimationFrame(()=>{if(w)w.scrollTop=w.scrollHeight;});return id;
}
function removeTyping(id){document.getElementById(id)?.remove();}
function clearChat(){
  chatHist=[];chatTurns=0;
  document.getElementById('turn-n').textContent='0';
  document.getElementById('depth-n').textContent='—';
  const w=document.getElementById('chat-msgs');if(w)w.innerHTML='';
  addMsg('ai','Sesi direstart. Mari mulai analisis argumen yang baru. Apa pandanganmu?');
  toast('Sesi dialog baru dimulai','p');
}
function setTopic(el,topic){
  document.querySelectorAll('.tchip').forEach(c=>c.classList.remove('on'));
  el.classList.add('on');chatTopic=topic;
  if(topic) toast('Konteks diatur ke topik khusus','p');
}
function insertP(el){
  const t=el.textContent.replace(/^"|"$/g,'').trim();
  const inp=document.getElementById('cinput');
  if(inp){inp.value=t;autoH(inp);inp.focus();}
}

document.addEventListener('DOMContentLoaded',()=>{
  updateApiStatus();
  renderDash();
  loadSettings();
  window.addEventListener('online', ()=>toast('Koneksi internet tersambung','t'));
  window.addEventListener('offline',()=>toast('Koneksi internet terputus','c'));
});
</script>
</body>
</html>
