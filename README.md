[index.html](https://github.com/user-attachments/files/35817498/index.html)
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Ain'Ccessible Gestion">
<meta name="mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#14181C">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="icon" type="image/png" href="/favicon.png">
<title>Ain'Ccessible Gestion</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#14181C;
  --ink-soft:#3A4149;
  --paper:#F6F4EF;
  --paper-raised:#FFFFFF;
  --line:#DDD8CD;
  --rope:#D8511A;
  --rope-dark:#B8440F;
  --safety:#1F5F63;
  --safety-light:#E4F0EE;
  --ok:#2C7A4B;
  --warn:#B8440F;
  --danger:#A3271F;
  --muted:#7A7368;
  --radius:2px;
  --sidebar-w:216px;
}
*{box-sizing:border-box;margin:0;padding:0;}
html,body{height:100%;}
body{
  font-family:'Manrope',-apple-system,system-ui,sans-serif;
  background:var(--paper);
  color:var(--ink);
  -webkit-font-smoothing:antialiased;
  overscroll-behavior-y:none;
}
.mono{font-family:'JetBrains Mono',ui-monospace,monospace;}
button, input, select, textarea{font-family:inherit;font-size:15px;color:inherit;}
button{cursor:pointer;}
a{color:inherit;}

/* ---------- App shell ---------- */
#app{display:flex;min-height:100vh;}

