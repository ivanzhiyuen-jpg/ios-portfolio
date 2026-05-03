# ios-portfolio
<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Folio">
<meta name="theme-color" content="#07101f">
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>📈</text></svg>">
<title>Folio — Portfolio Tracker</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Oxanium:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
:root{
  --bg:#07101f;--bg1:#0c1a2e;--bg2:#0f2040;
  --brd:#1a3050;--brd2:#234060;
  --tx:#d6e4f7;--mu:#5a7a9a;--di:#8aa4c0;
  --gr:#34d399;--gr2:rgba(52,211,153,.1);
  --re:#f87171;--re2:rgba(248,113,113,.1);
  --bl:#60a5fa;--am:#fbbf24;--pu:#a78bfa;
  --ac:#38bdf8;
  --nf:'JetBrains Mono',monospace;
  --uf:'Oxanium',sans-serif;
  --rad:10px;
  --sit:env(safe-area-inset-top,0px);
  --sib:env(safe-area-inset-bottom,0px);
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html{overflow-x:hidden}
body{background:var(--bg);color:var(--tx);font-family:var(--uf);overflow-x:hidden;padding-bottom:calc(24px + var(--sib))}

/* HEADER */
#hdr{background:var(–bg1);border-bottom:1px solid var(–brd);
padding:calc(14px + var(–sit)) 14px 10px;
position:sticky;top:0;z-index:100;
backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px)}
.hr1{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}
.logo{font-size:21px;font-weight:800;letter-spacing:.06em;
background:linear-gradient(90deg,#60a5fa,#34d399);
-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.hb{display:flex;gap:6px}
.btn{font-family:var(–uf);font-size:12px;font-weight:700;letter-spacing:.03em;
border:none;border-radius:7px;cursor:pointer;padding:7px 11px;
transition:all .14s;display:inline-flex;align-items:center;gap:4px}
.bp{background:var(–ac);color:#000}.bp:hover{background:#7dd3fc}.bp:active{transform:scale(.95)}
.bg2{background:var(–bg2);color:var(–tx);border:1px solid var(–brd)}.bg2:active{transform:scale(.95)}
.bsm{padding:5px 8px;font-size:11px}
.bld{opacity:.55;pointer-events:none}
#rfi{display:inline-block}
.spin{animation:sp .65s linear infinite}
@keyframes sp{to{transform:rotate(360deg)}}
.hr2{display:flex;align-items:center;gap:9px;flex-wrap:wrap}
.rf{display:flex;align-items:center;gap:5px;font-size:11px;color:var(–mu)}
.ri{font-family:var(–nf);font-size:12px;font-weight:600;
background:var(–bg2);border:1px solid var(–brd);border-radius:5px;
color:var(–ac);padding:3px 6px;width:50px;text-align:right;outline:none}
.ri:focus{border-color:var(–ac)}
#lu{font-size:10px;color:var(–mu);font-family:var(–nf);margin-left:auto}

/* STATUS */
#sb{display:none;margin:8px 14px 0;padding:8px 11px;border-radius:8px;
font-size:11px;border:1px solid;align-items:center;gap:6px;line-height:1.4}
#sb.ok{background:var(–gr2);border-color:rgba(52,211,153,.3);color:var(–gr);display:flex}
#sb.er{background:var(–re2);border-color:rgba(248,113,113,.3);color:var(–re);display:flex}
#sb.wn{background:rgba(251,191,36,.08);border-color:rgba(251,191,36,.3);color:var(–am);display:flex}
.sbc{margin-left:auto;background:none;border:none;cursor:pointer;color:inherit;font-size:15px;line-height:1;flex-shrink:0}
.aky{font-size:10px;text-decoration:underline;cursor:pointer;margin-left:4px;opacity:.8}

/* METRICS */
#met{display:grid;grid-template-columns:1fr 1fr;gap:9px;padding:10px 14px}
.mc{background:var(–bg1);border:1px solid var(–brd);border-radius:var(–rad);
padding:13px;position:relative;overflow:hidden}
.mc::before{content:’’;position:absolute;top:0;left:0;right:0;height:2px;
background:linear-gradient(90deg,var(–ac),var(–pu));opacity:.5}
.ml{font-size:10px;color:var(–mu);text-transform:uppercase;letter-spacing:.08em;margin-bottom:5px}
.mv{font-family:var(–nf);font-size:17px;font-weight:700;line-height:1.2}
.mv.big{font-size:19px}
.ms{font-size:10px;margin-top:3px;font-family:var(–nf)}
.g{color:var(–gr)}.r{color:var(–re)}.d{color:var(–mu)}

/* SECTIONS */
#tw{padding:0 14px}
.sw{margin-bottom:9px;border-radius:var(–rad);overflow:hidden;border:1px solid var(–brd)}
.sh{display:flex;align-items:center;justify-content:space-between;
padding:10px 13px;background:var(–bg1);cursor:pointer;user-select:none}
.sh:hover{background:var(–bg2)}
.stit{font-size:12px;font-weight:700;letter-spacing:.04em;display:flex;align-items:center;gap:7px}
.sbdg{font-size:9px;font-weight:700;padding:2px 6px;border-radius:3px;background:var(–bg2);color:var(–mu)}
.srt{display:flex;align-items:center;gap:9px}
.stot{font-family:var(–nf);font-size:11px;font-weight:600;color:var(–di)}
.sch{font-size:9px;color:var(–mu);transition:transform .18s}
.sw.col .sch{transform:rotate(-90deg)}
.sw.col .tbw{display:none}
.tbw{overflow-x:auto;-webkit-overflow-scrolling:touch}
table{width:100%;border-collapse:collapse;font-size:12px;min-width:820px}
th{font-family:var(–uf);font-size:9px;font-weight:700;text-transform:uppercase;
letter-spacing:.07em;color:var(–mu);padding:8px 10px;text-align:right;
background:var(–bg);border-bottom:1px solid var(–brd);
cursor:pointer;white-space:nowrap;user-select:none}
th:hover{color:var(–tx)}
th.la,td.la{text-align:left}
th.sa::after{content:’ ↑’;opacity:.55}th.sd::after{content:’ ↓’;opacity:.55}
th.stk{position:sticky;left:0;z-index:10;background:var(–bg)}
td{padding:9px 10px;border-bottom:1px solid rgba(26,48,80,.4);
text-align:right;vertical-align:middle;white-space:nowrap}
td.stc{text-align:left;position:sticky;left:0;background:var(–bg1);z-index:5}
tr:last-child td{border-bottom:none}
tr:hover td{background:rgba(255,255,255,.022)}
tr:hover td.stc{background:var(–bg2)}
.tsym{font-family:var(–nf);font-size:12px;font-weight:700;display:block}
.tbdg{font-size:9px;font-weight:700;padding:1px 5px;border-radius:3px;display:inline-block;margin-top:2px}
.bu{background:rgba(96,165,250,.15);color:var(–bl)}
.bc{background:rgba(251,191,36,.15);color:var(–am)}
.bm{background:rgba(52,211,153,.15);color:var(–gr)}
.bca{background:rgba(90,122,154,.15);color:var(–mu)}
.bo{background:rgba(167,139,250,.15);color:var(–pu)}
.tnm{font-size:11px;color:var(–di);max-width:130px;overflow:hidden;text-overflow:ellipsis}
.tsc{font-size:10px;color:var(–mu)}
.nm{font-family:var(–nf)}
.mbdg{font-size:9px;padding:2px 5px;background:rgba(90,122,154,.15);color:var(–mu);border-radius:3px}
.prc{font-family:var(–nf);font-weight:600}
.dot{display:inline-block;width:6px;height:6px;border-radius:50%;
background:var(–gr);margin-right:4px;animation:pu 2s ease-in-out infinite}
@keyframes pu{0%,100%{opacity:1}50%{opacity:.35}}
.abt{display:flex;gap:5px;justify-content:flex-end}
.btr{font-family:var(–uf);font-size:10px;font-weight:700;letter-spacing:.04em;
background:rgba(56,189,248,.1);color:var(–ac);border:1px solid rgba(56,189,248,.2);
border-radius:5px;padding:4px 9px;cursor:pointer;transition:all .14s}
.btr:hover{background:rgba(56,189,248,.2)}
.brm{font-size:11px;background:none;border:1px solid var(–brd);border-radius:5px;
color:var(–mu);padding:3px 7px;cursor:pointer;transition:all .14s}
.brm:hover{border-color:var(–re);color:var(–re)}
.ep{background:none;border:none;cursor:pointer;font-size:11px;color:var(–mu);padding:0 2px;vertical-align:middle}
.ep:hover{color:var(–ac)}

/* ADD BAR */
#ab{padding:8px 14px}
.badd{width:100%;font-family:var(–uf);font-size:12px;font-weight:600;
background:var(–bg1);border:1px dashed var(–brd2);border-radius:var(–rad);
color:var(–ac);padding:11px;cursor:pointer;letter-spacing:.03em;transition:all .14s}
.badd:hover{background:var(–bg2);border-color:var(–ac)}

/* CHARTS */
#ch{padding:0 14px;margin-top:4px}
.cgr{display:grid;grid-template-columns:1fr 1fr;gap:10px}
@media(max-width:600px){.cgr{grid-template-columns:1fr}}
.cc{background:var(–bg1);border:1px solid var(–brd);border-radius:var(–rad);padding:14px}
.ctt{font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.08em;color:var(–mu);margin-bottom:12px}
.clg{margin-top:10px;display:flex;flex-wrap:wrap;gap:5px}
.cli{display:flex;align-items:center;gap:3px;font-size:10px;color:var(–di);font-family:var(–nf)}
.cld{width:8px;height:8px;border-radius:2px;flex-shrink:0}

/* MODALS */
.mo{display:none;position:fixed;inset:0;z-index:200;
background:rgba(0,0,0,.78);backdrop-filter:blur(4px);-webkit-backdrop-filter:blur(4px);
align-items:flex-end;justify-content:center}
.mo.open{display:flex}
.md{background:var(–bg1);border:1px solid var(–brd2);border-radius:16px 16px 0 0;
width:100%;max-width:480px;max-height:90vh;overflow-y:auto;
padding:18px 18px calc(18px + var(–sib));
animation:su .22s ease;position:relative}
@media(min-width:480px){.mo{align-items:center}.md{border-radius:14px;max-height:85vh}}
@keyframes su{from{transform:translateY(36px);opacity:0}to{transform:none;opacity:1}}
.mh{width:34px;height:3px;background:var(–brd2);border-radius:2px;margin:0 auto 14px}
.mt{font-size:16px;font-weight:700;margin-bottom:3px}
.mst{font-size:11px;color:var(–mu);margin-bottom:16px}
.mc2{position:absolute;top:14px;right:14px;background:var(–bg2);border:none;
color:var(–di);width:26px;height:26px;border-radius:50%;cursor:pointer;
font-size:13px;display:flex;align-items:center;justify-content:center}
.mc2:hover{color:var(–tx)}
.fg{margin-bottom:12px}
.fl{font-size:10px;font-weight:700;text-transform:uppercase;letter-spacing:.07em;
color:var(–mu);margin-bottom:5px;display:block}
.fi{width:100%;background:var(–bg);border:1px solid var(–brd);border-radius:7px;
color:var(–tx);font-family:var(–nf);font-size:14px;padding:9px 11px;outline:none;transition:border-color .14s}
.fi:focus{border-color:var(–ac)}
.fi::placeholder{color:var(–mu)}
select.fi{font-family:var(–uf);font-size:13px;cursor:pointer}
.fr{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.tgg{display:flex;background:var(–bg);border:1px solid var(–brd);border-radius:7px;overflow:hidden;margin-bottom:12px}
.tgb{flex:1;font-family:var(–uf);font-size:13px;font-weight:700;padding:9px;
border:none;cursor:pointer;background:none;color:var(–mu);transition:all .14s}
.tgb.ab{background:var(–gr2);color:var(–gr)}.tgb.as{background:var(–re2);color:var(–re)}
.tsm{background:var(–bg);border:1px solid var(–brd);border-radius:7px;padding:11px;margin:12px 0;font-size:12px}
.tsr{display:flex;justify-content:space-between;padding:3px 0}
.tsr:not(:last-child){border-bottom:1px solid rgba(26,48,80,.4)}
.tsl{color:var(–mu)}.tsv{font-family:var(–nf);font-weight:600}
.ma{display:flex;gap:9px;margin-top:16px}
.bcf{flex:1;font-family:var(–uf);font-size:14px;font-weight:700;
border:none;border-radius:8px;padding:12px;cursor:pointer;transition:all .14s}
.bcf.buy{background:var(–gr);color:#000}.bcf.sell{background:var(–re);color:#fff}
.bcf.neu{background:var(–ac);color:#000}.bcf:active{transform:scale(.97)}
.bcn{font-family:var(–uf);font-size:13px;font-weight:600;background:var(–bg2);
border:1px solid var(–brd);border-radius:8px;color:var(–di);padding:12px 16px;cursor:pointer}
.bcn:hover{background:var(–brd)}
/* settings specific */
.key-hint{font-size:10px;color:var(–mu);margin-top:6px;line-height:1.5}
.key-hint a{color:var(–ac);text-decoration:none}
.src-list{font-size:11px;color:var(–di);line-height:1.8;padding:10px 12px;
background:var(–bg);border-radius:7px;margin-bottom:12px;border:1px solid var(–brd)}
.src-list b{color:var(–gr)}
.divider{border:none;border-top:1px solid var(–brd);margin:14px 0}

.mask-val{font-family:‘JetBrains Mono’,monospace;letter-spacing:2px;color:var(–muted);}
/* CHARTS PAGE */
#pg-charts{display:none;padding:14px 14px 40px;overflow-y:auto}
#pg-charts.active{display:block}
.ch-card{background:var(–bg1);border:1px solid var(–brd);border-radius:var(–rad);
padding:14px;margin-bottom:14px}
.ch-card-title{font-size:10px;font-weight:700;text-transform:uppercase;
letter-spacing:.09em;color:var(–mu);margin-bottom:12px;display:flex;
align-items:center;gap:6px}
.ch-card-title span{font-size:14px}
.ch-canvas-wrap{position:relative}
.ch-leg{margin-top:10px;display:flex;flex-wrap:wrap;gap:5px}
.ch-li{display:flex;align-items:center;gap:4px;font-size:10px;color:var(–di);font-family:var(–nf)}
.ch-ld{width:8px;height:8px;border-radius:2px;flex-shrink:0}
/* Chg% winners/losers badge row */
.wl-row{display:flex;flex-wrap:wrap;gap:6px;margin-top:4px}
.wl-chip{font-size:11px;font-family:var(–nf);font-weight:600;padding:4px 9px;border-radius:6px}
.wl-up{background:rgba(52,211,153,.12);color:var(–gr)}
.wl-dn{background:rgba(248,113,113,.12);color:var(–re)}
.eye-active{background:rgba(56,189,248,.15)!important;border-color:var(–ac)!important;color:var(–ac)!important;}
@media(max-width:380px){
.mv.big{font-size:16px}.mv{font-size:15px}
#met{padding:9px 11px;gap:7px}
#tw,#ch,#ab{padding:0 11px}
td,th{padding:8px 7px}
}
</style>

</head>
<body>

<div id="hdr">
  <div class="hr1">
    <div class="logo">FOLIO</div>
    <div class="hb">
      <button class="btn bg2 bsm" id="eyeBtn" onclick="toggleMask()" title="Hide values">👁</button>
      <button class="btn bg2 bsm" id="chartsTabBtn" onclick="toggleChartsPage()" title="Charts">📊</button>
      <button class="btn bg2 bsm" onclick="openSettings()">⚙</button>
      <button class="btn bg2 bsm" onclick="resetPortfolio()">⟳</button>
      <button class="btn bp" id="rfBtn" onclick="doRefresh()">
        <span id="rfi">↻</span> Refresh
      </button>
    </div>
  </div>
  <div class="hr2">
    <div class="rf"><span>1 USD = RM</span><input class="ri" id="uR" type="number" step="0.01" value="4.00"></div>
    <div class="rf"><span>1 AUD = RM</span><input class="ri" id="aR" type="number" step="0.01" value="2.75"></div>
    <div id="lu"></div>
  </div>
</div>

<div id="sb"><span id="sbm"></span><button class="sbc" onclick="hSB()">✕</button></div>

<div id="met">
  <div class="mc" style="grid-column:span 2">
    <div class="ml">Total Portfolio Value</div>
    <div class="mv big" id="m0">—</div>
    <div class="ms d" id="m0s"></div>
  </div>
  <div class="mc" style="grid-column:span 2">
    <div class="ml">Daily P&amp;L</div>
    <div class="mv" id="m2">—</div>
    <div class="ms d" id="m2s" style="font-size:9px">Refresh for live</div>
  </div>
  <div class="mc" style="grid-column:span 2">
    <div style="display:flex;justify-content:space-between;align-items:center">
      <div><div class="ml">Holdings</div><div class="mv" id="m3">—</div></div>
      <div style="text-align:right"><div class="ml">Daily Winners / Losers</div><div class="mv" id="m-wl" style="font-size:13px">—</div></div>
    </div>
  </div>
</div>

<div id="tw">
  <div class="sw" id="g-us">
    <div class="sh" onclick="togSec('us')">
      <div class="stit">🇺🇸 US Stocks &amp; ETFs<span class="sbdg" id="c-us"></span></div>
      <div class="srt"><span class="stot" id="t-us"></span><span class="sch">▾</span></div>
    </div>
    <div class="tbw"><table><thead id="h-us"></thead><tbody id="b-us"></tbody></table></div>
  </div>
  <div class="sw" id="g-cr">
    <div class="sh" onclick="togSec('cr')">
      <div class="stit">₿ Crypto<span class="sbdg" id="c-cr"></span></div>
      <div class="srt"><span class="stot" id="t-cr"></span><span class="sch">▾</span></div>
    </div>
    <div class="tbw"><table><thead id="h-cr"></thead><tbody id="b-cr"></tbody></table></div>
  </div>
  <div class="sw" id="g-my">
    <div class="sh" onclick="togSec('my')">
      <div class="stit">🇲🇾 MY Stocks<span class="sbdg" id="c-my"></span></div>
      <div class="srt"><span class="stot" id="t-my"></span><span class="sch">▾</span></div>
    </div>
    <div class="tbw"><table><thead id="h-my"></thead><tbody id="b-my"></tbody></table></div>
  </div>
  <div class="sw" id="g-ot">
    <div class="sh" onclick="togSec('ot')">
      <div class="stit">🏅 Other Assets<span class="sbdg" id="c-ot"></span></div>
      <div class="srt"><span class="stot" id="t-ot"></span><span class="sch">▾</span></div>
    </div>
    <div class="tbw"><table><thead id="h-ot"></thead><tbody id="b-ot"></tbody></table></div>
  </div>
  <div class="sw" id="g-ca">
    <div class="sh" onclick="togSec('ca')">
      <div class="stit">💵 Cash<span class="sbdg" id="c-ca"></span></div>
      <div class="srt"><span class="stot" id="t-ca"></span><span class="sch">▾</span></div>
    </div>
    <div class="tbw"><table><thead id="h-ca"></thead><tbody id="b-ca"></tbody></table></div>
  </div>
</div>

<div id="ab"><button class="badd" onclick="openAdd()">＋ Add Asset</button></div>

<!-- ── CHARTS PAGE ── -->

<div id="pg-charts">
  <div id="ch-body">
    <div style="text-align:center;padding:40px;color:var(--mu);font-size:12px">
      Loading charts…
    </div>
  </div>
</div>

<!-- charts moved to Charts tab -->

<!-- ── SETTINGS MODAL ── -->

<div class="mo" id="mo-st" onclick="ovClick(event,'mo-st')">
  <div class="md">
    <div class="mh"></div>
    <button class="mc2" onclick="closeMo('mo-st')">✕</button>
    <div class="mt">⚙ Settings</div>
    <div class="mst">Configure price sources &amp; API key</div>

```
<div class="src-list">
  <b>Always free</b> — Binance for crypto (no key needed)<br>
  <b>Finnhub key</b> — reliable US stocks, free forever, no credit card<br>
  <b>Anthropic key</b> — all-in-one AI fetch (optional, costs ~$0.01/refresh)
</div>

<div class="fg">
  <label class="fl">🟢 Finnhub API Key — Free Stock Prices</label>
  <input class="fi" id="st-fh" type="password" placeholder="Paste Finnhub key here…" autocomplete="off" spellcheck="false">
  <div class="key-hint">
    Free forever, no credit card:<br>
    1. Go to <a href="https://finnhub.io" target="_blank">finnhub.io</a> → "Get free API key" → sign in with Google<br>
    2. Copy your key and paste it above.<br>
    60 requests/min free. Stored only on your device.
  </div>
</div>

<div class="fg" style="margin-top:4px">
  <label class="fl">⚡ Anthropic API Key — AI-powered (optional)</label>
  <input class="fi" id="st-key" type="password" placeholder="sk-ant-api03-…" autocomplete="off" spellcheck="false">
  <div class="key-hint">
    Fetches all assets at once via web search. Get key at <a href="https://console.anthropic.com" target="_blank">console.anthropic.com</a>
  </div>
</div>

<hr class="divider">
<div class="fg">
  <label class="fl">USD → MYR Rate</label>
  <input class="fi" id="st-usd" type="number" step="0.01" placeholder="4.00">
</div>
<div class="fg">
  <label class="fl">AUD → MYR Rate</label>
  <input class="fi" id="st-aud" type="number" step="0.01" placeholder="2.75">
</div>

<div class="ma">
  <button class="bcn" onclick="closeMo('mo-st')">Cancel</button>
  <button class="bcf neu" onclick="saveSettings()">Save Settings</button>
</div>
```

  </div>
</div>

<!-- ── TRADE MODAL ── -->

<div class="mo" id="mo-tr" onclick="ovClick(event,'mo-tr')">
  <div class="md">
    <div class="mh"></div>
    <button class="mc2" onclick="closeMo('mo-tr')">✕</button>
    <div class="mt" id="tr-t">Trade</div>
    <div class="mst" id="tr-s"></div>
    <div id="tr-b"></div>
  </div>
</div>

<!-- ── EDIT PRICE MODAL ── -->

<div class="mo" id="mo-ep" onclick="ovClick(event,'mo-ep')">
  <div class="md">
    <div class="mh"></div>
    <button class="mc2" onclick="closeMo('mo-ep')">✕</button>
    <div class="mt" id="ep-t">Update Price</div>
    <div class="mst" id="ep-s"></div>
    <div class="fg">
      <label class="fl" id="ep-l">Value</label>
      <input class="fi" id="ep-v" type="number" step="any">
    </div>
    <div class="ma">
      <button class="bcn" onclick="closeMo('mo-ep')">Cancel</button>
      <button class="bcf neu" onclick="confEP()">Update</button>
    </div>
  </div>
</div>

<!-- ── ADD MODAL ── -->

<div class="mo" id="mo-ad" onclick="ovClick(event,'mo-ad')">
  <div class="md">
    <div class="mh"></div>
    <button class="mc2" onclick="closeMo('mo-ad')">✕</button>
    <div class="mt">Add Asset</div>
    <div class="mst">Add a new position to your portfolio</div>
    <div class="fr">
      <div class="fg"><label class="fl">Ticker</label><input class="fi" id="a-tk" placeholder="AAPL"></div>
      <div class="fg"><label class="fl">Type</label>
        <select class="fi" id="a-ty" onchange="togAddF()">
          <option value="US_STOCK">US Stock</option><option value="ETF">ETF</option>
          <option value="MY_STOCK">MY Stock</option><option value="CRYPTO">Crypto</option>
          <option value="CASH">Cash</option><option value="OTHER">Other</option>
        </select>
      </div>
    </div>
    <div class="fg"><label class="fl">Full Name</label><input class="fi" id="a-nm" placeholder="Company name"></div>
    <div class="fr">
      <div class="fg"><label class="fl">Sector</label>
        <select class="fi" id="a-se">
          <option>Technology</option><option>Consumer/EV</option><option>Finance</option>
          <option>ETF</option><option>Crypto</option><option>REITs</option>
          <option>Property/Construction</option><option>Utilities</option>
          <option>Consumer Staples</option><option>Commodities</option>
          <option>Cash &amp; Fixed Income</option>
        </select>
      </div>
      <div class="fg"><label class="fl">Currency</label>
        <select class="fi" id="a-cu"><option value="USD">USD</option><option value="MYR">MYR</option><option value="AUD">AUD</option></select>
      </div>
    </div>
    <div id="a-lf">
      <div class="fr">
        <div class="fg"><label class="fl">Units</label><input class="fi" id="a-un" type="number" step="any" placeholder="0"></div>
        <div class="fg"><label class="fl">Avg Cost</label><input class="fi" id="a-ac" type="number" step="any" placeholder="0.00"></div>
      </div>
    </div>
    <div id="a-mf" style="display:none">
      <div class="fg"><label class="fl">Current Value (native currency)</label>
        <input class="fi" id="a-vv" type="number" step="any" placeholder="0.00"></div>
    </div>
    <div class="ma">
      <button class="bcn" onclick="closeMo('mo-ad')">Cancel</button>
      <button class="bcf neu" onclick="confAdd()">Add to Portfolio</button>
    </div>
  </div>
</div>

<script>
// ══════════════════════════════════════════════════════
//  BINANCE symbol map for crypto
// ══════════════════════════════════════════════════════
const BN = {BTC:'BTCUSDT',ETH:'ETHUSDT',XRP:'XRPUSDT',DOGE:'DOGEUSDT'};
// USDT is always $1 — hardcoded

// Yahoo Finance ticker normalisation
function toYF(t){ return t==='BRK.B'?'BRK-B':t.replace(/\./g,'-') }
function frYF(t){ return t==='BRK-B'?'BRK.B':t }

// ══════════════════════════════════════════════════════
//  DEFAULT HOLDINGS
// ══════════════════════════════════════════════════════
let _idc=Date.now();
const uid=()=>(++_idc).toString(36);

const DEFS=[
  // US Stocks / ETFs
  {ticker:'VOO',  name:'Vanguard S&P 500 ETF',       type:'ETF',     sector:'ETF',                  cur:'USD',units:9.2248, ac:656.42},
  {ticker:'TSLA', name:'Tesla Inc',                   type:'US_STOCK',sector:'Consumer/EV',          cur:'USD',units:14,     ac:376.30},
  {ticker:'AMD',  name:'Advanced Micro Devices',      type:'US_STOCK',sector:'Technology',           cur:'USD',units:11,     ac:347.81},
  {ticker:'GOOGL',name:'Alphabet Inc (Class A)',      type:'US_STOCK',sector:'Technology',           cur:'USD',units:10,     ac:344.40},
  {ticker:'SOFI', name:'SoFi Technologies',           type:'US_STOCK',sector:'Finance',              cur:'USD',units:113,    ac:18.44},
  {ticker:'META', name:'Meta Platforms',              type:'US_STOCK',sector:'Technology',           cur:'USD',units:2.48,   ac:675.03},
  {ticker:'GRAB', name:'Grab Holdings',               type:'US_STOCK',sector:'Consumer/EV',          cur:'USD',units:140,    ac:3.90},
  {ticker:'BRK.B',name:'Berkshire Hathaway B',        type:'US_STOCK',sector:'Finance',              cur:'USD',units:1,      ac:469.32},
  {ticker:'NVDA', name:'NVIDIA Corp',                 type:'US_STOCK',sector:'Technology',           cur:'USD',units:0.8535, ac:208.27},
  // Crypto
  {ticker:'BTC',  name:'Bitcoin',  type:'CRYPTO',sector:'Crypto',cur:'USD',units:0.008114,  ac:78000},
  {ticker:'ETH',  name:'Ethereum', type:'CRYPTO',sector:'Crypto',cur:'USD',units:0.0765264, ac:2329},
  {ticker:'XRP',  name:'XRP',      type:'CRYPTO',sector:'Crypto',cur:'USD',units:185.28,    ac:1.4266},
  {ticker:'DOGE', name:'Dogecoin', type:'CRYPTO',sector:'Crypto',cur:'USD',units:3457,      ac:0.09843},
  {ticker:'USDT', name:'Tether',   type:'CRYPTO',sector:'Crypto',cur:'USD',units:61.8,      ac:1.00},
  // MY Stocks (manual price entry)
  {ticker:'BNASTRA',   name:'Binastra Corporation',       type:'MY_STOCK',sector:'Property/Construction',cur:'MYR',units:5700, ac:1.96},
  {ticker:'EXSIMHB',   name:'Exsim Hospitality Berhad',   type:'MY_STOCK',sector:'REITs',               cur:'MYR',units:31250,ac:0.305},
  {ticker:'SUNREIT',   name:'Sunway REIT',                 type:'MY_STOCK',sector:'REITs',               cur:'MYR',units:2200, ac:2.41},
  {ticker:'TENAGA',    name:'Tenaga Nasional',             type:'MY_STOCK',sector:'Utilities',           cur:'MYR',units:300,  ac:14.66},
  {ticker:'CKI',       name:'Cuckoo International',        type:'MY_STOCK',sector:'Property/Construction',cur:'MYR',units:4500,ac:0.45},
  {ticker:'EXSIMHB-WA',name:'Exsim Hospitality Warrants', type:'MY_STOCK',sector:'REITs',               cur:'MYR',units:8650, ac:0.17},
  {ticker:'MAYBANK',   name:'Malayan Banking Berhad',      type:'MY_STOCK',sector:'Finance',             cur:'MYR',units:100,  ac:11.16},
  {ticker:'FFB',       name:'Farm Fresh Berhad',           type:'MY_STOCK',sector:'Consumer Staples',    cur:'MYR',units:200,  ac:2.43},
  // Manual total-value assets
  {ticker:'GOLD',    name:'Physical Gold (18g)', type:'OTHER',sector:'Commodities',        cur:'MYR',isM:true,mv:10800},
  {ticker:'VERSA-C', name:'Versa Cash Account',  type:'CASH', sector:'Cash & Fixed Income',cur:'MYR',isM:true,mv:2620.66},
  {ticker:'VERSA-B', name:'Versa Bond Fund',      type:'CASH', sector:'Cash & Fixed Income',cur:'MYR',isM:true,mv:501.50},
  {ticker:'GX-BANK', name:'GX Bank Savings',      type:'CASH', sector:'Cash & Fixed Income',cur:'MYR',isM:true,mv:12109.39},
  {ticker:'RYT-BANK',name:'RYT Bank Savings',     type:'CASH', sector:'Cash & Fixed Income',cur:'MYR',isM:true,mv:4855.27},
  {ticker:'AUD-CASH',name:'AUD Cash',              type:'CASH', sector:'Cash & Fixed Income',cur:'AUD',isM:true,mv:11000},
].map(h=>({...h,id:uid()}));

// ══════════════════════════════════════════════════════
//  STATE
// ══════════════════════════════════════════════════════
const LS='folio_v6';
let S={h:[],p:{},rt:{USD:4,AUD:2.75},lu:null,so:{},apiKey:'',finnhubKey:''};
let _masked=false;

function save(){localStorage.setItem(LS,JSON.stringify(S))}
function load(){
  try{const d=JSON.parse(localStorage.getItem(LS)||'null');if(d){Object.assign(S,d);return;}}catch(e){}
  S.h=DEFS.map(h=>({...h,id:uid()}));
}

// ══════════════════════════════════════════════════════
//  CALC
// ══════════════════════════════════════════════════════
const rate=c=>c==='USD'?S.rt.USD:c==='AUD'?S.rt.AUD:1;
function effP(h){
  if(h.isM)return null;
  const lp=S.p[h.ticker];
  if(lp)return lp.price;
  return h.cp??h.ac;
}
function mvR(h){return h.isM?h.mv*rate(h.cur):effP(h)*h.units*rate(h.cur);}
function costR(h){return h.isM?null:h.ac*h.units*rate(h.cur);}
function pnlR(h){const c=costR(h);return c==null?null:mvR(h)-c;}
function pnlP(h){const c=costR(h);return(!c||c===0)?null:(pnlR(h)/c)*100;}
function dayR(h){
  if(h.isM)return 0;
  const p=S.p[h.ticker];
  if(!p||p.change==null)return 0;
  return p.change*h.units*rate(h.cur);
}

// ══════════════════════════════════════════════════════
//  FORMAT
// ══════════════════════════════════════════════════════
const fRM =v=>v==null||isNaN(v)?'—':'RM '+Math.abs(v).toLocaleString('en-MY',{minimumFractionDigits:2,maximumFractionDigits:2});
const fUSD=v=>v==null||isNaN(v)?'—':'$'+Math.abs(v).toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
function fN(v,c){if(v==null||isNaN(v))return'—';return c==='USD'?fUSD(v):'RM '+Math.abs(v).toLocaleString('en-MY',{minimumFractionDigits:2,maximumFractionDigits:4});}
function fU(u){if(u==null)return'—';return Number.isInteger(u)?String(u):u.toFixed(4).replace(/\.?0+$/,'')||'0';}
function fSgn(v,fmt){if(v==null||isNaN(v))return'<span class="d">—</span>';return`<span class="${v>=0?'g':'r'}">${v>=0?'+':'−'}${fmt(Math.abs(v))}</span>`;}
function fPct(v){if(v==null||isNaN(v))return'<span class="d">—</span>';return`<span class="${v>=0?'g':'r'}">${v>=0?'+':'−'}${Math.abs(v).toFixed(2)}%</span>`;}

// ══════════════════════════════════════════════════════
//  GROUP / BADGE
// ══════════════════════════════════════════════════════
function grp(h){return h.type==='US_STOCK'||h.type==='ETF'?'us':h.type==='CRYPTO'?'cr':h.type==='MY_STOCK'?'my':h.type==='OTHER'?'ot':'ca';}
function bdg(h){
  const lbl={US_STOCK:'US',ETF:'US',CRYPTO:'₿',MY_STOCK:'MY',CASH:'$',OTHER:'◆'}[h.type]||'?';
  const cls={US_STOCK:'bu',ETF:'bu',CRYPTO:'bc',MY_STOCK:'bm',CASH:'bca',OTHER:'bo'}[h.type]||'bca';
  return`<span class="tbdg ${cls}">${lbl}</span>`;
}

// ══════════════════════════════════════════════════════
//  ── PRICE SOURCES ──
//
//  METHOD A  (if Anthropic API key set):
//    → Single Anthropic web_search call for all live assets
//    → Most reliable; works on all browsers/iOS
//
//  METHOD B  (no API key):
//    Crypto → Binance public API (CORS-open, no key needed)
//    Stocks → Yahoo Finance, with corsproxy.io as fallback
// ══════════════════════════════════════════════════════

// ── METHOD A: Anthropic API ──
async function fetchViaAnthropic(apiKey) {
  const liveH = S.h.filter(h=>!h.isM&&h.type!=='MY_STOCK');
  const stocks = liveH.filter(h=>h.type!=='CRYPTO').map(h=>h.ticker);
  const crypto = liveH.filter(h=>h.type==='CRYPTO').map(h=>h.ticker);

  const prompt = `Search for the CURRENT live market prices for these assets right now (${new Date().toUTCString()}).

US Stocks/ETFs (prices in USD): ${stocks.join(', ')}
Cryptocurrencies (prices in USD): ${crypto.join(', ')}

Return ONLY a raw JSON array — NO markdown, NO backticks, NO explanation, just the array:
[{"ticker":"TSLA","price":287.50,"change":4.20,"changePct":1.49},{"ticker":"BTC","price":95000,"change":-500,"changePct":-0.52}]

Fields: ticker (exactly as listed above), price (current price as a number), change (price change from previous close), changePct (percentage change, e.g. 1.49 means +1.49%)`;

  const res = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': apiKey,
      'anthropic-version': '2023-06-01',
      'anthropic-dangerous-direct-browser-calls': 'true'
    },
    body: JSON.stringify({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 1000,
      tools: [{type:'web_search_20250305',name:'web_search'}],
      messages: [{role:'user',content:prompt}]
    })
  });

  if (!res.ok) {
    const err = await res.json().catch(()=>({}));
    throw new Error(err.error?.message || 'API error ' + res.status);
  }

  const d = await res.json();
  const text = (d.content||[]).filter(b=>b.type==='text').map(b=>b.text).join('');
  const match = text.match(/\[[\s\S]*?\]/);
  if (!match) throw new Error('No JSON in response');

  const prices = JSON.parse(match[0]);
  let n = 0;
  for (const p of prices) {
    if (p.ticker && p.price != null) {
      S.p[p.ticker] = {price:p.price, change:p.change??0, changePct:p.changePct??0, live:true};
      n++;
    }
  }
  return n;
}

// ── METHOD B1: Binance for crypto ──
// data-api.binance.vision is the CORS-open mirror — works on iOS Safari
async function fetchCryptoBinance() {
  const BASE = 'https://data-api.binance.vision/api/v3/ticker/24hr';
  const rev = Object.fromEntries(Object.entries(BN).map(([k,v])=>[v,k]));
  let n = 0;

  // Try batch first
  try {
    const syms = JSON.stringify(Object.values(BN));
    const res = await fetch(`${BASE}?symbols=${encodeURIComponent(syms)}`, {cache:'no-store'});
    if (!res.ok) throw new Error('batch ' + res.status);
    const rows = await res.json();
    for (const row of rows) {
      const tk = rev[row.symbol];
      if (tk) {
        const price = parseFloat(row.lastPrice);
        const change = parseFloat(row.priceChange);
        const changePct = parseFloat(row.priceChangePercent);
        if (price > 0) { S.p[tk] = {price, change, changePct, live:true}; n++; }
      }
    }
    if (n > 0) {
      S.p['USDT'] = {price:1.00, change:0, changePct:0, live:true};
      return n + 1;
    }
    throw new Error('empty batch');
  } catch(batchErr) {
    // Per-ticker fallback (same CORS-open endpoint)
    for (const [tk, sym] of Object.entries(BN)) {
      try {
        const res = await fetch(`${BASE}?symbol=${sym}`, {cache:'no-store'});
        if (!res.ok) continue;
        const row = await res.json();
        const price = parseFloat(row.lastPrice);
        const change = parseFloat(row.priceChange);
        const changePct = parseFloat(row.priceChangePercent);
        if (price > 0) { S.p[tk] = {price, change, changePct, live:true}; n++; }
      } catch(e) {}
    }
    if (!n) throw new Error('Binance unreachable (' + batchErr.message + ')');
    S.p['USDT'] = {price:1.00, change:0, changePct:0, live:true};
    return n + 1;
  }
}

// ── METHOD B2b: Finnhub for stocks (free API key) ──
async function fetchStocksFinnhub(holdings, token) {
  if (!holdings.length) return 0;
  // Fetch all stocks in parallel
  const results = await Promise.allSettled(
    holdings.map(async h => {
      const url = `https://finnhub.io/api/v1/quote?symbol=${h.ticker}&token=${token}`;
      const r = await fetch(url, {cache:'no-store'});
      if (!r.ok) throw new Error(h.ticker + ' HTTP ' + r.status);
      const d = await r.json();
      // d.c = current price, d.d = change, d.dp = change%, d.pc = prev close
      if (!d.c || d.c === 0) throw new Error(h.ticker + ' no data');
      S.p[h.ticker] = {price:d.c, change:d.d??0, changePct:d.dp??0, live:true};
    })
  );
  const ok   = results.filter(r=>r.status==='fulfilled').length;
  const fail = results.filter(r=>r.status==='rejected');
  if (!ok && fail.length) throw new Error('Finnhub: ' + fail[0].reason?.message);
  return ok;
}

// ── METHOD B3: Yahoo Finance for stocks (no key, CORS proxy fallback) ──
async function fetchStocksYF(holdings) {
  if (!holdings.length) return 0;
  const syms = holdings.map(h=>toYF(h.ticker)).join(',');
  const yfUrl = `https://query1.finance.yahoo.com/v7/finance/quote?symbols=${syms}&lang=en-US&region=US&corsDomain=finance.yahoo.com`;

  let data = null;
  let lastErr = '';

  // Attempt 1: Direct
  try {
    const r = await fetch(yfUrl, {cache:'no-store'});
    if (r.ok) { data = await r.json(); }
    else lastErr = 'YF direct HTTP ' + r.status;
  } catch(e) { lastErr = 'YF direct: ' + e.message; }

  // Attempt 2: corsproxy.io
  if (!data) {
    try {
      const r = await fetch('https://corsproxy.io/?' + encodeURIComponent(yfUrl), {cache:'no-store'});
      if (r.ok) { data = await r.json(); }
      else lastErr = 'corsproxy HTTP ' + r.status;
    } catch(e) { lastErr = 'corsproxy: ' + e.message; }
  }

  // Attempt 3: allorigins proxy
  if (!data) {
    try {
      const r = await fetch('https://api.allorigins.win/raw?url=' + encodeURIComponent(yfUrl), {cache:'no-store'});
      if (r.ok) { data = await r.json(); }
      else lastErr = 'allorigins HTTP ' + r.status;
    } catch(e) { lastErr = 'allorigins: ' + e.message; }
  }

  if (!data) throw new Error('All stock sources failed: ' + lastErr);

  const rows = data.quoteResponse?.result || [];
  if (!rows.length) throw new Error('No quotes returned');

  let n = 0;
  for (const q of rows) {
    const tk = frYF(q.symbol);
    if (q.regularMarketPrice != null) {
      S.p[tk] = {
        price: q.regularMarketPrice,
        change: q.regularMarketChange ?? 0,
        changePct: q.regularMarketChangePercent ?? 0,
        live: true
      };
      n++;
    }
  }
  return n;
}

// ── MAIN REFRESH ──
async function doRefresh() {
  const btn = document.getElementById('rfBtn');
  const ico = document.getElementById('rfi');
  btn.classList.add('bld'); ico.classList.add('spin');

  const msgs = []; let anyOk = false;

  if (S.apiKey) {
    // Anthropic all-in-one (if key set)
    try {
      const n = await fetchViaAnthropic(S.apiKey);
      msgs.push(`✓ ${n} assets via Anthropic AI`);
      anyOk = true;
    } catch(e) {
      msgs.push(`✗ Anthropic: ${e.message}`);
    }
  }

  if (!anyOk) {
    // Crypto always via Binance (free, no key)
    try {
      const n = await fetchCryptoBinance();
      msgs.push(`✓ ${n} crypto via Binance`);
      anyOk = true;
    } catch(e) {
      msgs.push(`✗ Crypto (Binance): ${e.message}`);
    }

    // Stocks: Finnhub key → else Yahoo Finance proxy
    const usH = S.h.filter(h=>!h.isM&&(h.type==='US_STOCK'||h.type==='ETF'));
    if (S.finnhubKey) {
      try {
        const n = await fetchStocksFinnhub(usH, S.finnhubKey);
        msgs.push(`✓ ${n} stocks via Finnhub`);
        anyOk = true;
      } catch(e) {
        msgs.push(`✗ Finnhub: ${e.message}`);
        // fallback to Yahoo Finance
        try {
          const n = await fetchStocksYF(usH);
          msgs.push(`✓ ${n} stocks via Yahoo Finance (fallback)`);
          anyOk = true;
        } catch(e2) { msgs.push(`✗ Yahoo: ${e2.message}`); }
      }
    } else {
      try {
        const n = await fetchStocksYF(usH);
        msgs.push(`✓ ${n} stocks via Yahoo Finance`);
        anyOk = true;
      } catch(e) {
        msgs.push(`✗ Stocks: ${e.message}`);
      }
    }
  }

  btn.classList.remove('bld'); ico.classList.remove('spin');

  if (anyOk) {
    S.lu = new Date().toLocaleTimeString();
    document.getElementById('lu').textContent = 'Live · ' + S.lu;
    save(); renAll();
    showSB('ok', msgs.join(' · '));
  } else {
    const hint = ' <span class="aky" onclick="openSettings()">Add free Finnhub key →</span>';
    showSB('er', msgs.join(' · ') + hint, true);
  }
}

// ══════════════════════════════════════════════════════
//  SETTINGS
// ══════════════════════════════════════════════════════
function openSettings() {
  document.getElementById('st-fh').value  = S.finnhubKey || '';
  document.getElementById('st-key').value = S.apiKey || '';
  document.getElementById('st-usd').value = S.rt.USD;
  document.getElementById('st-aud').value = S.rt.AUD;
  openMo('mo-st');
}

function saveSettings() {
  const fhKey  = document.getElementById('st-fh').value.trim();
  const antKey = document.getElementById('st-key').value.trim();
  const usd    = parseFloat(document.getElementById('st-usd').value);
  const aud    = parseFloat(document.getElementById('st-aud').value);
  S.finnhubKey = fhKey;
  S.apiKey     = antKey;
  if (!isNaN(usd)&&usd>0) { S.rt.USD=usd; document.getElementById('uR').value=usd; }
  if (!isNaN(aud)&&aud>0) { S.rt.AUD=aud; document.getElementById('aR').value=aud; }
  save(); renAll();
  closeMo('mo-st');
  const who = antKey ? 'Anthropic key' : fhKey ? 'Finnhub key' : 'settings (free sources)';
  showSB('ok', `✓ Saved ${who} — tap Refresh for live prices`);
}

// ══════════════════════════════════════════════════════
//  MASK / PRIVACY
// ══════════════════════════════════════════════════════
function toggleMask(){
  _masked=!_masked;
  const btn=document.getElementById('eyeBtn');
  btn.textContent=_masked?'🙈':'👁';
  btn.classList.toggle('eye-active',_masked);
  renAll(); // re-render with ***** in place of all values
}
// Returns ***** when masked, real value HTML when not
function mval(html){
  if(_masked) return'<span class="mask-val">*****</span>';
  return html;
}

// ══════════════════════════════════════════════════════
//  METRICS
// ══════════════════════════════════════════════════════
function renMet() {
  const hs=S.h;
  const tot=hs.reduce((s,h)=>s+mvR(h),0);
  const day=hs.reduce((s,h)=>s+dayR(h),0);
  const hasLive=Object.values(S.p).some(p=>p.live);

  si('m0',mval('RM '+tot.toLocaleString('en-MY',{minimumFractionDigits:2,maximumFractionDigits:2})));
  si('m0s',hs.length+' positions');

  if(hasLive){
    const ds=day>=0?'+':'−',dc=day>=0?'g':'r';
    const dayPct=tot>0?Math.abs(day/tot*100).toFixed(2):0;
    si('m2',mval(`<span class="${dc}">${ds}RM ${Math.abs(day).toLocaleString('en-MY',{minimumFractionDigits:2,maximumFractionDigits:2})}</span>`));
    si('m2s',`<span class="${dc}">${ds}${dayPct}% today</span>`);
  }else{
    si('m2','<span class="d" style="font-size:14px">—</span>');
    si('m2s','<span style="color:var(--mu);font-size:9px">Hit ↻ Refresh for live data</span>');
  }
  si('m3',hs.length);

  // Winners & Losers
  const live=hs.filter(h=>!h.isM&&S.p[h.ticker]?.live);
  const sorted=[...live].sort((a,b)=>(S.p[b.ticker]?.changePct||0)-(S.p[a.ticker]?.changePct||0));
  const top=sorted.slice(0,3),bot=sorted.slice(-3).reverse();
  const chip=(h,cls)=>{const pct=(S.p[h.ticker]?.changePct||0);return`<div class="wl-chip ${cls}">${h.ticker} ${pct>=0?'+':''}${pct.toFixed(2)}%</div>`;};
  const wlHtml=top.length?`<div class="wl-row">${top.map(h=>chip(h,'wl-up')).join('')}${bot.filter(h=>!top.includes(h)).map(h=>chip(h,'wl-dn')).join('')}</div>`:'<span class="d" style="font-size:11px">Refresh for live data</span>';
  si('m-wl',wlHtml);
}

// ══════════════════════════════════════════════════════
//  TABLE
// ══════════════════════════════════════════════════════
const COLS=[
  {k:'ticker',lb:'Ticker',la:1},{k:'name',lb:'Name',la:1},{k:'sector',lb:'Sector',la:1},
  {k:'units',lb:'Units'},{k:'price',lb:'Live Price'},
  {k:'change',lb:'Change'},{k:'chgPct',lb:'Chg %'},
  {k:'mv',lb:'Value (MYR)'},{k:'pnl',lb:'P&L (MYR)'},{k:'wt',lb:'Weight %'},
  {k:'act',lb:''},
];

function mkTH(gk){
  const s=S.so[gk]||{col:'mv',dir:'desc'};
  return'<tr>'+COLS.map(c=>{
    if(c.k==='act')return'<th></th>';
    const la=c.la?' la':'',stk=c.k==='ticker'?' stk':'';
    const sc=s.col===c.k?(s.dir==='asc'?' sa':' sd'):'';
    return`<th class="${la}${stk}${sc}" onclick="sortG('${gk}','${c.k}')">${c.lb}</th>`;
  }).join('')+'</tr>';
}

function sVal(h,k){
  const _tot=S.h.reduce((s,x)=>s+mvR(x),0);
  switch(k){
    case'ticker':return h.ticker;case'name':return h.name;case'sector':return h.sector;
    case'units':return h.units||0;
    case'price':return effP(h)||0;case'change':return(S.p[h.ticker]||{}).change||0;
    case'chgPct':return(S.p[h.ticker]||{}).changePct||0;
    case'mv':return mvR(h);case'pnl':return pnlR(h)||0;
    case'wt':return _tot>0?mvR(h)/_tot*100:0;
    default:return 0;
  }
}

function sortG(gk,col){
  const s=S.so[gk]||{col:'mv',dir:'desc'};
  S.so[gk]={col,dir:s.col===col?(s.dir==='asc'?'desc':'asc'):(['ticker','name','sector'].includes(col)?'asc':'desc')};
  renTbl();
}

function mkRow(h){
  const mv_=mvR(h),pnl_=pnlR(h),pp=pnlP(h);
  const lp=S.p[h.ticker],live=lp?.live;

  let pc;
  if(h.isM){
    const dv=h.cur==='AUD'?'A$'+h.mv.toLocaleString('en-AU',{minimumFractionDigits:2}):'RM'+h.mv.toLocaleString('en-MY',{minimumFractionDigits:2});
    pc=`<span class="nm">${dv}</span> <button class="ep" onclick="openEP('${h.id}')" title="Edit">✏️</button>`;
  }else if(h.type==='MY_STOCK'){
    const cp=h.cp??h.ac;
    pc=`<span class="nm">RM${cp.toLocaleString('en-MY',{minimumFractionDigits:3})}</span> <button class="ep" onclick="openEP('${h.id}')" title="Update Bursa price">✏️</button>`;
  }else if(live){
    const pf=h.cur==='USD'?fUSD(lp.price):'RM'+lp.price.toFixed(4);
    pc=`<span class="dot"></span><span class="nm">${pf}</span>`;
  }else{
    pc='<span class="d">—</span>';
  }

  const showCh=!h.isM&&h.type!=='MY_STOCK'&&live;
  const chH=showCh?fSgn(lp.change,v=>h.cur==='USD'?fUSD(v):'RM'+v.toFixed(4)):'<span class="d">—</span>';
  const cpH=showCh?fPct(lp.changePct):'<span class="d">—</span>';

  const tot_=S.h.reduce((s,x)=>s+mvR(x),0);
  const wt_=tot_>0?(mv_/tot_*100):0;
  const pnlH=pnl_!=null?mval(`<span class="${pnl_>=0?'g':'r'} nm">${pnl_>=0?'+':'−'}RM ${Math.abs(pnl_).toLocaleString('en-MY',{minimumFractionDigits:2,maximumFractionDigits:2})}</span>`):'<span class="d">—</span>';
  const wtH=`<span class="nm" style="color:var(--di)">${wt_.toFixed(2)}%</span>`;
  const unitF=h.isM?'<span class="d">—</span>':mval(`<span class="nm">${fU(h.units)}</span>`);

  return`<tr>
    <td class="stc">${bdg(h)}<span class="tsym">${h.ticker}</span></td>
    <td class="la"><span class="tnm">${h.name}</span></td>
    <td class="la"><span class="tsc">${h.sector}</span></td>
    <td>${unitF}</td>
    <td class="prc">${pc}</td>
    <td>${chH}</td><td>${cpH}</td>
    <td class="nm" style="font-weight:700">${mval(fRM(mv_))}</td>
    <td>${pnlH}</td><td>${wtH}</td>
    <td><div class="abt">
      <button class="btr" onclick="openTr('${h.id}')">Trade</button>
      <button class="brm" onclick="remH('${h.id}')">✕</button>
    </div></td>
  </tr>`;
}

function renTbl(){
  const grps={us:[],cr:[],my:[],ot:[],ca:[]};
  S.h.forEach(h=>grps[grp(h)].push(h));
  const meta={
    us:{c:'c-us',t:'t-us',h:'h-us',b:'b-us'},
    cr:{c:'c-cr',t:'t-cr',h:'h-cr',b:'b-cr'},
    my:{c:'c-my',t:'t-my',h:'h-my',b:'b-my'},
    ot:{c:'c-ot',t:'t-ot',h:'h-ot',b:'b-ot'},
    ca:{c:'c-ca',t:'t-ca',h:'h-ca',b:'b-ca'},
  };
  for(const[gk,hs] of Object.entries(grps)){
    const m=meta[gk];
    const s=S.so[gk]||{col:'mv',dir:'desc'};
    const srt=[...hs].sort((a,b)=>{
      const av=sVal(a,s.col),bv=sVal(b,s.col);
      return typeof av==='string'?(s.dir==='asc'?av.localeCompare(bv):bv.localeCompare(av)):(s.dir==='asc'?av-bv:bv-av);
    });
    const tot=hs.reduce((s,h)=>s+mvR(h),0);
    si(m.c,hs.length);
    si(m.t,'RM '+tot.toLocaleString('en-MY',{minimumFractionDigits:2,maximumFractionDigits:2}));
    si(m.h,mkTH(gk));
    si(m.b,srt.length?srt.map(mkRow).join(''):`<tr><td colspan="12" style="text-align:center;padding:20px;color:var(--mu);font-size:12px">No holdings</td></tr>`);
  }
}

function togSec(k){document.getElementById('g-'+k).classList.toggle('col');}

// ══════════════════════════════════════════════════════
//  CHARTS  (8 charts)
// ══════════════════════════════════════════════════════
const PAL=['#60a5fa','#34d399','#fbbf24','#f87171','#a78bfa','#2dd4bf','#fb923c','#e879f9','#4ade80','#facc15','#38bdf8','#f472b6','#84cc16','#6366f1','#ef4444','#10b981'];
const GBASE={color:'rgba(255,255,255,0)',grid:{color:'rgba(255,255,255,0.05)'},ticks:{color:'#5a7a9a',font:{size:9,family:'JetBrains Mono'}}};
const GBASE_Y={...GBASE,grid:{display:false}};
let _charts={};
let _chartsOpen=false;

function toggleChartsPage(){
  _chartsOpen=!_chartsOpen;
  const pg=document.getElementById('pg-charts');
  const btn=document.getElementById('chartsTabBtn');
  const main=document.getElementById('tw');
  const metDiv=document.getElementById('met');
  const ab=document.getElementById('ab');
  if(_chartsOpen){
    pg.classList.add('active');
    main.style.display='none';
    ab.style.display='none';
    btn.style.background='rgba(56,189,248,.15)';
    btn.style.borderColor='var(--ac)';
    btn.style.color='var(--ac)';
    renCh();
  } else {
    pg.classList.remove('active');
    main.style.display='';
    ab.style.display='';
    btn.style.background='';
    btn.style.borderColor='';
    btn.style.color='';
  }
}

function mkCanvas(id,h){return`<div class="ch-canvas-wrap" style="height:${h||200}px"><canvas id="${id}"></canvas></div>`;}
function mkLeg(items){return`<div class="ch-leg">${items.map((it,i)=>`<div class="ch-li"><div class="ch-ld" style="background:${it.c||PAL[i%PAL.length]}"></div>${it.l} ${it.p||''}</div>`).join('')}</div>`;}
function mkCard(icon,title,inner){return`<div class="ch-card"><div class="ch-card-title"><span>${icon}</span>${title}</div>${inner}</div>`;}
function chOpts(extra={}){return{responsive:true,maintainAspectRatio:false,animation:{duration:600},plugins:{legend:{display:false},...(extra.plugins||{})},scales:{x:{...GBASE,...(extra.scaleX||{})},y:{...GBASE,...(extra.scaleY||{})}},...extra};}
function killCh(id){if(_charts[id]){_charts[id].destroy();delete _charts[id];}}

function renCh(){
  const hs=S.h;
  const tot=hs.reduce((s,h)=>s+mvR(h),0);
  if(!tot){si('ch-body','<div style="text-align:center;padding:40px;color:var(--mu)">Refresh prices first</div>');return;}

  // Build HTML for all 8 chart cards
  const html=[
    mkCard('🍩','Asset Allocation — Doughnut',mkCanvas('c1',220)+'<div id="leg1" class="ch-leg"></div>'),
    mkCard('📊','Market Breakdown — by Category',mkCanvas('c2',180)),
    mkCard('🏭','Sector Weightings — Horizontal Bar',mkCanvas('c3',260)),
    mkCard('📈','Daily Change % — per Asset',mkCanvas('c4',220)),
    mkCard('💰','Top 10 Holdings — Value Bar',mkCanvas('c5',220)),
    mkCard('🌍','Currency Exposure — MYR / USD / AUD',mkCanvas('c6',180)),
    mkCard('📉','Risk Spread — Volatile vs Stable',mkCanvas('c7',180)),
    mkCard('⚖️','Portfolio Concentration — Herfindahl',mkCanvas('c8',180)+'<div id="hhi-note" style="font-size:10px;color:var(--mu);margin-top:8px;font-family:var(--nf);padding:0 2px"></div>'),
  ].join('');
  si('ch-body',html);

  // Short names for axes
  const nm=h=>h.ticker.length>8?h.ticker.slice(0,8):h.ticker;
  const fK=v=>v>=1000?'RM'+(v/1000).toFixed(0)+'k':'RM'+v.toFixed(0);

  // ── Chart 1: Doughnut Allocation ──
  const srt=[...hs].sort((a,b)=>mvR(b)-mvR(a));
  killCh('c1');
  _charts['c1']=new Chart(document.getElementById('c1'),{
    type:'doughnut',
    data:{labels:srt.map(h=>h.ticker),datasets:[{data:srt.map(h=>mvR(h)),backgroundColor:srt.map((_,i)=>PAL[i%PAL.length]),borderWidth:1,borderColor:'#07101f'}]},
    options:{responsive:true,maintainAspectRatio:false,cutout:'62%',animation:{duration:600},
      plugins:{legend:{display:false},tooltip:{callbacks:{label:ctx=>{const v=ctx.parsed,p=(v/tot*100).toFixed(1);return ` ${fK(v)} (${p}%)`;}}}}
    }
  });
  si('leg1',srt.slice(0,16).map((h,i)=>`<div class="ch-li"><div class="ch-ld" style="background:${PAL[i%PAL.length]}"></div>${h.ticker} ${(mvR(h)/tot*100).toFixed(1)}%</div>`).join(''));

  // ── Chart 2: Market Breakdown Doughnut ──
  const mktMap={us:0,cr:0,my:0,ot:0,ca:0};
  hs.forEach(h=>{const g=grp(h);mktMap[g]=(mktMap[g]||0)+mvR(h);});
  const mktLabels=['🇺🇸 US Stocks','₿ Crypto','🇲🇾 MY Stocks','🏅 Other','💵 Cash'];
  const mktKeys=['us','cr','my','ot','ca'];
  const mktColors=['#60a5fa','#fbbf24','#34d399','#a78bfa','#8aa4c0'];
  killCh('c2');
  _charts['c2']=new Chart(document.getElementById('c2'),{
    type:'pie',
    data:{labels:mktLabels,datasets:[{data:mktKeys.map(k=>mktMap[k]||0),backgroundColor:mktColors,borderWidth:1,borderColor:'#07101f'}]},
    options:{responsive:true,maintainAspectRatio:false,animation:{duration:600},
      plugins:{legend:{display:true,position:'bottom',labels:{color:'#8aa4c0',font:{size:10,family:'JetBrains Mono'},boxWidth:10,padding:8}},
        tooltip:{callbacks:{label:ctx=>{const v=ctx.parsed;return ` ${fK(v)} (${(v/tot*100).toFixed(1)}%)`;}}}}
    }
  });

  // ── Chart 3: Sector Horizontal Bar ──
  const secMap={};hs.forEach(h=>{secMap[h.sector]=(secMap[h.sector]||0)+mvR(h);});
  const secArr=Object.entries(secMap).sort((a,b)=>b[1]-a[1]);
  killCh('c3');
  _charts['c3']=new Chart(document.getElementById('c3'),{
    type:'bar',
    data:{labels:secArr.map(s=>s[0]),datasets:[{data:secArr.map(s=>s[1]),backgroundColor:secArr.map((_,i)=>PAL[i%PAL.length]),borderRadius:4,borderWidth:0}]},
    options:{indexAxis:'y',responsive:true,maintainAspectRatio:false,animation:{duration:600},
      plugins:{legend:{display:false},tooltip:{callbacks:{label:ctx=>{const v=ctx.parsed.x;return ` ${fK(v)} (${(v/tot*100).toFixed(1)}%)`;}}}}},
      scales:{x:{...GBASE,ticks:{...GBASE.ticks,callback:v=>fK(v)}},y:{...GBASE_Y,ticks:{...GBASE_Y.ticks,font:{size:10,family:'Oxanium'}}}}
  });

  // ── Chart 4: Daily Change % per Asset (bar, coloured green/red) ──
  const liveH=hs.filter(h=>!h.isM&&S.p[h.ticker]?.live&&h.type!=='MY_STOCK').sort((a,b)=>(S.p[b.ticker]?.changePct||0)-(S.p[a.ticker]?.changePct||0));
  const chgVals=liveH.map(h=>S.p[h.ticker]?.changePct||0);
  killCh('c4');
  _charts['c4']=new Chart(document.getElementById('c4'),{
    type:'bar',
    data:{labels:liveH.map(h=>nm(h)),datasets:[{data:chgVals,backgroundColor:chgVals.map(v=>v>=0?'rgba(52,211,153,.75)':'rgba(248,113,113,.75)'),borderRadius:4,borderWidth:0}]},
    options:{responsive:true,maintainAspectRatio:false,animation:{duration:600},
      plugins:{legend:{display:false},tooltip:{callbacks:{label:ctx=>`  ${ctx.parsed.y>=0?'+':''}${ctx.parsed.y.toFixed(2)}%`}}},
      scales:{x:{...GBASE_Y,ticks:{...GBASE.ticks}},y:{...GBASE,ticks:{...GBASE.ticks,callback:v=>`${v>=0?'+':''}${v.toFixed(1)}%`}}}
    }
  });

  // ── Chart 5: Top 10 Holdings Horizontal Bar ──
  const top10=[...hs].sort((a,b)=>mvR(b)-mvR(a)).slice(0,10);
  killCh('c5');
  _charts['c5']=new Chart(document.getElementById('c5'),{
    type:'bar',
    data:{labels:top10.map(h=>nm(h)),datasets:[{data:top10.map(h=>mvR(h)),backgroundColor:top10.map((_,i)=>PAL[i%PAL.length]),borderRadius:4,borderWidth:0}]},
    options:{indexAxis:'y',responsive:true,maintainAspectRatio:false,animation:{duration:600},
      plugins:{legend:{display:false},tooltip:{callbacks:{label:ctx=>{const v=ctx.parsed.x;return ` ${fK(v)} (${(v/tot*100).toFixed(1)}%)`;}}}}},
      scales:{x:{...GBASE,ticks:{...GBASE.ticks,callback:v=>fK(v)}},y:{...GBASE_Y,ticks:{...GBASE_Y.ticks}}}
  });

  // ── Chart 6: Currency Exposure Doughnut ──
  const curMap={MYR:0,USD:0,AUD:0};
  hs.forEach(h=>{curMap[h.cur]=(curMap[h.cur]||0)+mvR(h);});
  const curCols=['#34d399','#60a5fa','#fbbf24'];
  killCh('c6');
  _charts['c6']=new Chart(document.getElementById('c6'),{
    type:'doughnut',
    data:{labels:['MYR','USD','AUD'],datasets:[{data:[curMap.MYR,curMap.USD,curMap.AUD],backgroundColor:curCols,borderWidth:1,borderColor:'#07101f'}]},
    options:{responsive:true,maintainAspectRatio:false,cutout:'58%',animation:{duration:600},
      plugins:{legend:{display:true,position:'bottom',labels:{color:'#8aa4c0',font:{size:10,family:'JetBrains Mono'},boxWidth:10,padding:8}},
        tooltip:{callbacks:{label:ctx=>{const v=ctx.parsed;return ` ${fK(v)} (${(v/tot*100).toFixed(1)}%)`;}}}}
    }
  });

  // ── Chart 7: Risk Spread Bubble (Volatile vs Stable) ──
  // Volatile = crypto+EV, Stable = cash+REIT+ETF, Growth = tech+fintech
  const riskBuckets={Volatile:{v:0,col:'#f87171'},Growth:{v:0,col:'#fbbf24'},Stable:{v:0,col:'#34d399'}};
  hs.forEach(h=>{
    const sec=h.sector||'';
    if(['Crypto','Consumer/EV'].includes(sec)) riskBuckets.Volatile.v+=mvR(h);
    else if(['Cash & Fixed Income','REITs','Utilities','Commodities'].includes(sec)) riskBuckets.Stable.v+=mvR(h);
    else riskBuckets.Growth.v+=mvR(h);
  });
  const rbArr=Object.entries(riskBuckets);
  killCh('c7');
  _charts['c7']=new Chart(document.getElementById('c7'),{
    type:'doughnut',
    data:{labels:rbArr.map(r=>r[0]),datasets:[{data:rbArr.map(r=>r[1].v),backgroundColor:rbArr.map(r=>r[1].col),borderWidth:1,borderColor:'#07101f'}]},
    options:{responsive:true,maintainAspectRatio:false,cutout:'54%',animation:{duration:600},
      plugins:{legend:{display:true,position:'bottom',labels:{color:'#8aa4c0',font:{size:10,family:'JetBrains Mono'},boxWidth:10,padding:8}},
        tooltip:{callbacks:{label:ctx=>{const v=ctx.parsed;return ` ${fK(v)} (${(v/tot*100).toFixed(1)}%)`;}}}}
    }
  });

  // ── Chart 8: Concentration (HHI) — Radar / bar ──
  // HHI = sum of (share%)^2 — 0-100 low concentration, 1000+ high concentration
  const shares=hs.map(h=>mvR(h)/tot*100);
  const hhi=Math.round(shares.reduce((s,p)=>s+p*p,0));
  const hhiLabel=hhi<200?'Well diversified 🟢':hhi<500?'Moderate concentration 🟡':'High concentration 🔴';
  // Show top 8 concentration as a radar
  const top8=[...hs].sort((a,b)=>mvR(b)-mvR(a)).slice(0,8);
  killCh('c8');
  _charts['c8']=new Chart(document.getElementById('c8'),{
    type:'radar',
    data:{labels:top8.map(h=>nm(h)),datasets:[{data:top8.map(h=>+(mvR(h)/tot*100).toFixed(2)),backgroundColor:'rgba(124,111,255,.18)',borderColor:'#7c6fff',borderWidth:2,pointBackgroundColor:'#7c6fff',pointRadius:3}]},
    options:{responsive:true,maintainAspectRatio:false,animation:{duration:600},
      plugins:{legend:{display:false},tooltip:{callbacks:{label:ctx=>`${ctx.parsed.r.toFixed(1)}%`}}},
      scales:{r:{backgroundColor:'transparent',grid:{color:'rgba(255,255,255,0.07)'},
        ticks:{color:'#5a7a9a',backdropColor:'transparent',font:{size:9}},
        pointLabels:{color:'#8aa4c0',font:{size:10,family:'JetBrains Mono'}}}}
    }
  });
  si('hhi-note',`HHI Score: <b style="color:var(--ac)">${hhi}</b> — ${hhiLabel} (lower is better)`);
}

function renAll(){renMet();renTbl();if(_chartsOpen)renCh();}

// ══════════════════════════════════════════════════════
//  TRADE MODAL
// ══════════════════════════════════════════════════════
let _tid=null,_tm='BUY';

function openTr(id){
  const h=S.h.find(x=>x.id===id);if(!h)return;
  _tid=id;_tm='BUY';
  si('tr-t',h.isM?'Update Value':'Trade');
  si('tr-s',h.ticker+' · '+h.name);
  if(h.isM){
    const lbl=h.cur==='AUD'?'Value (AUD)':'Value (MYR)';
    si('tr-b',`<div class="fg"><label class="fl">${lbl}</label>
      <input class="fi" id="t-mv" type="number" step="any" value="${h.mv}"></div>
      <div class="ma"><button class="bcn" onclick="closeMo('mo-tr')">Cancel</button>
      <button class="bcf neu" onclick="confMv()">Update</button></div>`);
  }else{
    const ep=(S.p[h.ticker]?.price??h.ac).toFixed(4);
    si('tr-b',`<div class="tgg">
      <button class="tgb ab" id="t-buy" onclick="setTM('BUY')">BUY</button>
      <button class="tgb" id="t-sell" onclick="setTM('SELL')">SELL</button></div>
      <div class="fr">
        <div class="fg"><label class="fl">Units</label><input class="fi" id="t-un" type="number" step="any" placeholder="0" oninput="updTS()"></div>
        <div class="fg"><label class="fl">Price (${h.cur})</label><input class="fi" id="t-pr" type="number" step="any" value="${ep}" oninput="updTS()"></div>
      </div>
      <div class="tsm">
        <div class="tsr"><span class="tsl">Current Units</span><span class="tsv">${fU(h.units)}</span></div>
        <div class="tsr"><span class="tsl">Units After</span><span class="tsv" id="ts-a">—</span></div>
        <div class="tsr"><span class="tsl">New Avg Cost</span><span class="tsv" id="ts-c">—</span></div>
        <div class="tsr"><span class="tsl">Trade Value</span><span class="tsv" id="ts-v">—</span></div>
      </div>
      <div class="ma"><button class="bcn" onclick="closeMo('mo-tr')">Cancel</button>
      <button class="bcf buy" id="t-cf" onclick="confTr()">Confirm Buy</button></div>`);
  }
  openMo('mo-tr');
}

function setTM(m){
  _tm=m;
  const ib=document.getElementById('t-buy'),is=document.getElementById('t-sell');
  if(ib)ib.className='tgb'+(m==='BUY'?' ab':'');
  if(is)is.className='tgb'+(m==='SELL'?' as':'');
  const b=document.getElementById('t-cf');
  if(b){b.textContent='Confirm '+m;b.className='bcf '+(m==='BUY'?'buy':'sell');}
  updTS();
}

function updTS(){
  const h=S.h.find(x=>x.id===_tid);if(!h)return;
  const u=parseFloat(document.getElementById('t-un')?.value)||0;
  const p=parseFloat(document.getElementById('t-pr')?.value)||0;
  let au,nc;
  if(_tm==='BUY'){au=h.units+u;nc=au>0?(h.ac*h.units+p*u)/au:h.ac;}
  else{au=h.units-u;nc=h.ac;}
  const s=(id,v)=>{const el=document.getElementById(id);if(el)el.textContent=v;};
  s('ts-a',fU(au));s('ts-c',fN(nc,h.cur));s('ts-v',fN(u*p,h.cur));
}

function confTr(){
  const h=S.h.find(x=>x.id===_tid);if(!h)return;
  const u=parseFloat(document.getElementById('t-un').value);
  const p=parseFloat(document.getElementById('t-pr').value);
  if(!u||u<=0||!p||p<=0){alert('Enter valid units and price.');return;}
  if(_tm==='BUY'){const nt=h.units+u;h.ac=nt>0?(h.ac*h.units+p*u)/nt:h.ac;h.units=nt;}
  else{
    if(u>h.units){alert('Cannot sell more than you hold.');return;}
    h.units-=u;
    if(h.units===0&&confirm('Sold all units. Remove holding?'))S.h=S.h.filter(x=>x.id!==h.id);
  }
  closeMo('mo-tr');save();renAll();
}

function confMv(){
  const h=S.h.find(x=>x.id===_tid);if(!h)return;
  const v=parseFloat(document.getElementById('t-mv').value);
  if(isNaN(v)){alert('Enter a valid value.');return;}
  h.mv=v;closeMo('mo-tr');save();renAll();
}

// ══════════════════════════════════════════════════════
//  EDIT PRICE MODAL
// ══════════════════════════════════════════════════════
let _epid=null;
function openEP(id){
  const h=S.h.find(x=>x.id===id);if(!h)return;
  _epid=id;
  if(h.isM){
    si('ep-t','Update Value');si('ep-s',h.ticker+' · '+h.name);
    si('ep-l',h.cur==='AUD'?'Total Value (AUD)':'Total Value (MYR)');
    document.getElementById('ep-v').value=h.mv;
  }else{
    si('ep-t','Update Current Price');si('ep-s',h.ticker+' — enter today\'s Bursa price (MYR)');
    si('ep-l','Current Market Price (MYR)');
    document.getElementById('ep-v').value=h.cp??h.ac;
  }
  openMo('mo-ep');
}
function confEP(){
  const h=S.h.find(x=>x.id===_epid);if(!h)return;
  const v=parseFloat(document.getElementById('ep-v').value);
  if(isNaN(v)||v<0){alert('Enter a valid value.');return;}
  if(h.isM)h.mv=v;else h.cp=v;
  closeMo('mo-ep');save();renAll();
}

// ══════════════════════════════════════════════════════
//  ADD MODAL
// ══════════════════════════════════════════════════════
function openAdd(){
  ['a-tk','a-nm','a-un','a-ac','a-vv'].forEach(id=>{const el=document.getElementById(id);if(el)el.value='';});
  document.getElementById('a-ty').value='US_STOCK';
  document.getElementById('a-cu').value='USD';
  togAddF();openMo('mo-ad');
}
function togAddF(){
  const t=document.getElementById('a-ty').value;
  const isM=t==='CASH'||t==='OTHER';
  document.getElementById('a-lf').style.display=isM?'none':'block';
  document.getElementById('a-mf').style.display=isM?'block':'none';
}
function confAdd(){
  const tk=document.getElementById('a-tk').value.trim().toUpperCase();
  const nm=document.getElementById('a-nm').value.trim();
  const ty=document.getElementById('a-ty').value;
  const cu=document.getElementById('a-cu').value;
  const se=document.getElementById('a-se').value;
  if(!tk||!nm){alert('Ticker and name required.');return;}
  const isM=ty==='CASH'||ty==='OTHER';
  let nh;
  if(isM){
    const v=parseFloat(document.getElementById('a-vv').value);
    if(isNaN(v)){alert('Enter a valid value.');return;}
    nh={id:uid(),ticker:tk,name:nm,type:ty,sector:se,cur:cu,isM:true,mv:v};
  }else{
    const u=parseFloat(document.getElementById('a-un').value);
    const c=parseFloat(document.getElementById('a-ac').value);
    if(isNaN(u)||isNaN(c)){alert('Enter valid units and avg cost.');return;}
    nh={id:uid(),ticker:tk,name:nm,type:ty,sector:se,cur:cu,units:u,ac:c};
  }
  S.h.push(nh);closeMo('mo-ad');save();renAll();
}

// ══════════════════════════════════════════════════════
//  REMOVE
// ══════════════════════════════════════════════════════
function remH(id){
  const h=S.h.find(x=>x.id===id);if(!h)return;
  if(!confirm(`Remove ${h.ticker}?`))return;
  S.h=S.h.filter(x=>x.id!==id);save();renAll();
}

// ══════════════════════════════════════════════════════
//  STATUS BAR
// ══════════════════════════════════════════════════════
let _sbt=null;
function showSB(type,html,persist=false){
  if(_sbt)clearTimeout(_sbt);
  const el=document.getElementById('sb');
  el.className=type;
  document.getElementById('sbm').innerHTML=html;
  el.style.display='flex';
  if(!persist)_sbt=setTimeout(hSB,8000);
}
function hSB(){document.getElementById('sb').style.display='none';}

// ══════════════════════════════════════════════════════
//  MODAL HELPERS
// ══════════════════════════════════════════════════════
function openMo(id){document.getElementById(id).classList.add('open');}
function closeMo(id){document.getElementById(id).classList.remove('open');}
function ovClick(e,id){if(e.target.id===id)closeMo(id);}

// ══════════════════════════════════════════════════════
//  RATES
// ══════════════════════════════════════════════════════
function onRate(){
  const u=parseFloat(document.getElementById('uR').value);
  const a=parseFloat(document.getElementById('aR').value);
  if(!isNaN(u)&&u>0)S.rt.USD=u;
  if(!isNaN(a)&&a>0)S.rt.AUD=a;
  save();renAll();
}

// ══════════════════════════════════════════════════════
//  RESET
// ══════════════════════════════════════════════════════
function resetPortfolio(){
  if(!confirm('Reset to default portfolio? All edits will be lost.'))return;
  const fhKey = S.finnhubKey; const antKey = S.apiKey; // preserve keys
  localStorage.removeItem(LS);
  S={h:DEFS.map(h=>({...h,id:uid()})),p:{},rt:{USD:4,AUD:2.75},lu:null,so:{},apiKey:antKey,finnhubKey:fhKey};
  document.getElementById('uR').value='4.00';
  document.getElementById('aR').value='2.75';
  document.getElementById('lu').textContent='';
  save();renAll();hSB();
}

// ══════════════════════════════════════════════════════
//  UTIL
// ══════════════════════════════════════════════════════
function si(id,v){const el=document.getElementById(id);if(el)el.innerHTML=String(v);}

// ══════════════════════════════════════════════════════
//  BOOT
// ══════════════════════════════════════════════════════
load();
document.getElementById('uR').value=S.rt.USD;
document.getElementById('aR').value=S.rt.AUD;
if(S.lu)document.getElementById('lu').textContent='Live · '+S.lu;
document.getElementById('uR').addEventListener('input',onRate);
document.getElementById('aR').addEventListener('input',onRate);
renAll();
</script>

</body>
</html>