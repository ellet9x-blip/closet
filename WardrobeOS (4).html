<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>WardrobeOS</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300;9..144,400;9..144,500;9..144,600&family=Inter:wght@400;450;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --paper:#f6f4ef;
    --surface:#fbfaf7;
    --surface-2:#f1efe9;
    --ink:#161514;
    --ink-soft:#3a3835;
    --muted:#8c887f;
    --faint:#b6b1a7;
    --line:#e3dfd6;
    --line-strong:#d3cec3;
    --accent:#161514;
    --shadow:0 1px 2px rgba(20,18,16,.04), 0 8px 28px -18px rgba(20,18,16,.22);
    --shadow-lift:0 2px 6px rgba(20,18,16,.06), 0 22px 50px -26px rgba(20,18,16,.32);
    --radius:14px;
    --radius-sm:10px;
    --sans:'Inter',-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,'Helvetica Neue',Arial,sans-serif;
    --serif:'Fraunces','Georgia','Times New Roman',serif;
    --c-wishlist:#9a7bb0; --c-research:#c9a14a; --c-ready:#3f8f7d;
    --c-purchased:#4f7bb8; --c-owned:#3b7a4f; --c-sold:#b07a4f;
    --c-donated:#8c887f; --c-archived:#9a9389;
  }
  html[data-theme="dark"]{
    --paper:#100f0e;
    --surface:#1a1917;
    --surface-2:#211f1c;
    --ink:#f1efe9;
    --ink-soft:#cfcabf;
    --muted:#8f8a80;
    --faint:#5f5b53;
    --line:#2a2825;
    --line-strong:#34322e;
    --accent:#f1efe9;
    --shadow:0 1px 2px rgba(0,0,0,.3), 0 10px 30px -18px rgba(0,0,0,.7);
    --shadow-lift:0 2px 8px rgba(0,0,0,.4), 0 26px 56px -26px rgba(0,0,0,.8);
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%}
  body{
    font-family:var(--sans);
    background:var(--paper);
    color:var(--ink);
    -webkit-font-smoothing:antialiased;
    font-size:14px;
    line-height:1.5;
    letter-spacing:-0.005em;
    transition:background .4s ease,color .4s ease;
  }
  ::selection{background:var(--ink);color:var(--paper)}
  button{font-family:inherit;cursor:pointer;border:none;background:none;color:inherit}
  input,select,textarea{font-family:inherit;font-size:14px;color:var(--ink)}
  a{color:inherit}
  ::-webkit-scrollbar{width:10px;height:10px}
  ::-webkit-scrollbar-thumb{background:var(--line-strong);border-radius:20px;border:3px solid var(--paper)}
  ::-webkit-scrollbar-track{background:transparent}

  #app,.app{display:grid;grid-template-columns:264px 1fr;min-height:100vh}

  /* ---------- Sidebar ---------- */
  .sidebar{
    border-right:1px solid var(--line);
    background:var(--surface);
    display:flex;flex-direction:column;
    height:100vh;position:sticky;top:0;
    transition:transform .35s cubic-bezier(.4,0,.1,1),background .4s ease;
    z-index:60;
  }
  .brand{
    padding:26px 24px 18px;display:flex;align-items:center;gap:11px;
  }
  .brand .mark{
    width:30px;height:30px;border-radius:8px;background:var(--ink);color:var(--paper);
    display:grid;place-items:center;font-family:var(--serif);font-size:17px;font-weight:500;flex:none;
  }
  .brand h1{font-family:var(--serif);font-weight:400;font-size:20px;letter-spacing:-0.02em}
  .brand h1 b{font-weight:600}
  .nav{flex:1;overflow-y:auto;padding:4px 14px 24px}
  .nav-group{margin-top:18px}
  .nav-label{
    font-size:10.5px;letter-spacing:.16em;text-transform:uppercase;color:var(--faint);
    padding:6px 12px;display:flex;align-items:center;justify-content:space-between;font-weight:500;
  }
  .nav-label button{font-size:15px;color:var(--faint);line-height:1;padding:2px 4px;border-radius:6px}
  .nav-label button:hover{color:var(--ink);background:var(--surface-2)}
  .nav-item{
    display:flex;align-items:center;gap:11px;width:100%;text-align:left;
    padding:8px 12px;border-radius:9px;color:var(--ink-soft);font-size:13.5px;font-weight:450;
    transition:background .15s,color .15s;
  }
  .nav-item:hover{background:var(--surface-2)}
  .nav-item.active{background:var(--ink);color:var(--paper)}
  .nav-item .ic{width:17px;flex:none;display:grid;place-items:center;opacity:.85}
  .nav-item .count{margin-left:auto;font-size:11px;color:var(--faint);font-variant-numeric:tabular-nums}
  .nav-item.active .count{color:rgba(255,255,255,.6)}

  .cat-tree{margin-top:2px}
  .cat-row{display:flex;align-items:center;gap:6px;border-radius:9px;color:var(--ink-soft)}
  .cat-row:hover{background:var(--surface-2)}
  .cat-row.active{background:var(--ink)}
  .cat-row.active .cat-main,.cat-row.active .cat-twist{color:var(--paper)}
  .cat-twist{padding:8px 2px 8px 10px;color:var(--faint);font-size:10px;line-height:1}
  .cat-main{flex:1;display:flex;align-items:center;justify-content:space-between;padding:8px 12px 8px 2px;font-size:13.5px;font-weight:450;color:var(--ink-soft)}
  .cat-main .count{font-size:11px;color:var(--faint);font-variant-numeric:tabular-nums}
  .cat-row.active .cat-main .count{color:rgba(255,255,255,.6)}
  .subcats{padding-left:22px;overflow:hidden}
  .subcat{
    display:flex;align-items:center;justify-content:space-between;
    padding:6px 12px;border-radius:8px;font-size:12.5px;color:var(--muted);font-weight:450;
  }
  .subcat:hover{background:var(--surface-2);color:var(--ink)}
  .subcat.active{color:var(--ink);font-weight:500}
  .subcat .dot{width:4px;height:4px;border-radius:50%;background:var(--faint);margin-right:2px}
  .subcat .count{font-variant-numeric:tabular-nums;font-size:11px}

  .sidebar-foot{padding:14px;border-top:1px solid var(--line);display:flex;gap:8px;align-items:center}
  .theme-toggle{
    flex:1;display:flex;align-items:center;gap:9px;padding:9px 12px;border-radius:9px;
    color:var(--ink-soft);font-size:12.5px;border:1px solid var(--line);background:var(--surface);
  }
  .theme-toggle:hover{background:var(--surface-2)}

  /* ---------- Main ---------- */
  .main{min-width:0;display:flex;flex-direction:column}
  .topbar{
    position:sticky;top:0;z-index:40;background:color-mix(in srgb,var(--paper) 85%,transparent);
    backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line);
    padding:16px 34px;display:flex;align-items:center;gap:18px;
  }
  .menu-btn{display:none;width:38px;height:38px;border-radius:10px;border:1px solid var(--line);place-items:center;font-size:17px}
  .crumb{font-size:11px;letter-spacing:.16em;text-transform:uppercase;color:var(--faint);font-weight:500}
  .topbar h2{font-family:var(--serif);font-weight:400;font-size:23px;letter-spacing:-0.02em;line-height:1.1;margin-top:2px}
  .topbar-spacer{flex:1}
  .search{
    display:flex;align-items:center;gap:9px;background:var(--surface);border:1px solid var(--line);
    border-radius:11px;padding:9px 13px;width:248px;transition:border-color .2s,box-shadow .2s;
  }
  .search:focus-within{border-color:var(--line-strong);box-shadow:0 0 0 4px var(--surface-2)}
  .search input{border:none;background:none;outline:none;width:100%;font-size:13px}
  .search .ic{color:var(--faint)}
  .btn{
    display:inline-flex;align-items:center;gap:8px;padding:9px 16px;border-radius:11px;
    font-size:13px;font-weight:500;background:var(--ink);color:var(--paper);
    transition:transform .12s ease,opacity .2s;white-space:nowrap;
  }
  .btn:hover{opacity:.88}
  .btn:active{transform:scale(.97)}
  .btn.ghost{background:var(--surface);color:var(--ink);border:1px solid var(--line)}
  .btn.ghost:hover{background:var(--surface-2);opacity:1}
  .btn.sm{padding:7px 12px;font-size:12px;border-radius:9px}

  .view{padding:30px 34px 80px;max-width:1280px;width:100%;animation:fade .45s ease}
  @keyframes fade{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}

  /* generic */
  .label{font-size:10.5px;letter-spacing:.16em;text-transform:uppercase;color:var(--faint);font-weight:500}
  .serif{font-family:var(--serif)}
  .tnum{font-variant-numeric:tabular-nums;letter-spacing:-0.01em}
  .section-head{display:flex;align-items:baseline;justify-content:space-between;margin-bottom:16px;gap:14px;flex-wrap:wrap}
  .section-head h3{font-family:var(--serif);font-weight:400;font-size:19px;letter-spacing:-0.01em}
  .muted{color:var(--muted)}
  .faint{color:var(--faint)}

  .card{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);box-shadow:var(--shadow)}

  /* dashboard grid */
  .dash-grid{display:grid;grid-template-columns:repeat(12,1fr);gap:16px}
  .stat{padding:22px;border-radius:var(--radius);border:1px solid var(--line);background:var(--surface)}
  .stat .label{margin-bottom:10px}
  .stat .big{font-family:var(--serif);font-size:34px;font-weight:400;letter-spacing:-0.02em;line-height:1}
  .stat .sub{font-size:12px;color:var(--muted);margin-top:7px}
  .stat .trend{display:inline-flex;align-items:center;gap:5px;font-size:11.5px;margin-top:9px;color:var(--c-owned)}

  .ring-card{display:flex;gap:24px;align-items:center;padding:26px}
  .ring{position:relative;flex:none}
  .ring .pct{position:absolute;inset:0;display:grid;place-items:center;text-align:center}
  .ring .pct b{font-family:var(--serif);font-size:30px;font-weight:400;display:block;line-height:1}
  .ring .pct span{font-size:10px;letter-spacing:.14em;text-transform:uppercase;color:var(--faint)}

  .bar{height:6px;background:var(--surface-2);border-radius:20px;overflow:hidden}
  .bar > i{display:block;height:100%;background:var(--ink);border-radius:20px;transition:width .8s cubic-bezier(.4,0,.1,1)}
  .catbar-row{display:flex;align-items:center;gap:14px;padding:11px 0;border-bottom:1px solid var(--line)}
  .catbar-row:last-child{border:none}
  .catbar-row .nm{width:120px;font-size:13px;font-weight:450;flex:none}
  .catbar-row .bar{flex:1}
  .catbar-row .pc{width:42px;text-align:right;font-size:12.5px;color:var(--muted);font-variant-numeric:tabular-nums}

  /* item grid */
  .toolbar{display:flex;align-items:center;gap:10px;margin-bottom:20px;flex-wrap:wrap}
  .chip{
    display:inline-flex;align-items:center;gap:7px;padding:7px 13px;border-radius:20px;
    border:1px solid var(--line);background:var(--surface);font-size:12.5px;color:var(--ink-soft);
    transition:.15s;white-space:nowrap;
  }
  .chip:hover{border-color:var(--line-strong)}
  .chip.on{background:var(--ink);color:var(--paper);border-color:var(--ink)}
  .chip select{border:none;background:none;outline:none;font-size:12.5px;cursor:pointer;color:inherit}
  .chip .x{font-size:13px;opacity:.6;margin-left:2px}

  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(208px,1fr));gap:18px}
  .item{
    border-radius:var(--radius);overflow:hidden;background:var(--surface);border:1px solid var(--line);
    box-shadow:var(--shadow);transition:transform .25s cubic-bezier(.4,0,.1,1),box-shadow .25s,border-color .25s;
    cursor:pointer;display:flex;flex-direction:column;
  }
  .item:hover{transform:translateY(-4px);box-shadow:var(--shadow-lift);border-color:var(--line-strong)}
  .thumb{aspect-ratio:3/4;position:relative;overflow:hidden;background:var(--surface-2)}
  .thumb img{width:100%;height:100%;object-fit:cover;display:block}
  .thumb .ph{width:100%;height:100%;display:grid;place-items:center;font-family:var(--serif);font-size:42px;font-weight:300}
  .thumb .stat-dot{
    position:absolute;top:10px;left:10px;display:inline-flex;align-items:center;gap:6px;
    background:color-mix(in srgb,var(--surface) 88%,transparent);backdrop-filter:blur(6px);
    padding:4px 9px 4px 8px;border-radius:20px;font-size:10.5px;font-weight:500;letter-spacing:.02em;
    border:1px solid var(--line);
  }
  .stat-dot i{width:7px;height:7px;border-radius:50%;flex:none}
  .thumb .pri{position:absolute;top:10px;right:10px;font-size:9.5px;letter-spacing:.1em;text-transform:uppercase;
    background:var(--ink);color:var(--paper);padding:3px 7px;border-radius:6px;font-weight:600}
  .item-body{padding:14px 15px 16px}
  .item-brand{font-size:10.5px;letter-spacing:.13em;text-transform:uppercase;color:var(--faint);font-weight:500}
  .item-name{font-size:14px;font-weight:500;margin-top:5px;line-height:1.3;
    display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
  .item-meta{display:flex;align-items:center;justify-content:space-between;margin-top:11px}
  .item-meta .price{font-family:var(--serif);font-size:16px}
  .item-meta .swatch{display:flex;align-items:center;gap:6px;font-size:11.5px;color:var(--muted)}
  .item-meta .swatch i{width:11px;height:11px;border-radius:50%;border:1px solid var(--line-strong)}

  .empty{text-align:center;padding:70px 20px;color:var(--muted)}
  .empty .em-ic{font-size:34px;margin-bottom:14px;opacity:.5}
  .empty h4{font-family:var(--serif);font-size:21px;font-weight:400;color:var(--ink);margin-bottom:7px}

  /* checklist */
  .check-cat{margin-bottom:26px}
  .check-cat h4{font-family:var(--serif);font-size:17px;font-weight:400;display:flex;align-items:baseline;gap:12px;margin-bottom:4px}
  .check-cat h4 .pc{font-size:12px;color:var(--muted);font-family:var(--sans);letter-spacing:.04em}
  .check-row{display:flex;align-items:center;gap:13px;padding:11px 14px;border-radius:11px;transition:background .15s}
  .check-row:hover{background:var(--surface-2)}
  .check-box{
    width:21px;height:21px;border-radius:7px;border:1.5px solid var(--line-strong);flex:none;
    display:grid;place-items:center;transition:.18s;color:transparent;font-size:12px;
  }
  .check-row.done .check-box{background:var(--c-owned);border-color:var(--c-owned);color:#fff}
  .check-row.done .ck-label{color:var(--muted);text-decoration:line-through;text-decoration-thickness:1px}
  .ck-label{flex:1;font-size:14px}
  .ck-link{font-size:11.5px;color:var(--muted)}
  .ck-del{opacity:0;color:var(--faint);font-size:15px;padding:4px;border-radius:6px}
  .check-row:hover .ck-del{opacity:1}
  .ck-del:hover{color:var(--c-sold);background:var(--surface)}

  /* analytics rows */
  .rank{display:flex;align-items:center;gap:14px;padding:12px 0;border-bottom:1px solid var(--line)}
  .rank:last-child{border:none}
  .rank .n{font-family:var(--serif);font-size:15px;color:var(--faint);width:22px}
  .rank .info{flex:1;min-width:0}
  .rank .info .t{font-size:13.5px;font-weight:500;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .rank .info .s{font-size:11.5px;color:var(--muted)}
  .rank .v{font-family:var(--serif);font-size:15px}

  /* advisor */
  .insight{display:flex;gap:15px;padding:18px 20px;border-radius:var(--radius);border:1px solid var(--line);
    background:var(--surface);margin-bottom:13px;box-shadow:var(--shadow)}
  .insight .ic{width:34px;height:34px;border-radius:10px;display:grid;place-items:center;flex:none;font-size:16px;
    background:var(--surface-2)}
  .insight h5{font-size:14px;font-weight:600;margin-bottom:3px}
  .insight p{font-size:13px;color:var(--muted);line-height:1.55}
  .insight .tag{font-size:10px;letter-spacing:.12em;text-transform:uppercase;color:var(--faint);font-weight:600;margin-bottom:6px}

  /* collections */
  .coll{padding:20px 22px;border-radius:var(--radius);border:1px solid var(--line);background:var(--surface);
    box-shadow:var(--shadow);cursor:pointer;transition:transform .2s,box-shadow .2s,border-color .2s}
  .coll:hover{transform:translateY(-3px);box-shadow:var(--shadow-lift);border-color:var(--line-strong)}
  .coll h4{font-family:var(--serif);font-size:18px;font-weight:400;margin-bottom:3px}
  .coll .ph-row{display:flex;margin:16px 0 14px}
  .coll .ph-row .mini{width:34px;height:44px;border-radius:6px;margin-right:-8px;border:2px solid var(--surface);
    background:var(--surface-2);overflow:hidden;display:grid;place-items:center;font-family:var(--serif);font-size:13px}
  .coll .ph-row .mini img{width:100%;height:100%;object-fit:cover}

  /* budget */
  .bd-row{display:flex;align-items:center;gap:16px;padding:16px 0;border-bottom:1px solid var(--line)}
  .bd-row:last-child{border:none}
  .bd-row .nm{width:140px;flex:none;font-size:13.5px;font-weight:450}
  .bd-row .bar{flex:1}
  .bd-row .amt{width:150px;text-align:right;font-size:12.5px;color:var(--muted);font-variant-numeric:tabular-nums}
  .bd-row .amt b{color:var(--ink);font-family:var(--serif);font-size:14px;font-weight:400}
  .spend-chart{display:flex;align-items:flex-end;gap:10px;height:150px;padding-top:10px}
  .spend-chart .col{flex:1;display:flex;flex-direction:column;align-items:center;gap:8px;height:100%;justify-content:flex-end}
  .spend-chart .col .b{width:60%;max-width:30px;background:var(--ink);border-radius:5px 5px 0 0;transition:height .8s cubic-bezier(.4,0,.1,1);min-height:2px}
  .spend-chart .col .lbl{font-size:10px;color:var(--faint);letter-spacing:.04em}

  /* modal */
  .scrim{position:fixed;inset:0;background:rgba(20,18,16,.42);backdrop-filter:blur(3px);z-index:100;
    display:grid;place-items:center;padding:24px;opacity:0;animation:scrim .25s forwards;overflow-y:auto}
  @keyframes scrim{to{opacity:1}}
  .modal{background:var(--surface);border-radius:18px;width:100%;max-width:560px;box-shadow:var(--shadow-lift);
    border:1px solid var(--line);max-height:92vh;display:flex;flex-direction:column;
    transform:translateY(14px) scale(.98);animation:pop .3s cubic-bezier(.2,.9,.3,1.1) forwards}
  .modal.wide{max-width:760px}
  @keyframes pop{to{transform:none}}
  .modal-head{padding:22px 26px 16px;display:flex;align-items:flex-start;justify-content:space-between;border-bottom:1px solid var(--line)}
  .modal-head h3{font-family:var(--serif);font-weight:400;font-size:22px;letter-spacing:-0.01em}
  .modal-head p{font-size:12.5px;color:var(--muted);margin-top:3px}
  .modal-close{font-size:20px;color:var(--faint);width:32px;height:32px;border-radius:8px;display:grid;place-items:center}
  .modal-close:hover{background:var(--surface-2);color:var(--ink)}
  .modal-body{padding:22px 26px;overflow-y:auto}
  .modal-foot{padding:16px 26px;border-top:1px solid var(--line);display:flex;gap:10px;justify-content:flex-end;align-items:center}
  .modal-foot .spacer{flex:1}

  .field{margin-bottom:16px}
  .field > label{display:block;font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);font-weight:500;margin-bottom:7px}
  .field input,.field select,.field textarea{
    width:100%;padding:11px 13px;border-radius:10px;border:1px solid var(--line);background:var(--paper);
    outline:none;transition:border-color .2s,box-shadow .2s;
  }
  .field input:focus,.field select:focus,.field textarea:focus{border-color:var(--line-strong);box-shadow:0 0 0 4px var(--surface-2)}
  .field textarea{resize:vertical;min-height:64px;line-height:1.5}
  .row2{display:grid;grid-template-columns:1fr 1fr;gap:14px}
  .row3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px}

  .status-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
  .status-pick{display:flex;align-items:center;gap:7px;padding:9px 10px;border-radius:9px;border:1px solid var(--line);
    background:var(--paper);font-size:11.5px;font-weight:450;transition:.15s}
  .status-pick:hover{border-color:var(--line-strong)}
  .status-pick.on{border-color:var(--ink);background:var(--surface-2);font-weight:500}
  .status-pick i{width:9px;height:9px;border-radius:50%;flex:none}

  .img-zone{aspect-ratio:3/4;max-width:200px;border-radius:12px;overflow:hidden;background:var(--surface-2);
    border:1px dashed var(--line-strong);display:grid;place-items:center;position:relative;cursor:pointer}
  .img-zone img{width:100%;height:100%;object-fit:cover}
  .img-zone .ph{font-family:var(--serif);font-size:38px}
  .img-zone .hint{position:absolute;bottom:0;left:0;right:0;background:color-mix(in srgb,var(--ink) 78%,transparent);
    color:var(--paper);font-size:11px;text-align:center;padding:7px;letter-spacing:.04em}
  .img-actions{display:flex;flex-direction:column;gap:8px;justify-content:center}

  .toast{position:fixed;bottom:26px;left:50%;transform:translateX(-50%) translateY(20px);background:var(--ink);
    color:var(--paper);padding:12px 22px;border-radius:12px;font-size:13px;z-index:200;box-shadow:var(--shadow-lift);
    opacity:0;transition:.35s cubic-bezier(.2,.9,.3,1.1);pointer-events:none;display:flex;align-items:center;gap:10px}
  .toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

  .pill{display:inline-flex;align-items:center;gap:6px;font-size:11px;padding:4px 10px;border-radius:20px;border:1px solid var(--line);color:var(--muted)}
  .pill i{width:7px;height:7px;border-radius:50%}

  .seg{display:inline-flex;background:var(--surface-2);border-radius:10px;padding:3px;gap:2px}
  .seg button{padding:6px 14px;border-radius:8px;font-size:12.5px;color:var(--muted);font-weight:450}
  .seg button.on{background:var(--surface);color:var(--ink);box-shadow:var(--shadow);font-weight:500}

  .draggable{cursor:grab}
  .dragging{opacity:.4}
  .drag-over{box-shadow:inset 0 2px 0 var(--ink)}

  .scrim-mobile{display:none;position:fixed;inset:0;background:rgba(20,18,16,.4);z-index:55}

  @media(max-width:1080px){
    .dash-grid > .span6{grid-column:span 12 !important}
  }
  @media(max-width:880px){
    #app,.app{grid-template-columns:1fr}
    .sidebar{position:fixed;left:0;top:0;width:280px;transform:translateX(-100%)}
    .sidebar.open{transform:none}
    .scrim-mobile.show{display:block}
    .menu-btn{display:grid}
    .topbar{padding:14px 18px}
    .view{padding:22px 18px 80px}
    .search{width:auto;flex:1;max-width:200px}
    .topbar h2{font-size:20px}
    .row3{grid-template-columns:1fr 1fr}
    .status-grid{grid-template-columns:repeat(2,1fr)}
    .dash-grid > *{grid-column:span 12 !important}
  }
  .hide-sm{}
  @media(max-width:560px){
    .hide-sm{display:none}
    .grid{grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:13px}
    .row2{grid-template-columns:1fr}
  }
</style>
</head>
<body>
<div id="app" class="app"></div>
<div class="scrim-mobile" id="mscrim"></div>
<div id="modal-root"></div>
<div class="toast" id="toast"></div>

<script>
"use strict";
/* ============================================================
   WardrobeOS — single-file editorial wardrobe operating system
   Persistence via window.storage (graceful in-memory fallback)
   ============================================================ */

const STORE_KEY = 'wardrobeos:v1';
const $ = (s,r=document)=>r.querySelector(s);
const $$ = (s,r=document)=>[...r.querySelectorAll(s)];
const uid = ()=>Math.random().toString(36).slice(2,10);
const esc = s => String(s==null?'':s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

/* ---------- status config ---------- */
const STATUSES = [
  {id:'wishlist',  label:'Wishlist',     color:'var(--c-wishlist)', group:'plan'},
  {id:'research',  label:'Researching',  color:'var(--c-research)', group:'plan'},
  {id:'ready',     label:'Ready To Buy', color:'var(--c-ready)',    group:'plan'},
  {id:'purchased', label:'Purchased',    color:'var(--c-purchased)',group:'own'},
  {id:'owned',     label:'Owned',        color:'var(--c-owned)',    group:'own'},
  {id:'sold',      label:'Sold',         color:'var(--c-sold)',     group:'gone'},
  {id:'donated',   label:'Donated',      color:'var(--c-donated)',  group:'gone'},
  {id:'archived',  label:'Archived',     color:'var(--c-archived)', group:'gone'},
];
const ST = Object.fromEntries(STATUSES.map(s=>[s.id,s]));
const OWNED = new Set(['owned','purchased']);
const PLAN = new Set(['wishlist','research','ready']);
const PRIORITIES = [{id:'high',label:'High'},{id:'medium',label:'Medium'},{id:'low',label:'Low'}];
const SEASONS = ['All Season','Spring','Summer','Fall','Winter'];
const CURRENCIES = {USD:'$',CAD:'$',EUR:'€',GBP:'£',JPY:'¥',AUD:'$'};

const PH_COLORS = [
  ['#e9e4da','#9a9082'],['#e3e7e4','#869187'],['#ece2dc','#a8897a'],
  ['#e1e5ec','#85909f'],['#ece6e9','#9c8693'],['#e7e9e0','#8d937e'],
  ['#efe6d8','#b09a72'],['#e4e0e6','#928c9b'],
];

/* ---------- default data ---------- */
function defaultCategories(){
  const C = (name, subs=[])=>({id:uid(),name,collapsed:true,subs:subs.map(s=>({id:uid(),name:s}))});
  return [
    C('Undergarments',['Underwear','Socks','Bras','Tank Tops']),
    C('Tops',['Baby Tees','T-Shirts','Button-Ups','Sweaters','Hoodies','Jackets','Vests','Polos']),
    C('Bottoms',['Jeans','Shorts','Jorts','Pants','Sweatpants','Skirts']),
    C('Dresses',[]),
    C('Shoes',['Sneakers','Loafers','Boots','Sandals','Heels','Formal']),
    C('Bags',[]),
    C('Accessories',['Hats','Sunglasses','Jewelry','Belts','Scarves']),
  ];
}

function seedState(){
  const cats = defaultCategories();
  const cat = n => cats.find(c=>c.name===n);
  const sub = (c,n)=> (cat(c)?.subs.find(s=>s.name===n)||{}).id;
  const id = (c)=> cat(c)?.id;
  const today = Date.now();
  const day = 86400000;
  let n=0;
  const mk = (o)=>({
    id:uid(), name:'', brand:'', color:'', colorHex:'#cfc8bb', size:'', price:0, currency:'USD',
    status:'owned', season:'All Season', priority:'medium', notes:'', url:'', description:'',
    image:null, dateAdded: today - (n++ *3+2)*day, collections:[], ...o
  });
  const items = [
    mk({name:'Oversized Cotton Baby Tee', brand:'COS', categoryId:id('Tops'), subId:sub('Tops','Baby Tees'), color:'White', colorHex:'#f4f2ec', size:'M', price:35, status:'owned'}),
    mk({name:'Heavyweight Baby Tee', brand:'COS', categoryId:id('Tops'), subId:sub('Tops','Baby Tees'), color:'Black', colorHex:'#1d1c1a', size:'M', price:35, status:'owned'}),
    mk({name:'Boxy Crew T-Shirt', brand:'Uniqlo', categoryId:id('Tops'), subId:sub('Tops','T-Shirts'), color:'Ecru', colorHex:'#e7e0cf', size:'M', price:20, status:'owned'}),
    mk({name:'Merino Crewneck Sweater', brand:'Uniqlo', categoryId:id('Tops'), subId:sub('Tops','Sweaters'), color:'Charcoal', colorHex:'#3a3835', size:'M', price:50, status:'owned'}),
    mk({name:'Relaxed Oxford Button-Up', brand:'COS', categoryId:id('Tops'), subId:sub('Tops','Button-Ups'), color:'White', colorHex:'#f4f2ec', size:'M', price:69, status:'ready', priority:'high'}),
    mk({name:'Wool Chore Jacket', brand:'Aritzia', categoryId:id('Tops'), subId:sub('Tops','Jackets'), color:'Camel', colorHex:'#b79a6e', size:'M', price:188, status:'wishlist', priority:'medium'}),
    mk({name:'Straight Leg Selvedge Jean', brand:'A.P.C.', categoryId:id('Bottoms'), subId:sub('Bottoms','Jeans'), color:'Indigo', colorHex:'#2c3b53', size:'31', price:230, status:'owned'}),
    mk({name:'Wide Leg Trouser', brand:'COS', categoryId:id('Bottoms'), subId:sub('Bottoms','Pants'), color:'Stone', colorHex:'#c9bfac', size:'31', price:115, status:'owned'}),
    mk({name:'Pleated Cotton Shorts', brand:'Arket', categoryId:id('Bottoms'), subId:sub('Bottoms','Shorts'), color:'Navy', colorHex:'#2a3346', size:'M', price:55, status:'purchased'}),
    mk({name:'Leather Minimal Sneaker', brand:'Common Projects', categoryId:id('Shoes'), subId:sub('Shoes','Sneakers'), color:'White', colorHex:'#f1ede4', size:'42', price:425, status:'owned'}),
    mk({name:'Suede Penny Loafer', brand:'G.H. Bass', categoryId:id('Shoes'), subId:sub('Shoes','Loafers'), color:'Brown', colorHex:'#6b4a30', size:'42', price:195, status:'wishlist', priority:'high'}),
    mk({name:'Structured Leather Tote', brand:'Polène', categoryId:id('Bags'), color:'Tan', colorHex:'#b08c61', size:'One', price:390, status:'wishlist', priority:'medium'}),
    mk({name:'Acetate Sunglasses', brand:'Sun Buddies', categoryId:id('Accessories'), subId:sub('Accessories','Sunglasses'), color:'Tortoise', colorHex:'#5a3d24', size:'One', price:120, status:'owned'}),
    mk({name:'Woven Leather Belt', brand:'Anderson\'s', categoryId:id('Accessories'), subId:sub('Accessories','Belts'), color:'Brown', colorHex:'#6b4a30', size:'90', price:140, status:'research', priority:'low'}),
    mk({name:'Ribbed Cotton Crew Socks', brand:'Uniqlo', categoryId:id('Undergarments'), subId:sub('Undergarments','Socks'), color:'Mixed', colorHex:'#d8d2c5', size:'M', price:13, status:'owned'}),
  ];
  const capsule = uid(), summer = uid();
  items[0].collections=[capsule]; items[1].collections=[capsule]; items[3].collections=[capsule];
  items[6].collections=[capsule]; items[9].collections=[capsule];
  items[2].collections=[summer]; items[8].collections=[summer]; items[12].collections=[summer];

  const collections = [
    {id:capsule, name:'Capsule Wardrobe', desc:'The 30-piece foundation.', target:30},
    {id:summer, name:'Summer Wardrobe', desc:'Warm-weather rotation.', target:18},
  ];

  const ck = (c,label,done=false)=>({id:uid(),categoryId:id(c),label,done,linked:null});
  const checklist = [
    ck('Tops','White Baby Tee',true), ck('Tops','Black Baby Tee',true),
    ck('Tops','White Button-Up'), ck('Tops','Navy Polo'), ck('Tops','Grey Hoodie'),
    ck('Tops','Merino Sweater',true), ck('Tops','Camel Overshirt'),
    ck('Bottoms','Straight Leg Jean',true), ck('Bottoms','Wide Leg Trouser',true),
    ck('Bottoms','Tailored Shorts'), ck('Bottoms','Black Denim'),
    ck('Shoes','White Sneakers',true), ck('Shoes','Brown Loafers'),
    ck('Shoes','Black Boots'), ck('Shoes','Running Shoes'),
    ck('Bags','Everyday Tote'), ck('Bags','Weekend Holdall'),
    ck('Accessories','Sunglasses',true), ck('Accessories','Leather Belt'), ck('Accessories','Wool Scarf'),
  ];

  return {
    categories:cats, items, collections, checklist,
    budget:{ overall:6000, monthly:400, byCat:{ [id('Tops')]:1200, [id('Bottoms')]:1000, [id('Shoes')]:1500, [id('Bags')]:800 } },
    settings:{ theme:'light', currency:'USD' },
  };
}

/* ---------- storage ----------
   Tiered persistence:
   1) window.storage  — used inside the Claude preview
   2) localStorage    — used when the file is opened in a normal browser (persists across reloads)
   3) in-memory       — last-resort fallback (lost on reload) */
let memFallback = null;
const hasStore = typeof window!=='undefined' && window.storage && typeof window.storage.get==='function';
const hasLocal = (()=>{ try{ const k='__wos_test__'; localStorage.setItem(k,'1'); localStorage.removeItem(k); return true; }catch(e){ return false; } })();
async function loadState(){
  if(hasStore){
    try{ const r = await window.storage.get(STORE_KEY); if(r && r.value) return JSON.parse(r.value); }
    catch(e){ /* missing key */ }
    return null;
  }
  if(hasLocal){
    try{ const v = localStorage.getItem(STORE_KEY); if(v) return JSON.parse(v); }
    catch(e){ /* corrupt or missing */ }
    return null;
  }
  return memFallback;
}
let saveTimer=null;
function queueSave(){
  clearTimeout(saveTimer);
  saveTimer=setTimeout(doSave, 350);
}
async function doSave(){
  const payload = JSON.stringify(state);
  if(hasStore){
    try{ await window.storage.set(STORE_KEY, payload, false); }
    catch(e){ toast('Storage limit reached — try image URLs instead of uploads'); }
  } else if(hasLocal){
    try{ localStorage.setItem(STORE_KEY, payload); }
    catch(e){ toast('Browser storage full — export a backup or use image URLs instead of uploads'); }
  } else { memFallback = JSON.parse(payload); }
}

/* ---------- state ---------- */
let state = null;
const ui = { view:'dashboard', cat:null, sub:null, search:'', filters:{}, collOpen:null, sidebarOpen:false };

/* ---------- derived ---------- */
const catById = id => state.categories.find(c=>c.id===id);
const subName = it => { const c=catById(it.categoryId); if(!c)return ''; const s=c.subs.find(x=>x.id===it.subId); return s?s.name:''; };
const catName = it => (catById(it.categoryId)||{}).name||'Uncategorized';
const cur = ()=>CURRENCIES[state.settings.currency]||'$';
function money(n){
  n = Math.round(n||0);
  return cur()+n.toLocaleString('en-US');
}
function sumPrice(items){ return items.reduce((a,b)=>a+(Number(b.price)||0),0); }
function itemsByStatus(set){ return state.items.filter(i=>set.has(i.status)); }

function stats(){
  const owned = itemsByStatus(OWNED);
  const plan = itemsByStatus(PLAN);
  const ownedVal = sumPrice(owned);
  const wishVal = sumPrice(plan);
  const planned = state.checklist.length;
  const acquired = state.checklist.filter(isChecked).length;
  return {
    owned, plan, ownedVal, wishVal,
    plannedVal: ownedVal+wishVal,
    spent: sumPrice(state.items.filter(i=>['owned','purchased','sold','donated','archived'].includes(i.status))),
    planned, acquired, missing: planned-acquired,
    pct: planned? Math.round(acquired/planned*100):0,
    totalItems: state.items.length, ownedCount: owned.length,
  };
}
function isChecked(c){
  if(c.linked){ const it=state.items.find(i=>i.id===c.linked); if(it && OWNED.has(it.status)) return true; }
  return !!c.done;
}
function catCompletion(catId){
  const list = state.checklist.filter(c=>c.categoryId===catId);
  if(!list.length) return null;
  const done = list.filter(isChecked).length;
  return {done,total:list.length,pct:Math.round(done/list.length*100)};
}

/* ---------- placeholder image ---------- */
function phColor(seed){
  let h=0; for(const ch of (seed||'x')) h=(h*31+ch.charCodeAt(0))>>>0;
  return PH_COLORS[h%PH_COLORS.length];
}
function thumbHTML(it, cls=''){
  if(it.image){ return `<img src="${esc(it.image)}" alt="${esc(it.name)}" loading="lazy">`; }
  const [bg,fg]=phColor(it.brand||it.name);
  const ch = (it.brand||it.name||'?').trim()[0]?.toUpperCase()||'?';
  return `<div class="ph ${cls}" style="background:${bg};color:${fg}">${esc(ch)}</div>`;
}

/* ============================================================
   RENDER
   ============================================================ */
const NAV = [
  {id:'dashboard',label:'Dashboard',icon:icon('grid')},
  {id:'wardrobe',label:'Wardrobe',icon:icon('hanger')},
  {id:'wishlist',label:'Wishlist',icon:icon('heart')},
  {id:'checklist',label:'Checklist',icon:icon('check')},
  {id:'collections',label:'Collections',icon:icon('layers')},
  {id:'budget',label:'Budget',icon:icon('wallet')},
  {id:'analytics',label:'Analytics',icon:icon('chart')},
  {id:'advisor',label:'AI Advisor',icon:icon('spark')},
];

function icon(n){
  const p={
    grid:'<rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/><rect x="3" y="14" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/>',
    hanger:'<path d="M12 5a2 2 0 1 1 1.4 3.4L12 9v1"/><path d="M12 10 4 15.5a1.5 1.5 0 0 0 .8 2.7h14.4a1.5 1.5 0 0 0 .8-2.7L12 10Z"/>',
    heart:'<path d="M12 20s-7-4.6-9.2-9C1.3 7.6 3 4.5 6.2 4.5c1.9 0 3.1 1.1 3.8 2.2.7-1.1 1.9-2.2 3.8-2.2 3.2 0 4.9 3.1 3.4 6.5C19 15.4 12 20 12 20Z"/>',
    check:'<path d="M4 12.5 9 17.5 20 6.5"/>',
    layers:'<path d="M12 3 3 8l9 5 9-5-9-5Z"/><path d="m3 13 9 5 9-5"/>',
    wallet:'<rect x="3" y="6" width="18" height="13" rx="2.5"/><path d="M16 12.5h2"/><path d="M3 9h18"/>',
    chart:'<path d="M5 20V10"/><path d="M12 20V4"/><path d="M19 20v-7"/>',
    spark:'<path d="M12 3v4M12 17v4M3 12h4M17 12h4M6 6l2.5 2.5M15.5 15.5 18 18M18 6l-2.5 2.5M8.5 15.5 6 18"/>',
    plus:'<path d="M12 5v14M5 12h14"/>', search:'<circle cx="11" cy="11" r="7"/><path d="m21 21-4-4"/>',
    sun:'<circle cx="12" cy="12" r="4.5"/><path d="M12 2v2M12 20v2M2 12h2M20 12h2M5 5l1.4 1.4M17.6 17.6 19 19M19 5l-1.4 1.4M6.4 17.6 5 19"/>',
    moon:'<path d="M20 14.5A8 8 0 0 1 9.5 4 8 8 0 1 0 20 14.5Z"/>',
    settings:'<circle cx="12" cy="12" r="3"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M5 5l2 2M17 17l2 2M19 5l-2 2M7 17l-2 2"/>',
    menu:'<path d="M3 6h18M3 12h18M3 18h18"/>',
  }[n]||'';
  return `<svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">${p}</svg>`;
}

function render(){
  $('#app').innerHTML = `${sidebar()}<div class="main">${topbar()}<div class="view" id="view">${viewHTML()}</div></div>`;
  bindGlobal();
  afterView();
}

function sidebar(){
  const counts = {};
  state.items.forEach(i=>counts[i.categoryId]=(counts[i.categoryId]||0)+1);
  const navHTML = NAV.map(n=>`
    <button class="nav-item ${ui.view===n.id&&!ui.cat?'active':''}" data-nav="${n.id}">
      <span class="ic">${n.icon}</span>${n.label}
      ${n.id==='wishlist'?`<span class="count">${itemsByStatus(PLAN).length}</span>`:''}
      ${n.id==='wardrobe'?`<span class="count">${state.items.length}</span>`:''}
    </button>`).join('');

  const tree = state.categories.map(c=>{
    const open = !c.collapsed;
    const subs = open? `<div class="subcats">${c.subs.map(s=>{
      const sc = state.items.filter(i=>i.subId===s.id).length;
      return `<button class="subcat ${ui.cat===c.id&&ui.sub===s.id?'active':''}" data-sub="${c.id}|${s.id}">
        <span style="display:flex;align-items:center;gap:8px"><i class="dot"></i>${esc(s.name)}</span>
        <span class="count">${sc||''}</span></button>`;
    }).join('')}</div>`:'';
    return `<div class="cat-tree" data-cat-block="${c.id}">
      <div class="cat-row ${ui.cat===c.id&&!ui.sub?'active':''}">
        ${c.subs.length?`<button class="cat-twist" data-twist="${c.id}">${open?'▾':'▸'}</button>`:`<span class="cat-twist" style="opacity:.4">·</span>`}
        <button class="cat-main" data-cat="${c.id}"><span>${esc(c.name)}</span><span class="count">${counts[c.id]||''}</span></button>
      </div>${subs}</div>`;
  }).join('');

  const dark = state.settings.theme==='dark';
  return `<aside class="sidebar ${ui.sidebarOpen?'open':''}" id="sidebar">
    <div class="brand"><div class="mark">W</div><h1>Wardrobe<b>OS</b></h1></div>
    <nav class="nav">
      ${navHTML}
      <div class="nav-group">
        <div class="nav-label">Closet <button data-add-cat title="Add category">+</button></div>
        ${tree}
      </div>
    </nav>
    <div class="sidebar-foot">
      <button class="theme-toggle" data-theme-toggle>${icon(dark?'sun':'moon')} ${dark?'Light':'Dark'} mode</button>
      <button class="theme-toggle" style="flex:none;padding:9px 11px" data-nav="settings" title="Settings">${icon('settings')}</button>
    </div>
  </aside>`;
}

function topbar(){
  const titles = {dashboard:'Dashboard',wardrobe:'Wardrobe',wishlist:'Wishlist',checklist:'Acquisition Checklist',
    collections:'Collections',budget:'Budget',analytics:'Analytics',advisor:'AI Wardrobe Advisor',settings:'Settings'};
  let title = titles[ui.view]||'';
  let crumb = 'WardrobeOS';
  if(ui.view==='wardrobe' && ui.cat){
    const c=catById(ui.cat); title = c?c.name:'Wardrobe';
    if(ui.sub){ const s=c.subs.find(x=>x.id===ui.sub); crumb='Wardrobe · '+(c?c.name:''); title=s?s.name:title; }
    else crumb='Wardrobe';
  }
  const showSearch = ['wardrobe','wishlist'].includes(ui.view);
  return `<header class="topbar">
    <button class="menu-btn" data-menu>${icon('menu')}</button>
    <div><div class="crumb">${esc(crumb)}</div><h2>${esc(title)}</h2></div>
    <div class="topbar-spacer"></div>
    ${showSearch?`<div class="search">${icon('search')}<input id="search" placeholder="Search items, brands…" value="${esc(ui.search)}"></div>`:''}
    <button class="btn" data-add-item>${icon('plus')}<span class="hide-sm">Add item</span></button>
  </header>`;
}

function viewHTML(){
  switch(ui.view){
    case 'dashboard': return vDashboard();
    case 'wardrobe': return vWardrobe();
    case 'wishlist': return vWishlist();
    case 'checklist': return vChecklist();
    case 'collections': return ui.collOpen? vCollectionDetail(): vCollections();
    case 'budget': return vBudget();
    case 'analytics': return vAnalytics();
    case 'advisor': return vAdvisor();
    case 'settings': return vSettings();
  }
  return '';
}

/* ---------- ring svg ---------- */
function ring(pct,size=132,sw=10){
  const r=(size-sw)/2, c=2*Math.PI*r, off=c*(1-pct/100);
  return `<svg class="ring" width="${size}" height="${size}" viewBox="0 0 ${size} ${size}">
    <circle cx="${size/2}" cy="${size/2}" r="${r}" fill="none" stroke="var(--surface-2)" stroke-width="${sw}"/>
    <circle cx="${size/2}" cy="${size/2}" r="${r}" fill="none" stroke="var(--ink)" stroke-width="${sw}"
      stroke-linecap="round" stroke-dasharray="${c}" stroke-dashoffset="${off}"
      transform="rotate(-90 ${size/2} ${size/2})" style="transition:stroke-dashoffset 1s cubic-bezier(.4,0,.1,1)"/>
  </svg>`;
}

/* ============================================================
   VIEWS
   ============================================================ */
function vDashboard(){
  const s = stats();
  const recents = [...state.items].sort((a,b)=>b.dateAdded-a.dateAdded).slice(0,5);
  const catProg = state.categories.map(c=>({c,p:catCompletion(c.id)})).filter(x=>x.p);
  const monthSpent = (()=>{ const now=new Date(),m=now.getMonth(),y=now.getFullYear();
    return sumPrice(state.items.filter(i=>OWNED.has(i.status)&&(()=>{const d=new Date(i.dateAdded);return d.getMonth()===m&&d.getFullYear()===y;})())); })();
  const missing = state.checklist.filter(c=>!isChecked(c)).slice(0,5);
  const recs = advisorInsights().slice(0,2);

  return `<div class="dash-grid">
    <div class="card ring-card span6" style="grid-column:span 5">
      ${ring(s.pct)}
      <div>
        <div class="label" style="margin-bottom:8px">Wardrobe Completion</div>
        <div class="serif" style="font-size:30px">${s.acquired} <span class="faint">/ ${s.planned}</span></div>
        <div class="muted" style="font-size:13px;margin-top:4px">essentials acquired</div>
        <div class="muted" style="font-size:12.5px;margin-top:10px">${s.missing} item${s.missing===1?'':'s'} still missing</div>
      </div>
    </div>
    <div class="stat span6" style="grid-column:span 4">
      <div class="label">Owned Value</div>
      <div class="big tnum">${money(s.ownedVal)}</div>
      <div class="sub">${s.ownedCount} pieces in your closet</div>
      <div class="trend">${icon('wallet')} ${money(monthSpent)} added this month</div>
    </div>
    <div class="stat span6" style="grid-column:span 3">
      <div class="label">Wishlist Value</div>
      <div class="big tnum">${money(s.wishVal)}</div>
      <div class="sub">${s.plan.length} pieces planned</div>
    </div>

    <div class="card span6" style="grid-column:span 5;padding:24px">
      <div class="section-head" style="margin-bottom:14px"><h3>Category Progress</h3></div>
      ${catProg.map(({c,p})=>`<div class="catbar-row">
        <span class="nm">${esc(c.name)}</span>
        <span class="bar"><i style="width:${p.pct}%"></i></span>
        <span class="pc">${p.pct}%</span></div>`).join('')||'<p class="muted">Add checklist items to track progress.</p>'}
    </div>

    <div class="card span6" style="grid-column:span 4;padding:24px">
      <div class="section-head" style="margin-bottom:14px"><h3>Budget</h3>
        <button class="label" data-nav="budget" style="cursor:pointer">Manage →</button></div>
      ${budgetBar('Overall', s.spent, state.budget.overall)}
      ${budgetBar('This Month', monthSpent, state.budget.monthly)}
      <div style="margin-top:16px;display:flex;justify-content:space-between;font-size:13px">
        <span class="muted">Remaining planned spend</span>
        <span class="serif" style="font-size:16px">${money(s.wishVal)}</span></div>
    </div>

    <div class="card span6" style="grid-column:span 3;padding:24px">
      <div class="section-head" style="margin-bottom:12px"><h3>Missing Essentials</h3></div>
      ${missing.length? missing.map(c=>`<div style="display:flex;align-items:center;gap:10px;padding:7px 0;font-size:13px">
        <span class="check-box" style="width:18px;height:18px"></span>
        <span>${esc(c.label)}</span></div>`).join(''):'<p class="muted">All essentials acquired ✦</p>'}
    </div>

    <div class="card span6" style="grid-column:span 7;padding:24px">
      <div class="section-head" style="margin-bottom:16px"><h3>Recent Additions</h3>
        <button class="label" data-nav="wardrobe" style="cursor:pointer">View all →</button></div>
      <div class="grid" style="grid-template-columns:repeat(5,1fr);gap:13px">
        ${recents.map(itemCardSmall).join('')}
      </div>
    </div>

    <div class="card span6" style="grid-column:span 5;padding:24px">
      <div class="section-head" style="margin-bottom:14px"><h3>Advisor Notes</h3>
        <button class="label" data-nav="advisor" style="cursor:pointer">More →</button></div>
      ${recs.map(r=>`<div style="padding:12px 0;border-bottom:1px solid var(--line)">
        <div class="tag" style="font-size:10px;letter-spacing:.12em;text-transform:uppercase;color:var(--faint);font-weight:600;margin-bottom:5px">${esc(r.tag)}</div>
        <p style="font-size:13px;color:var(--ink-soft);line-height:1.5">${esc(r.text)}</p></div>`).join('')||'<p class="muted">Add more items for tailored advice.</p>'}
    </div>
  </div>`;
}

function budgetBar(name,used,total){
  total=Number(total)||0; const pc = total? Math.min(100,Math.round(used/total*100)):0;
  const over = used>total && total>0;
  return `<div style="margin-bottom:14px">
    <div style="display:flex;justify-content:space-between;font-size:12.5px;margin-bottom:7px">
      <span>${esc(name)}</span>
      <span class="muted tnum">${money(used)} / ${money(total)}</span></div>
    <div class="bar"><i style="width:${pc}%;background:${over?'var(--c-sold)':'var(--ink)'}"></i></div>
  </div>`;
}

function itemCardSmall(it){
  const st=ST[it.status];
  return `<div class="item" data-item="${it.id}" style="border-radius:10px">
    <div class="thumb">${thumbHTML(it)}
      <span class="stat-dot" style="padding:3px 7px;font-size:9.5px"><i style="background:${st.color}"></i>${st.label}</span></div>
    <div class="item-body" style="padding:10px 11px 12px">
      <div class="item-brand" style="font-size:9.5px">${esc(it.brand||'—')}</div>
      <div class="item-name" style="font-size:12.5px;-webkit-line-clamp:1">${esc(it.name)}</div>
    </div></div>`;
}

function itemCard(it){
  const st=ST[it.status];
  const pri = PLAN.has(it.status)&&it.priority==='high'?`<span class="pri">Priority</span>`:'';
  return `<div class="item draggable" data-item="${it.id}">
    <div class="thumb">${thumbHTML(it)}
      <span class="stat-dot"><i style="background:${st.color}"></i>${st.label}</span>${pri}</div>
    <div class="item-body">
      <div class="item-brand">${esc(it.brand||'—')}</div>
      <div class="item-name">${esc(it.name)}</div>
      <div class="item-meta">
        <span class="price tnum">${it.price?money(it.price):'<span class="faint">—</span>'}</span>
        <span class="swatch">${it.color?`<i style="background:${esc(it.colorHex||'#ccc')}"></i>${esc(it.color)}`:`<span class="faint">${esc(subName(it)||catName(it))}</span>`}</span>
      </div>
    </div></div>`;
}

function applyFilters(list){
  const f=ui.filters;
  let r=list;
  if(ui.search){ const q=ui.search.toLowerCase();
    r=r.filter(i=>[i.name,i.brand,i.color,i.size,subName(i),catName(i)].join(' ').toLowerCase().includes(q)); }
  if(f.status) r=r.filter(i=>i.status===f.status);
  if(f.brand) r=r.filter(i=>i.brand===f.brand);
  if(f.color) r=r.filter(i=>i.color===f.color);
  if(f.season) r=r.filter(i=>i.season===f.season);
  if(f.sort==='price-desc') r=[...r].sort((a,b)=>b.price-a.price);
  else if(f.sort==='price-asc') r=[...r].sort((a,b)=>a.price-b.price);
  else if(f.sort==='name') r=[...r].sort((a,b)=>a.name.localeCompare(b.name));
  else r=[...r].sort((a,b)=>b.dateAdded-a.dateAdded);
  return r;
}

function vWardrobe(){
  let list = state.items;
  if(ui.cat) list=list.filter(i=>i.categoryId===ui.cat);
  if(ui.sub) list=list.filter(i=>i.subId===ui.sub);
  const brands=[...new Set(state.items.map(i=>i.brand).filter(Boolean))].sort();
  const colors=[...new Set(state.items.map(i=>i.color).filter(Boolean))].sort();
  const f=ui.filters;
  const chip=(key,label,opts)=>`<label class="chip ${f[key]?'on':''}">${label}: 
    <select data-filter="${key}"><option value="">All</option>
    ${opts.map(o=>`<option value="${esc(o.v)}" ${f[key]===o.v?'selected':''}>${esc(o.l)}</option>`).join('')}</select></label>`;
  const toolbar = `<div class="toolbar">
    ${chip('status','Status',STATUSES.map(s=>({v:s.id,l:s.label})))}
    ${brands.length?chip('brand','Brand',brands.map(b=>({v:b,l:b}))):''}
    ${colors.length?chip('color','Color',colors.map(c=>({v:c,l:c}))):''}
    ${chip('season','Season',SEASONS.map(s=>({v:s,l:s})))}
    <label class="chip">Sort: <select data-filter="sort">
      <option value="recent" ${f.sort==='recent'||!f.sort?'selected':''}>Recent</option>
      <option value="price-desc" ${f.sort==='price-desc'?'selected':''}>Price ↓</option>
      <option value="price-asc" ${f.sort==='price-asc'?'selected':''}>Price ↑</option>
      <option value="name" ${f.sort==='name'?'selected':''}>Name</option></select></label>
    ${Object.values(f).some(Boolean)||ui.search?`<button class="chip" data-clear-filters><span class="x">×</span> Clear</button>`:''}
  </div>`;
  const filtered = applyFilters(list);
  return toolbar + `<div id="grid-region">${gridHTML(filtered)}</div>`;
}

function gridHTML(filtered){
  if(!filtered.length) return emptyState('No items here yet','Add a piece, or paste a product link to start curating.');
  return `<div class="muted" style="font-size:12.5px;margin-bottom:14px">${filtered.length} item${filtered.length===1?'':'s'} · ${money(sumPrice(filtered))}</div>
    <div class="grid">${filtered.map(itemCard).join('')}</div>`;
}

function emptyState(title,sub){
  return `<div class="empty"><div class="em-ic">${icon('hanger')}</div><h4>${esc(title)}</h4><p>${esc(sub)}</p>
    <button class="btn" data-add-item style="margin-top:18px">${icon('plus')}Add item</button></div>`;
}

function vWishlist(){
  let list = applyFilters(itemsByStatus(PLAN));
  const order={high:0,medium:1,low:2};
  list=[...list].sort((a,b)=>(order[a.priority]??1)-(order[b.priority]??1));
  const total=sumPrice(list);
  const byPri = ['high','medium','low'].map(p=>({p,items:list.filter(i=>i.priority===p)}));
  return `<div class="dash-grid" style="margin-bottom:24px">
    <div class="stat span6" style="grid-column:span 4"><div class="label">Wishlist Value</div><div class="big tnum">${money(total)}</div><div class="sub">${list.length} pieces wanted</div></div>
    <div class="stat span6" style="grid-column:span 4"><div class="label">High Priority</div><div class="big tnum">${byPri[0].items.length}</div><div class="sub">${money(sumPrice(byPri[0].items))} to acquire first</div></div>
    <div class="stat span6" style="grid-column:span 4"><div class="label">Avg. Wishlist Price</div><div class="big tnum">${money(list.length?total/list.length:0)}</div><div class="sub">per planned piece</div></div>
  </div>
  ${byPri.map(({p,items})=>items.length?`
    <div style="margin-bottom:28px">
      <div class="section-head"><h3 style="display:flex;align-items:center;gap:10px"><span class="pill"><i style="background:${p==='high'?'var(--c-sold)':p==='medium'?'var(--c-research)':'var(--faint)'}"></i>${p[0].toUpperCase()+p.slice(1)} priority</span></h3>
        <span class="label tnum">${money(sumPrice(items))}</span></div>
      <div class="grid">${items.map(itemCard).join('')}</div>
    </div>`:'').join('') || emptyState('Your wishlist is empty','Mark items as Wishlist, Researching, or Ready To Buy to plan future acquisitions.')}`;
}

function vChecklist(){
  const groups = state.categories.map(c=>({c, items: state.checklist.filter(x=>x.categoryId===c.id)})).filter(g=>g.items.length);
  const ungrouped = state.checklist.filter(x=>!catById(x.categoryId));
  if(ungrouped.length) groups.push({c:{id:null,name:'Other'},items:ungrouped});
  const s=stats();
  return `<div class="card ring-card" style="margin-bottom:26px;max-width:520px">
    ${ring(s.pct,108,9)}
    <div><div class="label">Completion</div>
    <div class="serif" style="font-size:26px;margin-top:4px">${s.acquired} / ${s.planned} acquired</div>
    <div class="muted" style="font-size:13px;margin-top:4px">${s.missing} essential${s.missing===1?'':'s'} remaining</div></div></div>
  ${groups.map(g=>{
    const done=g.items.filter(isChecked).length;
    return `<div class="check-cat">
      <h4>${esc(g.c.name)} <span class="pc">${done}/${g.items.length} · ${Math.round(done/g.items.length*100)}%</span></h4>
      <div class="bar" style="max-width:280px;margin:8px 0 12px"><i style="width:${done/g.items.length*100}%"></i></div>
      ${g.items.map(x=>{const ck=isChecked(x); const linked=x.linked?state.items.find(i=>i.id===x.linked):null;
        return `<div class="check-row ${ck?'done':''}" data-check="${x.id}">
        <button class="check-box" data-check-toggle="${x.id}">${icon('check')}</button>
        <span class="ck-label">${esc(x.label)}${linked?` <span class="ck-link">· ${esc(linked.brand||linked.name)}</span>`:''}</span>
        <button class="ck-del" data-check-del="${x.id}">×</button></div>`;}).join('')}
      <button class="chip sm" data-add-check="${g.c.id}" style="margin-top:8px;border-style:dashed">+ Add essential</button>
    </div>`;
  }).join('')}
  <button class="btn ghost" data-add-check="" style="margin-top:6px">${icon('plus')}New essential</button>`;
}

function vCollections(){
  return `<div class="section-head"><h3>Collections</h3><button class="btn sm" data-add-coll>${icon('plus')}New collection</button></div>
  <div class="grid" style="grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:18px">
    ${state.collections.map(col=>{
      const items=state.items.filter(i=>i.collections?.includes(col.id));
      const owned=items.filter(i=>OWNED.has(i.status)).length;
      const target=col.target||items.length||1;
      const pct=Math.round(Math.min(100,owned/target*100));
      return `<div class="coll" data-coll="${col.id}">
        <h4>${esc(col.name)}</h4>
        <p class="muted" style="font-size:12.5px">${esc(col.desc||'')}</p>
        <div class="ph-row">${items.slice(0,5).map(i=>`<div class="mini">${thumbHTML(i)}</div>`).join('')||'<span class="muted" style="font-size:12px">No items yet</span>'}</div>
        <div class="bar"><i style="width:${pct}%"></i></div>
        <div style="display:flex;justify-content:space-between;margin-top:10px;font-size:12px" class="muted">
          <span>${owned} / ${col.target||items.length} acquired</span><span class="tnum">${money(sumPrice(items))}</span></div>
      </div>`;
    }).join('')||'<p class="muted">No collections yet.</p>'}
  </div>`;
}

function vCollectionDetail(){
  const col=state.collections.find(c=>c.id===ui.collOpen);
  if(!col){ ui.collOpen=null; return vCollections(); }
  const items=state.items.filter(i=>i.collections?.includes(col.id));
  const owned=items.filter(i=>OWNED.has(i.status)).length;
  const target=col.target||items.length||1;
  const pct=Math.round(Math.min(100,owned/target*100));
  return `<button class="chip sm" data-coll-back style="margin-bottom:18px">← Collections</button>
    <div class="dash-grid" style="margin-bottom:22px">
      <div class="card ring-card span6" style="grid-column:span 5">${ring(pct,108,9)}
        <div><div class="label">${esc(col.name)}</div>
        <div class="serif" style="font-size:24px;margin-top:4px">${owned} / ${col.target||items.length}</div>
        <div class="muted" style="font-size:13px">${esc(col.desc||'')}</div></div></div>
      <div class="stat span6" style="grid-column:span 4"><div class="label">Value</div><div class="big tnum">${money(sumPrice(items))}</div><div class="sub">${items.length} pieces</div></div>
      <div class="stat span6" style="grid-column:span 3;display:flex;flex-direction:column;justify-content:center;gap:10px">
        <button class="btn ghost sm" data-edit-coll="${col.id}">Edit collection</button>
        <button class="btn ghost sm" data-manage-coll="${col.id}">Add / remove items</button></div>
    </div>
    ${items.length?`<div class="grid">${items.map(itemCard).join('')}</div>`:emptyState('No items in this collection','Use “Add / remove items” to curate this collection.')}`;
}

function vBudget(){
  const s=stats();
  const months=[]; const now=new Date();
  for(let i=5;i>=0;i--){ const d=new Date(now.getFullYear(),now.getMonth()-i,1);
    const spent=sumPrice(state.items.filter(it=>OWNED.has(it.status)&&(()=>{const x=new Date(it.dateAdded);return x.getMonth()===d.getMonth()&&x.getFullYear()===d.getFullYear();})()));
    months.push({label:d.toLocaleDateString('en',{month:'short'}),spent}); }
  const maxM=Math.max(...months.map(m=>m.spent),state.budget.monthly,1);
  const catSpend = id => sumPrice(state.items.filter(i=>i.categoryId===id&&OWNED.has(i.status)));
  return `<div class="dash-grid" style="margin-bottom:26px">
    <div class="stat span6" style="grid-column:span 4"><div class="label">Overall Budget</div><div class="big tnum">${money(state.budget.overall)}</div><div class="sub">${money(state.budget.overall-s.spent)} remaining</div></div>
    <div class="stat span6" style="grid-column:span 4"><div class="label">Total Spent</div><div class="big tnum">${money(s.spent)}</div><div class="sub">${Math.round(s.spent/(state.budget.overall||1)*100)}% of budget</div></div>
    <div class="stat span6" style="grid-column:span 4"><div class="label">Monthly Budget</div><div class="big tnum">${money(state.budget.monthly)}</div><div class="sub">target per month</div></div>
  </div>
  <div class="card" style="padding:24px;margin-bottom:22px">
    <div class="section-head"><h3>Budget by Category</h3><button class="btn ghost sm" data-edit-budget>Edit budgets</button></div>
    ${budgetBar('Overall wardrobe', s.spent, state.budget.overall)}
    ${state.categories.filter(c=>state.budget.byCat[c.id]).map(c=>budgetBar(c.name, catSpend(c.id), state.budget.byCat[c.id])).join('')}
  </div>
  <div class="card" style="padding:24px">
    <div class="section-head"><h3>Spending — last 6 months</h3><span class="label">monthly target ${money(state.budget.monthly)}</span></div>
    <div class="spend-chart">${months.map(m=>`<div class="col">
      <div class="b" style="height:${Math.round(m.spent/maxM*100)}%" title="${money(m.spent)}"></div>
      <div class="lbl">${m.label}</div></div>`).join('')}</div>
    <div style="text-align:center;font-size:11.5px;color:var(--faint);margin-top:10px">Bars reflect value added to your owned closet by month</div>
  </div>`;
}

function vAnalytics(){
  const items=state.items;
  const owned=itemsByStatus(OWNED);
  const byCat={}, byBrand={};
  items.forEach(i=>{const c=catName(i);byCat[c]=(byCat[c]||0)+1;});
  items.forEach(i=>{if(i.brand)byBrand[i.brand]=(byBrand[i.brand]||0)+1;});
  const catRank=Object.entries(byCat).sort((a,b)=>b[1]-a[1]);
  const brandRank=Object.entries(byBrand).sort((a,b)=>b[1]-a[1]).slice(0,6);
  const priced=items.filter(i=>i.price>0);
  const expensive=[...priced].sort((a,b)=>b.price-a.price).slice(0,5);
  const cheap=[...priced].sort((a,b)=>a.price-b.price).slice(0,5);
  const avg=priced.length?sumPrice(priced)/priced.length:0;
  const maxCat=Math.max(...catRank.map(c=>c[1]),1);
  return `<div class="dash-grid" style="margin-bottom:26px">
    <div class="stat span6" style="grid-column:span 3"><div class="label">Total Items</div><div class="big tnum">${items.length}</div></div>
    <div class="stat span6" style="grid-column:span 3"><div class="label">Avg. Price</div><div class="big tnum">${money(avg)}</div></div>
    <div class="stat span6" style="grid-column:span 3"><div class="label">Brands</div><div class="big tnum">${Object.keys(byBrand).length}</div></div>
    <div class="stat span6" style="grid-column:span 3"><div class="label">Largest Category</div><div class="big serif" style="font-size:26px">${esc(catRank[0]?.[0]||'—')}</div><div class="sub">${catRank[0]?.[1]||0} pieces</div></div>
  </div>
  <div class="dash-grid">
    <div class="card span6" style="grid-column:span 6;padding:24px">
      <div class="section-head"><h3>Items by Category</h3></div>
      ${catRank.map(([n,v])=>`<div class="catbar-row"><span class="nm">${esc(n)}</span><span class="bar"><i style="width:${v/maxCat*100}%"></i></span><span class="pc">${v}</span></div>`).join('')}
    </div>
    <div class="card span6" style="grid-column:span 6;padding:24px">
      <div class="section-head"><h3>Favorite Brands</h3></div>
      ${brandRank.map(([n,v],i)=>`<div class="rank"><span class="n">${i+1}</span><div class="info"><div class="t">${esc(n)}</div><div class="s">${money(sumPrice(items.filter(it=>it.brand===n)))} total</div></div><span class="v tnum">${v}</span></div>`).join('')||'<p class="muted">No brands yet.</p>'}
    </div>
    <div class="card span6" style="grid-column:span 6;padding:24px">
      <div class="section-head"><h3>Most Expensive</h3></div>
      ${expensive.map((it,i)=>`<div class="rank" data-item="${it.id}" style="cursor:pointer"><span class="n">${i+1}</span><div class="info"><div class="t">${esc(it.name)}</div><div class="s">${esc(it.brand||catName(it))}</div></div><span class="v tnum">${money(it.price)}</span></div>`).join('')||'<p class="muted">—</p>'}
    </div>
    <div class="card span6" style="grid-column:span 6;padding:24px">
      <div class="section-head"><h3>Best Value</h3></div>
      ${cheap.map((it,i)=>`<div class="rank" data-item="${it.id}" style="cursor:pointer"><span class="n">${i+1}</span><div class="info"><div class="t">${esc(it.name)}</div><div class="s">${esc(it.brand||catName(it))}</div></div><span class="v tnum">${money(it.price)}</span></div>`).join('')||'<p class="muted">—</p>'}
    </div>
  </div>`;
}

/* ---------- advisor engine ---------- */
function advisorInsights(){
  const out=[];
  const owned=itemsByStatus(OWNED);
  const sub = n => owned.filter(i=>subName(i)===n).length;
  const inCat = n => owned.filter(i=>catName(i)===n).length;
  const jeans=sub('Jeans'), sweaters=sub('Sweaters');
  if(jeans>=2 && jeans>sweaters*2 && sweaters>=0)
    out.push({tag:'Balance',icon:'⚖',text:`You own ${jeans} pair${jeans>1?'s':''} of jeans but only ${sweaters} sweater${sweaters===1?'':'s'}. Consider rounding out your knitwear for cooler days.`});
  const formal=owned.filter(i=>catName(i)==='Shoes'&&/loafer|formal|oxford|derby|heel/i.test((i.name+' '+subName(i)))).length;
  if(inCat('Shoes')>0 && formal===0)
    out.push({tag:'Gap',icon:'◇',text:'You currently have no formal or dressier shoes. A pair of loafers or derbies would cover smarter occasions.'});
  if(inCat('Shoes')===0)
    out.push({tag:'Gap',icon:'◇',text:'Your shoe rotation is empty. Start with a versatile white sneaker as a foundation.'});
  const colors={}; owned.forEach(i=>{if(i.color)colors[i.color.toLowerCase()]=(colors[i.color.toLowerCase()]||0)+1;});
  const tot=Object.values(colors).reduce((a,b)=>a+b,0);
  const top=Object.entries(colors).sort((a,b)=>b[1]-a[1])[0];
  if(top && tot>=4 && top[1]/tot>0.45)
    out.push({tag:'Palette',icon:'◐',text:`Your closet leans heavily ${top[0]} (${Math.round(top[1]/tot*100)}% of owned pieces). Lighter neutrals would add range to your palette.`});
  const outer=owned.filter(i=>['Jackets','Vests','Hoodies'].includes(subName(i))).length;
  if(outer<=1)
    out.push({tag:'Outerwear',icon:'❖',text:'Your outerwear collection is underdeveloped. A single overshirt or jacket dramatically extends an outfit\'s range.'});
  const catCount={}; owned.forEach(i=>catCount[catName(i)]=(catCount[catName(i)]||0)+1);
  const sorted=Object.entries(catCount).sort((a,b)=>b[1]-a[1]);
  if(sorted.length>=2){const hi=sorted[0], lo=sorted[sorted.length-1];
    if(hi[1]>=lo[1]*3) out.push({tag:'Distribution',icon:'≋',text:`${hi[0]} dominates your closet (${hi[1]} pieces) while ${lo[0]} sits at ${lo[1]}. Diversifying balances your rotation.`});}
  const s=stats();
  if(s.wishVal>state.budget.monthly*2 && state.budget.monthly>0)
    out.push({tag:'Budget',icon:'$',text:`Your wishlist (${money(s.wishVal)}) is about ${(s.wishVal/state.budget.monthly).toFixed(1)}× your monthly budget. Prioritise high-priority pieces to stay on plan.`});
  if(s.pct>=80) out.push({tag:'Progress',icon:'✦',text:`You're ${s.pct}% through your essentials list — the foundation is nearly complete. Focus remaining spend on quality upgrades.`});
  if(!out.length) out.push({tag:'Looking good',icon:'✦',text:'Your wardrobe is well balanced across categories. Keep curating intentionally.'});
  return out;
}

function vAdvisor(){
  const ins=advisorInsights();
  const s=stats();
  return `<div class="card" style="padding:26px 28px;margin-bottom:24px;display:flex;gap:20px;align-items:center;flex-wrap:wrap">
    <div style="width:52px;height:52px;border-radius:14px;background:var(--ink);color:var(--paper);display:grid;place-items:center;flex:none">${icon('spark')}</div>
    <div style="flex:1;min-width:200px"><div class="label">AI Wardrobe Advisor</div>
    <p class="serif" style="font-size:21px;margin-top:6px;line-height:1.3">${ins.length} observation${ins.length===1?'':'s'} from your ${s.ownedCount}-piece closet</p></div></div>
  ${ins.map(i=>`<div class="insight"><div class="ic">${i.icon}</div>
    <div><div class="tag">${esc(i.tag)}</div><p style="color:var(--ink-soft)">${esc(i.text)}</p></div></div>`).join('')}
  <p class="muted" style="font-size:12px;margin-top:16px;text-align:center">Recommendations are generated from your wardrobe’s balance, gaps, palette, and budget.</p>`;
}

function vSettings(){
  return `<div style="max-width:720px">
    <div class="card" style="padding:24px;margin-bottom:18px">
      <div class="section-head"><h3>Categories</h3><button class="btn ghost sm" data-add-cat>${icon('plus')}Add category</button></div>
      <p class="muted" style="font-size:12.5px;margin-bottom:16px">Drag to reorder. Rename, add subtypes, or remove categories.</p>
      <div id="cat-editor">${state.categories.map(catEditRow).join('')}</div>
    </div>
    <div class="card" style="padding:24px;margin-bottom:18px">
      <div class="section-head"><h3>Preferences</h3></div>
      <div class="row2">
        <div class="field"><label>Currency</label><select data-set-currency>${Object.keys(CURRENCIES).map(c=>`<option ${state.settings.currency===c?'selected':''}>${c}</option>`).join('')}</select></div>
        <div class="field"><label>Theme</label><select data-set-theme><option value="light" ${state.settings.theme==='light'?'selected':''}>Light</option><option value="dark" ${state.settings.theme==='dark'?'selected':''}>Dark</option></select></div>
      </div>
    </div>
    <div class="card" style="padding:24px">
      <div class="section-head"><h3>Data</h3></div>
      <p class="muted" style="font-size:12.5px;margin-bottom:14px">${hasStore?'Your wardrobe is saved automatically and persists between visits.':'Note: persistent storage is unavailable here — changes last for this session only.'}</p>
      <div style="display:flex;gap:10px;flex-wrap:wrap">
        <button class="btn ghost sm" data-export>Export JSON</button>
        <button class="btn ghost sm" data-load-sample>Load sample wardrobe</button>
        <button class="btn ghost sm" data-reset style="color:var(--c-sold)">Reset everything</button>
      </div>
    </div>
  </div>`;
}

function catEditRow(c){
  return `<div class="cat-edit draggable" draggable="true" data-cat-edit="${c.id}" style="border:1px solid var(--line);border-radius:11px;padding:12px 14px;margin-bottom:10px;background:var(--paper)">
    <div style="display:flex;align-items:center;gap:10px">
      <span style="color:var(--faint);cursor:grab" data-drag-handle>⠿</span>
      <input value="${esc(c.name)}" data-rename-cat="${c.id}" style="flex:1;border:none;background:none;font-size:14.5px;font-weight:500;outline:none;font-family:var(--serif)">
      <button class="chip sm" data-del-cat="${c.id}" style="color:var(--c-sold)">Remove</button>
    </div>
    <div style="display:flex;flex-wrap:wrap;gap:6px;margin-top:10px;padding-left:24px">
      ${c.subs.map(s=>`<span class="pill" style="gap:8px">${esc(s.name)}<button data-del-sub="${c.id}|${s.id}" style="color:var(--faint);font-size:14px;line-height:1">×</button></span>`).join('')}
      <button class="chip sm" data-add-sub="${c.id}" style="border-style:dashed">+ subtype</button>
    </div>
  </div>`;
}

/* ============================================================
   MODALS
   ============================================================ */
function openModal(html){ $('#modal-root').innerHTML = `<div class="scrim" data-scrim>${html}</div>`; }
function closeModal(){ $('#modal-root').innerHTML=''; }

let draftImage = null;
function itemModal(it){
  const editing=!!it;
  it = it || {currency:state.settings.currency,status:'wishlist',season:'All Season',priority:'medium',colorHex:'#cfc8bb'};
  draftImage = it.image||null;
  const catOpts = state.categories.map(c=>`<option value="${c.id}" ${it.categoryId===c.id?'selected':''}>${esc(c.name)}</option>`).join('');
  const c = catById(it.categoryId)||state.categories[0];
  const subOpts = (c?c.subs:[]).map(s=>`<option value="${s.id}" ${it.subId===s.id?'selected':''}>${esc(s.name)}</option>`).join('');
  openModal(`<div class="modal wide">
    <div class="modal-head"><div><h3>${editing?'Edit item':'Add item'}</h3><p>${editing?'Update the details of this piece.':'Fill in details, or paste a product link to prefill.'}</p></div>
      <button class="modal-close" data-close>×</button></div>
    <div class="modal-body">
      ${!editing?`<div class="field"><label>Paste product link</label>
        <div style="display:flex;gap:8px"><input id="m-url" placeholder="https://www.cos.com/…" value="${esc(it.url||'')}">
        <button class="btn ghost" data-import-url style="white-space:nowrap">Prefill</button></div></div>`:''}
      <div style="display:flex;gap:22px;flex-wrap:wrap">
        <div style="flex:none">
          <div class="img-zone" id="img-zone" data-img-zone>${imgZoneInner(it)}<div class="hint">Tap to upload</div></div>
          <input type="file" id="img-file" accept="image/*" style="display:none">
          <div style="display:flex;gap:6px;margin-top:8px">
            <button class="chip sm" data-img-url style="flex:1">Image URL</button>
            <button class="chip sm" data-img-clear style="flex:none">Clear</button>
          </div>
        </div>
        <div style="flex:1;min-width:260px">
          <div class="field"><label>Product name</label><input id="m-name" value="${esc(it.name||'')}" placeholder="Oversized Cotton Baby Tee"></div>
          <div class="row2">
            <div class="field"><label>Brand</label><input id="m-brand" value="${esc(it.brand||'')}" placeholder="COS"></div>
            <div class="field"><label>Price</label><input id="m-price" type="number" min="0" step="0.01" value="${it.price||''}" placeholder="0"></div>
          </div>
          <div class="row2">
            <div class="field"><label>Category</label><select id="m-cat">${catOpts}</select></div>
            <div class="field"><label>Subtype</label><select id="m-sub"><option value="">—</option>${subOpts}</select></div>
          </div>
        </div>
      </div>
      <div class="row3">
        <div class="field"><label>Color</label><input id="m-color" value="${esc(it.color||'')}" placeholder="White"></div>
        <div class="field"><label>Color swatch</label><input id="m-colorhex" type="color" value="${it.colorHex||'#cfc8bb'}" style="height:42px;padding:4px"></div>
        <div class="field"><label>Size</label><input id="m-size" value="${esc(it.size||'')}" placeholder="M"></div>
      </div>
      <div class="field"><label>Status</label>
        <div class="status-grid">${STATUSES.map(s=>`<button class="status-pick ${it.status===s.id?'on':''}" data-status="${s.id}"><i style="background:${s.color}"></i>${s.label}</button>`).join('')}</div>
      </div>
      <div class="row3">
        <div class="field"><label>Season</label><select id="m-season">${SEASONS.map(s=>`<option ${it.season===s?'selected':''}>${s}</option>`).join('')}</select></div>
        <div class="field"><label>Priority</label><select id="m-pri">${PRIORITIES.map(p=>`<option value="${p.id}" ${it.priority===p.id?'selected':''}>${p.label}</option>`).join('')}</select></div>
        <div class="field"><label>Currency</label><select id="m-cur">${Object.keys(CURRENCIES).map(x=>`<option ${ (it.currency||state.settings.currency)===x?'selected':''}>${x}</option>`).join('')}</select></div>
      </div>
      <div class="field"><label>Notes</label><textarea id="m-notes" placeholder="Fit, styling notes, why you want it…">${esc(it.notes||'')}</textarea></div>
    </div>
    <div class="modal-foot">
      ${editing?`<button class="btn ghost sm" data-del-item="${it.id}" style="color:var(--c-sold)">Delete</button>`:''}
      <div class="spacer"></div>
      <button class="btn ghost" data-close>Cancel</button>
      <button class="btn" data-save-item="${editing?it.id:''}">${editing?'Save changes':'Add to wardrobe'}</button>
    </div>
  </div>`);
  // local modal state
  modalDraft = {status: it.status};
  bindItemModal();
}
let modalDraft={};
function imgZoneInner(it){
  if(draftImage) return `<img src="${esc(draftImage)}" alt="">`;
  const [bg,fg]=phColor(it.brand||it.name||'new');
  return `<div class="ph" style="background:${bg};color:${fg}">${esc((it.brand||it.name||'+')[0]||'+')}</div>`;
}

function compressImage(file, cb){
  const reader=new FileReader();
  reader.onload=e=>{const img=new Image();img.onload=()=>{
    const max=560; let{width:w,height:h}=img;
    if(w>h && w>max){h=h*max/w;w=max;} else if(h>max){w=w*max/h;h=max;}
    const cv=document.createElement('canvas');cv.width=w;cv.height=h;
    cv.getContext('2d').drawImage(img,0,0,w,h);
    try{ cb(cv.toDataURL('image/jpeg',0.78)); }catch(err){ cb(e.target.result); }
  };img.onerror=()=>cb(e.target.result);img.src=e.target.result;};
  reader.readAsDataURL(file);
}

/* category / collection / checklist / budget mini-modals */
function catModal(){
  openModal(`<div class="modal"><div class="modal-head"><h3>New category</h3><button class="modal-close" data-close>×</button></div>
    <div class="modal-body"><div class="field"><label>Category name</label><input id="m-catname" placeholder="Loungewear" autofocus></div></div>
    <div class="modal-foot"><div class="spacer"></div><button class="btn ghost" data-close>Cancel</button><button class="btn" data-create-cat>Add category</button></div></div>`);
  setTimeout(()=>$('#m-catname')?.focus(),50);
}
function checkModal(catId){
  const opts=state.categories.map(c=>`<option value="${c.id}" ${c.id===catId?'selected':''}>${esc(c.name)}</option>`).join('');
  openModal(`<div class="modal"><div class="modal-head"><h3>New essential</h3><button class="modal-close" data-close>×</button></div>
    <div class="modal-body"><div class="field"><label>Item label</label><input id="m-cklabel" placeholder="Navy Polo" autofocus></div>
    <div class="field"><label>Category</label><select id="m-ckcat">${opts}</select></div></div>
    <div class="modal-foot"><div class="spacer"></div><button class="btn ghost" data-close>Cancel</button><button class="btn" data-create-check>Add essential</button></div></div>`);
  setTimeout(()=>$('#m-cklabel')?.focus(),50);
}
function collModal(col){
  col=col||{name:'',desc:'',target:''};
  const editing=!!col.id;
  openModal(`<div class="modal"><div class="modal-head"><h3>${editing?'Edit collection':'New collection'}</h3><button class="modal-close" data-close>×</button></div>
    <div class="modal-body">
      <div class="field"><label>Name</label><input id="m-collname" value="${esc(col.name)}" placeholder="Travel Wardrobe"></div>
      <div class="field"><label>Description</label><input id="m-colldesc" value="${esc(col.desc||'')}" placeholder="Pieces for the carry-on."></div>
      <div class="field"><label>Target item count (optional)</label><input id="m-colltarget" type="number" min="0" value="${col.target||''}" placeholder="e.g. 20"></div>
    </div>
    <div class="modal-foot">${editing?`<button class="btn ghost sm" data-del-coll="${col.id}" style="color:var(--c-sold)">Delete</button>`:''}<div class="spacer"></div><button class="btn ghost" data-close>Cancel</button><button class="btn" data-save-coll="${editing?col.id:''}">${editing?'Save':'Create'}</button></div></div>`);
}
function manageCollModal(colId){
  const col=state.collections.find(c=>c.id===colId);
  openModal(`<div class="modal wide"><div class="modal-head"><div><h3>Curate · ${esc(col.name)}</h3><p>Tap items to add or remove from this collection.</p></div><button class="modal-close" data-close>×</button></div>
    <div class="modal-body"><div class="grid" style="grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:12px">
      ${state.items.map(it=>{const inC=it.collections?.includes(colId);
        return `<div class="item" data-toggle-coll="${it.id}|${colId}" style="opacity:${inC?1:.5};outline:${inC?'2px solid var(--ink)':'none'}">
          <div class="thumb">${thumbHTML(it)}${inC?'<span class="stat-dot" style="left:auto;right:8px;top:8px;background:var(--ink);color:var(--paper);border:none">✓</span>':''}</div>
          <div class="item-body" style="padding:8px 9px"><div class="item-name" style="font-size:11.5px;-webkit-line-clamp:1">${esc(it.name)}</div></div></div>`;}).join('')}
    </div></div>
    <div class="modal-foot"><div class="spacer"></div><button class="btn" data-close>Done</button></div></div>`);
}
function budgetModal(){
  openModal(`<div class="modal"><div class="modal-head"><h3>Budgets</h3><button class="modal-close" data-close>×</button></div>
    <div class="modal-body">
      <div class="row2">
        <div class="field"><label>Overall budget</label><input id="b-overall" type="number" min="0" value="${state.budget.overall}"></div>
        <div class="field"><label>Monthly budget</label><input id="b-monthly" type="number" min="0" value="${state.budget.monthly}"></div>
      </div>
      <label class="label" style="display:block;margin:6px 0 12px">Category budgets</label>
      ${state.categories.map(c=>`<div class="field" style="display:flex;align-items:center;gap:12px;margin-bottom:10px">
        <span style="width:140px;font-size:13px">${esc(c.name)}</span>
        <input type="number" min="0" data-bcat="${c.id}" value="${state.budget.byCat[c.id]||''}" placeholder="—" style="flex:1"></div>`).join('')}
    </div>
    <div class="modal-foot"><div class="spacer"></div><button class="btn ghost" data-close>Cancel</button><button class="btn" data-save-budget>Save budgets</button></div></div>`);
}
function confirmModal(msg,onYes){
  openModal(`<div class="modal" style="max-width:420px"><div class="modal-head"><h3>Are you sure?</h3><button class="modal-close" data-close>×</button></div>
    <div class="modal-body"><p style="font-size:14px;color:var(--ink-soft)">${esc(msg)}</p></div>
    <div class="modal-foot"><div class="spacer"></div><button class="btn ghost" data-close>Cancel</button><button class="btn" id="confirm-yes" style="background:var(--c-sold)">Yes, continue</button></div></div>`);
  $('#confirm-yes').onclick=()=>{closeModal();onYes();};
}

/* ============================================================
   EVENTS
   ============================================================ */
function setView(v){ ui.view=v; if(v!=='wardrobe'){ui.cat=null;ui.sub=null;} ui.collOpen=null; ui.sidebarOpen=false; render(); }

function bindGlobal(){
  // nav + clicks via delegation
  $('#app').onclick = e=>{
    const t=e.target;
    const nav=t.closest('[data-nav]'); if(nav){setView(nav.dataset.nav);return;}
    const menu=t.closest('[data-menu]'); if(menu){ui.sidebarOpen=!ui.sidebarOpen;$('#sidebar').classList.toggle('open');$('#mscrim').classList.toggle('show');return;}
    if(t.closest('[data-add-item]')){ itemModal(null); return; }
    if(t.closest('[data-add-cat]')){ catModal(); return; }
    if(t.closest('[data-theme-toggle]')){ toggleTheme(); return; }
    const twist=t.closest('[data-twist]'); if(twist){ const c=catById(twist.dataset.twist); c.collapsed=!c.collapsed; queueSave(); render(); return; }
    const cat=t.closest('[data-cat]'); if(cat){ ui.view='wardrobe'; ui.cat=cat.dataset.cat; ui.sub=null; ui.sidebarOpen=false; render(); return; }
    const sub=t.closest('[data-sub]'); if(sub){ const[c,s]=sub.dataset.sub.split('|'); ui.view='wardrobe';ui.cat=c;ui.sub=s;ui.sidebarOpen=false; render(); return; }
    const item=t.closest('[data-item]'); if(item){ const it=state.items.find(i=>i.id===item.dataset.item); if(it) itemModal(it); return; }
    // checklist
    const ctog=t.closest('[data-check-toggle]'); if(ctog){ const c=state.checklist.find(x=>x.id===ctog.dataset.checkToggle); c.done=!isChecked(c)?true:false; if(c.linked)c.linked=null; queueSave(); render(); return; }
    const cdel=t.closest('[data-check-del]'); if(cdel){ state.checklist=state.checklist.filter(x=>x.id!==cdel.dataset.checkDel); queueSave(); render(); return; }
    const cadd=t.closest('[data-add-check]'); if(cadd){ checkModal(cadd.dataset.addCheck||null); return; }
    // collections
    const coll=t.closest('[data-coll]'); if(coll && !t.closest('[data-edit-coll]')){ ui.collOpen=coll.dataset.coll; render(); return; }
    if(t.closest('[data-coll-back]')){ ui.collOpen=null; render(); return; }
    if(t.closest('[data-add-coll]')){ collModal(null); return; }
    const ec=t.closest('[data-edit-coll]'); if(ec){ collModal(state.collections.find(c=>c.id===ec.dataset.editColl)); return; }
    const mc=t.closest('[data-manage-coll]'); if(mc){ manageCollModal(mc.dataset.manageColl); return; }
    if(t.closest('[data-edit-budget]')){ budgetModal(); return; }
    // filters
    if(t.closest('[data-clear-filters]')){ ui.filters={}; ui.search=''; render(); return; }
    // settings actions
    if(t.closest('[data-export]')){ exportJSON(); return; }
    if(t.closest('[data-load-sample]')){ confirmModal('Replace your current wardrobe with the sample data?',()=>{state=seedState();applyTheme();queueSave();setView('dashboard');toast('Sample wardrobe loaded');}); return; }
    if(t.closest('[data-reset]')){ confirmModal('This permanently clears all items, collections, and settings.',()=>{state=blankState();applyTheme();queueSave();setView('dashboard');toast('Wardrobe reset');}); return; }
    const dcat=t.closest('[data-del-cat]'); if(dcat){ const id=dcat.dataset.delCat; const used=state.items.some(i=>i.categoryId===id);
      confirmModal(used?'Items in this category will become uncategorized. Remove it?':'Remove this category?',()=>{state.categories=state.categories.filter(c=>c.id!==id);queueSave();render();}); return; }
    const asub=t.closest('[data-add-sub]'); if(asub){ const c=catById(asub.dataset.addSub); const n=prompt('New subtype name'); if(n&&n.trim()){c.subs.push({id:uid(),name:n.trim()});queueSave();render();} return; }
    const dsub=t.closest('[data-del-sub]'); if(dsub){ const[c,s]=dsub.dataset.delSub.split('|'); const cc=catById(c); cc.subs=cc.subs.filter(x=>x.id!==s); queueSave(); render(); return; }
  };

  // search (preserve focus — update grid only)
  const sb=$('#search');
  if(sb){ sb.oninput=e=>{ ui.search=e.target.value;
      if(ui.view==='wardrobe'){ const reg=$('#grid-region'); let list=state.items;
        if(ui.cat)list=list.filter(i=>i.categoryId===ui.cat); if(ui.sub)list=list.filter(i=>i.subId===ui.sub);
        if(reg) reg.innerHTML=gridHTML(applyFilters(list)); }
      else render(); }; }

  // filter selects
  $$('[data-filter]').forEach(sel=>sel.onchange=e=>{ const k=e.target.dataset.filter; const v=e.target.value;
    if(v)ui.filters[k]=v; else delete ui.filters[k]; render(); });

  // settings inline
  const cc=$('[data-set-currency]'); if(cc) cc.onchange=e=>{state.settings.currency=e.target.value;queueSave();render();};
  const ct=$('[data-set-theme]'); if(ct) ct.onchange=e=>{state.settings.theme=e.target.value;applyTheme();queueSave();render();};
  $$('[data-rename-cat]').forEach(inp=>inp.onchange=e=>{const c=catById(e.target.dataset.renameCat);c.name=e.target.value.trim()||c.name;queueSave();});

  // category drag reorder (settings)
  bindCatDrag();

  // scrim mobile
  $('#mscrim').onclick=()=>{ui.sidebarOpen=false;$('#sidebar').classList.remove('open');$('#mscrim').classList.remove('show');};
}

function bindCatDrag(){
  const rows=$$('[data-cat-edit]'); let dragId=null;
  rows.forEach(r=>{
    r.addEventListener('dragstart',()=>{dragId=r.dataset.catEdit;r.classList.add('dragging');});
    r.addEventListener('dragend',()=>{r.classList.remove('dragging');$$('[data-cat-edit]').forEach(x=>x.classList.remove('drag-over'));});
    r.addEventListener('dragover',e=>{e.preventDefault();r.classList.add('drag-over');});
    r.addEventListener('dragleave',()=>r.classList.remove('drag-over'));
    r.addEventListener('drop',e=>{e.preventDefault();const tid=r.dataset.catEdit;
      if(dragId&&dragId!==tid){const from=state.categories.findIndex(c=>c.id===dragId);const to=state.categories.findIndex(c=>c.id===tid);
        const[m]=state.categories.splice(from,1);state.categories.splice(to,0,m);queueSave();render();}});
  });
}

function bindItemModal(){
  // item-modal-specific dynamic bindings (the generic click handler is global)
  const catSel=$('#m-cat'); if(catSel) catSel.onchange=e=>{ const c=catById(e.target.value); $('#m-sub').innerHTML='<option value="">—</option>'+(c?c.subs:[]).map(s=>`<option value="${s.id}">${esc(s.name)}</option>`).join(''); };
  const file=$('#img-file'); if(file) file.onchange=e=>{ const f=e.target.files[0]; if(f) compressImage(f,d=>{draftImage=d;refreshImgZone();}); };
}

function bindModalRoot(){
  const root=$('#modal-root');
  root.onclick=e=>{
    const t=e.target;
    if(t.classList.contains('scrim')){ closeModal(); return; }
    if(t.closest('[data-close]')){ closeModal(); return; }
    const sp=t.closest('[data-status]'); if(sp){ modalDraft.status=sp.dataset.status; $$('.status-pick').forEach(x=>x.classList.remove('on')); sp.classList.add('on'); return; }
    if(t.closest('[data-img-zone]')||t.closest('[data-img-upload]')){ $('#img-file')?.click(); return; }
    if(t.closest('[data-img-url]')){ const u=prompt('Paste an image URL'); if(u){draftImage=u.trim();refreshImgZone();} return; }
    if(t.closest('[data-img-clear]')){ draftImage=null; refreshImgZone(); return; }
    if(t.closest('[data-import-url]')){ importFromURL(); return; }
    const save=t.closest('[data-save-item]'); if(save){ saveItem(save.dataset.saveItem||null); return; }
    const del=t.closest('[data-del-item]'); if(del){ const id=del.dataset.delItem; confirmModal('Delete this item permanently?',()=>{state.items=state.items.filter(i=>i.id!==id);queueSave();closeModal();render();toast('Item deleted');}); return; }
    if(t.closest('[data-create-cat]')){ const n=$('#m-catname').value.trim(); if(n){state.categories.push({id:uid(),name:n,collapsed:false,subs:[]});queueSave();closeModal();render();toast('Category added');} return; }
    if(t.closest('[data-create-check]')){ const l=$('#m-cklabel').value.trim(); const c=$('#m-ckcat').value; if(l){state.checklist.push({id:uid(),categoryId:c,label:l,done:false,linked:null});queueSave();closeModal();render();} return; }
    const sc=t.closest('[data-save-coll]'); if(sc){ saveColl(sc.dataset.saveColl||null); return; }
    const dc=t.closest('[data-del-coll]'); if(dc){ const id=dc.dataset.delColl; state.collections=state.collections.filter(c=>c.id!==id); state.items.forEach(i=>{if(i.collections)i.collections=i.collections.filter(x=>x!==id);}); ui.collOpen=null; queueSave(); closeModal(); render(); return; }
    const tg=t.closest('[data-toggle-coll]'); if(tg){ const[iid,cid]=tg.dataset.toggleColl.split('|'); const it=state.items.find(i=>i.id===iid); it.collections=it.collections||[]; if(it.collections.includes(cid))it.collections=it.collections.filter(x=>x!==cid); else it.collections.push(cid); queueSave(); manageCollModal(cid); return; }
    if(t.closest('[data-save-budget]')){ state.budget.overall=+$('#b-overall').value||0; state.budget.monthly=+$('#b-monthly').value||0; state.budget.byCat={}; $$('[data-bcat]').forEach(i=>{if(i.value)state.budget.byCat[i.dataset.bcat]=+i.value;}); queueSave(); closeModal(); render(); toast('Budgets saved'); return; }
  };
}
function refreshImgZone(){ const z=$('#img-zone'); if(!z)return; z.innerHTML=(draftImage?`<img src="${esc(draftImage)}">`:`<div class="ph">+</div>`)+'<div class="hint">Tap to upload</div>'; }

function importFromURL(){
  const url=$('#m-url').value.trim(); if(!url){toast('Paste a link first');return;}
  let brand=''; try{ const h=new URL(url).hostname.replace(/^www\./,'').split('.')[0];
    const map={cos:'COS',zara:'Zara',mango:'Mango',hm:'H&M',uniqlo:'Uniqlo',aritzia:'Aritzia',ssense:'SSENSE',
      netaporter:'Net-A-Porter','net-a-porter':'Net-A-Porter',amazon:'Amazon',arket:'Arket',everlane:'Everlane',apc:'A.P.C.'};
    brand=map[h]||h.charAt(0).toUpperCase()+h.slice(1); }catch(e){}
  if(brand) $('#m-brand').value=brand;
  $('#m-name').focus();
  toast(brand?`Brand set to ${brand} — fill the rest`:'Add details below');
}

function saveItem(id){
  const get=s=>$('#'+s)?.value||'';
  const existing = id ? state.items.find(i=>i.id===id) : null;
  const data={
    name:get('m-name').trim()||'Untitled item', brand:get('m-brand').trim(),
    price:+get('m-price')||0, categoryId:get('m-cat'), subId:get('m-sub')||null,
    color:get('m-color').trim(), colorHex:get('m-colorhex'), size:get('m-size').trim(),
    status:modalDraft.status||'wishlist', season:get('m-season'), priority:get('m-pri'),
    currency:get('m-cur'), notes:get('m-notes').trim(),
    url:$('#m-url')?$('#m-url').value.trim():(existing?.url||''), image:draftImage,
  };
  if(id){ const it=state.items.find(i=>i.id===id); Object.assign(it,data); toast('Item updated'); }
  else { state.items.unshift({id:uid(),dateAdded:Date.now(),collections:[],...data}); toast('Added to wardrobe'); }
  draftImage=null; queueSave(); closeModal(); render();
}
function saveColl(id){
  const name=$('#m-collname').value.trim(); if(!name){toast('Name required');return;}
  const desc=$('#m-colldesc').value.trim(); const target=+$('#m-colltarget').value||null;
  if(id){ const c=state.collections.find(x=>x.id===id); Object.assign(c,{name,desc,target}); }
  else state.collections.push({id:uid(),name,desc,target});
  queueSave(); closeModal(); render();
}

/* ---------- theme ---------- */
function applyTheme(){ document.documentElement.setAttribute('data-theme', state.settings.theme==='dark'?'dark':'light'); }
function toggleTheme(){ state.settings.theme = state.settings.theme==='dark'?'light':'dark'; applyTheme(); queueSave(); render(); }

/* ---------- misc ---------- */
function blankState(){ const s=seedState(); s.items=[]; s.collections=[]; s.checklist=[]; s.budget={overall:0,monthly:0,byCat:{}}; return s; }
function exportJSON(){
  const blob=new Blob([JSON.stringify(state,null,2)],{type:'application/json'});
  const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='wardrobeos-export.json'; a.click(); toast('Exported');
}
let toastTimer;
function toast(msg){ const el=$('#toast'); el.innerHTML=msg; el.classList.add('show'); clearTimeout(toastTimer); toastTimer=setTimeout(()=>el.classList.remove('show'),2200); }
function afterView(){ /* hook for post-render */ }

/* ---------- boot ---------- */
async function boot(){
  const saved = await loadState();
  state = saved || seedState();
  // migrate-safety
  state.settings = state.settings||{theme:'light',currency:'USD'};
  state.budget = state.budget||{overall:0,monthly:0,byCat:{}};
  state.checklist = state.checklist||[]; state.collections=state.collections||[];
  applyTheme();
  render();
  bindModalRoot();
  if(!saved) queueSave();
}
boot();
</script>
</body>
</html>