.sidebar{
  width:var(--sidebar-w);
  flex-shrink:0;
  background:var(--ink);
  color:#EDE9E1;
  display:flex;
  flex-direction:column;
  position:sticky;
  top:0;
  height:100vh;
}
.sidebar-brand{
  padding:22px 20px 16px;
  border-bottom:1px solid rgba(255,255,255,.09);
}
.sidebar-brand .name{font-weight:800;font-size:16px;letter-spacing:.2px;line-height:1.25;}
.sidebar-brand .sub{font-size:11.5px;color:#A6ACA1;margin-top:4px;}
.sidebar-nav{flex:1;padding:14px 10px;display:flex;flex-direction:column;gap:2px;overflow-y:auto;}
.nav-item{
  display:flex;align-items:center;gap:10px;
  padding:10px 12px;border-radius:var(--radius);
  background:none;border:none;text-align:left;width:100%;
  color:#C7C2B7;font-weight:600;font-size:14px;
  transition:background .12s,color .12s;
}
.nav-item svg{width:17px;height:17px;flex-shrink:0;opacity:.85;}
/* BADGES-NAV (début) */
.ico{position:relative;display:inline-flex;}
.nav-badge{
  position:absolute;top:-8px;right:-10px;min-width:16px;height:16px;padding:0 4px;border-radius:8px;
  background:#E5322D;color:#fff;font-size:10px;font-weight:800;line-height:1;
  display:none;align-items:center;justify-content:center;box-shadow:0 0 0 2px #14181C;
}
.nav-item.active .nav-badge{box-shadow:0 0 0 2px var(--rope);}
/* BADGES-NAV (fin) */
.nav-item:hover{background:rgba(255,255,255,.06);color:#fff;}
.nav-item.active{background:var(--rope);color:#fff;}
.nav-item.active svg{opacity:1;}
.sidebar-foot{padding:14px;border-top:1px solid rgba(255,255,255,.09);font-size:11px;color:#7C8177;}

.main{flex:1;min-width:0;padding:28px 34px 90px;max-width:1080px;}
.page-head{display:flex;align-items:flex-end;justify-content:space-between;gap:16px;margin-bottom:22px;flex-wrap:wrap;}
.page-head h1{font-size:22px;font-weight:800;letter-spacing:-.2px;}
.page-head p{color:var(--muted);font-size:13.5px;margin-top:3px;}

/* Mobile bottom tabs */
.tabbar{display:none;}
.mobile-settings-fab{display:none;}

/* ---------- Buttons ---------- */
.btn{
  display:inline-flex;align-items:center;gap:6px;
  padding:9px 16px;border-radius:var(--radius);border:1px solid transparent;
  font-weight:700;font-size:13.5px;white-space:nowrap;
  background:var(--ink);color:#fff;
}
.btn:active{transform:translateY(1px);}
.btn.primary{background:var(--rope);}
.btn.outline{background:transparent;border-color:var(--line);color:var(--ink);}
.btn.ghost{background:transparent;color:var(--ink-soft);padding:9px 10px;}
.btn.danger{background:transparent;color:var(--danger);border-color:#E7C9C4;}
.btn.sm{padding:6px 11px;font-size:12.5px;}
.btn:disabled{opacity:.4;cursor:not-allowed;}

/* ---------- Cards / tables ---------- */
.card{background:var(--paper-raised);border:1px solid var(--line);border-radius:var(--radius);}
.card-pad{padding:20px;}
.stat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px;margin-bottom:24px;}
.stat{background:var(--paper-raised);border:1px solid var(--line);padding:16px 18px;border-radius:var(--radius);}
.stat .label{font-size:11.5px;color:var(--muted);font-weight:600;}
.stat .value{font-size:23px;font-weight:800;margin-top:6px;font-family:'JetBrains Mono',monospace;}
.stat .value.rope{color:var(--rope-dark);}
.stat .value.safety{color:var(--safety);}

table{width:100%;border-collapse:collapse;font-size:14px;}
thead th{
  text-align:left;font-size:11px;color:var(--muted);font-weight:700;
  padding:0 12px 8px;border-bottom:1px solid var(--line);
}
tbody td{padding:12px;border-bottom:1px solid var(--line);vertical-align:middle;}
tbody tr:last-child td{border-bottom:none;}
tbody tr.clickable{cursor:pointer;}
tbody tr.clickable:hover{background:#FBFAF7;}
.list-wrap{overflow-x:auto;}

.badge{
  display:inline-flex;align-items:center;gap:5px;
  padding:3px 9px;border-radius:20px;font-size:11.5px;font-weight:700;
}
.badge.grey{background:#EDEAE3;color:var(--ink-soft);}
.badge.orange{background:#FBE6DA;color:var(--rope-dark);}
.badge.green{background:#DCEFE1;color:var(--ok);}
.badge.blue{background:var(--safety-light);color:var(--safety);}
.badge.red{background:#F4DDD9;color:var(--danger);}

.empty{padding:50px 20px;text-align:center;color:var(--muted);}
.empty .big{font-size:15px;color:var(--ink-soft);font-weight:700;margin-bottom:5px;}

/* ---------- Forms ---------- */
.field{margin-bottom:14px;}
.field label{display:block;font-size:12px;font-weight:700;color:var(--ink-soft);margin-bottom:5px;}
.field input, .field select, .field textarea{
  width:100%;padding:9px 11px;border:1px solid var(--line);border-radius:var(--radius);
  background:#fff;
}
.field input:focus, .field select:focus, .field textarea:focus{outline:2px solid var(--rope);outline-offset:-1px;}
.field textarea{resize:vertical;min-height:70px;}
.field-row{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
.field-row3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;}
@media(max-width:640px){.field-row,.field-row3{grid-template-columns:1fr;}}

/* ---------- Modal / drawer ---------- */
.overlay{
  position:fixed;inset:0;background:rgba(20,24,28,.5);z-index:50;
  display:flex;justify-content:flex-end;
}
.overlay.center{justify-content:center;align-items:center;padding:20px;}
.drawer{
  width:min(560px,100%);background:var(--paper);height:100%;overflow-y:auto;
  padding:24px 26px 100px;
  animation:slidein .18s ease-out;
}
.overlay.center .drawer{
  width:min(420px,100%);height:auto;border-radius:var(--radius);
  padding:26px;animation:popin .14s ease-out;
}
@keyframes slidein{from{transform:translateX(24px);opacity:0;}to{transform:translateX(0);opacity:1;}}
@keyframes popin{from{transform:scale(.97);opacity:0;}to{transform:scale(1);opacity:1;}}
.drawer-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;}
.drawer-head h2{font-size:18px;font-weight:800;}
.close-x{background:none;border:none;font-size:20px;color:var(--muted);padding:4px 8px;}
.drawer-actions{display:flex;gap:10px;margin-top:22px;padding-top:18px;border-top:1px solid var(--line);}

.divider{height:1px;background:var(--line);margin:20px 0;}
.section-title{font-size:12px;font-weight:800;color:var(--muted);text-transform:uppercase;letter-spacing:.5px;margin-bottom:10px;}

/* Line items editor */
.li-row{display:grid;grid-template-columns:1fr 60px 90px 70px 30px;gap:8px;align-items:center;margin-bottom:8px;}
.li-row input{padding:7px 9px;font-size:13.5px;}
.li-head{display:grid;grid-template-columns:1fr 60px 90px 70px 30px;gap:8px;font-size:10.5px;color:var(--muted);font-weight:700;margin-bottom:6px;}
@media(max-width:640px){.li-row,.li-head{grid-template-columns:1fr 45px 70px 55px 24px;}}
.li-remove{background:none;border:none;color:var(--danger);font-size:16px;}
.forfait-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:8px;margin-top:10px;}
.forfait-card{border:1px solid var(--line);border-radius:var(--radius);padding:10px 12px;background:#fff;text-align:left;}
.forfait-card:hover{border-color:var(--rope);}
.forfait-card:active{transform:translateY(1px);}
.forfait-card .fd{font-size:12.5px;font-weight:700;line-height:1.3;}
.forfait-card .fp{font-size:12px;color:var(--safety);margin-top:4px;}
.totals-box{margin-top:14px;padding:14px 16px;background:#fff;border:1px solid var(--line);border-radius:var(--radius);}
.totals-box .row{display:flex;justify-content:space-between;font-size:13.5px;padding:4px 0;}
.totals-box .row.grand{font-weight:800;font-size:16px;border-top:1px solid var(--line);margin-top:6px;padding-top:10px;}
.totals-box .row .mono{font-family:'JetBrains Mono',monospace;}

/* Calendar */
.cal-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:16px;}
.cal-nav{display:flex;align-items:center;gap:10px;}
.cal-title{font-weight:800;font-size:16px;min-width:150px;text-align:center;text-transform:capitalize;}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:1px;background:var(--line);border:1px solid var(--line);border-radius:var(--radius);overflow:hidden;}
.cal-dow{background:#EFEBE3;text-align:center;font-size:10.5px;font-weight:700;color:var(--muted);padding:7px 0;}
.cal-cell{background:var(--paper-raised);min-height:88px;padding:6px;position:relative;}
.cal-cell.out{background:#FBFAF7;}
.cal-cell .dnum{font-size:12px;font-weight:700;color:var(--muted);}
.cal-cell.today .dnum{color:#fff;background:var(--rope);width:20px;height:20px;border-radius:50%;display:inline-flex;align-items:center;justify-content:center;}
.cal-evt{
  margin-top:4px;padding:3px 6px;border-radius:3px;font-size:10.5px;font-weight:600;
  background:var(--safety-light);color:var(--safety);cursor:pointer;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;
}
.cal-evt.rope{background:#FBE6DA;color:var(--rope-dark);}
@media(max-width:760px){.cal-cell{min-height:60px;padding:4px;}.cal-evt{font-size:9px;padding:2px 4px;}}

.agenda-list{display:flex;flex-direction:column;gap:10px;margin-top:18px;}
.agenda-item{display:flex;gap:14px;background:var(--paper-raised);border:1px solid var(--line);border-radius:var(--radius);padding:13px 15px;cursor:pointer;}
.agenda-item:hover{border-color:var(--rope);}
.agenda-date{width:52px;flex-shrink:0;text-align:center;}
.agenda-date .d{font-size:19px;font-weight:800;font-family:'JetBrains Mono',monospace;line-height:1;}
.agenda-date .m{font-size:10px;color:var(--muted);text-transform:uppercase;font-weight:700;}
.agenda-body{flex:1;min-width:0;}
.agenda-body .t{font-weight:700;font-size:14px;}
.agenda-body .meta{font-size:12px;color:var(--muted);margin-top:2px;}

/* Toolbar */
.toolbar{display:flex;gap:10px;align-items:center;margin-bottom:16px;flex-wrap:wrap;}
.toolbar input[type=search]{
  padding:8px 12px;border:1px solid var(--line);border-radius:var(--radius);background:#fff;
  min-width:180px;flex:1;
}
.seg{display:flex;border:1px solid var(--line);border-radius:var(--radius);overflow:hidden;}
.seg button{padding:7px 12px;background:#fff;border:none;font-size:12.5px;font-weight:700;color:var(--ink-soft);border-right:1px solid var(--line);}
.seg button:last-child{border-right:none;}
.seg button.active{background:var(--ink);color:#fff;}

/* Print sheet (facture/devis/livre) */
.print-sheet{background:#fff;color:#1a1a1a;max-width:800px;margin:0 auto;padding:46px;position:relative;z-index:0;overflow:hidden;}
/* FILIGRANE-DEVIS (début) */
.watermark-devis{
  position:absolute;top:50%;left:50%;z-index:-1;pointer-events:none;user-select:none;
  transform:translate(-50%,-50%) rotate(-30deg);
  font-family:'Manrope',sans-serif;font-weight:800;font-size:170px;letter-spacing:.04em;
  color:#14181C;opacity:.02;white-space:nowrap;
}
.watermark-devis.is-facture{font-size:118px;}
/* FILIGRANE-DEVIS (fin) */
.ps-top{display:flex;justify-content:space-between;align-items:flex-start;gap:20px;margin-bottom:18px;}
.ps-client{min-width:240px;max-width:300px;border:1px solid #1a1a1a;padding:12px 14px;font-size:13px;line-height:1.55;}
.ps-client .cname{font-size:14px;font-weight:800;margin-bottom:4px;}
.ps-company{font-size:11px;line-height:1.5;}
.ps-company .cname{font-size:17px;font-weight:800;margin-bottom:4px;}
.ps-doc{text-align:right;}
.ps-doc .kind{font-size:22px;font-weight:800;letter-spacing:.3px;}
.ps-doc .num{font-family:'JetBrains Mono',monospace;color:#555;margin-top:2px;font-size:13px;}
.ps-doc .client-num{font-family:'JetBrains Mono',monospace;color:#999;margin-top:2px;font-size:10.5px;}
.ps-meta{display:flex;justify-content:space-between;gap:24px;margin-bottom:16px;font-size:13px;}
.ps-meta .block{line-height:1.6;}
.ps-meta .ps-dates{font-size:11px;}
.ps-meta .ps-dates b{font-size:9px !important;}
.ps-meta .block b{display:block;font-size:10.5px;text-transform:uppercase;color:#888;letter-spacing:.4px;margin-bottom:4px;font-weight:700;}
.ps-table{width:100%;border-collapse:collapse;margin-bottom:14px;font-size:13px;}
.ps-table th{text-align:left;font-size:10.5px;text-transform:uppercase;color:#888;padding:0 8px 8px;border-bottom:2px solid #1a1a1a;letter-spacing:.3px;}
.ps-table td{padding:6px 8px;border-bottom:1px solid #e5e2da;}
.ps-table th:last-child,.ps-table td:last-child{text-align:right;}
.ps-table th:nth-child(2),.ps-table td:nth-child(2),.ps-table th:nth-child(3),.ps-table td:nth-child(3){text-align:right;}
.ps-totals{margin-left:auto;width:260px;font-size:13.5px;}
.ps-totals .row{display:flex;justify-content:space-between;padding:5px 0;}
.ps-totals .row.grand{font-weight:800;font-size:16.5px;border-top:2px solid #1a1a1a;margin-top:6px;padding-top:10px;}
.ps-notes{margin-top:14px;font-size:12.5px;color:#555;line-height:1.5;white-space:pre-wrap;}
.ps-legal{margin-top:16px;padding-top:10px;border-top:1px solid #e5e2da;font-size:10px;color:#888;line-height:1.5;white-space:pre-wrap;}
.ps-bottom{margin-top:auto;padding-top:16px;}
.no-print-bar{max-width:800px;margin:0 auto 16px;display:flex;justify-content:space-between;gap:10px;}
#print-root{display:none;}
@media print{
  body.printing-doc > *:not(#print-root){display:none !important;}
  body.printing-doc #print-root{display:block;}
  .no-print-bar,.sidebar,.tabbar,.mobile-settings-fab{display:none !important;}
  body{background:#fff;margin:0;}
  .print-sheet{padding:0;margin:0;max-width:none;width:100%;box-shadow:none;display:flex;flex-direction:column;min-height:270mm;}
  .main{padding:0;max-width:none;margin:0;}
}
@page{size:A4;margin:12mm 15mm;}

/* Livre de recette table */
.livre-tabs{display:flex;gap:6px;margin-bottom:26px;border-bottom:1px solid var(--line);}
.livre-tab{
  display:inline-flex;align-items:center;gap:9px;
  padding:13px 22px;font-size:15px;font-weight:700;color:var(--muted);
  background:none;border:none;border-bottom:3px solid transparent;margin-bottom:-1px;cursor:pointer;
}
.livre-tab svg{width:17px;height:17px;}
.livre-tab:hover{color:var(--ink);}
.livre-tab.active{color:var(--ink);border-bottom-color:var(--rope);}
.livre-tab.active svg{color:var(--rope);}
.lr-table{font-size:13px;}
.lr-table .amt{font-family:'JetBrains Mono',monospace;text-align:right;}
.lr-total-row td{font-weight:800;background:#FBFAF7;}

/* Toast */
#toast{position:fixed;bottom:22px;left:50%;transform:translateX(-50%);background:var(--ink);color:#fff;
  padding:11px 20px;border-radius:var(--radius);font-size:13.5px;font-weight:600;z-index:200;opacity:0;
  pointer-events:none;transition:opacity .2s,transform .2s;}
#toast.show{opacity:1;transform:translateX(-50%) translateY(-6px);}

/* Scrollbar subtlety */
::-webkit-scrollbar{width:9px;height:9px;}
::-webkit-scrollbar-thumb{background:#00000022;border-radius:6px;}

@media(max-width:900px){
  .sidebar{display:none;}
  .main{padding:18px 16px 90px;}
  .tabbar{
    display:flex;position:fixed;bottom:0;left:0;right:0;background:var(--ink);
    padding:6px 4px calc(6px + env(safe-area-inset-bottom));z-index:40;border-top:1px solid rgba(255,255,255,.08);
  }
  .tabbar button{
    flex:1;background:none;border:none;color:#9CA2A8;display:flex;flex-direction:column;align-items:center;gap:3px;
    padding:6px 2px;font-size:9.5px;font-weight:700;line-height:1.15;
  }
  .tabbar button svg{width:19px;height:19px;}
  .tabbar button.active{color:#fff;}
  .tabbar button.active svg{color:var(--rope);}
  .mobile-settings-fab{
    display:flex;align-items:center;justify-content:center;
    position:fixed;top:calc(14px + env(safe-area-inset-top));right:14px;z-index:41;
    width:36px;height:36px;border-radius:50%;background:var(--ink);color:#EDE9E1;border:none;
  }
  .mobile-settings-fab svg{width:17px;height:17px;}
}
</style>
</head>
<body>
<div id="toast"></div>
<div id="app"></div>

<script>
/* ============================================================
   EVEREST GESTION — Planning / Devis / Factures / Livre de recette
   Application autonome, stockage localStorage, aucune dépendance.
   ============================================================ */

const LOGO2_DATA_URL = 'data:image/png;base64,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';
const LOGO_DATA_URL = 'data:image/png;base64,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';
const APP_VERSION = '2026-10-06.4';
const STORE_KEY = 'everest-gestion-v1';
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2,8);
const todayISO = () => new Date().toISOString().slice(0,10);

function normalizeDB(data){
  if(!data.catalogue) data.catalogue = [];
  if(!data.fournitures) data.fournitures = [];
  if(data.settings){
    const st = data.settings;
    if(st.retardDelayValue==null) st.retardDelayValue = 1;
    if(!st.retardDelayUnit) st.retardDelayUnit = 'mois';
    if(st.devisBrouillonDelayValue==null) st.devisBrouillonDelayValue = 7;
    if(!st.devisBrouillonDelayUnit) st.devisBrouillonDelayUnit = 'jours';
    if(st.factureBrouillonDelayValue==null) st.factureBrouillonDelayValue = 7;
    if(!st.factureBrouillonDelayUnit) st.factureBrouillonDelayUnit = 'jours';
  }
  return data;
}
function loadDB(){
  let raw = localStorage.getItem(STORE_KEY);
  if(raw){
    try{
      const data = JSON.parse(raw);
      return normalizeDB(data);
    }catch(e){}
  }
  return {
    settings:{
      companyName:"Ain'Ccessible",
      siret:'', address:'', zipCity:'', phone:'', email:'', website:'everest-travaux.com',
      iban:'', bic:'', apeCode:'', rcs:'', legalForm:'Micro-entreprise',
      tvaDefault:20, tvaApplicable:true,
      devisPrefix:'D', facturePrefix:'F',
      devisCounter:1, factureCounter:1, counterYear:new Date().getFullYear(),
      paymentTerms:'Paiement à réception de facture. En cas de retard, pénalités au taux légal en vigueur + indemnité forfaitaire de recouvrement de 40€ (art. L441-10 C.com).',
      devisValidityDays:30,
      retardDelayValue:1,
      retardDelayUnit:'mois',
      devisBrouillonDelayValue:7,
      devisBrouillonDelayUnit:'jours',
      factureBrouillonDelayValue:7,
      factureBrouillonDelayUnit:'jours',
      legalMentions:''
    },
    clients:[],
    devis:[],
    factures:[],
    planning:[],
    catalogue:[],
    fournitures:[]
  };
}
function saveDB(){
  localStorage.setItem(STORE_KEY, JSON.stringify(DB));
  clearTimeout(saveDB._t);
  saveDB._t = setTimeout(()=>pushToServer(), 500);
  updateNavBadges();
}
let DB = loadDB();

/* ---- Synchronisation multi-appareils (fonction Netlify + Netlify Blobs) ----
   Un seul entrepôt partagé pour ce site : tous les appareils qui ouvrent
   cette même appli déployée se synchronisent automatiquement, sans clé
   à copier. */
const SYNC_URL = '/api/gestion-data';
let SERVER_UPDATED_AT = 0;
let SYNC_STATUS = 'init'; // init | ok | offline | error

function setSyncStatus(status){
  SYNC_STATUS = status;
  const el = document.getElementById('sync-status');
  if(el) el.textContent = syncStatusLabel();
  const el2 = document.getElementById('sync-status-settings');
  if(el2) el2.textContent = syncStatusLabel();
}
function syncStatusLabel(){
  const map = {
    init:['⏳','Connexion…'],
    ok:['🟢','Synchronisé'],
    offline:['⚪','Hors ligne'],
    error:['🟠','Erreur de sync'],
  };
  const [dot,label] = map[SYNC_STATUS] || map.init;
  return `${dot} ${label}`;
}

async function pushToServer(){
  try{
    const res = await fetch(SYNC_URL, {
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body: JSON.stringify(DB)
    });
    if(res.ok){
      const json = await res.json();
      SERVER_UPDATED_AT = json.updatedAt;
      setSyncStatus('ok');
    } else { setSyncStatus('error'); }
  }catch(e){ setSyncStatus('offline'); }
}

async function pullFromServer(){
  try{
    const res = await fetch(SYNC_URL);
    if(!res.ok){ setSyncStatus('error'); return; }
    const json = await res.json();
    if(json.data && json.updatedAt && json.updatedAt > SERVER_UPDATED_AT){
      SERVER_UPDATED_AT = json.updatedAt;
      if(!openDrawer && ROUTE!=='devis-detail'){
        DB = normalizeDB(json.data);
        localStorage.setItem(STORE_KEY, JSON.stringify(DB));
        render();
        toast('Données mises à jour');
      }
    }
    setSyncStatus('ok');
  }catch(e){ setSyncStatus('offline'); }
}


function toast(msg){
  const t=document.getElementById('toast');
  t.textContent=msg; t.classList.add('show');
  clearTimeout(toast._h);
  toast._h=setTimeout(()=>t.classList.remove('show'),2200);
}

function eur(n){
  n = Number(n)||0;
  return n.toLocaleString('fr-FR',{minimumFractionDigits:2,maximumFractionDigits:2}) + ' €';
}
function fmtDate(iso){
  if(!iso) return '—';
  const d = new Date(iso+'T00:00:00');
  return d.toLocaleDateString('fr-FR',{day:'2-digit',month:'2-digit',year:'numeric'});
}
function fmtDateLong(iso){
  if(!iso) return '—';
  const d = new Date(iso+'T00:00:00');
  return d.toLocaleDateString('fr-FR',{day:'2-digit',month:'long',year:'numeric'});
}
function esc(s){ return (s==null?'':String(s)).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

function ensureYearCounters(){
  const y = new Date().getFullYear();
  if(DB.settings.counterYear !== y){
    DB.settings.counterYear = y;
    DB.settings.devisCounter = 1;
    DB.settings.factureCounter = 1;
    saveDB();
  }
}
function nextDevisNumber(){
  ensureYearCounters();
  const n = DB.settings.devisCounter;
  DB.settings.devisCounter++; saveDB();
  return `${DB.settings.devisPrefix}-${DB.settings.counterYear}-${String(n).padStart(3,'0')}`;
}
function nextFactureNumber(){
  ensureYearCounters();
  const n = DB.settings.factureCounter;
  DB.settings.factureCounter++; saveDB();
  return `${DB.settings.facturePrefix}-${DB.settings.counterYear}-${String(n).padStart(3,'0')}`;
}

function computeTotals(items, tvaApplicable){
  let ht=0, tva=0;
  (items||[]).forEach(it=>{
    const lineHt = (Number(it.qty)||0) * (Number(it.unitPrice)||0);
    ht += lineHt;
    if(tvaApplicable) tva += lineHt * ((Number(it.tva)||0)/100);
  });
  return { ht, tva, ttc: ht+tva };
}

function clientDisplayName(c){
  if(!c) return '—';
  const full = `${c.nom||''} ${c.prenom||''}`.trim();
  return (c.raisonSociale && c.raisonSociale.trim()) || full || 'Client sans nom';
}
function clientName(id){
  const c = DB.clients.find(c=>c.id===id);
  return clientDisplayName(c);
}
function clientById(id){ return DB.clients.find(c=>c.id===id); }
function mapsLink(address){
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address)}`;
}
function printFileName(kind, doc){
  const label = kind==='devis' ? 'Devis' : 'Facture';
  return `${DB.settings.companyName || "Ain'Ccessible"} ${label} ${doc.number}`;
}
function clientDocNumber(kind, doc){
  const list = (kind==='devis' ? DB.devis : DB.factures)
    .filter(d=>d.clientId===doc.clientId)
    .sort((a,b)=> (a.date+a.number).localeCompare(b.date+b.number) || (a.id===doc.id?-1:1));
  const idx = list.findIndex(d=>d.id===doc.id);
  return String(idx>=0 ? idx+1 : list.length+1).padStart(3,'0');
}

/* ============================================================
   ROUTER / STATE
   ============================================================ */
let ROUTE = 'dashboard';
let CAL_MONTH = new Date(); CAL_MONTH.setDate(1);
let openDrawer = null; // {type, data}

const ICONS = {
  dashboard:`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="9" rx="1"/><rect x="14" y="3" width="7" height="5" rx="1"/><rect x="14" y="12" width="7" height="9" rx="1"/><rect x="3" y="16" width="7" height="5" rx="1"/></svg>`,
  planning:`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="4" width="18" height="17" rx="2"/><path d="M3 9h18M8 2v4M16 2v4"/></svg>`,
  devis:`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6M9 13h6M9 17h6"/></svg>`,
  factures:`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 2h13l3 3v17H4z"/><path d="M9 8h6M9 12h6M9 16h4"/></svg>`,
  livre:`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>`,
  clients:`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87M16 3.13a4 4 0 0 1 0 7.75"/></svg>`,
  settings:`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>`,
  plus:`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M12 5v14M5 12h14"/></svg>`,
  print:`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 9V2h12v7M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"/><rect x="6" y="14" width="12" height="8"/></svg>`,
};

const NAV = [
  {id:'dashboard', label:"Tableau de bord"},
  {id:'planning', label:'Planning'},
  {id:'devis', label:'Devis'},
  {id:'factures', label:'Factures'},
  {id:'livre', label:'Livre de recettes'},
  {id:'clients', label:'Clients'},
  {id:'settings', label:'Paramètres'},
];

function go(route){ ROUTE = route; openDrawer=null; render(); window.scrollTo(0,0); }

/* ============================================================
   RENDER: SHELL
   ============================================================ */
function render(){
  const app = document.getElementById('app');
  app.innerHTML = `
    <aside class="sidebar">
      <div class="sidebar-brand">
        <div class="name">${esc(DB.settings.companyName || "Ain'Ccessible")}</div>
        <div class="sub">Gestion d'activité</div>
      </div>
      <nav class="sidebar-nav">
        ${NAV.map(n=>`<button class="nav-item ${ROUTE===n.id?'active':''}" data-nav="${n.id}"><span class="ico">${ICONS[n.id]}${navBadgeHTML(n.id)}</span>${n.label}</button>`).join('')}
      </nav>
      <div class="sidebar-foot"><span id="sync-status">${syncStatusLabel()}</span></div>
    </aside>
    <main class="main" id="main"></main>
    <nav class="tabbar">
      ${['dashboard','planning','devis','factures','livre'].map(id=>{
        const n = NAV.find(x=>x.id===id);
        const tabLabel = id==='livre' ? 'Archive<br>Recette' : n.label.split(' ')[0];
        return `<button class="${ROUTE===id?'active':''}" data-nav="${id}"><span class="ico">${ICONS[id]}${navBadgeHTML(id)}</span><span>${tabLabel}</span></button>`;
      }).join('')}
      <button class="${ROUTE==='clients'?'active':''}" data-nav="clients">${ICONS.clients}<span>Contact</span></button>
    </nav>
    <button class="mobile-settings-fab" data-nav="settings" aria-label="Paramètres">${ICONS.settings}</button>
  `;
  app.querySelectorAll('[data-nav]').forEach(b=>b.onclick=()=>go(b.dataset.nav));
  renderMain();
  if(openDrawer) renderDrawer(); else closeDrawerDOM();
}

let DETAIL_DEVIS_ID = null;
function renderMain(){
  const main = document.getElementById('main');
  try{
    if(ROUTE==='dashboard') main.innerHTML = viewDashboard();
    else if(ROUTE==='planning') main.innerHTML = viewPlanning();
    else if(ROUTE==='devis') main.innerHTML = viewDevisList();
    else if(ROUTE==='factures') main.innerHTML = viewFacturesList();
    else if(ROUTE==='livre') main.innerHTML = viewLivre();
    else if(ROUTE==='clients') main.innerHTML = viewClients();
    else if(ROUTE==='settings') main.innerHTML = viewSettings();
    else if(ROUTE==='devis-detail'){
      const d = DB.devis.find(x=>x.id===DETAIL_DEVIS_ID);
      if(d){ main.innerHTML = printableDocHTML('devis', d); bindPrintableEvents('devis', d); }
      else { ROUTE = 'devis'; main.innerHTML = viewDevisList(); }
    }
  }catch(e){
    main.innerHTML = `<div class="card card-pad" style="border-color:var(--danger);">
      <div style="font-weight:800;color:var(--danger);margin-bottom:8px;">Erreur d'affichage</div>
      <div style="font-size:13px;color:var(--ink-soft);white-space:pre-wrap;font-family:'JetBrains Mono',monospace;">${esc(e.message)}\n\n${esc((e.stack||'').slice(0,600))}</div>
    </div>`;
    return;
  }
  bindMainEvents();
}

/* ============================================================
   DASHBOARD
   ============================================================ */
function viewDashboard(){
  const now = new Date();
  const ym = now.toISOString().slice(0,7);
  const caMois = DB.factures.filter(f=>f.status==='payee' && f.paymentDate && f.paymentDate.slice(0,7)===ym)
    .reduce((s,f)=>s+computeTotals(f.items, f.tvaApplicable).ttc,0);
  const devisEnAttente = DB.devis.filter(d=>d.status==='envoye').length;
  const facturesImpayees = DB.factures.filter(f=>f.status==='envoyee' || f.status==='retard');
  const montantImpaye = facturesImpayees.reduce((s,f)=>s+computeTotals(f.items,f.tvaApplicable).ttc,0);
  const todayStr = todayISO();
  const prochains = DB.planning.filter(e=>e.date>=todayStr).sort((a,b)=>a.date.localeCompare(b.date)).slice(0,5);

  return `
    <div class="page-head">
      <div><h1>Tableau de bord</h1><p>${fmtDateLong(todayISO())}</p></div>
    </div>
    <div class="stat-grid">
      <div class="stat"><div class="label">Encaissé ce mois-ci</div><div class="value safety">${eur(caMois)}</div></div>
      <div class="stat"><div class="label">Devis en attente</div><div class="value">${devisEnAttente}</div></div>
      <div class="stat"><div class="label">Factures impayées</div><div class="value rope">${eur(montantImpaye)}</div></div>
      <div class="stat"><div class="label">Interventions à venir</div><div class="value">${DB.planning.filter(e=>e.date>=todayStr).length}</div></div>
    </div>

    <div class="section-title">Prochaines interventions</div>
    ${prochains.length ? `<div class="agenda-list">${prochains.map(e=>agendaItemHTML(e)).join('')}</div>`
      : emptyHTML('Rien de prévu','Ajoutez un événement depuis le Planning.')}

    <div class="divider"></div>
    <div class="section-title">Factures en attente de paiement</div>
    ${facturesImpayees.length ? `<div class="list-wrap"><table><thead><tr><th>N°</th><th>Client</th><th>Échéance</th><th>Montant</th><th>Statut</th></tr></thead><tbody>
      ${facturesImpayees.slice(0,6).map(f=>{
        const t=computeTotals(f.items,f.tvaApplicable);
        return `<tr class="clickable" data-open-facture="${f.id}">
          <td class="mono">${esc(f.number)}</td><td>${esc(clientName(f.clientId))}</td>
          <td>${fmtDate(f.dueDate)}</td><td class="mono">${eur(t.ttc)}</td>
          <td>${statusBadge('facture',f.status)}</td></tr>`;
      }).join('')}
    </tbody></table></div>` : emptyHTML('Aucune facture impayée','Tout est réglé, bien joué.')}
  `;
}

function agendaItemHTML(e){
  const d = new Date(e.date+'T00:00:00');
  return `<div class="agenda-item" data-open-event="${e.id}">
    <div class="agenda-date">
      <div class="d">${String(d.getDate()).padStart(2,'0')}</div>
      <div class="m">${d.toLocaleDateString('fr-FR',{month:'short'}).replace('.','')}</div>
    </div>
    <div class="agenda-body">
      <div class="t">${esc(e.title)}</div>
      <div class="meta">${e.clientId?esc(clientName(e.clientId)):''}${e.location?(e.clientId?' · ':'')+esc(e.location):''}${e.phone?(e.clientId||e.location?' · ':'')+esc(e.phone):''}${(!e.clientId&&!e.location&&!e.phone)?'Aucun détail':''}</div>
    </div>
  </div>`;
}

function emptyHTML(big, small){
  return `<div class="card"><div class="empty"><div class="big">${esc(big)}</div><div>${esc(small)}</div></div></div>`;
}

function statusBadge(kind, status){
  const map = {
    devis:{brouillon:['Brouillon','grey'],envoye:['Envoyé','blue'],accepte:['Accepté','green'],refuse:['Refusé','red']},
    facture:{brouillon:['Brouillon','grey'],envoyee:['Envoyée','blue'],payee:['Payée','green'],retard:['En retard','red']},
  };
  const [label,color] = (map[kind] && map[kind][status]) || [status,'grey'];
  return `<span class="badge ${color}">${label}</span>`;
}

/* ============================================================
   PLANNING
   ============================================================ */
let PLANNING_VIEW = 'calendrier';

function viewPlanning(){
  return `
    <div class="page-head">
      <div><h1>Planning</h1><p>Chantiers et interventions</p></div>
      <button class="btn primary" data-new-event>${ICONS.plus} Nouvel événement</button>
    </div>
    <div class="toolbar">
      <div class="seg">
        <button class="${PLANNING_VIEW==='calendrier'?'active':''}" data-pview="calendrier">Calendrier</button>
        <button class="${PLANNING_VIEW==='liste'?'active':''}" data-pview="liste">Liste</button>
      </div>
    </div>
    ${PLANNING_VIEW==='calendrier' ? calendarHTML() : planningListHTML()}
  `;
}

function calendarHTML(){
  const y = CAL_MONTH.getFullYear(), m = CAL_MONTH.getMonth();
  const first = new Date(y,m,1);
  const startOffset = (first.getDay()+6)%7; // lundi=0
  const daysInMonth = new Date(y,m+1,0).getDate();
  const daysInPrev = new Date(y,m,0).getDate();
  const cells = [];
  for(let i=startOffset-1;i>=0;i--) cells.push({d:daysInPrev-i, out:true, iso:null});
  for(let d=1; d<=daysInMonth; d++){
    const iso = `${y}-${String(m+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    cells.push({d, out:false, iso});
  }
  while(cells.length % 7 !== 0) cells.push({d:cells.length, out:true, iso:null});
  const todayStr = todayISO();
  const dows = ['Lun','Mar','Mer','Jeu','Ven','Sam','Dim'];

  return `
    <div class="cal-head">
      <div class="cal-title">${CAL_MONTH.toLocaleDateString('fr-FR',{month:'long',year:'numeric'})}</div>
      <div class="cal-nav">
        <button class="btn outline sm" data-cal="prev">←</button>
        <button class="btn outline sm" data-cal="today">Aujourd'hui</button>
        <button class="btn outline sm" data-cal="next">→</button>
      </div>
    </div>
    <div class="cal-grid">
      ${dows.map(d=>`<div class="cal-dow">${d}</div>`).join('')}
      ${cells.map(c=>{
        if(c.out) return `<div class="cal-cell out"></div>`;
        const evts = DB.planning.filter(e=>e.date===c.iso).sort((a,b)=>a.title.localeCompare(b.title));
        return `<div class="cal-cell ${c.iso===todayStr?'today':''}" data-day="${c.iso}">
          <div class="dnum">${c.d}</div>
          ${evts.slice(0,3).map(e=>`<div class="cal-evt ${e.clientId?'rope':''}" data-open-event="${e.id}">${esc(e.title)}</div>`).join('')}
          ${evts.length>3?`<div style="font-size:10px;color:var(--muted);margin-top:2px;">+${evts.length-3}</div>`:''}
        </div>`;
      }).join('')}
    </div>
  `;
}

function planningListHTML(){
  const sorted = [...DB.planning].sort((a,b)=>a.date.localeCompare(b.date));
  if(!sorted.length) return emptyHTML('Aucun événement','Créez votre premier rendez-vous ou chantier.');
  return `<div class="agenda-list">${sorted.map(e=>agendaItemHTML(e)).join('')}</div>`;
}

/* ============================================================
   CLIENTS
   ============================================================ */
function viewClients(){
  const rows = [...DB.clients].sort((a,b)=>clientDisplayName(a).localeCompare(clientDisplayName(b)));
  return `
    <div class="page-head">
      <div><h1>Contact</h1><p>${DB.clients.length} client${DB.clients.length>1?'s':''}</p></div>
      <button class="btn primary" data-new-client>${ICONS.plus} Nouveau client</button>
    </div>
    ${rows.length ? `<div class="card list-wrap"><table><thead><tr><th>Nom</th><th>Contact</th><th>Adresse</th><th></th></tr></thead><tbody>
      ${rows.map(c=>`<tr class="clickable" data-open-client="${c.id}">
        <td><b>${esc(clientDisplayName(c))}</b>${c.raisonSociale && (c.prenom||c.nom) ? `<div style="font-size:12px;color:var(--muted);">${esc(`${c.nom||''} ${c.prenom||''}`.trim())}</div>` : ''}</td>
        <td>${esc(c.email||'')}${c.phone?'<br>'+esc(c.phone):''}</td>
        <td>${esc(c.address||'')} ${esc(c.zipCity||'')}</td>
        <td style="text-align:right;color:var(--muted);">→</td>
      </tr>`).join('')}
    </tbody></table></div>` : emptyHTML('Aucun client','Ajoutez vos clients pour créer devis et factures.')}
  `;
}

/* ============================================================
   DEVIS — LIST
   ============================================================ */
let DEVIS_FILTER = 'tous';
function viewDevisList(){
  // Les devis déjà transformés en facture quittent cette liste (ils restent dans l'Archive)
  const active = DB.devis.filter(d=>!DB.factures.some(f=>f.devisId===d.id));
  const hiddenCount = DB.devis.length - active.length;
  let rows = [...active];
  if(DEVIS_FILTER!=='tous') rows = rows.filter(d=>d.status===DEVIS_FILTER);
  rows.sort((a,b)=>b.date.localeCompare(a.date));
  return `
    <div class="page-head">
      <div><h1>Devis</h1><p>${active.length} devis au total${hiddenCount?` · ${hiddenCount} déjà facturé${hiddenCount>1?'s':''} (voir Archive)`:''}</p></div>
      <button class="btn primary" data-new-devis>${ICONS.plus} Nouveau devis</button>
    </div>
    <div class="toolbar">
      <div class="seg">
        ${['tous','brouillon','envoye','accepte','refuse'].map(s=>`<button class="${DEVIS_FILTER===s?'active':''}" data-devisfilter="${s}">${s==='tous'?'Tous':statusLabel('devis',s)}</button>`).join('')}
      </div>
    </div>
    ${rows.length ? `<div class="card list-wrap"><table><thead><tr><th>N°</th><th>Client</th><th>Date</th><th>Montant TTC</th><th>Statut</th></tr></thead><tbody>
      ${rows.map(d=>{
        const t = computeTotals(d.items, d.tvaApplicable);
        return `<tr class="clickable" data-open-devis="${d.id}">
          <td class="mono">${esc(d.number)}</td><td>${esc(clientName(d.clientId))}</td>
          <td>${fmtDate(d.date)}</td><td class="mono">${eur(t.ttc)}</td>
          <td>${statusBadge('devis',d.status)}</td></tr>`;
      }).join('')}
    </tbody></table></div>` : emptyHTML('Aucun devis', DEVIS_FILTER==='tous' ? 'Créez votre premier devis.' : 'Aucun devis avec ce statut.')}
  `;
}
function statusLabel(kind,s){
  const map = {devis:{brouillon:'Brouillon',envoye:'Envoyé',accepte:'Accepté',refuse:'Refusé'},
    facture:{brouillon:'Brouillon',envoyee:'Envoyée',payee:'Payée',retard:'En retard'}};
  return (map[kind]&&map[kind][s]) || s;
}

/* ============================================================
   FACTURES — LIST
   ============================================================ */
let FACTURE_FILTER = 'tous';
function viewFacturesList(){
  let rows = [...DB.factures];
  if(FACTURE_FILTER!=='tous') rows = rows.filter(f=>f.status===FACTURE_FILTER);
  rows.sort((a,b)=>b.date.localeCompare(a.date));
  return `
    <div class="page-head">
      <div><h1>Factures</h1><p>${DB.factures.length} facture${DB.factures.length>1?'s':''} au total</p></div>
      <button class="btn primary" data-new-facture>${ICONS.plus} Nouvelle facture</button>
    </div>
    <div class="toolbar">
      <div class="seg">
        ${['tous','brouillon','envoyee','payee','retard'].map(s=>`<button class="${FACTURE_FILTER===s?'active':''}" data-facturefilter="${s}">${s==='tous'?'Tous':statusLabel('facture',s)}</button>`).join('')}
      </div>
    </div>
    ${rows.length ? `<div class="card list-wrap"><table><thead><tr><th>N°</th><th>Client</th><th>Date</th><th>Échéance</th><th>Montant TTC</th><th>Statut</th></tr></thead><tbody>
      ${rows.map(f=>{
        const t = computeTotals(f.items, f.tvaApplicable);
        return `<tr class="clickable" data-open-facture="${f.id}">
          <td class="mono">${esc(f.number)}</td><td>${esc(clientName(f.clientId))}</td>
          <td>${fmtDate(f.date)}</td><td>${fmtDate(f.dueDate)}</td><td class="mono">${eur(t.ttc)}</td>
          <td>${statusBadge('facture',f.status)}</td></tr>`;
      }).join('')}
    </tbody></table></div>` : emptyHTML('Aucune facture', FACTURE_FILTER==='tous' ? 'Créez une facture ou transformez un devis accepté.' : 'Aucune facture avec ce statut.')}
  `;
}

/* ============================================================
   LIVRE DE RECETTES
   ============================================================ */
let LIVRE_TAB = 'archive';

function viewLivre(){
  return `
    <div class="page-head">
      <div><h1>Livre de recettes</h1><p>Archive des documents et registre des encaissements</p></div>
    </div>
    <div class="livre-tabs">
      <button class="livre-tab ${LIVRE_TAB==='archive'?'active':''}" data-livre-tab="archive">${ICONS.livre}Archive</button>
      <button class="livre-tab ${LIVRE_TAB==='recette'?'active':''}" data-livre-tab="recette">${ICONS.dashboard}Recette</button>
      <button class="livre-tab ${LIVRE_TAB==='annee'?'active':''}" data-livre-tab="annee">${ICONS.planning}Année</button>
    </div>
    ${LIVRE_TAB==='archive' ? viewArchive() : LIVRE_TAB==='recette' ? viewRecette() : viewAnnee()}
  `;
}

let ARCHIVE_SHOW_DEVIS = true;
let ARCHIVE_SHOW_FACTURE = true;

function viewArchive(){
  return `
    <div style="display:flex;align-items:flex-end;gap:28px;margin-bottom:18px;flex-wrap:wrap;">
      <div class="field" style="margin-bottom:0;flex:2;min-width:180px;"><label>N° de facture ou devis</label><input id="archive-num-input" placeholder="Ex. F-2026-009"></div>
      <div class="field" style="margin-bottom:0;flex:1;min-width:150px;"><label>Date</label><input id="archive-date-input" type="date"></div>
      <div style="display:flex;gap:8px;">
        <button class="btn ${ARCHIVE_SHOW_DEVIS?'primary':'outline'} sm" data-archive-toggle="devis" type="button">Devis</button>
        <button class="btn ${ARCHIVE_SHOW_FACTURE?'primary':'outline'} sm" data-archive-toggle="facture" type="button">Facture</button>
      </div>
    </div>
    <div id="archive-results"></div>
  `;
}

function archiveDocsList(){
  const devisDocs = DB.devis.map(d=>({kind:'devis', doc:d, number:d.number, date:d.date, clientId:d.clientId, totals:computeTotals(d.items,d.tvaApplicable)}));
  const factureDocs = DB.factures.map(f=>({kind:'facture', doc:f, number:f.number, date:f.date, clientId:f.clientId, totals:computeTotals(f.items,f.tvaApplicable)}));
  return [...devisDocs, ...factureDocs].sort((a,b)=>b.date.localeCompare(a.date));
}

function renderArchiveResults(){
  const numInput = document.getElementById('archive-num-input');
  const dateInput = document.getElementById('archive-date-input');
  const numQuery = (numInput ? numInput.value : '').trim().toLowerCase();
  const dateQuery = dateInput ? dateInput.value : '';
  let results = archiveDocsList();
  if(numQuery) results = results.filter(r=>r.number.toLowerCase().includes(numQuery));
  if(dateQuery) results = results.filter(r=>r.date===dateQuery);
  results = results.filter(r=>(r.kind==='devis' && ARCHIVE_SHOW_DEVIS) || (r.kind==='facture' && ARCHIVE_SHOW_FACTURE));

  const container = document.getElementById('archive-results');
  if(!container) return;
  container.innerHTML = results.length ? `<div class="card list-wrap"><table><thead><tr>
      <th>Type</th><th>N°</th><th>Client</th><th>Date</th><th>Montant TTC</th><th>Statut</th>
    </tr></thead><tbody>
      ${results.map(r=>`<tr class="clickable" data-archive-open="${r.kind}:${r.doc.id}">
        <td>${r.kind==='devis'?'<span class="badge grey">Devis</span>':'<span class="badge blue">Facture</span>'}</td>
        <td class="mono">${esc(r.number)}</td>
        <td>${esc(clientName(r.clientId))}</td>
        <td>${fmtDate(r.date)}</td>
        <td class="mono">${eur(r.totals.ttc)}</td>
        <td>${statusBadge(r.kind, r.doc.status)}</td>
      </tr>`).join('')}
    </tbody></table></div>`
    : emptyHTML('Aucun résultat', 'Essaie un autre numéro ou une autre date.');

  container.querySelectorAll('[data-archive-open]').forEach(el=>{
    el.onclick = ()=>{
      const [kind,id] = el.dataset.archiveOpen.split(':');
      if(kind==='devis') openDevisDetail(id); else openFactureDetail(id);
    };
  });
}

function viewRecette(){
  const all = [...DB.factures].sort((a,b)=>b.date.localeCompare(a.date));
  const rowsHTML = all.map(f=>{
    const t = computeTotals(f.items, f.tvaApplicable);
    return `<tr class="clickable" data-open-facture="${f.id}">
      <td>${esc(clientName(f.clientId))}</td>
      <td class="mono">${esc(f.number)}</td>
      <td>${esc(f.objet || (f.items[0]&&f.items[0].desc) || '—')}</td>
      <td>${f.status==='payee' ? fmtDate(f.paymentDate||f.date) : '—'}</td>
      <td>${f.status==='payee' ? esc(paymentMethodLabel(f.paymentMethod)) : '—'}</td>
      <td class="amt">${eur(t.ttc)}</td>
    </tr>`;
  }).join('');
  const totalEncaisse = DB.factures.filter(f=>f.status==='payee').reduce((s,f)=>s+computeTotals(f.items,f.tvaApplicable).ttc,0);

  return `
    <div style="display:flex;justify-content:flex-end;gap:8px;margin-bottom:18px;">
      <button class="btn outline" data-export-csv>Export CSV</button>
      <button class="btn primary" data-print-livre>${ICONS.print} Imprimer / PDF</button>
    </div>
    <div class="stat-grid" style="grid-template-columns:repeat(auto-fit,minmax(200px,1fr));">
      <div class="stat"><div class="label">Total encaissé</div><div class="value safety">${eur(totalEncaisse)}</div></div>
      <div class="stat"><div class="label">Nombre de factures</div><div class="value">${all.length}</div></div>
    </div>
    ${all.length ? `<div class="card list-wrap"><table class="lr-table"><thead><tr>
      <th>Client</th><th>N° facture</th><th>Nature des travaux</th><th>Date de paiement</th><th>Mode de paiement</th><th style="text-align:right;">Montant</th>
    </tr></thead><tbody>${rowsHTML}</tbody></table></div>`
      : emptyHTML('Aucune facture', 'Les factures que tu crées apparaîtront ici.')}
  `;
}
let ANNEE_SELECTED = null;

function getAvailableYears(){
  const years = new Set();
  DB.factures.forEach(f=>{ if(f.status==='payee' && f.paymentDate) years.add(f.paymentDate.slice(0,4)); });
  [...DB.devis, ...DB.factures].forEach(d=>{ if(d.date) years.add(d.date.slice(0,4)); });
  years.add(String(new Date().getFullYear()));
  return [...years].sort((a,b)=>b.localeCompare(a));
}

let ANNEE_MONTH = null;
const MONTH_NAMES = ['Janvier','Février','Mars','Avril','Mai','Juin','Juillet','Août','Septembre','Octobre','Novembre','Décembre'];

function encaisseParMois(year){
  const totals = Array(12).fill(0);
  DB.factures.forEach(f=>{
    if(f.status!=='payee' || !f.paymentDate) return;
    if(f.paymentDate.slice(0,4)!==year) return;
    const m = parseInt(f.paymentDate.slice(5,7),10)-1;
    if(m>=0 && m<12) totals[m] += computeTotals(f.items, f.tvaApplicable).ttc;
  });
  return totals;
}

// Documents émis dans le mois et envoyés (= hors brouillon)
function monthDocs(year, monthIdx){
  const prefix = `${year}-${String(monthIdx+1).padStart(2,'0')}`;
  const inMonth = d => (d.date||'').startsWith(prefix) && d.status!=='brouillon';
  const byDate = (a,b)=>a.date.localeCompare(b.date);
  const sentDevis = DB.devis.filter(inMonth).sort(byDate);
  const factures = DB.factures.filter(inMonth).sort(byDate);
  const sum = list => list.reduce((acc,d)=>acc+computeTotals(d.items,d.tvaApplicable).ttc,0);
  const refuses = sentDevis.filter(d=>d.status==='refuse');
  const devis = sentDevis.filter(d=>d.status!=='refuse');
  return {devis, factures, refuses, totalDevis:sum(devis), totalFactures:sum(factures), totalRefuses:sum(refuses)};
}

function viewAnnee(){
  if(!ANNEE_SELECTED) ANNEE_SELECTED = String(new Date().getFullYear());
  if(ANNEE_MONTH!==null) return viewMois();
  const years = getAvailableYears();
  const monthlyTotals = encaisseParMois(ANNEE_SELECTED);
  const totalBrut = monthlyTotals.reduce((a,b)=>a+b,0);
  const refusesParMois = MONTH_NAMES.map((_,i)=>monthDocs(ANNEE_SELECTED, i).refuses.length);
  const totalRefuses = refusesParMois.reduce((a,b)=>a+b,0);

  return `
    <div class="field" style="max-width:160px;margin-bottom:20px;">
      <label>Année</label>
      <select id="annee-select">${years.map(y=>`<option value="${y}" ${y===ANNEE_SELECTED?'selected':''}>${y}</option>`).join('')}</select>
    </div>
    <p style="font-size:13px;color:var(--muted);margin:-6px 0 14px;">Clique sur un mois pour voir le détail et l'imprimer.</p>
    <div class="card list-wrap"><table class="lr-table"><thead><tr>
      <th>Mois</th>
      <th style="text-align:right;">Montant avant cotisation (25%)</th>
      <th style="text-align:right;">Montant net (-25%)</th>
      <th style="text-align:right;">Devis refusés</th>
    </tr></thead><tbody>
      ${MONTH_NAMES.map((name,i)=>`<tr class="clickable" data-annee-month="${i}"><td><b>${name}</b></td><td class="amt">${eur(monthlyTotals[i])}</td><td class="amt">${eur(monthlyTotals[i]*0.75)}</td><td class="amt">${refusesParMois[i]||'—'}</td></tr>`).join('')}
      <tr class="lr-total-row"><td>Total</td><td class="amt">${eur(totalBrut)}</td><td class="amt">${eur(totalBrut*0.75)}</td><td class="amt">${totalRefuses}</td></tr>
    </tbody></table></div>
  `;
}

function monthDocsTable(kind, list, emptyLabel){
  if(!list.length) return `<div class="card"><div class="empty" style="padding:22px;">${kind==='devis' ? 'Aucun '+(emptyLabel||'devis envoyé') : 'Aucune facture envoyée'} ce mois-ci.</div></div>`;
  return `<div class="card list-wrap"><table><thead><tr><th>N°</th><th>Client</th><th>Date</th><th>Montant TTC</th><th>Statut</th></tr></thead><tbody>
    ${list.map(d=>`<tr class="clickable" data-open-${kind}="${d.id}">
      <td class="mono">${esc(d.number)}</td><td>${esc(clientName(d.clientId))}</td>
      <td>${fmtDate(d.date)}</td><td class="mono">${eur(computeTotals(d.items,d.tvaApplicable).ttc)}</td>
      <td>${statusBadge(kind, d.status)}</td></tr>`).join('')}
  </tbody></table></div>`;
}

function viewMois(){
  const i = ANNEE_MONTH;
  const docs = monthDocs(ANNEE_SELECTED, i);
  const enc = encaisseParMois(ANNEE_SELECTED)[i];
  return `
    <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:18px;">
      <button class="btn ghost" data-annee-back type="button">← Retour à l'année</button>
      <button class="btn primary" data-print-mois type="button">${ICONS.print} Imprimer / PDF</button>
    </div>
    <h2 style="margin:0 0 16px;font-size:20px;font-weight:800;">${MONTH_NAMES[i]} ${ANNEE_SELECTED}</h2>
    <div class="stat-grid" style="grid-template-columns:repeat(auto-fit,minmax(200px,1fr));">
      <div class="stat"><div class="label">Devis envoyés</div><div class="value">${docs.devis.length}</div><div style="font-size:12px;color:var(--muted);margin-top:4px;">${eur(docs.totalDevis)} TTC</div></div>
      <div class="stat"><div class="label">Devis refusés</div><div class="value" style="color:var(--danger);">${docs.refuses.length}</div><div style="font-size:12px;color:var(--muted);margin-top:4px;">${eur(docs.totalRefuses)} TTC</div></div>
      <div class="stat"><div class="label">Factures envoyées</div><div class="value">${docs.factures.length}</div><div style="font-size:12px;color:var(--muted);margin-top:4px;">${eur(docs.totalFactures)} TTC</div></div>
      <div class="stat"><div class="label">Encaissé dans le mois</div><div class="value safety">${eur(enc)}</div><div style="font-size:12px;color:var(--muted);margin-top:4px;">${eur(enc*0.75)} après 25 %</div></div>
    </div>
    <div class="section-title">Devis envoyés</div>
    ${monthDocsTable('devis', docs.devis)}
    <div class="section-title" style="margin-top:24px;color:var(--danger);">Devis refusés</div>
    ${monthDocsTable('devis', docs.refuses, 'devis refusé')}
    <div class="section-title" style="margin-top:24px;">Factures envoyées</div>
    ${monthDocsTable('facture', docs.factures)}
  `;
}

function printMois(){
  const s = DB.settings;
  const i = ANNEE_MONTH;
  const docs = monthDocs(ANNEE_SELECTED, i);
  const enc = encaisseParMois(ANNEE_SELECTED)[i];
  const label = `${MONTH_NAMES[i]} ${ANNEE_SELECTED}`;
  const rows = (list, kind) => list.length ? list.map(d=>`<tr><td>${esc(d.number)}</td><td>${esc(clientName(d.clientId))}</td><td>${fmtDate(d.date)}</td><td>${esc(statusLabel(kind,d.status))}</td><td style="text-align:right;">${eur(computeTotals(d.items,d.tvaApplicable).ttc)}</td></tr>`).join('')
    : `<tr><td colspan="5" style="color:#999;">Aucun</td></tr>`;
  const table = (title, list, total, kind) => `
    <h2>${title} (${list.length})</h2>
    <table><thead><tr><th>N°</th><th>Client</th><th>Date</th><th>Statut</th><th style="text-align:right;">Montant TTC</th></tr></thead>
    <tbody>${rows(list,kind)}</tbody>
    <tfoot><tr><td colspan="4">Total</td><td style="text-align:right;">${eur(total)}</td></tr></tfoot></table>`;

  printHTMLDocument(`${s.companyName || "Ain'Ccessible"} Archive ${label}`, `
  <h1>Archive — ${esc(label)}</h1>
  <div class="sub">${esc(s.companyName)}${s.siret?' — SIRET : '+esc(s.siret):''} — Édité le ${fmtDateLong(todayISO())}</div>
  <div class="quota">
    <div><span>Devis envoyés</span><b>${docs.devis.length}</b><small>${eur(docs.totalDevis)} TTC</small></div>
    <div><span>Devis refusés</span><b>${docs.refuses.length}</b><small>${eur(docs.totalRefuses)} TTC</small></div>
    <div><span>Factures envoyées</span><b>${docs.factures.length}</b><small>${eur(docs.totalFactures)} TTC</small></div>
    <div><span>Encaissé dans le mois</span><b>${eur(enc)}</b><small>${eur(enc*0.75)} après 25 %</small></div>
  </div>
  ${table('Devis envoyés', docs.devis, docs.totalDevis, 'devis')}
  ${table('Devis refusés', docs.refuses, docs.totalRefuses, 'devis')}
  ${table('Factures envoyées', docs.factures, docs.totalFactures, 'facture')}`);
}

function paymentMethodLabel(m){
  return {virement:'Virement',cb:'Carte bancaire',cheque:'Chèque',especes:'Espèces',autre:'Autre'}[m] || '—';
}

/* ============================================================
   SETTINGS
   ============================================================ */
function viewSettings(){
  const s = DB.settings;
  return `
    <div class="page-head"><div><h1>Paramètres</h1><p>Informations de l'entreprise et préférences</p></div></div>

    <div class="card card-pad" style="margin-bottom:18px;">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
        <div class="section-title" style="margin-bottom:0;">Synchronisation entre appareils</div>
        <span id="sync-status-settings" class="badge grey">${syncStatusLabel()}</span>
      </div>
      <p style="font-size:13px;color:var(--muted);margin-bottom:12px;">Automatique — Mac, téléphone et tablette partagent les mêmes données dès qu'ils ouvrent cette appli déployée. Rien à configurer.</p>
      <button class="btn outline" data-sync-now type="button">Synchroniser maintenant</button>
    </div>

    <div class="card card-pad" style="margin-bottom:18px;">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
        <div class="section-title" style="margin-bottom:0;">Rappels</div>
      </div>
      <p style="font-size:13px;color:var(--muted);margin-bottom:12px;">Une facture envoyée passe automatiquement en « retard » après le premier délai. Un devis ou une facture laissé en brouillon est signalé après son délai. Le nombre apparaît en rouge sur l'icône Factures / Devis du menu.</p>
      <div class="field-row">
        <div class="field"><label>Délai avant retard (factures)</label><input id="st-retardDelayValue" type="number" min="1" value="${s.retardDelayValue}"></div>
        <div class="field"><label>Unité</label>
          <select id="st-retardDelayUnit">
            ${['minutes','heures','jours','semaines','mois'].map(u=>`<option value="${u}" ${s.retardDelayUnit===u?'selected':''}>${u}</option>`).join('')}
          </select>
        </div>
      </div>
      <div class="field-row">
        <div class="field"><label>Signaler un devis en brouillon après</label><input id="st-devisBrouillonDelayValue" type="number" min="1" value="${s.devisBrouillonDelayValue}"></div>
        <div class="field"><label>Unité</label>
          <select id="st-devisBrouillonDelayUnit">
            ${['minutes','heures','jours','semaines','mois'].map(u=>`<option value="${u}" ${s.devisBrouillonDelayUnit===u?'selected':''}>${u}</option>`).join('')}
          </select>
        </div>
      </div>
      <div class="field-row">
        <div class="field"><label>Signaler une facture en brouillon après</label><input id="st-factureBrouillonDelayValue" type="number" min="1" value="${s.factureBrouillonDelayValue}"></div>
        <div class="field"><label>Unité</label>
          <select id="st-factureBrouillonDelayUnit">
            ${['minutes','heures','jours','semaines','mois'].map(u=>`<option value="${u}" ${s.factureBrouillonDelayUnit===u?'selected':''}>${u}</option>`).join('')}
          </select>
        </div>
      </div>
    </div>

    <div class="card card-pad" style="margin-bottom:18px;">
      <div class="section-title">Entreprise</div>
      <div class="field-row">
        <div class="field"><label>Nom de l'entreprise</label><input id="st-companyName" value="${esc(s.companyName)}"></div>
        <div class="field"><label>Forme juridique</label><input id="st-legalForm" value="${esc(s.legalForm)}"></div>
      </div>
      <div class="field"><label>Adresse</label><input id="st-address" value="${esc(s.address)}" placeholder="N° et rue"></div>
      <div class="field-row">
        <div class="field"><label>Code postal / Ville</label><input id="st-zipCity" value="${esc(s.zipCity)}"></div>
        <div class="field"><label>SIRET</label><input id="st-siret" value="${esc(s.siret)}"></div>
      </div>
      <div class="field-row">
        <div class="field"><label>Téléphone</label><input id="st-phone" value="${esc(s.phone)}"></div>
        <div class="field"><label>Email</label><input id="st-email" value="${esc(s.email)}"></div>
      </div>
      <div class="field-row">
        <div class="field"><label>Site web</label><input id="st-website" value="${esc(s.website)}"></div>
        <div class="field"><label>Code APE/NAF</label><input id="st-apeCode" value="${esc(s.apeCode)}"></div>
      </div>
      <div class="field-row">
        <div class="field"><label>RCS / RM (si applicable)</label><input id="st-rcs" value="${esc(s.rcs)}"></div>
        <div class="field"><label></label></div>
      </div>
    </div>

    <div class="card card-pad" style="margin-bottom:18px;">
      <div class="section-title">Facturation</div>
      <div class="field">
        <label><input type="checkbox" id="st-tvaApplicable" ${s.tvaApplicable?'checked':''} style="width:auto;margin-right:8px;">Assujetti à la TVA</label>
      </div>
      <div class="field-row">
        <div class="field"><label>Taux de TVA par défaut (%)</label><input id="st-tvaDefault" type="number" step="0.1" value="${s.tvaDefault}"></div>
        <div class="field"><label>Validité des devis (jours)</label><input id="st-devisValidityDays" type="number" value="${s.devisValidityDays}"></div>
      </div>
      <div class="field-row">
        <div class="field"><label>Préfixe numéro devis</label><input id="st-devisPrefix" value="${esc(s.devisPrefix)}"></div>
        <div class="field"><label>Préfixe numéro facture</label><input id="st-facturePrefix" value="${esc(s.facturePrefix)}"></div>
      </div>
      <div class="field"><label>IBAN</label><input id="st-iban" value="${esc(s.iban)}"></div>
      <div class="field"><label>BIC</label><input id="st-bic" value="${esc(s.bic)}"></div>
      <div class="field"><label>Conditions de paiement / pénalités (imprimé sur les factures)</label><textarea id="st-paymentTerms">${esc(s.paymentTerms)}</textarea></div>
      <div class="field"><label>Mentions légales complémentaires (optionnel)</label><textarea id="st-legalMentions" placeholder="Ex. Dispensé d'immatriculation au RCS et au RM, TVA non applicable art. 293B du CGI, etc.">${esc(s.legalMentions)}</textarea></div>
    </div>

    <div class="card card-pad" style="margin-bottom:18px;">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
        <div class="section-title" style="margin-bottom:0;">Catalogue de prestations</div>
        <button class="btn outline sm" data-new-catalogue type="button">${ICONS.plus} Ajouter</button>
      </div>
      <p style="font-size:13px;color:var(--muted);margin-bottom:12px;">Ces désignations et montants sont proposés automatiquement dans les lignes des devis et factures.</p>
      ${DB.catalogue.length ? `<div class="list-wrap"><table><thead><tr><th>Désignation</th><th>Prix U. HT</th><th></th></tr></thead><tbody>
        ${DB.catalogue.map(it=>`<tr>
          <td>${esc(it.desc)}${it.comment?`<div style="font-size:12px;color:var(--muted);font-style:italic;white-space:pre-wrap;">${esc(it.comment)}</div>`:''}</td>
          <td class="mono">${eur(it.price)}</td>
          <td style="text-align:right;white-space:nowrap;">
            <button class="btn ghost sm" data-edit-catalogue="${it.id}" type="button">Modifier</button>
            <button class="btn ghost sm" data-delete-catalogue="${it.id}" type="button" style="color:var(--danger);">Suppr.</button>
          </td>
        </tr>`).join('')}
      </tbody></table></div>` : `<p style="font-size:13px;color:var(--muted);">Aucune prestation enregistrée.</p>`}
    </div>

    <div class="card card-pad" style="margin-bottom:18px;">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
        <div class="section-title" style="margin-bottom:0;">Catalogue de fournitures</div>
        <button class="btn outline sm" data-new-fourniture type="button">${ICONS.plus} Ajouter</button>
      </div>
      <p style="font-size:13px;color:var(--muted);margin-bottom:12px;">Séparé du catalogue de prestations — utile pour facturer les fournitures à part de la main d'œuvre.</p>
      ${DB.fournitures.length ? `<div class="list-wrap"><table><thead><tr><th>Désignation</th><th>Prix vente HT</th><th>Achat / Marge</th><th></th></tr></thead><tbody>
        ${DB.fournitures.map(it=>`<tr>
          <td>${esc(it.desc)}${it.comment?`<div style="font-size:12px;color:var(--muted);font-style:italic;white-space:pre-wrap;">${esc(it.comment)}</div>`:''}</td>
          <td class="mono">${eur(it.price)}</td>
          <td class="mono" style="font-size:12px;color:var(--muted);">${it.buyPrice!=null?eur(it.buyPrice):'—'} · +${it.marginPercent!=null?it.marginPercent:0}%</td>
          <td style="text-align:right;white-space:nowrap;">
            <button class="btn ghost sm" data-edit-fourniture="${it.id}" type="button">Modifier</button>
            <button class="btn ghost sm" data-delete-fourniture="${it.id}" type="button" style="color:var(--danger);">Suppr.</button>
          </td>
        </tr>`).join('')}
      </tbody></table></div>` : `<p style="font-size:13px;color:var(--muted);">Aucune fourniture enregistrée.</p>`}
    </div>

    <div class="card card-pad" style="margin-bottom:18px;">
      <div class="section-title">Sauvegarde</div>
      <p style="font-size:13px;color:var(--muted);margin-bottom:12px;">Toutes les données (clients, devis, factures, planning) sont stockées uniquement sur cet appareil, dans ce navigateur. Exportez régulièrement une sauvegarde.</p>
      <div style="display:flex;gap:10px;flex-wrap:wrap;">
        <button class="btn outline" data-export-json>Exporter une sauvegarde (JSON)</button>
        <label class="btn outline" style="position:relative;overflow:hidden;">
          Importer une sauvegarde
          <input type="file" accept="application/json" id="import-file" style="position:absolute;inset:0;opacity:0;cursor:pointer;">
        </label>
      </div>
    </div>

    <button class="btn primary" data-save-settings>Enregistrer les paramètres</button>
    <p style="font-size:12px;color:var(--muted);margin-top:18px;">Version de l'appli : <span class="mono">${APP_VERSION}</span></p>
  `;
}

/* ============================================================
   MAIN EVENTS BINDING
   ============================================================ */
function bindMainEvents(){
  const main = document.getElementById('main');

  main.querySelectorAll('[data-open-event]').forEach(el=>el.onclick=()=>{
    const ev = DB.planning.find(x=>x.id===el.dataset.openEvent);
    openDrawer = {type:'event', data:ev};
    render();
  });
  main.querySelectorAll('[data-new-event]').forEach(el=>el.onclick=()=>{
    openDrawer = {type:'event', data:null};
    render();
  });
  main.querySelectorAll('[data-day]').forEach(el=>{
    el.addEventListener('dblclick',()=>{
      openDrawer = {type:'event', data:null, presetDate:el.dataset.day};
      render();
    });
  });
  main.querySelectorAll('[data-pview]').forEach(el=>el.onclick=()=>{ PLANNING_VIEW=el.dataset.pview; renderMain(); });
  main.querySelectorAll('[data-cal]').forEach(el=>el.onclick=()=>{
    if(el.dataset.cal==='prev') CAL_MONTH.setMonth(CAL_MONTH.getMonth()-1);
    else if(el.dataset.cal==='next') CAL_MONTH.setMonth(CAL_MONTH.getMonth()+1);
    else { CAL_MONTH = new Date(); CAL_MONTH.setDate(1); }
    renderMain();
  });

  main.querySelectorAll('[data-open-client]').forEach(el=>el.onclick=()=>{
    openDrawer = {type:'client', data: DB.clients.find(c=>c.id===el.dataset.openClient)};
    render();
  });
  main.querySelectorAll('[data-new-client]').forEach(el=>el.onclick=()=>{ openDrawer={type:'client',data:null}; render(); });

  main.querySelectorAll('[data-devisfilter]').forEach(el=>el.onclick=()=>{ DEVIS_FILTER=el.dataset.devisfilter; renderMain(); });
  main.querySelectorAll('[data-facturefilter]').forEach(el=>el.onclick=()=>{ FACTURE_FILTER=el.dataset.facturefilter; renderMain(); });

  main.querySelectorAll('[data-open-devis]').forEach(el=>el.onclick=()=>{
    ROUTE='devis-detail'; openDevisDetail(el.dataset.openDevis);
  });
  main.querySelectorAll('[data-new-devis]').forEach(el=>el.onclick=()=>{ openDrawer={type:'devis',data:null}; render(); });

  main.querySelectorAll('[data-open-facture]').forEach(el=>el.onclick=()=>{
    openFactureDetail(el.dataset.openFacture);
  });
  main.querySelectorAll('[data-new-facture]').forEach(el=>el.onclick=()=>{ openDrawer={type:'facture',data:null}; render(); });

  main.querySelectorAll('[data-new-catalogue]').forEach(el=>el.onclick=()=>{ openDrawer={type:'catalogue',data:null}; render(); });
  main.querySelectorAll('[data-edit-catalogue]').forEach(el=>el.onclick=()=>{
    openDrawer = {type:'catalogue', data: DB.catalogue.find(x=>x.id===el.dataset.editCatalogue)};
    render();
  });
  main.querySelectorAll('[data-delete-catalogue]').forEach(el=>el.onclick=()=>{
    DB.catalogue = DB.catalogue.filter(x=>x.id!==el.dataset.deleteCatalogue);
    saveDB(); toast('Prestation supprimée'); renderMain();
  });

  main.querySelectorAll('[data-new-fourniture]').forEach(el=>el.onclick=()=>{ openDrawer={type:'fourniture',data:null}; render(); });
  main.querySelectorAll('[data-edit-fourniture]').forEach(el=>el.onclick=()=>{
    openDrawer = {type:'fourniture', data: DB.fournitures.find(x=>x.id===el.dataset.editFourniture)};
    render();
  });
  main.querySelectorAll('[data-delete-fourniture]').forEach(el=>el.onclick=()=>{
    DB.fournitures = DB.fournitures.filter(x=>x.id!==el.dataset.deleteFourniture);
    saveDB(); toast('Fourniture supprimée'); renderMain();
  });

  const printBtn = main.querySelector('[data-print-livre]');
  if(printBtn) printBtn.onclick = ()=>printLivre();
  const csvBtn = main.querySelector('[data-export-csv]');
  if(csvBtn) csvBtn.onclick = ()=>exportLivreCSV();

  main.querySelectorAll('[data-livre-tab]').forEach(el=>el.onclick=()=>{ LIVRE_TAB=el.dataset.livreTab; ANNEE_MONTH=null; renderMain(); });
  main.querySelectorAll('[data-annee-month]').forEach(el=>el.onclick=()=>{ ANNEE_MONTH=parseInt(el.dataset.anneeMonth,10); renderMain(); });
  const anneeBack = main.querySelector('[data-annee-back]');
  if(anneeBack) anneeBack.onclick = ()=>{ ANNEE_MONTH=null; renderMain(); };
  const printMoisBtn = main.querySelector('[data-print-mois]');
  if(printMoisBtn) printMoisBtn.onclick = printMois;
  const anneeSelect = main.querySelector('#annee-select');
  if(anneeSelect) anneeSelect.onchange = ()=>{ ANNEE_SELECTED = anneeSelect.value; renderMain(); };
  main.querySelectorAll('[data-archive-toggle]').forEach(el=>el.onclick=()=>{
    const which = el.dataset.archiveToggle;
    if(which==='devis'){
      if(ARCHIVE_SHOW_DEVIS && !ARCHIVE_SHOW_FACTURE) return; // garde au moins un type actif
      ARCHIVE_SHOW_DEVIS = !ARCHIVE_SHOW_DEVIS;
    } else {
      if(ARCHIVE_SHOW_FACTURE && !ARCHIVE_SHOW_DEVIS) return;
      ARCHIVE_SHOW_FACTURE = !ARCHIVE_SHOW_FACTURE;
    }
    renderMain();
  });
  const archiveNumInput = main.querySelector('#archive-num-input');
  const archiveDateInput = main.querySelector('#archive-date-input');
  if(archiveNumInput || archiveDateInput){
    if(archiveNumInput) archiveNumInput.oninput = renderArchiveResults;
    if(archiveDateInput) archiveDateInput.oninput = renderArchiveResults;
    renderArchiveResults();
  }

  const saveSettingsBtn = main.querySelector('[data-save-settings]');
  if(saveSettingsBtn) saveSettingsBtn.onclick = saveSettingsForm;
  const exportJsonBtn = main.querySelector('[data-export-json]');
  if(exportJsonBtn) exportJsonBtn.onclick = exportBackup;
  const importFile = main.querySelector('#import-file');
  if(importFile) importFile.onchange = importBackup;

  const syncNowBtn = main.querySelector('[data-sync-now]');
  if(syncNowBtn) syncNowBtn.onclick = async ()=>{ await pushToServer(); await pullFromServer(); toast('Synchronisé'); };

}

function saveSettingsForm(){
  const g = id => document.getElementById(id);
  const s = DB.settings;
  s.companyName = g('st-companyName').value.trim();
  s.legalForm = g('st-legalForm').value.trim();
  s.address = g('st-address').value.trim();
  s.zipCity = g('st-zipCity').value.trim();
  s.siret = g('st-siret').value.trim();
  s.phone = g('st-phone').value.trim();
  s.email = g('st-email').value.trim();
  s.website = g('st-website').value.trim();
  s.apeCode = g('st-apeCode').value.trim();
  s.rcs = g('st-rcs').value.trim();
  s.tvaApplicable = g('st-tvaApplicable').checked;
  s.tvaDefault = parseFloat(g('st-tvaDefault').value)||0;
  s.devisValidityDays = parseInt(g('st-devisValidityDays').value)||30;
  s.retardDelayValue = parseFloat(g('st-retardDelayValue').value)||1;
  s.retardDelayUnit = g('st-retardDelayUnit').value;
  s.devisBrouillonDelayValue = parseFloat(g('st-devisBrouillonDelayValue').value)||7;
  s.devisBrouillonDelayUnit = g('st-devisBrouillonDelayUnit').value;
  s.factureBrouillonDelayValue = parseFloat(g('st-factureBrouillonDelayValue').value)||7;
  s.factureBrouillonDelayUnit = g('st-factureBrouillonDelayUnit').value;
  s.devisPrefix = g('st-devisPrefix').value.trim()||'D';
  s.facturePrefix = g('st-facturePrefix').value.trim()||'F';
  s.iban = g('st-iban').value.trim();
  s.bic = g('st-bic').value.trim();
  s.paymentTerms = g('st-paymentTerms').value;
  s.legalMentions = g('st-legalMentions').value;
  saveDB();
  toast('Paramètres enregistrés');
}

function exportBackup(){
  const blob = new Blob([JSON.stringify(DB,null,2)], {type:'application/json'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = `everest-gestion-sauvegarde-${todayISO()}.json`;
  a.click(); URL.revokeObjectURL(url);
  toast('Sauvegarde exportée');
}
function importBackup(e){
  const file = e.target.files[0]; if(!file) return;
  const reader = new FileReader();
  reader.onload = ()=>{
    try{
      const data = JSON.parse(reader.result);
      if(!data.settings || !data.clients) throw new Error('format invalide');
      DB = data; saveDB(); toast('Sauvegarde importée'); render();
    }catch(err){ toast('Fichier invalide'); }
  };
  reader.readAsText(file);
}

function exportLivreCSV(){
  const payees = DB.factures.filter(f=>f.status==='payee').sort((a,b)=>(a.paymentDate||a.date).localeCompare(b.paymentDate||b.date));
  let rows = [['#','Date encaissement','N° facture','Client','Désignation','Mode de règlement','Montant TTC']];
  payees.forEach((f,i)=>{
    const t = computeTotals(f.items, f.tvaApplicable);
    rows.push([i+1, fmtDate(f.paymentDate||f.date), f.number, clientName(f.clientId),
      (f.items[0]&&f.items[0].desc)||'', paymentMethodLabel(f.paymentMethod), t.ttc.toFixed(2).replace('.',',')]);
  });
  const csv = rows.map(r=>r.map(c=>`"${String(c).replace(/"/g,'""')}"`).join(';')).join('\n');
  const blob = new Blob(['\ufeff'+csv], {type:'text/csv;charset=utf-8;'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a'); a.href=url; a.download=`livre-de-recettes-${todayISO()}.csv`; a.click();
  URL.revokeObjectURL(url);
}

/* ============================================================
   DRAWERS (event, client, devis-edit, facture-edit)
   ============================================================ */
function closeDrawerDOM(){
  const ex = document.getElementById('drawer-overlay');
  if(ex) ex.remove();
}
function renderDrawer(){
  closeDrawerDOM();
  const ov = document.createElement('div');
  ov.id = 'drawer-overlay';
  ov.className = 'overlay' + (openDrawer.type==='confirm' ? ' center' : '');
  ov.innerHTML = drawerContent();
  document.body.appendChild(ov);
  ov.addEventListener('mousedown', e=>{ if(e.target===ov){ openDrawer=null; render(); } });
  bindDrawerEvents();
}
function drawerContent(){
  if(openDrawer.type==='event') return eventDrawerHTML(openDrawer.data);
  if(openDrawer.type==='client') return clientDrawerHTML(openDrawer.data);
  if(openDrawer.type==='devis') return devisFormDrawerHTML(openDrawer.data);
  if(openDrawer.type==='facture') return factureFormDrawerHTML(openDrawer.data);
  if(openDrawer.type==='catalogue') return catalogueDrawerHTML(openDrawer.data);
  if(openDrawer.type==='fourniture') return fournitureDrawerHTML(openDrawer.data);
  return '';
}

/* ---- Catalogue drawer ---- */
function catalogueDrawerHTML(it){
  const isNew = !it;
  return `<div class="drawer">
    <div class="drawer-head"><h2>${isNew?'Nouvelle prestation':'Modifier la prestation'}</h2><button class="close-x" data-close>✕</button></div>
    <div class="field"><label>Désignation</label><input id="ct-desc" value="${esc(it?it.desc:'')}" placeholder="Ex. Nettoyage de façade"></div>
    <div class="field"><label>Prix unitaire HT</label><input id="ct-price" type="number" step="0.01" value="${it&&it.price!=null?it.price:''}"></div>
    <div class="field"><label>Commentaire (optionnel, affiché en gris italique sous la désignation)</label><textarea id="ct-comment" placeholder="Ex. Nettoyage haute pression, accès par cordes inclus">${esc(it?it.comment:'')}</textarea></div>
    <div class="drawer-actions">
      <button class="btn primary" data-save-catalogue>Enregistrer</button>
      <button class="btn outline" data-close>Annuler</button>
      ${!isNew?`<button class="btn danger" data-delete-catalogue-item="${it.id}" style="margin-left:auto;">Supprimer</button>`:''}
    </div>
  </div>`;
}
function fournitureDrawerHTML(it){
  const isNew = !it;
  const buyPrice = it&&it.buyPrice!=null ? it.buyPrice : '';
  const margin = it&&it.marginPercent!=null ? it.marginPercent : '';
  return `<div class="drawer">
    <div class="drawer-head"><h2>${isNew?'Nouvelle fourniture':'Modifier la fourniture'}</h2><button class="close-x" data-close>✕</button></div>
    <div class="field"><label>Désignation</label><input id="fn-desc" value="${esc(it?it.desc:'')}" placeholder="Ex. Silicone, mastic, peinture..."></div>
    <div class="field-row">
      <div class="field"><label>Prix d'achat HT</label><input id="fn-buyprice" type="number" step="0.01" value="${buyPrice}"></div>
      <div class="field"><label>Marge (%)</label><input id="fn-margin" type="number" step="0.1" value="${margin}"></div>
    </div>
    <div class="totals-box" style="margin-top:0;margin-bottom:14px;">
      <div class="row grand"><span>Prix de vente HT</span><span class="mono" id="fn-sellprice-display">${eur(it&&it.price!=null?it.price:0)}</span></div>
    </div>
    <p style="font-size:12px;color:var(--muted);margin-top:-8px;margin-bottom:14px;">Seul le prix de vente apparaît sur les devis et factures — le prix d'achat et la marge restent internes.</p>
    <div class="field"><label>Commentaire (optionnel, affiché en gris italique sous la désignation)</label><textarea id="fn-comment" placeholder="Ex. Prix au litre">${esc(it?it.comment:'')}</textarea></div>
    <div class="drawer-actions">
      <button class="btn primary" data-save-fourniture>Enregistrer</button>
      <button class="btn outline" data-close>Annuler</button>
      ${!isNew?`<button class="btn danger" data-delete-fourniture-item="${it.id}" style="margin-left:auto;">Supprimer</button>`:''}
    </div>
  </div>`;
}

/* ---- Event drawer ---- */
function eventDrawerHTML(ev){
  const isNew = !ev;
  const date = ev ? ev.date : (openDrawer.presetDate || todayISO());
  return `<div class="drawer">
    <div class="drawer-head"><h2>${isNew?"Nouvel événement":"Modifier l'événement"}</h2><button class="close-x" data-close>✕</button></div>
    <div class="field"><label>Titre</label><input id="ev-title" value="${esc(ev?ev.title:'')}" placeholder="Ex. Intervention façade — Immeuble Rivoli"></div>
    <div class="field-row">
      <div class="field"><label>Date</label><input id="ev-date" type="date" value="${date}"></div>
      <div class="field"><label>Client (optionnel)</label>
        <select id="ev-client"><option value="">—</option>${DB.clients.map(c=>`<option value="${c.id}" ${ev&&ev.clientId===c.id?'selected':''}>${esc(clientDisplayName(c))}</option>`).join('')}</select>
      </div>
    </div>
    <div class="field"><label>Téléphone</label><input id="ev-phone" type="tel" value="${esc(ev?ev.phone:'')}"></div>
    <div class="field">
      <label>Lieu</label>
      <input id="ev-location" value="${esc(ev?ev.location:'')}">
      <button type="button" class="btn outline sm" data-maps-for="ev-location" style="margin-top:6px;">📍 Voir sur Google Maps</button>
    </div>
    <div class="field"><label>Notes</label><textarea id="ev-notes">${esc(ev?ev.notes:'')}</textarea></div>
    <div class="drawer-actions">
      <button class="btn primary" data-save-event>Enregistrer</button>
      <button class="btn outline" data-close>Annuler</button>
      ${!isNew?`<button class="btn danger" data-delete-event="${ev.id}" style="margin-left:auto;">Supprimer</button>`:''}
    </div>
  </div>`;
}

/* ---- Client drawer ---- */
function clientDrawerHTML(c){
  const isNew = !c;
  return `<div class="drawer">
    <div class="drawer-head"><h2>${isNew?'Nouveau client':'Fiche client'}</h2><button class="close-x" data-close>✕</button></div>
    <div class="field-row">
      <div class="field"><label>Nom</label><input id="cl-nom" value="${esc(c?c.nom:'')}"></div>
      <div class="field"><label>Prénom</label><input id="cl-prenom" value="${esc(c?c.prenom:'')}"></div>
    </div>
    <div class="field-row">
      <div class="field"><label>Âge</label><input id="cl-age" type="number" min="0" value="${c&&c.age!=null?c.age:''}"></div>
      <div class="field"><label>Raison sociale</label><input id="cl-raisonSociale" value="${esc(c?c.raisonSociale:'')}"></div>
    </div>
    <div class="field-row">
      <div class="field"><label>Email</label><input id="cl-email" value="${esc(c?c.email:'')}"></div>
      <div class="field"><label>Téléphone</label><input id="cl-phone" type="tel" value="${esc(c?c.phone:'')}"></div>
    </div>
    <div class="field"><label>Adresse</label><input id="cl-address" value="${esc(c?c.address:'')}"></div>
    <div class="field">
      <label>Code postal / Ville</label>
      <input id="cl-zipCity" value="${esc(c?c.zipCity:'')}">
      <button type="button" class="btn outline sm" data-maps-for="cl-address" data-maps-extra="cl-zipCity" style="margin-top:6px;">📍 Voir sur Google Maps</button>
    </div>
    <div class="field"><label>Notes</label><textarea id="cl-notes">${esc(c?c.notes:'')}</textarea></div>
    <div class="drawer-actions">
      <button class="btn primary" data-save-client>Enregistrer</button>
      <button class="btn outline" data-close>Annuler</button>
      ${!isNew?`<button class="btn danger" data-delete-client="${c.id}" style="margin-left:auto;">Supprimer</button>`:''}
    </div>
  </div>`;
}

/* ---- Line items editor shared HTML ---- */
function lineItemsHTML(items, tvaApplicable){
  return `
    <div class="section-title">Prestations</div>
    <div class="li-head"><div>Désignation</div><div>Qté</div><div>Prix U. HT</div>${tvaApplicable?'<div>TVA %</div>':'<div></div>'}<div></div></div>
    <div id="li-rows">${items.map((it,i)=>lineRowHTML(it,i,tvaApplicable)).join('')}</div>
    <div style="display:flex;gap:8px;flex-wrap:wrap;">
      <button class="btn outline sm" data-add-line type="button">${ICONS.plus} Ligne vide</button>
      ${DB.catalogue.length?`<button class="btn outline sm" data-toggle-forfaits type="button">${ICONS.plus} Choisir un forfait</button>`:''}
      ${DB.fournitures.length?`<button class="btn outline sm" data-toggle-fournitures type="button">${ICONS.plus} Choisir une fourniture</button>`:''}
    </div>
    ${DB.catalogue.length?`<div id="forfait-picker" class="forfait-grid" style="display:none;">
      ${DB.catalogue.map(it=>`<button type="button" class="forfait-card" data-pick-forfait="${it.id}">
        <div class="fd">${esc(it.desc)}</div>
        <div class="fp mono">${eur(it.price)}</div>
      </button>`).join('')}
    </div>`:''}
    ${DB.fournitures.length?`<div id="fourniture-picker" class="forfait-grid" style="display:none;">
      ${DB.fournitures.map(it=>`<button type="button" class="forfait-card" data-pick-fourniture="${it.id}">
        <div class="fd">${esc(it.desc)}</div>
        <div class="fp mono">${eur(it.price)}</div>
      </button>`).join('')}
    </div>`:''}
    <datalist id="catalogue-datalist">${[...DB.catalogue,...DB.fournitures].map(it=>`<option value="${esc(it.desc)}"></option>`).join('')}</datalist>
  `;
}
function lineRowHTML(it,i,tvaApplicable){
  return `<div class="li-row" data-line="${i}">
    <input data-li="desc" value="${esc(it.desc||'')}" placeholder="Désignation" list="catalogue-datalist" autocomplete="off">
    <input data-li="qty" type="number" step="0.01" value="${it.qty!=null?it.qty:1}">
    <input data-li="unitPrice" type="number" step="0.01" value="${it.unitPrice!=null?it.unitPrice:''}">
    <input data-li="tva" type="number" step="0.1" value="${it.tva!=null?it.tva:DB.settings.tvaDefault}" ${tvaApplicable?'':'style="visibility:hidden;"'}>
    <button class="li-remove" data-remove-line="${i}" type="button">✕</button>
    <input data-li="comment" value="${esc(it.comment||'')}" placeholder="Commentaire (optionnel, sous la désignation)" style="grid-column:1/-1;font-style:italic;color:var(--muted);">
  </div>`;
}

function readLineItemsFromDOM(){
  const rows = document.querySelectorAll('#li-rows [data-line]');
  const items = [];
  rows.forEach(r=>{
    const desc = r.querySelector('[data-li=desc]').value.trim();
    const qty = parseFloat(r.querySelector('[data-li=qty]').value)||0;
    const unitPrice = parseFloat(r.querySelector('[data-li=unitPrice]').value)||0;
    const tva = parseFloat(r.querySelector('[data-li=tva]').value)||0;
    const comment = r.querySelector('[data-li=comment]').value.trim();
    if(desc || qty || unitPrice) items.push({desc,qty,unitPrice,tva,comment});
  });
  return items;
}

function refreshTotalsPreview(tvaApplicable){
  const items = readLineItemsFromDOM();
  const t = computeTotals(items, tvaApplicable);
  const box = document.getElementById('totals-preview');
  if(!box) return;
  box.innerHTML = `
    <div class="row"><span>Total HT</span><span class="mono">${eur(t.ht)}</span></div>
    ${tvaApplicable?`<div class="row"><span>TVA</span><span class="mono">${eur(t.tva)}</span></div>`:''}
    <div class="row grand"><span>Total TTC</span><span class="mono">${eur(t.ttc)}</span></div>
  `;
}

/* ---- Devis form drawer ---- */
function devisFormDrawerHTML(d){
  const isNew = !d;
  const items = d ? d.items : [{desc:'',qty:1,unitPrice:'',tva:DB.settings.tvaDefault}];
  const tvaApplicable = DB.settings.tvaApplicable;
  return `<div class="drawer">
    <div class="drawer-head"><h2>${isNew?'Nouveau devis':'Modifier le devis '+esc(d.number)}</h2><button class="close-x" data-close>✕</button></div>
    <div class="field-row">
      <div class="field"><label>Client</label>
        <select id="dv-client">${DB.clients.length?'':'<option value="">Aucun client — créez-en un d\'abord</option>'}${DB.clients.map(c=>`<option value="${c.id}" ${d&&d.clientId===c.id?'selected':''}>${esc(clientDisplayName(c))}</option>`).join('')}</select>
      </div>
      <div class="field"><label>Date</label><input id="dv-date" type="date" value="${d?d.date:todayISO()}"></div>
    </div>
    <div class="field"><label>Objet</label><input id="dv-objet" value="${esc(d?d.objet:'')}" placeholder="Ex. Nettoyage de façade — accès cordistes"></div>
    ${lineItemsHTML(items, tvaApplicable)}
    <div class="totals-box" id="totals-preview"></div>
    <div class="field" style="margin-top:14px;"><label>Statut</label>
      <select id="dv-status">
        ${['brouillon','envoye','accepte','refuse'].map(s=>`<option value="${s}" ${d&&d.status===s?'selected':''}>${statusLabel('devis',s)}</option>`).join('')}
      </select>
    </div>
    <div class="field"><label>Notes (imprimées sur le devis)</label><textarea id="dv-notes">${esc(d?d.notes:'')}</textarea></div>
    <div class="drawer-actions">
      <button class="btn primary" data-save-devis>Enregistrer</button>
      <button class="btn outline" data-close>Annuler</button>
      ${!isNew?`<button class="btn danger" data-delete-devis="${d.id}" style="margin-left:auto;">Supprimer</button>`:''}
    </div>
  </div>`;
}

/* ---- Facture form drawer ---- */
function factureFormDrawerHTML(f){
  const isNew = !f;
  const items = f ? f.items : [{desc:'',qty:1,unitPrice:'',tva:DB.settings.tvaDefault}];
  const tvaApplicable = f ? f.tvaApplicable : DB.settings.tvaApplicable;
  return `<div class="drawer">
    <div class="drawer-head"><h2>${isNew?'Nouvelle facture':'Modifier la facture '+esc(f.number)}</h2><button class="close-x" data-close>✕</button></div>
    <div class="field-row">
      <div class="field"><label>Client</label>
        <select id="fa-client">${DB.clients.length?'':'<option value="">Aucun client — créez-en un d\'abord</option>'}${DB.clients.map(c=>`<option value="${c.id}" ${f&&f.clientId===c.id?'selected':''}>${esc(clientDisplayName(c))}</option>`).join('')}</select>
      </div>
      <div class="field"><label>Date</label><input id="fa-date" type="date" value="${f?f.date:todayISO()}"></div>
    </div>
    <div class="field-row">
      <div class="field"><label>Échéance</label><input id="fa-dueDate" type="date" value="${f?f.dueDate:todayISO()}"></div>
      <div class="field"><label>Objet</label><input id="fa-objet" value="${esc(f?f.objet:'')}"></div>
    </div>
    ${lineItemsHTML(items, tvaApplicable)}
    <div class="totals-box" id="totals-preview"></div>
    <div class="field-row" style="margin-top:14px;">
      <div class="field"><label>Statut</label>
        <select id="fa-status">
          ${['brouillon','envoyee','payee','retard'].map(s=>`<option value="${s}" ${f&&f.status===s?'selected':''}>${statusLabel('facture',s)}</option>`).join('')}
        </select>
      </div>
      <div class="field"><label>Mode de règlement</label>
        <select id="fa-paymentMethod">
          ${Object.entries({virement:'Virement',cb:'Carte bancaire',cheque:'Chèque',especes:'Espèces',autre:'Autre'}).map(([k,v])=>`<option value="${k}" ${f&&f.paymentMethod===k?'selected':''}>${v}</option>`).join('')}
        </select>
      </div>
    </div>
    <div class="field"><label>Date d'encaissement (si payée)</label><input id="fa-paymentDate" type="date" value="${f&&f.paymentDate||''}"></div>
    <div class="field"><label>Notes (imprimées sur la facture)</label><textarea id="fa-notes">${esc(f?f.notes:'')}</textarea></div>
    <div class="drawer-actions">
      <button class="btn primary" data-save-facture>Enregistrer</button>
      <button class="btn outline" data-close>Annuler</button>
      ${!isNew?`<button class="btn danger" data-delete-facture="${f.id}" style="margin-left:auto;">Supprimer</button>`:''}
    </div>
  </div>`;
}

/* ---- Drawer events ---- */
function bindDrawerEvents(){
  const ov = document.getElementById('drawer-overlay');
  ov.querySelectorAll('[data-close]').forEach(el=>el.onclick=()=>{ openDrawer=null; render(); });
  ov.querySelectorAll('[data-maps-for]').forEach(btn=>{
    btn.onclick = ()=>{
      let val = document.getElementById(btn.dataset.mapsFor).value.trim();
      const extraId = btn.dataset.mapsExtra;
      if(extraId){
        const extraVal = document.getElementById(extraId).value.trim();
        if(extraVal) val = (val + ' ' + extraVal).trim();
      }
      if(!val){ toast('Renseignez une adresse'); return; }
      window.open(mapsLink(val), '_blank');
    };
  });

  // line items (devis/facture)
  const addLineBtn = ov.querySelector('[data-add-line]');
  if(addLineBtn){
    const tvaApplicable = openDrawer.type==='devis' ? DB.settings.tvaApplicable : (openDrawer.data? openDrawer.data.tvaApplicable : DB.settings.tvaApplicable);
    addLineBtn.onclick = ()=>{
      const wrap = ov.querySelector('#li-rows');
      const idx = wrap.children.length;
      wrap.insertAdjacentHTML('beforeend', lineRowHTML({desc:'',qty:1,unitPrice:'',tva:DB.settings.tvaDefault}, idx, tvaApplicable));
      bindLineRowEvents(tvaApplicable);
      refreshTotalsPreview(tvaApplicable);
    };
    bindLineRowEvents(tvaApplicable);
    refreshTotalsPreview(tvaApplicable);

    const toggleForfaitsBtn = ov.querySelector('[data-toggle-forfaits]');
    const forfaitPicker = ov.querySelector('#forfait-picker');
    if(toggleForfaitsBtn && forfaitPicker){
      toggleForfaitsBtn.onclick = ()=>{
        forfaitPicker.style.display = forfaitPicker.style.display==='none' ? 'grid' : 'none';
      };
      forfaitPicker.querySelectorAll('[data-pick-forfait]').forEach(card=>{
        card.onclick = ()=>{
          const it = DB.catalogue.find(x=>x.id===card.dataset.pickForfait);
          if(!it) return;
          const wrap = ov.querySelector('#li-rows');
          const idx = wrap.children.length;
          wrap.insertAdjacentHTML('beforeend', lineRowHTML({desc:it.desc,qty:1,unitPrice:it.price,tva:DB.settings.tvaDefault,comment:it.comment||''}, idx, tvaApplicable));
          bindLineRowEvents(tvaApplicable);
          refreshTotalsPreview(tvaApplicable);
          toast('Forfait ajouté');
        };
      });
    }

    const toggleFournituresBtn = ov.querySelector('[data-toggle-fournitures]');
    const fournyPicker = ov.querySelector('#fourniture-picker');
    if(toggleFournituresBtn && fournyPicker){
      toggleFournituresBtn.onclick = ()=>{
        fournyPicker.style.display = fournyPicker.style.display==='none' ? 'grid' : 'none';
      };
      fournyPicker.querySelectorAll('[data-pick-fourniture]').forEach(card=>{
        card.onclick = ()=>{
          const it = DB.fournitures.find(x=>x.id===card.dataset.pickFourniture);
          if(!it) return;
          const wrap = ov.querySelector('#li-rows');
          const idx = wrap.children.length;
          wrap.insertAdjacentHTML('beforeend', lineRowHTML({desc:it.desc,qty:1,unitPrice:it.price,tva:DB.settings.tvaDefault,comment:it.comment||''}, idx, tvaApplicable));
          bindLineRowEvents(tvaApplicable);
          refreshTotalsPreview(tvaApplicable);
          toast('Fourniture ajoutée');
        };
      });
    }
  }

  if(openDrawer.type==='event'){
    const clientSelect = ov.querySelector('#ev-client');
    if(clientSelect) clientSelect.onchange = ()=>{
      const c = clientById(clientSelect.value);
      if(!c) return;
      const phoneInput = document.getElementById('ev-phone');
      const locationInput = document.getElementById('ev-location');
      if(c.phone) phoneInput.value = c.phone;
      const addr = `${c.address||''} ${c.zipCity||''}`.trim();
      if(addr) locationInput.value = addr;
    };
    const saveBtn = ov.querySelector('[data-save-event]');
    if(saveBtn) saveBtn.onclick = ()=>{
      const title = document.getElementById('ev-title').value.trim();
      if(!title){ toast('Titre requis'); return; }
      const data = {
        title,
        date: document.getElementById('ev-date').value,
        clientId: document.getElementById('ev-client').value || null,
        phone: document.getElementById('ev-phone').value.trim(),
        location: document.getElementById('ev-location').value.trim(),
        notes: document.getElementById('ev-notes').value,
      };
      if(openDrawer.data){ Object.assign(openDrawer.data, data); }
      else { DB.planning.push({id:uid(), ...data}); }
      saveDB(); openDrawer=null; toast('Événement enregistré'); render();
    };
    const delBtn = ov.querySelector('[data-delete-event]');
    if(delBtn) delBtn.onclick = ()=>{
      DB.planning = DB.planning.filter(e=>e.id!==delBtn.dataset.deleteEvent);
      saveDB(); openDrawer=null; toast('Événement supprimé'); render();
    };
  }

  if(openDrawer.type==='client'){
    const saveBtn = ov.querySelector('[data-save-client]');
    if(saveBtn) saveBtn.onclick = ()=>{
      const prenom = document.getElementById('cl-prenom').value.trim();
      const nom = document.getElementById('cl-nom').value.trim();
      const raisonSociale = document.getElementById('cl-raisonSociale').value.trim();
      if(!prenom && !nom && !raisonSociale){ toast('Indiquez au moins un nom ou une raison sociale'); return; }
      const ageVal = document.getElementById('cl-age').value;
      const data = {
        prenom, nom, raisonSociale,
        age: ageVal? parseInt(ageVal) : null,
        email: document.getElementById('cl-email').value.trim(),
        phone: document.getElementById('cl-phone').value.trim(),
        address: document.getElementById('cl-address').value.trim(),
        zipCity: document.getElementById('cl-zipCity').value.trim(),
        notes: document.getElementById('cl-notes').value,
      };
      if(openDrawer.data){ Object.assign(openDrawer.data, data); }
      else { DB.clients.push({id:uid(), ...data}); }
      saveDB(); openDrawer=null; toast('Client enregistré'); render();
    };
    const delBtn = ov.querySelector('[data-delete-client]');
    if(delBtn) delBtn.onclick = ()=>{
      DB.clients = DB.clients.filter(c=>c.id!==delBtn.dataset.deleteClient);
      saveDB(); openDrawer=null; toast('Client supprimé'); render();
    };
  }

  if(openDrawer.type==='devis'){
    const saveBtn = ov.querySelector('[data-save-devis]');
    if(saveBtn) saveBtn.onclick = ()=>{
      const clientId = document.getElementById('dv-client').value;
      if(!clientId){ toast('Sélectionnez un client'); return; }
      const items = readLineItemsFromDOM();
      if(!items.length){ toast('Ajoutez au moins une ligne'); return; }
      const date = document.getElementById('dv-date').value;
      const validUntil = new Date(new Date(date).getTime() + DB.settings.devisValidityDays*86400000).toISOString().slice(0,10);
      const data = {
        clientId, date, validUntil,
        objet: document.getElementById('dv-objet').value.trim(),
        items,
        tvaApplicable: DB.settings.tvaApplicable,
        status: document.getElementById('dv-status').value,
        notes: document.getElementById('dv-notes').value,
      };
      const wasBrouillon = openDrawer.data && openDrawer.data.status==='brouillon';
      const wasAccepted = openDrawer.data && openDrawer.data.status==='accepte';
      if(data.status==='brouillon'){
        if(!wasBrouillon){ data.brouillonAt = Date.now(); }
      } else { data.brouillonAt = null; }
      if(openDrawer.data){
        Object.assign(openDrawer.data, data);
        let msg = 'Devis mis à jour';
        if(data.status==='accepte' && !wasAccepted){
          const r = createFactureFromDevis(openDrawer.data);
          if(r.created) msg = `Devis accepté — facture ${r.facture.number} créée en brouillon`;
        }
        saveDB(); toast(msg); openDrawer=null; ROUTE='devis'; render(); window.scrollTo(0,0);
      } else {
        const nd = {id:uid(), number: nextDevisNumber(), ...data};
        DB.devis.push(nd);
        let msg = 'Devis créé';
        if(data.status==='accepte'){
          const r = createFactureFromDevis(nd);
          if(r.created) msg = `Devis accepté — facture ${r.facture.number} créée en brouillon`;
        }
        saveDB(); toast(msg); openDrawer=null; ROUTE='devis'; render();
        openDevisDetail(nd.id);
      }
    };
    const delBtn = ov.querySelector('[data-delete-devis]');
    if(delBtn) delBtn.onclick = ()=>{
      DB.devis = DB.devis.filter(x=>x.id!==delBtn.dataset.deleteDevis);
      saveDB(); openDrawer=null; toast('Devis supprimé'); go('devis');
    };
  }

  if(openDrawer.type==='facture'){
    const statusSelect = ov.querySelector('#fa-status');
    if(statusSelect) statusSelect.onchange = ()=>{
      const payDateInput = document.getElementById('fa-paymentDate');
      if(statusSelect.value==='payee' && payDateInput && !payDateInput.value){
        payDateInput.value = todayISO();
      }
    };
    const saveBtn = ov.querySelector('[data-save-facture]');
    if(saveBtn) saveBtn.onclick = ()=>{
      const clientId = document.getElementById('fa-client').value;
      if(!clientId){ toast('Sélectionnez un client'); return; }
      const items = readLineItemsFromDOM();
      if(!items.length){ toast('Ajoutez au moins une ligne'); return; }
      const status = document.getElementById('fa-status').value;
      const paymentDate = document.getElementById('fa-paymentDate').value;
      const wasEnvoyee = openDrawer.data && openDrawer.data.status==='envoyee';
      const wasBrouillon = openDrawer.data && openDrawer.data.status==='brouillon';
      const data = {
        clientId,
        date: document.getElementById('fa-date').value,
        dueDate: document.getElementById('fa-dueDate').value,
        objet: document.getElementById('fa-objet').value.trim(),
        items,
        tvaApplicable: openDrawer.data ? openDrawer.data.tvaApplicable : DB.settings.tvaApplicable,
        status,
        paymentMethod: document.getElementById('fa-paymentMethod').value,
        paymentDate: status==='payee' ? (paymentDate||todayISO()) : paymentDate,
        notes: document.getElementById('fa-notes').value,
      };
      if(status==='envoyee' && !wasEnvoyee){ data.envoyeeAt = Date.now(); }
      if(status!=='envoyee' && status!=='retard'){ data.envoyeeAt = null; }
      if(status==='brouillon'){ if(!wasBrouillon) data.brouillonAt = Date.now(); } else { data.brouillonAt = null; }
      if(openDrawer.data){ Object.assign(openDrawer.data, data); saveDB(); toast('Facture mise à jour'); openDrawer=null; render(); }
      else {
        const nf = {id:uid(), number: nextFactureNumber(), devisId: openDrawer.fromDevisId||null, ...data};
        DB.factures.push(nf); saveDB(); toast('Facture créée'); openDrawer=null; ROUTE='factures'; render();
        openFactureDetail(nf.id);
      }
    };
    const delBtn = ov.querySelector('[data-delete-facture]');
    if(delBtn) delBtn.onclick = ()=>{
      DB.factures = DB.factures.filter(x=>x.id!==delBtn.dataset.deleteFacture);
      saveDB(); openDrawer=null; toast('Facture supprimée'); go('factures');
    };
  }

  if(openDrawer.type==='catalogue'){
    const saveBtn = ov.querySelector('[data-save-catalogue]');
    if(saveBtn) saveBtn.onclick = ()=>{
      const desc = document.getElementById('ct-desc').value.trim();
      if(!desc){ toast('Désignation requise'); return; }
      const price = parseFloat(document.getElementById('ct-price').value)||0;
      const comment = document.getElementById('ct-comment').value.trim();
      if(openDrawer.data){ Object.assign(openDrawer.data, {desc, price, comment}); }
      else { DB.catalogue.push({id:uid(), desc, price, comment}); }
      saveDB(); openDrawer=null; toast('Prestation enregistrée'); render();
    };
    const delBtn = ov.querySelector('[data-delete-catalogue-item]');
    if(delBtn) delBtn.onclick = ()=>{
      DB.catalogue = DB.catalogue.filter(x=>x.id!==delBtn.dataset.deleteCatalogueItem);
      saveDB(); openDrawer=null; toast('Prestation supprimée'); render();
    };
  }

  if(openDrawer.type==='fourniture'){
    const buyInput = ov.querySelector('#fn-buyprice');
    const marginInput = ov.querySelector('#fn-margin');
    const sellDisplay = ov.querySelector('#fn-sellprice-display');
    const updateSellPrice = ()=>{
      const buy = parseFloat(buyInput.value)||0;
      const margin = parseFloat(marginInput.value)||0;
      sellDisplay.textContent = eur(buy * (1 + margin/100));
    };
    if(buyInput && marginInput){
      buyInput.oninput = updateSellPrice;
      marginInput.oninput = updateSellPrice;
    }
    const saveBtn = ov.querySelector('[data-save-fourniture]');
    if(saveBtn) saveBtn.onclick = ()=>{
      const desc = document.getElementById('fn-desc').value.trim();
      if(!desc){ toast('Désignation requise'); return; }
      const buyPrice = parseFloat(document.getElementById('fn-buyprice').value)||0;
      const marginPercent = parseFloat(document.getElementById('fn-margin').value)||0;
      const price = Math.round(buyPrice * (1 + marginPercent/100) * 100) / 100;
      const comment = document.getElementById('fn-comment').value.trim();
      if(openDrawer.data){ Object.assign(openDrawer.data, {desc, buyPrice, marginPercent, price, comment}); }
      else { DB.fournitures.push({id:uid(), desc, buyPrice, marginPercent, price, comment}); }
      saveDB(); openDrawer=null; toast('Fourniture enregistrée'); render();
    };
    const delBtn = ov.querySelector('[data-delete-fourniture-item]');
    if(delBtn) delBtn.onclick = ()=>{
      DB.fournitures = DB.fournitures.filter(x=>x.id!==delBtn.dataset.deleteFournitureItem);
      saveDB(); openDrawer=null; toast('Fourniture supprimée'); render();
    };
  }
}

function bindLineRowEvents(tvaApplicable){
  const ov = document.getElementById('drawer-overlay');
  ov.querySelectorAll('#li-rows input').forEach(inp=>{
    inp.oninput = ()=>{
      if(inp.dataset.li==='desc'){
        const match = [...DB.catalogue,...DB.fournitures].find(it=>it.desc===inp.value);
        if(match){
          const row = inp.closest('[data-line]');
          row.querySelector('[data-li=unitPrice]').value = match.price;
          row.querySelector('[data-li=comment]').value = match.comment || '';
        }
      }
      refreshTotalsPreview(tvaApplicable);
    };
  });
  ov.querySelectorAll('[data-remove-line]').forEach(btn=>{
    btn.onclick = ()=>{
      btn.closest('[data-line]').remove();
      refreshTotalsPreview(tvaApplicable);
    };
  });
}

/* ============================================================
   DEVIS / FACTURE DETAIL (print view)
   ============================================================ */
function openDevisDetail(id){
  const d = DB.devis.find(x=>x.id===id);
  if(!d) return go('devis');
  DETAIL_DEVIS_ID = id;
  document.getElementById('main').innerHTML = printableDocHTML('devis', d);
  bindPrintableEvents('devis', d);
  window.scrollTo(0,0);
}
function openFactureDetail(id){
  const f = DB.factures.find(x=>x.id===id);
  if(!f) return go('factures');
  document.getElementById('main').innerHTML = printableDocHTML('facture', f);
  bindPrintableEvents('facture', f);
  window.scrollTo(0,0);
}

function printableDocHTML(kind, doc){
  const s = DB.settings;
  const c = clientById(doc.clientId);
  const t = computeTotals(doc.items, doc.tvaApplicable);
  const isDevis = kind==='devis';

  return `
    <div class="no-print-bar">
      <button class="btn ghost" data-back="${kind}">← Retour</button>
      <div style="display:flex;gap:8px;">
        ${isDevis && doc.status==='accepte' ? `<button class="btn outline" data-to-facture="${doc.id}">Transformer en facture</button>` : ''}
        <button class="btn outline" data-edit-doc="${kind}:${doc.id}">Modifier</button>
        <button class="btn primary" data-print>${ICONS.print} Imprimer / PDF</button>
      </div>
    </div>
    <div class="print-sheet">
      <div class="watermark-devis ${isDevis?'':'is-facture'}" aria-hidden="true">${isDevis?'DEVIS':'FACTURE'}</div>
      <div class="ps-top">
        <div class="ps-company">
          <img src="${LOGO_DATA_URL}" alt="${esc(s.companyName)}" style="display:block;width:160px;max-width:100%;height:auto;margin-bottom:12px;">
          ${s.address?`${esc(s.address)}<br>`:''}
          ${s.zipCity?`${esc(s.zipCity)}<br>`:''}
          ${s.siret?`SIRET : ${esc(s.siret)}<br>`:''}
          ${s.phone?`${esc(s.phone)}<br>`:''}
          ${s.email?`${esc(s.email)}<br>`:''}
          ${s.website?`${esc(s.website)}`:''}
        </div>
        <div class="ps-doc">
          <div class="kind">${isDevis?'Devis':'Facture'}</div>
          <div class="num">N° ${esc(doc.number)}</div>
          <div class="client-num">N° client ${clientDocNumber(kind, doc)}</div>
        </div>
      </div>
      <div class="ps-meta">
        <div class="ps-client">
          ${c ? `<div class="cname">${esc(clientDisplayName(c))}</div>${c.address?esc(c.address)+'<br>':''}${c.zipCity?esc(c.zipCity)+'<br>':''}${c.phone?esc(c.phone):''}` : '—'}
        </div>
        <div class="block ps-dates" style="text-align:right;">
          <b>Date</b>${fmtDate(doc.date)}<br><br>
          <b>${isDevis?"Valable jusqu'au":'Échéance'}</b>${fmtDate(isDevis?doc.validUntil:doc.dueDate)}
        </div>
      </div>
      ${doc.objet?`<p style="font-size:13px;margin-bottom:18px;"><b>Objet :</b> ${esc(doc.objet)}</p>`:''}
      <table class="ps-table">
        <thead><tr><th>Désignation</th><th>Qté</th><th>Prix U. HT</th><th>Total HT</th></tr></thead>
        <tbody>
          ${doc.items.map(it=>`<tr><td>${esc(it.desc)}${it.comment?`<div style="color:#888;font-style:italic;font-size:11.5px;margin-top:3px;white-space:pre-wrap;">${esc(it.comment)}</div>`:''}</td><td>${it.qty}</td><td>${eur(it.unitPrice)}</td><td>${eur(it.qty*it.unitPrice)}</td></tr>`).join('')}
        </tbody>
      </table>
      <div class="ps-bottom">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:20px;">
        <img src="${LOGO2_DATA_URL}" alt="" style="width:150px;height:auto;opacity:.10;">
      <div class="ps-totals">
        <div class="row"><span>Total HT</span><span>${eur(t.ht)}</span></div>
        ${doc.tvaApplicable?`<div class="row"><span>TVA</span><span>${eur(t.tva)}</span></div>`:`<div class="row"><span colspan=2 style="font-size:11px;">TVA non applicable, art. 293 B du CGI</span></div>`}
        <div class="row grand"><span>Total TTC</span><span>${eur(t.ttc)}</span></div>
      </div>
      </div>
      ${!isDevis ? `<div style="margin-top:18px;font-size:12.5px;">${s.iban?`<b>IBAN :</b> ${esc(s.iban)}<br>`:''}${s.bic?`<b>BIC :</b> ${esc(s.bic)}`:''}</div>` : ''}
      ${doc.notes?`<div class="ps-notes">${esc(doc.notes)}</div>`:''}
      <div class="ps-legal">${isDevis ? `Devis valable ${s.devisValidityDays} jours à compter de sa date d'émission. Bon pour accord précédé de la mention manuscrite, date et signature.` : esc(s.paymentTerms)}${s.legalMentions?'\n'+esc(s.legalMentions):''}${s.apeCode?`\nAPE : ${esc(s.apeCode)}`:''}${s.rcs?` — ${esc(s.rcs)}`:''}</div>
      </div>
    </div>
  `;
}

function bindPrintableEvents(kind, doc){
  const main = document.getElementById('main');
  const back = main.querySelector('[data-back]');
  if(back) back.onclick = ()=>go(kind==='devis'?'devis':'factures');
  const printBtn = main.querySelector('[data-print]');
  if(printBtn) printBtn.onclick = ()=>{
    clearPrintRoot();
    const prevTitle = document.title;
    document.title = printFileName(kind, doc);
    const restore = ()=>{ document.title = prevTitle; window.removeEventListener('afterprint', restore); };
    window.addEventListener('afterprint', restore);
    window.print();
    setTimeout(restore, 15000);
  };
  const editBtn = main.querySelector('[data-edit-doc]');
  if(editBtn) editBtn.onclick = ()=>{ openDrawer = {type:kind, data:doc}; render(); };
  const toFactureBtn = main.querySelector('[data-to-facture]');
  if(toFactureBtn) toFactureBtn.onclick = ()=>{
    const r = createFactureFromDevis(doc);
    saveDB();
    toast(r.created ? 'Facture créée à partir du devis' : 'Une facture existe déjà pour ce devis');
    ROUTE='factures'; openFactureDetail(r.facture.id);
  };
}

// Crée une facture en brouillon à partir d'un devis (une seule fois par devis)
function createFactureFromDevis(devis){
  const existing = DB.factures.find(f=>f.devisId===devis.id);
  if(existing) return {facture:existing, created:false};
  const nf = {
    id:uid(), number: nextFactureNumber(), devisId: devis.id,
    clientId: devis.clientId, date: todayISO(),
    dueDate: new Date(Date.now()+30*86400000).toISOString().slice(0,10),
    objet: devis.objet, items: JSON.parse(JSON.stringify(devis.items)),
    tvaApplicable: devis.tvaApplicable, status:'brouillon', paymentMethod:'virement',
    paymentDate:'', notes: devis.notes, brouillonAt: Date.now(),
  };
  DB.factures.push(nf);
  return {facture:nf, created:true};
}

/* Impression d'un document sans ouvrir de fenêtre (évite le blocage des pop-ups) */
const PRINT_ROOT_CSS = `
  #print-root{font-family:'Manrope',Arial,sans-serif;color:#1a1a1a;background:#fff;}
  #print-root h1{font-size:20px;margin:0 0 2px;}
  #print-root h2{font-size:14px;margin:26px 0 8px;}
  #print-root .sub{color:#777;font-size:13px;margin-bottom:22px;}
  #print-root .quota{display:flex;gap:14px;margin:0 3px 6px 0;}
  #print-root .quota div{flex:1 1 0;min-width:0;box-sizing:border-box;border:1px solid #1a1a1a;padding:10px 12px;}
  #print-root .quota b{display:block;font-size:22px;margin:2px 0;}
  #print-root .quota span{display:block;font-size:10px;color:#777;text-transform:uppercase;letter-spacing:.03em;}
  #print-root .quota small{font-size:12px;color:#555;}
  #print-root table{width:100%;border-collapse:collapse;font-size:12.5px;}
  #print-root th{text-align:left;border-bottom:2px solid #1a1a1a;padding:6px 8px;font-size:10.5px;text-transform:uppercase;color:#777;background:none;}
  #print-root td{padding:7px 8px;border-bottom:1px solid #e5e2da;}
  #print-root tfoot td{font-weight:800;border-top:2px solid #1a1a1a;border-bottom:none;}
`;
function clearPrintRoot(){
  const r = document.getElementById('print-root'); if(r) r.remove();
  document.body.classList.remove('printing-doc');
}
function printHTMLDocument(title, bodyHTML){
  clearPrintRoot();
  const root = document.createElement('div');
  root.id = 'print-root';
  root.innerHTML = `<style>${PRINT_ROOT_CSS}</style>${bodyHTML}`;
  document.body.appendChild(root);
  document.body.classList.add('printing-doc');
  const prevTitle = document.title;
  document.title = title;
  const cleanup = ()=>{ document.title = prevTitle; clearPrintRoot(); window.removeEventListener('afterprint', cleanup); };
  window.addEventListener('afterprint', cleanup);
  setTimeout(()=>window.print(), 80);
}

function printLivre(){
  const s = DB.settings;
  const payees = DB.factures.filter(f=>f.status==='payee').sort((a,b)=>(a.paymentDate||a.date).localeCompare(b.paymentDate||b.date));
  let running = 0;
  const rows = payees.map((f,i)=>{
    const t = computeTotals(f.items, f.tvaApplicable);
    running += t.ttc;
    return `<tr><td>${i+1}</td><td>${fmtDate(f.paymentDate||f.date)}</td><td>${esc(f.number)}</td><td>${esc(clientName(f.clientId))}</td><td>${esc((f.items[0]&&f.items[0].desc)||'')}</td><td>${esc(paymentMethodLabel(f.paymentMethod))}</td><td style="text-align:right;">${eur(t.ttc)}</td><td style="text-align:right;">${eur(running)}</td></tr>`;
  }).join('');
  const total = payees.reduce((sum,f)=>sum+computeTotals(f.items,f.tvaApplicable).ttc,0);

  printHTMLDocument(`${s.companyName || "Ain'Ccessible"} Livre de recettes`, `
  <h1>Livre de recettes — ${esc(s.companyName)}</h1>
  <div class="sub">${s.siret?'SIRET : '+esc(s.siret)+' — ':''}Édité le ${fmtDateLong(todayISO())}</div>
  <table><thead><tr><th>#</th><th>Date encaiss.</th><th>N° facture</th><th>Client</th><th>Désignation</th><th>Règlement</th><th style="text-align:right;">Montant</th><th style="text-align:right;">Cumul</th></tr></thead>
  <tbody>${rows}</tbody>
  <tfoot><tr><td colspan="6">Total</td><td style="text-align:right;">${eur(total)}</td><td style="text-align:right;">${eur(total)}</td></tr></tfoot>
  </table>`);
}

/* ============================================================
   FACTURES EN RETARD — bascule auto + notification
   ============================================================ */
function delayToMinutes(value, unit){
  const perUnit = {minutes:1, heures:60, jours:1440, semaines:1440*7, mois:1440*30};
  const mins = (Number(value)||1) * (perUnit[unit]||perUnit.mois);
  return Math.min(Math.max(mins, 1), 1440*61); // borné entre 1 minute et ~2 mois
}
function staleDevisCount(){
  const now = Date.now();
  const delayMs = delayToMinutes(DB.settings.devisBrouillonDelayValue, DB.settings.devisBrouillonDelayUnit) * 60000;
  return DB.devis.filter(d=>{
    if(d.status!=='brouillon') return false;
    const since = d.brouillonAt || new Date((d.date||todayISO())+'T00:00:00').getTime();
    return now - since >= delayMs;
  }).length;
}
function staleFacturesBrouillonCount(){
  const now = Date.now();
  const delayMs = delayToMinutes(DB.settings.factureBrouillonDelayValue, DB.settings.factureBrouillonDelayUnit) * 60000;
  return DB.factures.filter(f=>{
    if(f.status!=='brouillon') return false;
    const since = f.brouillonAt || new Date((f.date||todayISO())+'T00:00:00').getTime();
    return now - since >= delayMs;
  }).length;
}
function lateFacturesCount(){
  return DB.factures.filter(f=>f.status==='retard').length;
}
function navBadgeCount(id){
  if(id==='devis') return staleDevisCount();
  if(id==='factures') return lateFacturesCount() + staleFacturesBrouillonCount();
  return 0;
}
function navBadgeHTML(id){
  if(id!=='devis' && id!=='factures') return '';
  const n = navBadgeCount(id);
  return `<span class="nav-badge" data-badge="${id}" style="display:${n>0?'flex':'none'};">${n>9?'9+':n}</span>`;
}
function updateNavBadges(){
  document.querySelectorAll('[data-badge]').forEach(el=>{
    const n = navBadgeCount(el.dataset.badge);
    el.textContent = n>9 ? '9+' : n;
    el.style.display = n>0 ? 'flex' : 'none';
  });
}
function checkStaleDevis(){
  // Horodate les anciens brouillons qui n'ont pas encore de date de départ, puis rafraîchit les pastilles
  let changed = false;
  DB.devis.forEach(d=>{
    if(d.status==='brouillon' && !d.brouillonAt){
      d.brouillonAt = new Date((d.date||todayISO())+'T00:00:00').getTime();
      changed = true;
    }
  });
  DB.factures.forEach(f=>{
    if(f.status==='brouillon' && !f.brouillonAt){
      f.brouillonAt = new Date((f.date||todayISO())+'T00:00:00').getTime();
      changed = true;
    }
  });
  if(changed) saveDB(); else updateNavBadges();
}
function checkOverdueFactures(){
  const now = Date.now();
  const delayMs = delayToMinutes(DB.settings.retardDelayValue, DB.settings.retardDelayUnit) * 60000;
  let changed = false;
  DB.factures.forEach(f=>{
    if(f.status==='envoyee'){
      if(!f.envoyeeAt){
        // Facture existante sans horodatage : on l'initialise à sa date d'échéance
        const base = f.dueDate ? new Date(f.dueDate+'T00:00:00').getTime() - delayMs : now;
        f.envoyeeAt = base;
      }
      if(now - f.envoyeeAt >= delayMs){
        f.status = 'retard';
        changed = true;
      }
    }
  });
  if(changed){
    saveDB();
    if(ROUTE==='factures' || ROUTE==='dashboard') renderMain();
  }
}

/* ============================================================
   MISE À JOUR AUTOMATIQUE
   Compare la version affichée à celle publiée sur le site ; si elle a changé,
   recharge l'appli (les données sont conservées).
   ============================================================ */
async function checkForUpdate(){
  if(openDrawer) return; // ne jamais couper une saisie en cours
  try{
    const res = await fetch(location.pathname, {cache:'reload'});
    if(!res.ok) return;
    const txt = await res.text();
    const m = txt.match(/const APP_VERSION = '([^']+)'/);
    if(!m || m[1]===APP_VERSION) return;
    const tried = sessionStorage.getItem('updTried');
    if(tried===m[1]){
      // 2e tentative : on force une adresse « neuve » pour contourner le cache
      sessionStorage.removeItem('updTried');
      location.replace(location.pathname + '?v=' + encodeURIComponent(m[1]));
    } else {
      sessionStorage.setItem('updTried', m[1]);
      toast('Mise à jour de l\'appli…');
      setTimeout(()=>location.reload(), 600);
    }
  }catch(e){}
}
document.addEventListener('visibilitychange', ()=>{ if(!document.hidden) checkForUpdate(); });
setTimeout(checkForUpdate, 2500);
setInterval(checkForUpdate, 10*60*1000);

/* ============================================================
   INIT
   ============================================================ */
render();
pullFromServer();
checkOverdueFactures();
checkStaleDevis();
setInterval(pullFromServer, 6000);
setInterval(()=>{ checkOverdueFactures(); checkStaleDevis(); }, 60*1000);
</script>
</body>
</html>
