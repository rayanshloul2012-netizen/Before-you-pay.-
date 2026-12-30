<!doctype html>
<html lang="ar" dir="rtl" data-theme="dark">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="referrer" content="no-referrer">
<meta name="color-scheme" content="light dark">
<meta name="theme-color" content="#080d18">
<link rel="icon" href="data:,">
<title>قبل لا تدفع | CyberShield</title>
<style>
:root{
  --bg:#080d18; --bg2:#0b1322; --panel:#111a2b; --panel2:#172238; --inset:#080f1d;
  --border:#26354e; --text:#edf3ff; --muted:#9db0cf; --faint:#7286a8;
  --blue:#4798ff; --cyan:#42d9ed; --green:#30d69b; --yellow:#ffca59; --orange:#ff9f43; --red:#ff5875;
  --good-bg:#10352e; --bad-bg:#3b1927; --warn-bg:#392e19; --info-bg:#15303b;
  --header:rgba(8,13,24,.92); --shadow:0 18px 55px rgba(0,10,30,.45);
  --radius:17px;
}
html[data-theme="light"]{
  --bg:#eef3fa; --bg2:#e3ecf7; --panel:#ffffff; --panel2:#eef4fc; --inset:#f4f8fd;
  --border:#cfdcec; --text:#12233d; --muted:#4c607e; --faint:#7186a3;
  --blue:#1668d8; --cyan:#0b86a3; --green:#0b8a5f; --yellow:#9a6b00; --orange:#b35c00; --red:#d92c4e;
  --good-bg:#dcf5ea; --bad-bg:#ffe1e8; --warn-bg:#fdf0d2; --info-bg:#dcf2f8;
  --header:rgba(244,248,253,.92); --shadow:0 18px 45px rgba(30,60,110,.14);
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  background:
    radial-gradient(900px 420px at 85% -80px, rgba(66,217,237,.13), transparent 60%),
    radial-gradient(800px 400px at 5% 0, rgba(71,152,255,.12), transparent 60%),
    linear-gradient(180deg,var(--bg),var(--bg2));
  color:var(--text);
  font-family:"Segoe UI",Tahoma,Arial,sans-serif;
  line-height:1.7;min-height:100vh;
  padding-bottom:max(env(safe-area-inset-bottom,0px),var(--bottom-padding,0px));
}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;min-height:40px}
a{color:var(--cyan);text-decoration:none}
:focus-visible{outline:2px solid var(--cyan);outline-offset:2px;border-radius:6px}
.skip{position:absolute;inset-inline-start:12px;top:-60px;background:var(--panel2);color:var(--text);
  padding:10px 16px;border-radius:10px;z-index:200;transition:top .2s}
.skip:focus{top:12px}
header{position:sticky;top:0;z-index:50;background:var(--header);
  -webkit-backdrop-filter:blur(15px);backdrop-filter:blur(15px);border-bottom:1px solid var(--border)}
.nav{max-width:1250px;margin:auto;padding:12px 20px;display:flex;align-items:center;
  justify-content:space-between;gap:16px;flex-wrap:wrap}
.logo{font-size:20px;font-weight:900;line-height:1.25}
.logo .dot{color:var(--cyan)}
.logo small{display:block;font-size:9px;color:var(--muted);letter-spacing:3px;font-weight:600}
.nav-links{display:flex;gap:4px;font-size:13px;flex-wrap:wrap;align-items:center}
.nav-links a{color:var(--muted);padding:9px 11px;border-radius:9px;min-height:40px;display:inline-flex;align-items:center}
.nav-links a:hover{color:var(--text);background:var(--panel2)}
.theme-btn{background:var(--panel2);border:1px solid var(--border);border-radius:10px;
  padding:8px 14px;font-size:13px;font-weight:700}
.container{max-width:1250px;margin:auto;padding:22px 20px 10px}
.hero{text-align:center;padding:38px 10px 26px}
.hero h1{font-size:clamp(27px,5vw,47px);font-weight:900;line-height:1.45}
.hero h1 .grad{background:linear-gradient(90deg,var(--cyan),var(--blue));
  -webkit-background-clip:text;background-clip:text;color:transparent}
.hero p{color:var(--muted);max-width:720px;margin:14px auto 0;font-size:14.5px}
.tag{display:inline-block;padding:5px 13px;background:var(--info-bg);color:var(--cyan);
  border:1px solid var(--border);border-radius:30px;font-size:11.5px;font-weight:700}
.panel{background:var(--panel);border:1px solid var(--border);border-radius:var(--radius);
  padding:22px;margin-bottom:22px;box-shadow:var(--shadow)}
.panel-title{display:flex;align-items:center;justify-content:space-between;gap:10px;
  margin-bottom:16px;flex-wrap:wrap}
.panel-title h2{font-size:17px}
.panel-title p{color:var(--muted);font-size:12px}
.scanner{max-width:880px;margin-inline:auto;border-color:var(--cyan)}
.input-wrap{display:flex;gap:10px;background:var(--inset);padding:8px;
  border:1.5px solid var(--border);border-radius:14px;transition:border-color .2s}
.input-wrap:focus-within{border-color:var(--cyan)}
.input-wrap input{flex:1;min-width:0;background:transparent;border:0;outline:none;
  color:var(--text);padding:10px;direction:ltr;text-align:left;font-size:15px}
.btn{border:0;padding:10px 18px;border-radius:11px;font-weight:700;font-size:13.5px;
  transition:transform .15s,filter .15s;display:inline-flex;align-items:center;gap:7px;justify-content:center}
.btn:hover{transform:translateY(-1px);filter:brightness(1.08)}
.btn:active{transform:translateY(0)}
.btn:disabled{opacity:.55;cursor:wait;transform:none}
.btn-primary{background:linear-gradient(135deg,#2f83f6,#1fb6cf);color:#fff;white-space:nowrap}
.btn-secondary{background:var(--panel2);color:var(--text);border:1px solid var(--border)}
.btn-danger{background:var(--bad-bg);color:var(--red);border:1px solid var(--border)}
.btn-sm{padding:7px 13px;font-size:12.5px;min-height:38px}
.row{display:flex;gap:9px;flex-wrap:wrap;align-items:center}
.mt{margin-top:13px}
.disclaimer{color:var(--muted);font-size:11.5px;margin-top:13px}
.hint{font-size:12.5px;margin-top:11px;padding:9px 13px;border-radius:10px;display:none;
  background:var(--inset);border:1px solid var(--border)}
.hint.show{display:block}
.hint b{direction:ltr;unicode-bidi:isolate;color:var(--cyan)}
.hint.err{color:var(--red);border-color:var(--red)}
.toggle{display:inline-flex;align-items:center;gap:8px;font-size:13px;color:var(--muted);
  cursor:pointer;padding:8px 6px;min-height:40px}
.toggle input{width:19px;height:19px;accent-color:var(--cyan);cursor:pointer}
.loading{display:none;color:var(--cyan);font-size:13.5px;margin-top:16px;text-align:center;font-weight:700}
.loading.show{display:block}
.spinner{display:inline-block;width:16px;height:16px;border:2.5px solid var(--border);
  border-top-color:var(--cyan);border-radius:50%;vertical-align:-3px;margin-inline-end:8px;
  animation:spin .7s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
.result{display:none;margin-top:24px;border-top:1px solid var(--border);padding-top:20px;scroll-margin-top:150px}
.result.show{display:block;animation:fadeIn .35s ease}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
.verdict{border-radius:14px;padding:15px 18px;font-weight:800;font-size:16px;margin:14px 0;
  border:1.5px solid var(--border);background:var(--inset)}
.verdict small{display:block;font-weight:500;font-size:13px;color:var(--muted);margin-top:3px}
.verdict.v-high{background:var(--bad-bg);border-color:var(--red);color:var(--red)}
.verdict.v-med{background:var(--warn-bg);border-color:var(--yellow);color:var(--yellow)}
.verdict.v-low{background:var(--good-bg);border-color:var(--green);color:var(--green)}
.verdict small{color:var(--text);opacity:.85}
.domain-hero{font-size:13px;color:var(--muted)}
.domain-hero b{display:block;font-size:clamp(19px,3.4vw,27px);color:var(--text);
  direction:ltr;text-align:right;unicode-bidi:isolate;overflow-wrap:anywhere;line-height:1.4}
.result-url{direction:ltr;text-align:left;overflow-wrap:anywhere;color:var(--cyan);font-size:12.5px;
  margin-top:8px;background:var(--inset);padding:9px 12px;border-radius:9px;border:1px solid var(--border)}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.chip{font-size:11.5px;padding:4px 11px;border-radius:20px;background:var(--panel2);
  border:1px solid var(--border);color:var(--muted)}
.chip b{color:var(--text);direction:ltr;unicode-bidi:isolate}
.score-area{display:flex;gap:30px;align-items:center;margin:24px 0 6px;flex-wrap:wrap}
.ring{position:relative;width:138px;height:138px;flex-shrink:0}
.ring svg{transform:rotate(-90deg)}
.ring .track{stroke:var(--panel2)}
.ring .arc{transition:stroke-dashoffset .6s ease,stroke .4s}
.ring-center{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}
.ring-center strong{font-size:37px;line-height:1.15}
.ring-center small{font-size:10.5px;color:var(--muted)}
.score-info{flex:1;min-width:210px}
.score-info h3{font-size:22px;margin-bottom:6px}
.score-info p{color:var(--muted);font-size:13.5px}
.progress{width:100%;height:10px;background:var(--panel2);border-radius:20px;overflow:hidden;margin-top:14px}
.progress>div{height:100%;width:0;border-radius:20px;transition:width .55s ease,background .4s}
.checks{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-top:20px}
.check-item{padding:14px 15px;border:1px solid var(--border);background:var(--inset);border-radius:13px;min-width:0}
.check-item strong{font-size:13px;display:block}
.check-item p{font-size:12px;color:var(--muted);margin-top:4px;overflow-wrap:anywhere}
.status{display:inline-block;padding:2px 10px;border-radius:20px;font-size:10.5px;margin-top:8px;font-weight:800}
.status.good{color:var(--green);background:var(--good-bg)}
.status.bad{color:var(--red);background:var(--bad-bg)}
.status.warn{color:var(--yellow);background:var(--warn-bg)}
.status.info{color:var(--cyan);background:var(--info-bg)}
.sub-panel{margin-top:18px;background:var(--inset);border:1px solid var(--border);
  border-radius:14px;padding:17px}
.sub-panel h3{font-size:15px;margin-bottom:11px}
.finding-item{padding:11px 0;border-bottom:1px solid var(--border);display:flex;gap:12px;align-items:flex-start}
.finding-item:last-child{border-bottom:0;padding-bottom:2px}
.finding-item .pts{flex-shrink:0;font-weight:900;font-size:12.5px;padding:3px 10px;border-radius:20px;
  background:var(--bad-bg);color:var(--red);direction:ltr}
.finding-item .pts.mid{background:var(--warn-bg);color:var(--yellow)}
.finding-item strong{font-size:13.5px;display:block}
.finding-item p{font-size:12.5px;color:var(--muted);overflow-wrap:anywhere}
.recommendations p{margin-bottom:7px;font-size:13.5px;padding-inline-start:20px;position:relative}
.recommendations p::before{content:"✓";position:absolute;inset-inline-start:0;color:var(--green);font-weight:900}
.grid{display:grid;grid-template-columns:repeat(5,1fr);gap:14px;margin:6px 0 4px}
.grid>*,.two-col>*,.feature-grid>*,.checks>*{min-width:0}
.stat{background:var(--panel);border:1px solid var(--border);padding:18px;border-radius:15px;box-shadow:var(--shadow)}
.stat span{display:block;font-size:12px;color:var(--muted)}
.stat strong{display:block;font-size:29px;margin:5px 0;line-height:1.25}
.stat small{color:var(--faint);font-size:11px}
.green{color:var(--green)} .red{color:var(--red)} .yellow{color:var(--yellow)} .blue{color:var(--blue)}
.dist{display:flex;height:12px;border-radius:20px;overflow:hidden;background:var(--panel2);margin-top:16px}
.dist>div{transition:width .5s ease;min-width:0}
.two-col{display:grid;grid-template-columns:1.35fr .65fr;gap:20px;align-items:start}
.controls{display:flex;gap:9px;flex-wrap:wrap;margin-bottom:12px}
.controls .search{flex:1 1 170px}
.search,select.field,textarea.field{background:var(--inset);border:1px solid var(--border);
  border-radius:11px;color:var(--text);padding:10px 13px;font-size:13.5px;min-height:42px}
textarea.field{width:100%;direction:ltr;text-align:left;resize:vertical;line-height:1.6}
select.field{cursor:pointer}
table{width:100%;border-collapse:collapse;font-size:12.5px;table-layout:fixed}
th,td{padding:11px 8px;text-align:right;border-bottom:1px solid var(--border);vertical-align:middle}
th{color:var(--muted);font-weight:600;font-size:11.5px}
td{overflow-wrap:anywhere}
tbody tr.clickable{cursor:pointer;transition:background .15s}
tbody tr.clickable:hover{background:var(--panel2)}
.ltr{direction:ltr;unicode-bidi:isolate;text-align:right}
.score-pill{display:inline-block;min-width:38px;text-align:center;font-weight:900;
  padding:2px 8px;border-radius:16px;background:var(--panel2)}
.icon-btn{background:transparent;border:1px solid var(--border);color:var(--red);border-radius:9px;
  width:38px;height:38px;font-size:16px;line-height:1;padding:0}
.icon-btn:hover{background:var(--bad-bg)}
.empty{text-align:center;padding:28px;color:var(--muted);font-size:13px}
.feature-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}
.feature{background:var(--panel);border:1px solid var(--border);padding:20px;border-radius:15px;box-shadow:var(--shadow)}
.feature h3{font-size:14.5px;margin-bottom:8px}
.feature p{color:var(--muted);font-size:12.5px}
.feature .icon{width:42px;height:42px;border-radius:12px;background:var(--info-bg);
  display:flex;align-items:center;justify-content:center;margin-bottom:12px}
.feature .icon svg{width:22px;height:22px;stroke:var(--cyan);fill:none;stroke-width:1.9;
  stroke-linecap:round;stroke-linejoin:round}
.section{margin-top:42px}
.section>h2{font-size:22px;margin-bottom:18px}
section[id]{scroll-margin-top:92px}
.check-task{display:flex;gap:12px;align-items:flex-start;padding:13px 14px;border:1px solid var(--border);
  border-radius:13px;background:var(--inset);cursor:pointer;margin-bottom:10px;min-height:48px}
.check-task input{width:21px;height:21px;accent-color:var(--green);flex-shrink:0;margin-top:3px;cursor:pointer}
.check-task span{font-size:13.5px}
.check-task small{display:block;color:var(--muted);font-size:12px}
.check-task.done span{text-decoration:line-through;color:var(--muted)}
details.faq{border:1px solid var(--border);border-radius:13px;background:var(--inset);
  padding:4px 16px;margin-bottom:10px}
details.faq summary{cursor:pointer;font-weight:700;font-size:14px;padding:12px 0;min-height:44px}
details.faq p{color:var(--muted);font-size:13px;padding-bottom:14px}
footer{margin-top:52px;border-top:1px solid var(--border);padding:28px 20px calc(28px + max(env(safe-area-inset-bottom,0px),var(--bottom-padding,0px)));
  text-align:center;color:var(--muted);font-size:12px}
.toast{position:fixed;bottom:calc(20px + max(env(safe-area-inset-bottom,0px),var(--bottom-padding,0px)));
  inset-inline-start:20px;max-width:min(92vw,430px);background:var(--panel2);
  border:1.5px solid var(--cyan);color:var(--text);padding:13px 19px;border-radius:13px;
  display:none;z-index:120;font-size:13.5px;box-shadow:var(--shadow)}
.toast.show{display:block;animation:fadeIn .25s ease}
.modal-back{position:fixed;inset:0;background:rgba(3,8,18,.66);z-index:130;display:none;
  align-items:center;justify-content:center;padding:20px}
.modal-back.show{display:flex}
.modal{background:var(--panel);border:1px solid var(--border);border-radius:17px;
  padding:24px;max-width:420px;width:100%;box-shadow:var(--shadow)}
.modal h3{font-size:17px;margin-bottom:9px}
.modal p{color:var(--muted);font-size:13.5px;margin-bottom:19px}
.sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
@media(max-width:980px){.grid{grid-template-columns:repeat(3,1fr)}}
@media(max-width:850px){
  .two-col{grid-template-columns:1fr}
  .feature-grid{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:560px){
  .container{padding:14px 13px 6px}
  .hero{padding:26px 4px 18px}
  .panel{padding:16px}
  .input-wrap{flex-direction:column}
  .input-wrap .btn{width:100%}
  .checks{grid-template-columns:1fr}
  .feature-grid{grid-template-columns:1fr}
  .grid{grid-template-columns:repeat(2,1fr)}
  .score-area{justify-content:center;text-align:center}
  .score-info{min-width:0}
  .nav{padding:10px 14px}
  .nav-links{width:100%}
  th,td{padding:10px 5px}
  .hide-sm{display:none}
}
@media(prefers-reduced-motion:reduce){
  *{animation:none!important;transition:none!important;scroll-behavior:auto!important}
}
@media print{
  header,.hero,.scanner .input-wrap,.scanner .row,.scanner .hint,#bulk,#dashboard,
  #history-wrap,#checklist,#learn,#features,footer,.toast,.no-print{display:none!important}
  body{background:#fff;color:#000}
  .panel{box-shadow:none;border-color:#bbb}
  .result{display:block!important}
}
</style>
</head>
<body>
<a class="skip" href="#scanner">تخطَّ إلى فحص الروابط</a>
<header>
  <div class="nav">
    <div class="logo">قبل لا تدفع <span class="dot">●</span><small>CYBERSHIELD SECURITY</small></div>
    <nav class="nav-links" aria-label="التنقل الرئيسي">
      <a href="#scanner">فحص الروابط</a>
      <a href="#bulk">فحص جماعي</a>
      <a href="#dashboard">لوحة التحكم</a>
      <a href="#history-wrap">السجل</a>
      <a href="#checklist">قبل الدفع</a>
      <a href="#learn">تعلّم</a>
      <button type="button" class="theme-btn" id="themeBtn" aria-pressed="false">المظهر الفاتح</button>
    </nav>
  </div>
</header>

<div class="container">
  <section class="hero">
    <span class="tag">تحليل محلي فوري — دون فتح الرابط ودون إرساله لأي خادم</span>
    <h1>افحص الرابط قبل ما تثق فيه<br><span class="grad">وقبل لا تدفع ريال واحد</span></h1>
    <p>الصق أي رابط وصلك برسالة أو متجر أو صفحة دفع، وسيحلّل النظام مؤشرات التصيّد وانتحال
       العلامات والملفات الخطيرة وإعادة التوجيه، ويعطيك حكمًا عمليًا واضحًا قبل أن تفتحه.</p>
  </section>

  <section class="panel scanner" id="scanner" aria-labelledby="scannerTitle">
    <div class="panel-title">
      <div>
        <h2 id="scannerTitle">محرك فحص الروابط</h2>
        <p>URL Threat Analysis Engine — يعمل بالكامل على جهازك</p>
      </div>
      <span class="tag" id="versionTag">SCAN v2.0.0</span>
    </div>

    <div class="input-wrap">
      <input id="urlInput" aria-label="الرابط المراد فحصه" inputmode="url" dir="ltr" maxlength="2048"
             type="text" placeholder="https://example.com" autocomplete="off" spellcheck="false">
      <button type="button" class="btn btn-primary" id="scanBtn">افحص الرابط</button>
    </div>

    <div class="hint" id="liveHint" aria-live="polite"></div>

    <div class="row mt">
      <button type="button" class="btn btn-secondary btn-sm" id="pasteScanBtn">لصق وفحص</button>
      <button type="button" class="btn btn-secondary btn-sm" id="pasteBtn">لصق فقط</button>
      <button type="button" class="btn btn-secondary btn-sm" id="clearBtn">مسح</button>
      <label class="toggle" for="autoScan">
        <input type="checkbox" id="autoScan" checked> فحص تلقائي عند اللصق
      </label>
    </div>

    <div class="row mt" aria-label="أمثلة جاهزة">
      <span style="font-size:12.5px;color:var(--muted)">جرّب مثالًا:</span>
      <button type="button" class="btn btn-secondary btn-sm example" data-example="phishing">رابط مشبوه</button>
      <button type="button" class="btn btn-secondary btn-sm example" data-example="official">رابط رسمي</button>
      <button type="button" class="btn btn-secondary btn-sm example" data-example="short">رابط مختصر</button>
      <button type="button" class="btn btn-secondary btn-sm example" data-example="apk">ملف خطير</button>
      <button type="button" class="btn btn-secondary btn-sm example" data-example="brandsub">علامة مزيفة</button>
    </div>

    <p class="disclaimer">لا تفتح الروابط المشبوهة للتجربة. الفحص يحلّل نص الرابط ومؤشراته فقط
      دون زيارته، وانخفاض الدرجة لا يضمن سلامة الموقع.</p>
    <p class="disclaimer">اختصارات: اضغط <b>/</b> للانتقال لحقل الرابط، و<b>Esc</b> لمسحه.</p>

    <div class="loading" id="loading" role="status"><span class="spinner" aria-hidden="true"></span>جارٍ تحليل الرابط وتجميع مؤشرات المخاطر…</div>

    <div class="result" id="result">
      <div class="panel-title">
        <h2 id="resultHeading" tabindex="-1">تقرير الفحص</h2>
        <div class="row no-print">
          <button type="button" class="btn btn-secondary btn-sm" id="copyReportBtn">نسخ التقرير</button>
          <button type="button" class="btn btn-secondary btn-sm" id="shareBtn">مشاركة</button>
          <button type="button" class="btn btn-secondary btn-sm" id="copyDomainBtn">نسخ النطاق</button>
          <button type="button" class="btn btn-secondary btn-sm" id="exportJsonBtn">تصدير JSON</button>
          <button type="button" class="btn btn-secondary btn-sm" id="printReportBtn">تقرير للطباعة</button>
        </div>
      </div>

      <div class="domain-hero">النطاق الفعلي الذي ستتعامل معه:
        <b id="effectiveDomain"></b>
      </div>
      <div class="result-url" id="resultURL"></div>
      <div class="chips" id="metaChips"></div>

      <div class="verdict" id="verdictBanner"></div>

      <div class="score-area">
        <div class="ring" role="img" id="ringWrap" aria-label="درجة الخطر">
          <svg width="138" height="138" viewBox="0 0 138 138" aria-hidden="true">
            <circle class="track" cx="69" cy="69" r="58" fill="none" stroke-width="11"></circle>
            <circle class="arc" id="scoreArc" cx="69" cy="69" r="58" fill="none" stroke-width="11"
                    stroke-linecap="round" stroke-dasharray="364.4" stroke-dashoffset="364.4"></circle>
          </svg>
          <div class="ring-center"><strong id="score">0</strong><small>درجة الخطر / 100</small></div>
        </div>
        <div class="score-info">
          <h3 id="riskText">—</h3>
          <p id="riskDescription"></p>
          <div class="progress" role="progressbar" id="progressWrap" aria-label="مؤشر درجة الخطر"
               aria-valuemin="0" aria-valuemax="100" aria-valuenow="0"><div id="progressBar"></div></div>
        </div>
      </div>

      <div class="checks" id="checks"></div>

      <div class="sub-panel">
        <h3>المؤشرات المكتشفة مرتبة بالأخطر</h3>
        <div id="findings"></div>
      </div>

      <div class="sub-panel recommendations">
        <h3>ماذا تفعل الآن؟</h3>
        <div id="recommendations"></div>
      </div>

      <p class="disclaimer" id="scanMeta"></p>
      <p class="sr-only" aria-live="polite" id="resultAnnouncer"></p>
    </div>
  </section>

  <section class="panel" id="bulk" aria-labelledby="bulkTitle">
    <div class="panel-title">
      <div>
        <h2 id="bulkTitle">فحص جماعي</h2>
        <p>الصق حتى 20 رابطًا، كل رابط في سطر مستقل</p>
      </div>
      <span class="tag">حتى 20 رابطًا</span>
    </div>
    <label class="sr-only" for="bulkInput">الروابط المراد فحصها جماعيًا</label>
    <textarea class="field" id="bulkInput" rows="5" spellcheck="false"
      placeholder="https://example.com&#10;http://suspicious.example.xyz/login"></textarea>
    <div class="row mt">
      <button type="button" class="btn btn-primary" id="bulkBtn">افحص الكل</button>
      <button type="button" class="btn btn-secondary" id="bulkClearBtn">مسح القائمة</button>
      <span id="bulkSummary" style="font-size:13px;color:var(--muted)" aria-live="polite"></span>
    </div>
    <div id="bulkResult" style="margin-top:16px;display:none">
      <table>
        <thead><tr>
          <th style="width:46%">النطاق الفعلي</th>
          <th style="width:16%">الدرجة</th>
          <th style="width:38%">الحكم</th>
        </tr></thead>
        <tbody id="bulkBody"></tbody>
      </table>
      <p class="disclaimer">انقر أي نتيجة لعرض تقريرها الكامل في الأعلى. تُحفظ النتائج الصحيحة في السجل.</p>
    </div>
  </section>

  <section id="dashboard" aria-labelledby="dashTitle">
    <div class="panel-title">
      <div>
        <h2 id="dashTitle">لوحة مراقبة الأمن الرقمي</h2>
        <p>إحصائيات عمليات الفحص المحفوظة على هذا الجهاز فقط</p>
      </div>
    </div>
    <div class="grid">
      <div class="stat"><span>إجمالي الفحوصات</span><strong id="totalScans">0</strong><small>عمليات مسجلة في السجل</small></div>
      <div class="stat"><span>عالية الخطورة</span><strong class="red" id="highRisk">0</strong><small>درجة 60 فأكثر</small></div>
      <div class="stat"><span>تحتاج انتباهًا</span><strong class="yellow" id="mediumRisk">0</strong><small>درجة 30 – 59</small></div>
      <div class="stat"><span>منخفضة المؤشرات</span><strong class="green" id="lowRisk">0</strong><small>درجة أقل من 30</small></div>
      <div class="stat"><span>متوسط الدرجة</span><strong class="blue" id="avgScore">—</strong><small>متوسط درجات الخطر</small></div>
    </div>
    <div class="dist" id="distBar" role="img" aria-label="توزيع مستويات الخطورة">
      <div id="distHigh" style="background:var(--red);width:0"></div>
      <div id="distMed" style="background:var(--yellow);width:0"></div>
      <div id="distLow" style="background:var(--green);width:0"></div>
    </div>
  </section>

  <div class="two-col" style="margin-top:22px">
    <section class="panel" id="history-wrap" aria-labelledby="historyTitle">
      <div class="panel-title">
        <div>
          <h2 id="historyTitle">سجل الفحص</h2>
          <p>انقر أي عملية لإعادة عرض تقريرها — <span id="historyCount">0</span> سجل</p>
        </div>
        <button type="button" class="btn btn-danger btn-sm" id="clearHistoryBtn">مسح السجل</button>
      </div>
      <div class="controls">
        <input class="search" id="historySearch" type="search" placeholder="ابحث بالنطاق أو الحكم" aria-label="بحث في السجل">
        <select class="field" id="historyFilter" aria-label="فلترة حسب الخطورة">
          <option value="all">كل المستويات</option>
          <option value="high">عالية الخطورة</option>
          <option value="med">تحتاج انتباهًا</option>
          <option value="low">منخفضة المؤشرات</option>
        </select>
        <select class="field" id="historySort" aria-label="فرز السجل">
          <option value="new">الأحدث أولًا</option>
          <option value="old">الأقدم أولًا</option>
          <option value="scoreDesc">الأخطر أولًا</option>
          <option value="scoreAsc">الأقل خطرًا أولًا</option>
        </select>
      </div>
      <div class="row" style="margin-bottom:12px">
        <button type="button" class="btn btn-secondary btn-sm" id="exportCsvBtn">تصدير CSV</button>
        <button type="button" class="btn btn-secondary btn-sm" id="exportAllJsonBtn">تصدير السجل JSON</button>
        <button type="button" class="btn btn-secondary btn-sm" id="importBtn">استيراد JSON</button>
        <input type="file" id="importFile" accept="application/json,.json" class="sr-only" aria-label="اختر ملف سجل JSON للاستيراد">
      </div>
      <table>
        <thead><tr>
          <th style="width:40%">النطاق الفعلي</th>
          <th style="width:15%">الخطر</th>
          <th style="width:25%">الحكم</th>
          <th style="width:20%" class="hide-sm">التاريخ</th>
          <th style="width:44px"><span class="sr-only">حذف</span></th>
        </tr></thead>
        <tbody id="historyBody"></tbody>
      </table>
    </section>

    <section class="panel" aria-labelledby="scoringTitle">
      <div class="panel-title">
        <div><h2 id="scoringTitle">كيف تُحسب الدرجة؟</h2><p>Risk Scoring System</p></div>
      </div>
      <p style="font-size:13px;color:var(--muted)">كل مؤشر خطر يضيف نقاطًا حسب قوته:
        انتحال علامة معروفة أخطر من مجرد امتداد نطاق غريب، وتجتمع النقاط في درجة من 0 إلى 100.</p>
      <div style="margin-top:16px;font-size:13.5px;line-height:2.1">
        <p class="red"><b>80 – 100:</b> خطر مرتفع جدًا — لا تفتح</p>
        <p class="red"><b>60 – 79:</b> خطر مرتفع — لا تدفع</p>
        <p class="yellow"><b>30 – 59:</b> يحتاج حذرًا — تحقق أولًا</p>
        <p class="green"><b>0 – 29:</b> مؤشرات منخفضة — تحقق سريع</p>
      </div>
      <p class="disclaimer">الدرجات تقديرية بناءً على تحليل نص الرابط محليًا، وليست حكمًا نهائيًا
        على سلامة الموقع أو ملكيته.</p>
    </section>
  </div>

  <section class="section" id="checklist" aria-labelledby="checklistTitle">
    <h2 id="checklistTitle">قائمة «قبل لا تدفع»</h2>
    <div class="panel">
      <div class="panel-title">
        <div><p>راجع كل بند قبل إدخال بيانات بطاقتك في أي متجر أو صفحة دفع</p></div>
        <span class="tag" id="checklistCount">0 / 8</span>
      </div>
      <div class="progress" role="progressbar" id="checklistBarWrap" aria-label="تقدم قائمة التحقق"
           aria-valuemin="0" aria-valuemax="8" aria-valuenow="0" style="margin:0 0 18px">
        <div id="checklistBar" style="background:var(--green)"></div>
      </div>
      <div id="checklistItems">
        <label class="check-task"><input type="checkbox"><span>فحصت الرابط هنا ودرجته منخفضة<small>أو تحققت من مصدره الرسمي إن كانت درجته متوسطة</small></span></label>
        <label class="check-task"><input type="checkbox"><span>النطاق الفعلي يطابق اسم المتجر الرسمي حرفيًا<small>انتبه لحرف زائد أو ناقص أو أرقام بدل حروف</small></span></label>
        <label class="check-task"><input type="checkbox"><span>وصلت للموقع بنفسي لا من رابط رسالة مفاجئة<small>اكتب العنوان يدويًا أو افتح التطبيق الرسمي</small></span></label>
        <label class="check-task"><input type="checkbox"><span>السعر منطقي وليس «أرخص من أن يُصدق»<small>خصم 90% على منتج مشهور علامة احتيال كلاسيكية</small></span></label>
        <label class="check-task"><input type="checkbox"><span>الدفع ببطاقة أو بوابة معروفة، لا تحويل مباشر لشخص<small>وتجنب الدفع بعملات رقمية أو بطاقات هدايا</small></span></label>
        <label class="check-task"><input type="checkbox"><span>لا أحد يطلب مني رمز OTP أو كلمة المرور<small>البنك والمتجر لا يطلبان الرمز أبدًا</small></span></label>
        <label class="check-task"><input type="checkbox"><span>لا ضغط زمني مصطنع يدفعني للعجلة<small>«بقي 5 دقائق» و«حسابك سيُغلق» أسلوبا ضغط</small></span></label>
        <label class="check-task"><input type="checkbox"><span>عندي وسيلة تواصل رسمية مع المتجر عند الحاجة<small>رقم أو بريد من الموقع الرسمي، لا من الرسالة نفسها</small></span></label>
      </div>
      <div class="row mt">
        <button type="button" class="btn btn-secondary btn-sm" id="checklistReset">إعادة تعيين القائمة</button>
        <span id="checklistMsg" style="font-size:13px;color:var(--muted)" aria-live="polite"></span>
      </div>
    </div>
  </section>

  <section class="section" id="features" aria-labelledby="featuresTitle">
    <h2 id="featuresTitle">أنظمة الحماية والتحليل</h2>
    <div class="feature-grid">
      <div class="feature">
        <div class="icon"><svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.8-3.8"/></svg></div>
        <h3>كشف انتحال العلامات</h3>
        <p>مقارنة النطاق بعلامات عالمية وقطرية وخليجية (QNB وOoredoo وحكومي وأبشر وغيرها)،
           ورصد الاستبدالات مثل paypa1 وrnicrosoft والأخطاء الإملائية بحرف واحد.</p>
      </div>
      <div class="feature">
        <div class="icon"><svg viewBox="0 0 24 24"><path d="M12 3l7 3v5c0 5-3.2 8.4-7 10-3.8-1.6-7-5-7-10V6z"/><path d="m9 12 2 2 4-4"/></svg></div>
        <h3>تحليل التصيّد والاستعجال</h3>
        <p>رصد كلمات التصيّد والضغط الزمني بالإنجليزية والعربية، وصفحات الدخول والدفع وOTP
           على نطاقات غير موثوقة.</p>
      </div>
      <div class="feature">
        <div class="icon"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c2.7 2.6 4 5.6 4 9s-1.3 6.4-4 9c-2.7-2.6-4-5.6-4-9s1.3-6.4 4-9z"/></svg></div>
        <h3>النطاق الفعلي والاستضافات المشتركة</h3>
        <p>إظهار النطاق الحقيقي خلف النطاقات الفرعية والاستضافات المشتركة مثل github.io،
           وفك ترميز Punycode لكشف الأحرف الخادعة للعين.</p>
      </div>
      <div class="feature">
        <div class="icon"><svg viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V8a4 4 0 0 1 8 0v3"/></svg></div>
        <h3>خصوصية كاملة</h3>
        <p>لا يُفتح الرابط ولا يُرسل لأي خادم. تُخفى كلمات المرور وقيم المعاملات قبل الحفظ
           أو النسخ أو المشاركة، والسجل يبقى على جهازك.</p>
      </div>
      <div class="feature">
        <div class="icon"><svg viewBox="0 0 24 24"><path d="M4 20V10M10 20V4M16 20v-8M22 20H2"/></svg></div>
        <h3>تقييم وتقارير</h3>
        <p>درجة خطر مع شرح كل مؤشر ونقاطه، وحكم عملي (لا تدفع / تحقق / حذر)،
           ونسخ ومشاركة وتصدير JSON وCSV وتقرير للطباعة.</p>
      </div>
      <div class="feature">
        <div class="icon"><svg viewBox="0 0 24 24"><path d="M13 3 4 14h6l-1 7 9-11h-6z"/></svg></div>
        <h3>سرعة وسهولة</h3>
        <p>لصق وفحص بضغطة، تلميح فوري بالنطاق الفعلي أثناء الكتابة، فحص جماعي حتى 20 رابطًا،
           وسجل قابل للبحث والفلترة والفرز.</p>
      </div>
    </div>
  </section>

  <section class="section" id="learn" aria-labelledby="learnTitle">
    <h2 id="learnTitle">علامات الاحتيال — أسئلة شائعة</h2>
    <details class="faq">
      <summary>وصلتني رسالة أن حسابي البنكي سيُوقف، ماذا أفعل؟</summary>
      <p>لا تضغط الرابط. البنوك لا تطلب تحديث البيانات عبر روابط رسائل. افتح تطبيق البنك
         الرسمي أو اتصل بالرقم المطبوع على بطاقتك، وتحقق من حسابك من هناك.</p>
    </details>
    <details class="faq">
      <summary>كيف أعرف أن المتجر مزيف رغم أنه يشبه الرسمي؟</summary>
      <p>انظر للنطاق الفعلي لا لشكل الصفحة: حرف واحد مختلف أو امتداد غريب (.xyz بدل .com)
         أو اسم العلامة داخل نطاق آخر (paypal.com.evil.top) كلها علامات انتحال.
         الصق الرابط هنا وسيظهر لك النطاق الحقيقي.</p>
    </details>
    <details class="faq">
      <summary>هل وجود HTTPS والقفل يعني أن الموقع آمن؟</summary>
      <p>لا. HTTPS يعني أن الاتصال مشفّر فقط، والمواقع الاحتيالية تستخدمه أيضًا.
         الأهم هو النطاق الفعلي ومصدر الرابط.</p>
    </details>
    <details class="faq">
      <summary>ما خطورة الروابط المختصرة وملفات APK؟</summary>
      <p>الرابط المختصر يخفي الوجهة النهائية، فلا تعرف أين ستذهب. وملف APK من خارج متجر
         التطبيقات الرسمي قد يثبّت برمجية خبيثة تسرق بياناتك ورموز التحقق.</p>
    </details>
    <details class="faq">
      <summary>أدخلت بيانات بطاقتي في موقع مشبوه، ماذا الآن؟</summary>
      <p>اتصل ببنكك فورًا واطلب إيقاف البطاقة ومراجعة العمليات، ثم غيّر كلمات مرورك من جهاز
         موثوق وفعّل التحقق بخطوتين. السرعة هنا تصنع الفرق.</p>
    </details>
    <details class="faq">
      <summary>هل درجة منخفضة تعني أن الموقع مضمون؟</summary>
      <p>لا. هذا النظام يحلّل نص الرابط محليًا ولا يتصل بقواعد بيانات التصيّد العالمية
         ولا يتحقق من ملكية الشركات أو محتوى الصفحات. الدرجة المنخفضة تعني غياب مؤشرات
         ظاهرة، لا ضمان سلامة.</p>
    </details>
  </section>

  <section class="section panel">
    <h2 style="font-size:18px;margin-bottom:10px">حدود النظام</h2>
    <p style="font-size:13px;color:var(--muted)">يعتمد هذا الإصدار على التحليل المحلي لقواعد الرابط
      دون أي اتصال خارجي: لا يزور الرابط المفحوص، ولا يتحقق من عمر النطاق أو سمعته في قواعد
      بيانات عالمية، ولا من محتوى الصفحة. لذلك تبقى النتيجة مؤشرًا مساعدًا لاتخاذ القرار،
      والتحقق من القناة الرسمية هو الخطوة الحاسمة قبل أي دفع.</p>
  </section>
</div>

<footer>قبل لا تدفع | CyberShield v2.0.0<br>تحليل مؤشرات المخاطر الرقمية — محليًا على جهازك</footer>

<div class="toast" id="toast" role="status" aria-live="polite"></div>

<div class="modal-back" id="modalBack">
  <div class="modal" role="alertdialog" aria-modal="true" aria-labelledby="modalTitle" aria-describedby="modalText">
    <h3 id="modalTitle">تأكيد</h3>
    <p id="modalText"></p>
    <div class="row" style="justify-content:flex-start">
      <button type="button" class="btn btn-danger" id="modalConfirm">نعم، تابع</button>
      <button type="button" class="btn btn-secondary" id="modalCancel">إلغاء</button>
    </div>
  </div>
</div>

<script>
"use strict";
/* ============================================================
   CYBERSHIELD SECURITY ENGINE v2.0.0
   Local-only URL risk analysis. The scanned URL is never
   visited and never sent anywhere.
   ============================================================ */
const CONFIG = {
  version: "2.0.0",
  maxHistory: 100,
  maxBulk: 20,
  storageKey: "cyber_history",
  themeKey: "cyber_theme",
  suspiciousTLDHigh: [".zip",".mov",".gq",".tk",".ml",".cf",".ga",".click",".top",".country",".work",".xyz",".icu",".buzz",".quest",".sbs",".cfd",".bond",".lol",".monster",".cam",".uno",".rest"],
  suspiciousTLDMed: [".online",".site",".fun",".live",".store",".shop",".vip",".pro",".info",".biz",".cc",".su",".pw",".link",".today",".life",".world",".agency",".digital",".network",".support"],
  shorteners: ["bit.ly","tinyurl.com","t.co","is.gd","cutt.ly","rb.gy","shorturl.at","rebrand.ly","ow.ly","buff.ly","goo.gl","tiny.cc","short.io","bl.ink","s.id","qr.ae","v.gd","x.co","yourls.org"],
  sharedHosts: ["github.io","gitlab.io","netlify.app","vercel.app","web.app","firebaseapp.com","pages.dev","workers.dev","blogspot.com","wordpress.com","herokuapp.com","azurewebsites.net","cloudfront.net","s3.amazonaws.com","amazonaws.com","googleusercontent.com","storage.googleapis.com","r2.dev","surge.sh","glitch.me","replit.app","repl.co","notion.site","wixsite.com","myshopify.com","weebly.com","tumblr.com","webflow.io","framer.website","bubbleapps.io","appspot.com"],
  brands: {
    google:{label:"Google",domains:["google.com","google.com.qa","google.com.sa","google.ae","google.com.kw","google.com.bh","google.com.om","google.com.eg","google.de","google.fr","google.co.uk","google.co.jp","google.co.in","googleapis.com","youtube.com","gmail.com"]},
    paypal:{label:"PayPal",domains:["paypal.com","paypal.me","paypalobjects.com"]},
    amazon:{label:"Amazon",domains:["amazon.com","amazon.qa","amazon.sa","amazon.ae","amazon.co.uk","amazon.eg","amazon.de","amazon.fr","amazon.ca","amazon.co.jp","amazon.in"]},
    microsoft:{label:"Microsoft",domains:["microsoft.com","microsoftonline.com","live.com","outlook.com","office.com"]},
    apple:{label:"Apple",domains:["apple.com","icloud.com"]},
    instagram:{label:"Instagram",domains:["instagram.com"]},
    facebook:{label:"Facebook",domains:["facebook.com","facebookmail.com"]},
    meta:{label:"Meta",domains:["meta.com"]},
    netflix:{label:"Netflix",domains:["netflix.com"]},
    telegram:{label:"Telegram",domains:["telegram.org","telegram.me","t.me"]},
    whatsapp:{label:"WhatsApp",domains:["whatsapp.com","whatsapp.net","wa.me"]},
    visa:{label:"Visa",domains:["visa.com","visa.com.qa","visa.co.uk"]},
    mastercard:{label:"Mastercard",domains:["mastercard.com"]},
    adobe:{label:"Adobe",domains:["adobe.com"]},
    steam:{label:"Steam",domains:["steampowered.com","steamcommunity.com"]},
    roblox:{label:"Roblox",domains:["roblox.com"]},
    binance:{label:"Binance",domains:["binance.com"]},
    dhl:{label:"DHL",domains:["dhl.com"]},
    fedex:{label:"FedEx",domains:["fedex.com"]},
    aramex:{label:"Aramex",domains:["aramex.com"]},
    noon:{label:"Noon نون",domains:["noon.com"]},
    shein:{label:"SHEIN",domains:["shein.com"]},
    temu:{label:"Temu",domains:["temu.com"]},
    qatarairways:{label:"Qatar Airways الخطوط القطرية",domains:["qatarairways.com"]},
    qnb:{label:"QNB بنك قطر الوطني",domains:["qnb.com","qnb.com.qa"]},
    qib:{label:"QIB مصرف قطر الإسلامي",domains:["qib.com.qa"]},
    dohabank:{label:"Doha Bank بنك الدوحة",domains:["dohabank.com.qa","dohabank.com"]},
    cbq:{label:"CBQ البنك التجاري",domains:["cbq.qa","cbq.com.qa"]},
    dukhanbank:{label:"Dukhan Bank بنك دخان",domains:["dukhanbank.com"]},
    ooredoo:{label:"Ooredoo أوريدو",domains:["ooredoo.qa","ooredoo.com","ooredoo.com.kw","ooredoo.om"]},
    vodafone:{label:"Vodafone فودافون قطر",domains:["vodafone.qa","vodafone.com","vodafone.com.eg","vodafone.co.uk"]},
    hukoomi:{label:"Hukoomi حكومي",domains:["hukoomi.gov.qa"]},
    kahramaa:{label:"Kahramaa كهرماء",domains:["km.qa"]},
    qatarenergy:{label:"QatarEnergy قطر للطاقة",domains:["qatarenergy.qa","qp.com.qa"]},
    talabat:{label:"Talabat طلبات",domains:["talabat.com"]},
    snoonu:{label:"Snoonu سنونو",domains:["snoonu.com"]},
    alrajhi:{label:"Al Rajhi الراجحي",domains:["alrajhibank.com.sa","alrajhi.com.sa"]},
    stc:{label:"STC",domains:["stc.com.sa","stc.com.kw","stc.com.bh","stc.com"]},
    absher:{label:"Absher أبشر",domains:["absher.sa"]},
    zain:{label:"Zain زين",domains:["zain.com","sa.zain.com","kw.zain.com","bh.zain.com"]},
    mobily:{label:"Mobily موبايلي",domains:["mobily.com.sa"]},
    etisalat:{label:"Etisalat اتصالات",domains:["etisalat.ae","eand.com"]},
    mashreq:{label:"Mashreq المشرق",domains:["mashreqbank.com","mashreq.com"]},
    emiratesnbd:{label:"Emirates NBD",domains:["emiratesnbd.com"]}
  }
};
const BRAND_KEYS = Object.keys(CONFIG.brands);
const MULTI_SUFFIX = [
  "com.qa","org.qa","net.qa","gov.qa","edu.qa","mil.qa",
  "com.sa","org.sa","net.sa","gov.sa","edu.sa",
  "com.ae","org.ae","net.ae","gov.ae","ac.ae",
  "com.kw","org.kw","gov.kw","com.bh","org.bh","gov.bh","com.om","org.om","gov.om",
  "com.eg","org.eg","gov.eg","edu.eg","com.tr","com.br","com.mx","com.sg","com.my",
  "com.in","co.in","co.id","co.za","com.pk","com.jo","com.lb","com.tn","com.ma",
  "com.cn","net.cn","org.cn","co.uk","org.uk","ac.uk","gov.uk","com.au","org.au",
  "gov.au","co.nz","co.jp","or.jp","ne.jp","com.tw","com.hk","com.ar","com.co"
];
/* Phrases are matched after normalizing - _ / + to spaces. */
const PHISH_PHRASES = [
  "verify account","account verification","account verify","secure login","password reset",
  "confirm payment","wallet connect","free gift","claim prize","claim reward","urgent action",
  "account suspended","account locked","login verify","bank security","signin secure",
  "update billing","update your account","confirm your identity","unusual activity",
  "limited time","act now","winner","you won","gift card","refund pending","delivery failed",
  "package held","customs fee","verify now","secure your account","suspended account",
  "تحقق من حسابك","حسابك موقوف","تم إيقاف حسابك","سيتم إغلاق حسابك","ادفع الآن",
  "ربحت جائزة","مبروك ربحت","رمز التحقق","تحديث بياناتك","تحديث البيانات","تأكيد الدفع",
  "رسوم الشحن","رسوم الجمارك","طردك محتجزة","طردك محتجز","عاجل","هدية مجانية",
  "استلم جائزتك","حسابك سيغلق","نشاط غير معتاد"
];
const SENSITIVE_SEGMENTS = ["login","signin","sign-in","sign_in","payment","pay","checkout","verify","wallet","password","otp","kyc","billing","account","secure","auth","banking","transfer","deposit","withdraw"];
const HOST_LURE_WORDS = ["secure","verify","login","signin","account","update","confirm","support","helpdesk","billing","recovery","alert","official","service","customer"];
const REDIRECT_KEYS = ["url","redirect","redirect_url","redirecturl","next","return","returnurl","return_url","target","dest","destination","continue","goto","link","out","u","r","ref_url","callback","forward"];
const DANGEROUS_EXT = [".apk",".exe",".msi",".scr",".bat",".cmd",".ps1",".vbs",".jar",".dmg",".pkg",".deb",".rpm",".com.exe",".hta",".lnk"];
const ARCHIVE_EXT = [".zip",".rar",".7z",".iso",".img",".tar",".gz"];
const STATUS_LABELS = {good:"سليم",bad:"خطر",warn:"انتباه",info:"معلومة"};

/* ---------- URL normalization & domain helpers ---------- */
function isValidIPv4(host){
  const p = host.split(".");
  return p.length === 4 && p.every(x => /^\d{1,3}$/.test(x) && Number(x) <= 255);
}
function isIPv6(host){ return host.startsWith("[") && host.endsWith("]"); }
function isPrivateIP(host){
  if(isIPv6(host)){
    const h = host.slice(1,-1).toLowerCase();
    return h === "::1" || h.startsWith("fe8") || h.startsWith("fe9") || h.startsWith("fea") ||
           h.startsWith("feb") || h.startsWith("fc") || h.startsWith("fd") || h === "::";
  }
  if(!isValidIPv4(host)) return false;
  const [a,b] = host.split(".").map(Number);
  return a === 10 || a === 127 || a === 0 ||
         (a === 172 && b >= 16 && b <= 31) ||
         (a === 192 && b === 168) ||
         (a === 169 && b === 254) ||
         (a === 100 && b >= 64 && b <= 127);
}
function hasValidDomainLabels(host){
  const labels = host.split(".");
  if(labels.length < 2) return false;
  if(labels.some(l => !l || l.length > 63 || l.startsWith("-") || l.endsWith("-"))) return false;
  if(/^\d+$/.test(labels[labels.length-1])) return false;
  return true;
}
function normalizeURL(input){
  input = String(input == null ? "" : input).trim();
  if(!input) throw new Error("اكتب الرابط أولًا");
  if(input.length > 2048) throw new Error("الرابط طويل جدًا (الحد 2048 حرفًا)");
  if(/\s/.test(input)) throw new Error("الرابط يحتوي على مسافات غير مسموحة");
  if(/[\u0000-\u001f\u007f]/.test(input)) throw new Error("الرابط يحتوي على أحرف تحكم غير مسموحة");
  if(/^\/\//.test(input)) input = "https:" + input;
  /* "example.com:8080" is host:port, not a scheme. Anything else with a
     scheme must be http/https — javascript:, data:, file: etc. are refused. */
  const hasScheme = /^[a-z][a-z0-9+.-]*:(?!\d{1,5}([/?#]|$))/i.test(input);
  let url;
  try{ url = new URL(hasScheme ? input : "https://" + input); }
  catch(e){ throw new Error("صيغة الرابط غير صحيحة"); }
  if(url.protocol !== "http:" && url.protocol !== "https:")
    throw new Error("البروتوكول غير مدعوم وخطير محتملًا (يُقبل http و https فقط)");
  const host = url.hostname.toLowerCase().replace(/\.+$/,"");
  if(!host || (!isValidIPv4(host) && !isIPv6(host) && host !== "localhost" && !hasValidDomainLabels(host)))
    throw new Error("لا يوجد اسم نطاق صالح (مثال: example.com)");
  return {url, assumedScheme: !hasScheme};
}
function getDomain(host){ return host.toLowerCase().replace(/\.+$/,"").replace(/^www\./,""); }
function getBaseDomain(host){
  host = getDomain(host);
  if(isValidIPv4(host) || isIPv6(host) || host === "localhost") return host;
  const parts = host.split(".");
  const size = MULTI_SUFFIX.includes(parts.slice(-2).join(".")) ? 3 : 2;
  return parts.slice(-size).join(".");
}
function getSharedHost(host){
  const dom = getDomain(host);
  let best = null;
  for(const suffix of CONFIG.sharedHosts){
    if(dom === suffix || dom.endsWith("." + suffix)){
      if(!best || suffix.length > best.length) best = suffix;
    }
  }
  return best;
}
/* The domain the user is really dealing with: tenant label + shared
   suffix (user.github.io), otherwise the registrable base domain. */
function getEffectiveDomain(host){
  const dom = getDomain(host);
  if(isValidIPv4(host) || isIPv6(host) || host === "localhost") return host;
  const shared = getSharedHost(host);
  if(shared){
    if(dom === shared) return dom;
    const tenant = dom.slice(0, -(shared.length + 1)).split(".").pop();
    return tenant + "." + shared;
  }
  return getBaseDomain(host);
}
function safeDecode(str){
  let cur = String(str);
  for(let i = 0; i < 2; i++){
    const next = cur.replace(/(?:%[0-9a-f]{2})+/gi, seq => {
      try{ return decodeURIComponent(seq); }catch(e){ return seq; }
    });
    if(next === cur) break;
    cur = next;
  }
  return cur;
}
function levenshtein(a,b){
  let prev = Array.from({length:a.length+1},(_,j)=>j);
  for(let i = 1; i <= b.length; i++){
    const row = [i];
    for(let j = 1; j <= a.length; j++)
      row[j] = Math.min(prev[j-1] + (b[i-1] === a[j-1] ? 0 : 1), row[j-1] + 1, prev[j] + 1);
    prev = row;
  }
  return prev[a.length];
}
/* Punycode decode (RFC 3492) so the real name behind xn-- is shown. */
function decodeLabel(label){
  const lower = String(label).toLowerCase();
  if(!lower.startsWith("xn--")) return label;
  const s = lower.slice(4), cut = s.lastIndexOf("-"), out = [];
  if(cut >= 0){
    for(const ch of s.slice(0,cut)){
      if(ch.charCodeAt(0) >= 128) return label;
      out.push(ch);
    }
  }
  let n = 128, i = 0, bias = 72;
  for(let p = cut >= 0 ? cut + 1 : 0; p < s.length;){
    const old = i;
    for(let w = 1, k = 36; ; k += 36){
      if(p >= s.length) return label;
      const c = s.charCodeAt(p++);
      const d = c >= 48 && c <= 57 ? c - 22 : c >= 97 && c <= 122 ? c - 97 : -1;
      if(d < 0) return label;
      i += d * w;
      if(!Number.isSafeInteger(i)) return label;
      const t = k <= bias ? 1 : k >= bias + 26 ? 26 : k - bias;
      if(d < t) break;
      w *= 36 - t;
      if(!Number.isSafeInteger(w)) return label;
    }
    const len = out.length + 1;
    let delta = Math.floor((i - old) / (old === 0 ? 700 : 2));
    delta += Math.floor(delta / len);
    let k = 0;
    while(delta > 455){ delta = Math.floor(delta / 35); k += 36; }
    bias = k + Math.floor(36 * delta / (delta + 38));
    n += Math.floor(i / len);
    i %= len;
    if(n > 0x10FFFF || (n >= 0xD800 && n <= 0xDFFF) || n < 0x20 || (n >= 0x7F && n <= 0x9F)) return label;
    out.splice(i++, 0, String.fromCodePoint(n));
  }
  return out.join("");
}
function decodeHost(host){ return String(host).toLowerCase().split(".").map(decodeLabel).join("."); }
function toSkeleton(str){
  return str.replace(/0/g,"o").replace(/1/g,"l").replace(/i/g,"l")
            .replace(/3/g,"e").replace(/4/g,"a").replace(/5/g,"s")
            .replace(/rn/g,"m").replace(/vv/g,"w").replace(/cl/g,"d");
}
function brandLabel(key){ return CONFIG.brands[key] ? CONFIG.brands[key].label : key; }

function detectBrand(host, sharedHost){
  const dom = getDomain(host);
  const base = getBaseDomain(host);
  let labels, target = dom;
  if(sharedHost){
    const sub = dom.endsWith("." + sharedHost) ? dom.slice(0, -(sharedHost.length + 1)) : "";
    if(!sub) return {};
    target = sub;
    labels = sub.split(".");
  }else{
    const official = BRAND_KEYS.find(b => CONFIG.brands[b].domains.includes(base));
    if(official) return {official};
    labels = dom.split(".").slice(0,-1);
  }
  const tokens = [];
  for(const l of labels){
    const decoded = decodeLabel(l);
    tokens.push(decoded);
    for(const part of decoded.split("-")) if(part) tokens.push(part);
    const collapsed = decoded.replace(/-/g,"");
    if(collapsed !== decoded) tokens.push(collapsed);
  }
  /* Full official domain planted as a subdomain: paypal.com.evil.top */
  const full = "." + target + ".";
  const faked = BRAND_KEYS.find(b => CONFIG.brands[b].domains.some(d => full.includes("." + d + ".")));
  if(faked) return {lookalike:faked, kind:"subdomain"};
  /* Lookalike substitutions: paypa1, g00gle, rnicrosoft, v1sa, netf11x */
  for(const t of tokens){
    const clean = t.replace(/-/g,"");
    const skel = toSkeleton(clean);
    for(const b of BRAND_KEYS){
      if(clean !== b && skel === toSkeleton(b)) return {lookalike:b, kind:"skeleton"};
    }
  }
  for(const b of BRAND_KEYS){
    if(tokens.includes(b) || (b.length >= 6 && tokens.some(t => t.includes(b))))
      return {mentioned:b};
  }
  /* One-letter typo for longer brand names (limits false positives). */
  for(const b of BRAND_KEYS){
    if(b.length >= 6 && tokens.some(t => Math.abs(t.length - b.length) <= 1 && levenshtein(t,b) === 1))
      return {lookalike:b, kind:"typo"};
  }
  return {};
}
function brandInPath(url){
  const text = safeDecode(url.pathname + " " + url.search).toLowerCase().replace(/[-_/+.]/g," ");
  const words = text.split(/\s+/).filter(Boolean);
  for(const b of BRAND_KEYS){
    if(b.length >= 4 && words.includes(b)) return b;
  }
  return null;
}
/* Strip credentials and parameter values before saving/copying/sharing. */
function redactURL(url){
  const u = new URL(url.href);
  if(u.username || u.password){ u.username = "***"; u.password = ""; }
  for(const key of [...u.searchParams.keys()]) u.searchParams.set(key,"***");
  if(u.hash) u.hash = "***";
  return u.href;
}
</script>
<script>
"use strict";
/* ---------- Scan engine ---------- */
function scanEngine(url, assumedScheme){
  let score = 0;
  const findings = [], checks = [];
  const add = (points,title,description,tag) => { score += points; findings.push({points,title,description,tag:tag||""}); };
  const check = (title,status,description) => checks.push({title,status,description});

  const host = url.hostname.toLowerCase().replace(/\.+$/,"");
  const base = getBaseDomain(host);
  const effective = getEffectiveDomain(host);
  const isIP = isValidIPv4(host) || isIPv6(host);
  const isLocal = host === "localhost" || (isIP && isPrivateIP(host));
  const sharedHost = isIP ? null : getSharedHost(host);
  const shown = isIP ? host : decodeHost(host);
  const decodedPath = safeDecode(url.pathname).toLowerCase();
  const brand = isIP ? {} : detectBrand(host, sharedHost);
  const official = brand.official || null;

  /* Encryption */
  if(url.protocol === "http:"){
    add(10,"اتصال غير مشفر","الرابط يستخدم HTTP بدل HTTPS، فبياناتك قد تُقرأ أثناء انتقالها.","http");
    check("تشفير الاتصال","bad","الرابط لا يستخدم HTTPS");
  }else if(assumedScheme){
    check("تشفير الاتصال","info","لم تكتب البروتوكول (http/https)، فلا يمكن الحكم على التشفير من النص وحده");
  }else{
    check("تشفير الاتصال","good","الرابط يستخدم HTTPS — وهذا وحده لا يعني أن الموقع أمين");
  }

  /* Host type */
  if(isLocal){
    add(35,"عنوان محلي أو خاص","الرابط يشير إلى عنوان داخل شبكة محلية (" + host + ")، وهو أسلوب غير معتاد للمتاجر والبنوك.","ip");
    check("عنوان النطاق","bad","عنوان IP خاص/محلي: " + host);
  }else if(isIP){
    add(30,"استخدام عنوان IP مباشر","الرابط يستخدم عنوان IP بدل اسم نطاق، فيصعب معرفة الجهة المسؤولة عنه.","ip");
    check("عنوان النطاق","bad","تم اكتشاف عنوان IP مباشر");
  }else{
    check("عنوان النطاق","good","النطاق الفعلي: " + decodeHost(effective));
  }

  if(sharedHost){
    add(10,"استضافة سحابية مشتركة","النطاق يعمل على خدمة استضافة مشتركة (" + sharedHost + ") يستطيع أي شخص نشر صفحات عليها، فالهوية الحقيقية هي «" + decodeHost(effective) + "».","shared");
    check("الاستضافة المشتركة","warn","صفحة مستخدم على " + sharedHost);
  }

  /* Brand impersonation */
  if(!isIP){
    if(brand.lookalike){
      const why = brand.kind === "subdomain"
        ? "يضع نطاق " + brandLabel(brand.lookalike) + " الرسمي كنطاق فرعي لخداع العين، بينما النطاق الفعلي هو " + decodeHost(effective) + "."
        : "اسم النطاق يشبه «" + brandLabel(brand.lookalike) + "» باستبدال حروف أو خطأ إملائي، وليس من نطاقاتها الرسمية المسجلة هنا.";
      add(60,"اسم يشبه علامة معروفة",why,"brand");
      check("انتحال العلامات","bad","تشابه خطير مع: " + brandLabel(brand.lookalike));
    }else if(brand.mentioned){
      add(35,"اسم علامة في نطاق غير مسجل لها","يظهر اسم «" + brandLabel(brand.mentioned) + "» بينما النطاق الفعلي هو " + decodeHost(effective) + "، وهو ليس من نطاقاتها الرسمية هنا.","brand");
      check("انتحال العلامات","bad","استخدام محتمل لاسم: " + brandLabel(brand.mentioned));
    }else if(official){
      check("انتحال العلامات","good","النطاق ضمن القائمة الرسمية لـ " + brandLabel(official));
    }else{
      check("انتحال العلامات","info","لم يظهر تشابه مع العلامات في القائمة (عالمية وقطرية وخليجية)");
    }
    if(!official && !brand.lookalike && !brand.mentioned){
      const pathBrand = brandInPath(url);
      if(pathBrand){
        add(20,"اسم علامة في مسار الرابط","يظهر اسم «" + brandLabel(pathBrand) + "» داخل مسار الرابط أو معاملاته بينما النطاق الفعلي هو " + decodeHost(effective) + ".","brand");
        check("علامة في المسار","warn","اسم " + brandLabel(pathBrand) + " خارج النطاق الرسمي");
      }
    }
  }

  /* Port */
  if(url.port){
    add(10,"منفذ اتصال غير قياسي","الرابط يستخدم المنفذ (" + url.port + ")، وهو غير معتاد لمواقع الدفع والمتاجر.","port");
    check("منفذ الاتصال","warn","منفذ مخصص: " + url.port);
  }

  /* Punycode / homograph */
  if(!isIP && host.split(".").some(l => l.startsWith("xn--"))){
    const mixed = shown.split(".").some(l => /[a-z]/i.test(l) && /[^\x00-\x7f]/.test(l)) ||
                  /[\u0400-\u04FF\u0370-\u03FF]/.test(shown);
    if(mixed){
      add(45,"أحرف قد تخدع العين","النطاق الحقيقي بعد فك الترميز: " + shown + " — يخلط أحرفًا أجنبية تشبه اللاتينية.","punycode");
      check("تشابه الأحرف","bad","خلط أحرف أو سيريلية/يونانية مشابهة");
    }else{
      add(10,"نطاق دولي (Punycode)","النطاق الحقيقي بعد فك الترميز: " + shown + " — تأكد أنه الاسم الذي تقصده فعلًا.","punycode");
      check("تشابه الأحرف","warn","نطاق بأحرف غير لاتينية");
    }
  }else if(!isIP){
    check("تشابه الأحرف","good","لم يظهر ترميز Punycode مخفي في النطاق");
  }

  /* Credentials before @ */
  if(url.username || url.password){
    add(30,"بيانات مخفية قبل علامة @","كل ما قبل @ مجرد تمويه؛ الوجهة الحقيقية هي ما بعدها: " + host + ".","at");
    check("تركيب الرابط","bad","الرابط يحتوي على @ قبل النطاق");
  }

  /* Length */
  if(url.href.length > 150){
    add(8,"رابط طويل جدًا","طول الرابط (" + url.href.length + " حرفًا) يصعّب فهم وجهته الحقيقية.","length");
    check("طول الرابط","warn","أطول من 150 حرفًا");
  }else if(url.href.length > 100){
    add(4,"رابط طويل نسبيًا","طول الرابط (" + url.href.length + " حرفًا) أعلى من المعتاد.","length");
    check("طول الرابط","warn","أطول من 100 حرف");
  }else{
    check("طول الرابط","good","طول الرابط ضمن الحد المعتاد");
  }

  /* Subdomains, hyphens, digits, randomness, lure words */
  if(!isIP && !sharedHost){
    const extra = getDomain(host).split(".").length - base.split(".").length;
    if(extra >= 3){
      add(12,"عدد كبير من النطاقات الفرعية","كثرة النطاقات الفرعية تخفي النطاق الأساسي: " + base + ".","subdomain");
      check("النطاقات الفرعية","warn","العدد مرتفع (" + extra + ")");
    }else if(extra === 2){
      add(6,"نطاقان فرعيان","تحقق أن النطاق الأساسي هو فعلًا: " + base + ".","subdomain");
      check("النطاقات الفرعية","warn","يوجد مستويان فرعيان");
    }
  }
  if(!isIP){
    const hyphens = (shown.match(/-/g) || []).length;
    if(hyphens >= 3){
      add(10,"شرطات متعددة في الدومين","تعدد الشرطات (" + hyphens + ") أسلوب شائع في نطاقات التصيّد المركّبة.","hyphen");
      check("تركيب الدومين","warn","شرطات متعددة");
    }else if(hyphens === 2){
      add(5,"شرطتان في الدومين","اسم مركّب بشرطتين يستحق نظرة إضافية.","hyphen");
      check("تركيب الدومين","warn","شرطتان في الاسم");
    }
    const mainLabel = getDomain(shown).split(".")[0] || "";
    const digits = (mainLabel.match(/\d/g) || []).length;
    if(digits >= 4 || (mainLabel.length >= 6 && digits / mainLabel.length > 0.35)){
      add(8,"أرقام كثيرة في اسم النطاق","الاسم «" + mainLabel + "» يحتوي أرقامًا كثيرة، وهو نمط نطاقات مولّدة آليًا.","digits");
    }
    const letters = mainLabel.replace(/[^a-z]/gi,"");
    if(!official && letters.length >= 10){
      const vowels = (letters.match(/[aeiou]/gi) || []).length;
      if(vowels / letters.length < 0.18){
        add(10,"اسم نطاق يبدو عشوائيًا","الاسم «" + mainLabel + "» قليل الحروف المتحركة ويشبه الأسماء المولّدة عشوائيًا.","random");
      }
    }
    if(!official){
      const hostWords = shown.split(/[.-]/).filter(Boolean);
      const lures = HOST_LURE_WORDS.filter(w => hostWords.includes(w));
      if(lures.length){
        add(Math.min(6 + lures.length * 4, 14),"كلمات إغراء في اسم النطاق",
            "يحتوي النطاق كلمات مثل: " + lures.join("، ") + " — تُستخدم لإضفاء شرعية زائفة.","lure");
      }
    }
  }

  /* Shortener */
  const isShortener = CONFIG.shorteners.includes(base);
  if(isShortener){
    add(35,"رابط مختصر يخفي الوجهة","خدمة الاختصار (" + base + ") تخفي الوجهة النهائية، فلا تعرف أين ستصل قبل الضغط.","shortener");
    check("الوجهة النهائية","warn","وجهة مخفية خلف رابط مختصر");
  }else{
    check("الوجهة النهائية","info","النطاق ظاهر مباشرة وليس خدمة اختصار معروفة");
  }

  /* TLD reputation tiers */
  if(!isIP){
    const tld = "." + host.split(".").pop();
    if(CONFIG.suspiciousTLDHigh.includes(tld)){
      add(15,"امتداد نطاق عالي التنبيه","الامتداد (" + tld + ") رخيص ويكثر استخدامه في حملات التصيّد.","tld");
      check("امتداد النطاق","warn","امتداد يكثر التنبيه عليه: " + tld);
    }else if(CONFIG.suspiciousTLDMed.includes(tld)){
      add(8,"امتداد نطاق يحتاج مراجعة","الامتداد (" + tld + ") يستحق فحصًا إضافيًا قبل الدفع.","tld");
      check("امتداد النطاق","warn","امتداد أقل شيوعًا للمتاجر: " + tld);
    }else{
      check("امتداد النطاق","good","امتداد شائع: " + tld);
    }
  }

  /* Phishing / urgency phrases (EN + AR), suppressed on official brand domains */
  const rawText = (shown + " " + decodedPath + " " + safeDecode(url.search) + " " + safeDecode(url.hash)).toLowerCase();
  const normText = " " + rawText.replace(/[-_/+.=&?#%]+/g," ").replace(/\s+/g," ") + " ";
  if(!official){
    const hits = PHISH_PHRASES.filter(p => normText.includes(" " + p + " ") || normText.includes(p));
    if(hits.length){
      add(Math.min(hits.length * 12, 30),"كلمات تصيّد أو استعجال",
          "عبارات تُستخدم للضغط عليك: " + hits.slice(0,4).join("، ") + ".","phishwords");
      check("مؤشرات التصيّد","bad",hits.slice(0,4).join("، "));
    }else{
      check("مؤشرات التصيّد","good","لم تظهر عبارات تصيّد أو استعجال من القائمة");
    }
  }else{
    check("مؤشرات التصيّد","good","نطاق رسمي لعلامة معروفة، فكلمات الدخول والدفع متوقعة");
  }

  /* Sensitive path segments */
  const segments = decodedPath.split("/").map(s => s.replace(/\.(php|html?|aspx?|jsp)$/,"")).filter(Boolean);
  const sensitiveHit = segments.find(s => SENSITIVE_SEGMENTS.includes(s));
  if(sensitiveHit && !official){
    add(5,"صفحة حساسة (دخول/دفع/تحقق)","المسار يحتوي «" + sensitiveHit + "» — إدخال بياناتك هنا يحتاج ثقة كاملة بالنطاق.","sensitive");
    check("الصفحات الحساسة","warn","مسار دخول أو دفع أو تحقق");
    if(brand.lookalike || brand.mentioned || isIP || sharedHost || isShortener){
      add(10,"صفحة حساسة على نطاق غير موثوق","اجتماع صفحة دخول/دفع مع مؤشرات انتحال أو إخفاء وجهة يرفع الخطر كثيرًا.","sensitive");
    }
  }else if(sensitiveHit){
    check("الصفحات الحساسة","info","مسار حساس على نطاق رسمي");
  }

  /* Dangerous / archive files */
  const fileHit = DANGEROUS_EXT.find(ext => decodedPath.endsWith(ext));
  const archiveHit = !fileHit && ARCHIVE_EXT.find(ext => decodedPath.endsWith(ext));
  if(fileHit){
    add(35,"ملف تنفيذي أو تطبيق خطير","الرابط ينزّل ملفًا بامتداد (" + fileHit + ") قد يثبّت برمجية خبيثة أو تطبيقًا مزيفًا خارج المتجر الرسمي.","file");
    check("نوع الملف","bad","ملف خطير: " + fileHit);
  }else if(archiveHit){
    add(15,"ملف أرشيف مضغوط","الرابط ينزّل أرشيفًا (" + archiveHit + ") قد يخفي ملفات تنفيذية بداخله.","file");
    check("نوع الملف","warn","أرشيف مضغوط: " + archiveHit);
  }

  /* Redirect parameters */
  const redirectHits = [];
  for(const [key,value] of url.searchParams.entries()){
    if(REDIRECT_KEYS.includes(key.toLowerCase())){
      const v = safeDecode(value).trim();
      if(/^(https?:)?\/\//i.test(v) || /^[a-z0-9-]+\.[a-z]{2,}/i.test(v) || v.includes("."))
        redirectHits.push(key);
    }
  }
  if(redirectHits.length){
    add(20,"إعادة توجيه مخفية في الرابط","المعامل (" + redirectHits.join("، ") + ") قد ينقلك لوجهة أخرى غير النطاق الظاهر.","redirect");
    check("إعادة التوجيه","warn","معامل توجيه: " + redirectHits.join("، "));
  }

  /* Sensitive parameter names */
  const paramKeys = [...url.searchParams.keys()];
  if(paramKeys.some(k => /password|passwd|token|secret|otp|pin|cvv|credit_?card|card_?number/i.test(k))){
    add(15,"معلمات حساسة في الرابط","أسماء المعلمات تشير لبيانات حساسة (كلمة مرور/رمز/بطاقة) لا ينبغي أن تسافر داخل رابط.","params");
    check("معلمات الرابط","warn","معلمات حساسة محتملة");
  }

  /* Double encoding */
  if(/%25[0-9a-f]{2}/i.test(url.href)){
    add(12,"ترميز مزدوج مخفي","يحتوي الرابط ترميزًا مزدوجًا (%25..) يُستخدم لإخفاء الوجهة أو الكلمات الحقيقية.","encoding");
    check("ترميز الرابط","warn","ترميز مزدوج مكتشف");
  }

  if(host.length > 60){
    add(10,"اسم نطاق طويل جدًا","طول اسم النطاق (" + host.length + " حرفًا) يصعّب قراءته والتحقق منه.","length");
  }

  score = Math.min(Math.max(score,0),100);
  findings.sort((a,b) => b.points - a.points);
  return {
    version: CONFIG.version,
    date: new Date().toISOString(),
    url: redactURL(url),
    host, effectiveDomain: effective,
    assumedScheme: !!assumedScheme,
    score, checks, findings,
    recommendations: recommend(score, findings)
  };
}

function recommend(score, findings){
  const tags = new Set((findings || []).map(f => f.tag));
  const out = [];
  if(score >= 60){
    out.push("لا تفتح الرابط ولا تدخل أي بيانات أو رمز تحقق.");
    out.push("إذا أدخلت بيانات بطاقتك بالفعل، اتصل ببنكك فورًا واطلب إيقافها.");
  }else if(score >= 30){
    out.push("تحقق من الجهة المرسلة عبر قناة رسمية تعرفها قبل أي خطوة.");
  }else{
    out.push("لم تظهر مؤشرات قوية، لكن هذا لا يضمن سلامة الموقع — تحقق سريع قبل الدفع.");
  }
  if(tags.has("brand")) out.push("ادخل للجهة من تطبيقها الرسمي أو بكتابة عنوانها بنفسك، لا من هذا الرابط.");
  if(tags.has("file")) out.push("لا تثبّت الملف، واحذفه إن نزّلته؛ التطبيقات الرسمية من متجر جهازك فقط.");
  if(tags.has("shortener") || tags.has("redirect")) out.push("الوجهة الحقيقية مخفية؛ اطلب الرابط الكامل من المرسل أو تجاهله.");
  if(tags.has("ip")) out.push("المتاجر والبنوك لا تستخدم عناوين IP مباشرة؛ تعامل مع هذا الرابط كمشبوه.");
  if(tags.has("http")) out.push("لا تدخل بيانات دفع في صفحة غير مشفرة (HTTP).");
  out.push("لا تشارك رمز OTP مع أي شخص مهما ادّعى أنه من البنك.");
  return [...new Set(out)].slice(0,6);
}

function riskLevel(score){
  if(score >= 80) return {text:"خطر مرتفع جدًا",cls:"red",color:"var(--red)",
    verdict:"لا تفتح هذا الرابط",verdictCls:"v-high",
    desc:"مؤشرات قوية ومتعددة على الاحتيال. تجنّب الرابط تمامًا.",
    action:"احذف الرسالة، وإذا كنت أدخلت بياناتك فاتصل ببنكك فورًا."};
  if(score >= 60) return {text:"خطر مرتفع",cls:"red",color:"var(--red)",
    verdict:"لا تدفع عبر هذا الرابط",verdictCls:"v-high",
    desc:"عدة مؤشرات مقلقة. لا تدخل بياناتك ولا بطاقتك هنا.",
    action:"ادخل للجهة من تطبيقها الرسمي أو عنوانها الذي تكتبه بنفسك."};
  if(score >= 30) return {text:"يحتاج إلى حذر",cls:"yellow",color:"var(--yellow)",
    verdict:"تحقق قبل أن تدفع",verdictCls:"v-med",
    desc:"مؤشرات غير محسومة تستحق التحقق من المصدر أولًا.",
    action:"تأكد من المرسل عبر قناة رسمية، وقارن النطاق الفعلي بالاسم الرسمي حرفيًا."};
  return {text:"مؤشرات منخفضة",cls:"green",color:"var(--green)",
    verdict:"مؤشرات منخفضة — تحقق سريع قبل الدفع",verdictCls:"v-low",
    desc:"التحليل محلي للنص فقط ولا يضمن سلامة الموقع.",
    action:"راجع قائمة «قبل لا تدفع» في الأسفل قبل إدخال بيانات بطاقتك."};
}

/* Whitelist-validate stored/imported records. Extra or sensitive fields
   from old versions are dropped, and host must match the URL. */
function upgradeRecord(r){
  if(!r || typeof r !== "object" || Array.isArray(r)) return null;
  if(!Number.isFinite(r.score) || typeof r.host !== "string" || !r.host.trim()) return null;
  if(!Array.isArray(r.checks) || !Array.isArray(r.findings)) return null;
  let parsed;
  try{ parsed = new URL(r.url); }catch(e){ return null; }
  if(parsed.protocol !== "http:" && parsed.protocol !== "https:") return null;
  const host = parsed.hostname.toLowerCase().replace(/\.+$/,"");
  if(!host || r.host.trim().toLowerCase().replace(/\.+$/,"") !== host) return null;
  const score = Math.min(Math.max(Math.round(r.score),0),100);
  const cleanStr = (v,max) => typeof v === "string" ? v.slice(0,max || 500) : "";
  const checks = r.checks.slice(0,40)
    .filter(c => c && typeof c === "object" && cleanStr(c.title) && cleanStr(c.description))
    .map(c => ({title:cleanStr(c.title,120),description:cleanStr(c.description),
                status:Object.prototype.hasOwnProperty.call(STATUS_LABELS,c.status) ? c.status : "info"}));
  const findings = r.findings.slice(0,40)
    .filter(f => f && typeof f === "object" && Number.isFinite(f.points) && cleanStr(f.title))
    .map(f => ({points:Math.min(Math.max(Math.round(f.points),0),100),
                title:cleanStr(f.title,160),description:cleanStr(f.description),
                tag:cleanStr(f.tag,30)}));
  const recs = Array.isArray(r.recommendations)
    ? r.recommendations.filter(x => typeof x === "string" && x.trim()).slice(0,8).map(x => x.slice(0,400))
    : [];
  const d = r.date ? new Date(r.date) : null;
  return {
    version: cleanStr(r.version,20) || CONFIG.version,
    date: d && !Number.isNaN(d.getTime()) ? d.toISOString() : new Date().toISOString(),
    url: redactURL(parsed),
    host,
    effectiveDomain: getEffectiveDomain(host),
    assumedScheme: r.assumedScheme === true,
    score, checks, findings,
    recommendations: recs.length ? recs : recommend(score, findings)
  };
}
if(typeof module !== "undefined" && module.exports){
  module.exports = {CONFIG,normalizeURL,scanEngine,riskLevel,upgradeRecord,
                    getEffectiveDomain,getBaseDomain,decodeHost,redactURL};
}
</script>
<script>
"use strict";
/* ---------- UI layer (textContent only — no innerHTML with user data) ---------- */
(function(){
  if(typeof document === "undefined") return;
  const $ = id => document.getElementById(id);
  if(!$("urlInput")) return;

  let current = null;
  let history_ = loadHistory();
  let toastTimer = null;
  let hintTimer = null;
  let modalAction = null;
  let lastFocus = null;

  function el(tag,text,cls){
    const node = document.createElement(tag);
    if(text !== undefined && text !== null) node.textContent = text;
    if(cls) node.className = cls;
    return node;
  }
  function toast(message){
    const t = $("toast");
    t.textContent = message;
    t.classList.add("show");
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => t.classList.remove("show"), 3200);
  }
  function fmtDateTime(iso){
    const d = new Date(iso);
    return Number.isNaN(d.getTime()) ? "غير متاح" : d.toLocaleString("ar-QA");
  }
  function fmtDate(iso){
    const d = new Date(iso);
    return Number.isNaN(d.getTime()) ? "غير متاح" : d.toLocaleDateString("ar-QA");
  }
  function download(filename, content, type){
    const link = el("a");
    link.href = URL.createObjectURL(new Blob([content],{type:type || "application/octet-stream"}));
    link.download = filename;
    document.body.append(link);
    link.click();
    link.remove();
    setTimeout(() => URL.revokeObjectURL(link.href), 1500);
  }

  /* ----- storage ----- */
  function loadHistory(){
    try{
      const data = JSON.parse(localStorage.getItem(CONFIG.storageKey));
      return Array.isArray(data)
        ? data.map(upgradeRecord).filter(Boolean).slice(0,CONFIG.maxHistory)
        : [];
    }catch(e){ return []; }
  }
  function saveHistory(){
    try{ localStorage.setItem(CONFIG.storageKey, JSON.stringify(history_)); }
    catch(e){ toast("تعذر حفظ السجل في هذا المتصفح"); }
  }

  /* ----- theme ----- */
  function applyTheme(theme, save){
    document.documentElement.setAttribute("data-theme", theme);
    const btn = $("themeBtn");
    btn.textContent = theme === "light" ? "المظهر الداكن" : "المظهر الفاتح";
    btn.setAttribute("aria-pressed", theme === "light" ? "true" : "false");
    if(save){ try{ localStorage.setItem(CONFIG.themeKey, theme); }catch(e){} }
  }
  (function initTheme(){
    let saved = null;
    try{ saved = localStorage.getItem(CONFIG.themeKey); }catch(e){}
    /* Dark navy identity is the default; light is an opt-in toggle. */
    if(saved === "light" || saved === "dark") applyTheme(saved,false);
    else applyTheme("dark",false);
  })();
  $("themeBtn").addEventListener("click", () => {
    const next = document.documentElement.getAttribute("data-theme") === "light" ? "dark" : "light";
    applyTheme(next,true);
  });

  /* ----- live hint while typing ----- */
  function updateHint(){
    const hint = $("liveHint");
    const value = $("urlInput").value.trim();
    if(!value){ hint.className = "hint"; hint.replaceChildren(); return; }
    try{
      const {url,assumedScheme} = normalizeURL(value);
      const host = url.hostname.toLowerCase().replace(/\.+$/,"");
      const eff = decodeHost(getEffectiveDomain(host));
      hint.className = "hint show";
      hint.replaceChildren(
        document.createTextNode("النطاق الفعلي: "),
        el("b",eff),
        document.createTextNode(assumedScheme
          ? " — لم تكتب البروتوكول، وسيُذكر ذلك في التقرير"
          : " — اضغط «افحص الرابط» للتحليل الكامل")
      );
    }catch(e){
      hint.className = "hint show err";
      hint.textContent = e.message;
    }
  }
  $("urlInput").addEventListener("input", () => {
    clearTimeout(hintTimer);
    hintTimer = setTimeout(updateHint, 160);
  });
  $("urlInput").addEventListener("paste", () => {
    setTimeout(() => {
      updateHint();
      if($("autoScan").checked && $("urlInput").value.trim()) scanURL();
    }, 30);
  });
  $("urlInput").addEventListener("keydown", e => {
    if(e.key === "Enter"){ e.preventDefault(); scanURL(); }
  });

  /* ----- rendering a report ----- */
  function metaChips(report){
    let parsed = null;
    try{ parsed = new URL(report.url); }catch(e){}
    const chips = [];
    const chip = (label,value) => {
      const c = el("span",null,"chip");
      c.append(document.createTextNode(label + ": "), el("b",value));
      chips.push(c);
    };
    if(parsed){
      chip("البروتوكول", report.assumedScheme ? "غير مكتوب" : parsed.protocol.replace(":","").toUpperCase());
      chip("المضيف", decodeHost(report.host));
      if(parsed.port) chip("المنفذ", parsed.port);
      const tld = report.host.includes(".") ? "." + report.host.split(".").pop() : "—";
      chip("الامتداد", tld);
    }
    chip("المؤشرات", String(report.findings.length));
    return chips;
  }

  function render(report, focusResult){
    current = report;
    const level = riskLevel(report.score);
    $("resultHeading").textContent = "تقرير فحص " + decodeHost(report.effectiveDomain);
    $("effectiveDomain").textContent = decodeHost(report.effectiveDomain);
    $("resultURL").textContent = report.url;
    $("metaChips").replaceChildren(...metaChips(report));

    const verdict = $("verdictBanner");
    verdict.className = "verdict " + level.verdictCls;
    verdict.replaceChildren(
      document.createTextNode(level.verdict + " — " + report.score + "/100"),
      el("small", level.action)
    );

    $("score").textContent = report.score;
    const arc = $("scoreArc");
    const circumference = 364.4;
    arc.style.stroke = level.color;
    arc.style.strokeDashoffset = String(circumference * (1 - report.score / 100));
    $("ringWrap").setAttribute("aria-label","درجة الخطر " + report.score + " من 100: " + level.text);
    $("riskText").textContent = level.text;
    $("riskText").className = level.cls;
    $("riskDescription").textContent = level.desc;
    $("progressBar").style.width = report.score + "%";
    $("progressBar").style.background = level.color;
    $("progressWrap").setAttribute("aria-valuenow", String(report.score));

    $("checks").replaceChildren(...report.checks.map(c => {
      const status = Object.prototype.hasOwnProperty.call(STATUS_LABELS,c.status) ? c.status : "info";
      const box = el("div",null,"check-item");
      box.append(el("strong",c.title), el("p",c.description),
                 el("span",STATUS_LABELS[status],"status " + status));
      return box;
    }));

    $("findings").replaceChildren(...(report.findings.length
      ? report.findings.map(f => {
          const box = el("div",null,"finding-item");
          const body = el("div");
          body.append(el("strong",f.title), el("p",f.description));
          box.append(el("span","+" + f.points,"pts" + (f.points < 15 ? " mid" : "")), body);
          return box;
        })
      : [el("p","لم تُكتشف مؤشرات خطر في نص الرابط.","disclaimer")]));

    $("recommendations").replaceChildren(...report.recommendations.map(r => el("p",r)));
    $("scanMeta").textContent =
      "تاريخ الفحص: " + fmtDateTime(report.date) +
      " · تحليل محلي لنص الرابط فقط دون زيارته" +
      (report.assumedScheme ? " · لم يُكتب البروتوكول في الإدخال" : "") +
      " · كلمات المرور وقيم المعاملات مخفية في هذا التقرير.";
    $("result").classList.add("show");
    $("resultAnnouncer").textContent =
      "اكتمل الفحص. النطاق الفعلي " + decodeHost(report.effectiveDomain) +
      "، درجة الخطر " + report.score + " من 100، " + level.text + ". " + level.verdict + ".";
    if(focusResult){
      $("resultHeading").focus({preventScroll:true});
      $("result").scrollIntoView({behavior:"smooth",block:"start"});
    }
  }

  /* ----- scanning ----- */
  function setLoading(on){
    $("loading").classList.toggle("show", on);
    $("scanBtn").disabled = on;
    $("bulkBtn").disabled = on;
  }
  function scanURL(){
    let parsed;
    try{ parsed = normalizeURL($("urlInput").value); }
    catch(e){
      $("result").classList.remove("show");
      current = null;
      updateHint();
      toast(e.message);
      $("urlInput").focus();
      return;
    }
    setLoading(true);
    const reduced = window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    setTimeout(() => {
      const report = scanEngine(parsed.url, parsed.assumedScheme);
      render(report, true);
      history_ = [report, ...history_].slice(0, CONFIG.maxHistory);
      saveHistory();
      renderDashboard();
      setLoading(false);
    }, reduced ? 0 : 320);
  }
  $("scanBtn").addEventListener("click", scanURL);

  const EXAMPLES = {
    phishing: "http://paypa1-secure-login.example.xyz/verify-account",
    official: "https://www.google.com",
    short: "https://bit.ly/3xAmPle",
    apk: "https://files-download.example.top/update.apk",
    brandsub: "https://paypal.com.evil.top/login"
  };
  document.querySelectorAll(".example").forEach(btn => {
    btn.addEventListener("click", () => {
      $("urlInput").value = EXAMPLES[btn.dataset.example] || "";
      updateHint();
      scanURL();
    });
  });

  function clearInput(){
    $("urlInput").value = "";
    $("result").classList.remove("show");
    current = null;
    updateHint();
    $("urlInput").focus();
  }
  $("clearBtn").addEventListener("click", clearInput);

  async function pasteInto(scanAfter){
    try{
      const text = (await navigator.clipboard.readText()).trim();
      if(!text){ toast("الحافظة فارغة"); return; }
      $("urlInput").value = text;
      updateHint();
      if(scanAfter) scanURL(); else $("urlInput").focus();
    }catch(e){
      toast("المتصفح منع اللصق التلقائي — الصق يدويًا في الحقل");
      $("urlInput").focus();
    }
  }
  $("pasteBtn").addEventListener("click", () => pasteInto(false));
  $("pasteScanBtn").addEventListener("click", () => pasteInto(true));

  /* ----- report actions ----- */
  function reportText(report){
    const level = riskLevel(report.score);
    const lines = [
      "تقرير فحص — قبل لا تدفع | CyberShield v" + CONFIG.version,
      "النطاق الفعلي: " + decodeHost(report.effectiveDomain),
      "الرابط (بعد إخفاء القيم الحساسة): " + report.url,
      "الدرجة: " + report.score + "/100 (" + level.text + ")",
      "الحكم: " + level.verdict,
      "المؤشرات:"
    ];
    if(report.findings.length)
      for(const f of report.findings) lines.push("- (+" + f.points + ") " + f.title + ": " + f.description);
    else lines.push("- لم تُكتشف مؤشرات خطر.");
    lines.push("ماذا تفعل:");
    for(const r of report.recommendations) lines.push("- " + r);
    lines.push("تاريخ الفحص: " + fmtDateTime(report.date) + " — تحليل محلي لا يضمن سلامة الموقع.");
    return lines.join("\n");
  }
  async function copyText(text, okMsg){
    try{ await navigator.clipboard.writeText(text); toast(okMsg); return true; }
    catch(e){ toast("تعذر النسخ في هذا المتصفح"); return false; }
  }
  $("copyReportBtn").addEventListener("click", () => {
    if(!current) return toast("لا يوجد تقرير بعد");
    copyText(reportText(current), "تم نسخ التقرير");
  });
  $("copyDomainBtn").addEventListener("click", () => {
    if(!current) return toast("لا يوجد تقرير بعد");
    copyText(decodeHost(current.effectiveDomain), "تم نسخ النطاق الفعلي");
  });
  $("shareBtn").addEventListener("click", async () => {
    if(!current) return toast("لا يوجد تقرير بعد");
    const text = reportText(current);
    if(navigator.share){
      try{ await navigator.share({title:"تقرير فحص رابط — قبل لا تدفع", text}); }
      catch(e){ /* user cancelled */ }
    }else{
      copyText(text, "المشاركة غير متاحة هنا، نُسخ التقرير بدلًا من ذلك");
    }
  });
  $("exportJsonBtn").addEventListener("click", () => {
    if(!current) return toast("لا يوجد تقرير بعد");
    download("cybershield-report-" + Date.now() + ".json",
             JSON.stringify(current,null,2), "application/json");
    toast("تم تصدير التقرير JSON");
  });
  function escapeHtml(s){
    return String(s).replace(/[&<>"']/g, c =>
      ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
  }
  $("printReportBtn").addEventListener("click", () => {
    if(!current) return toast("لا يوجد تقرير بعد");
    const level = riskLevel(current.score);
    const findings = current.findings.length
      ? current.findings.map(f =>
          "<li><b>(+" + f.points + ") " + escapeHtml(f.title) + "</b> — " +
          escapeHtml(f.description) + "</li>").join("")
      : "<li>لم تُكتشف مؤشرات خطر.</li>";
    const recs = current.recommendations.map(r => "<li>" + escapeHtml(r) + "</li>").join("");
    const html = "<!doctype html><html lang=\"ar\" dir=\"rtl\"><head><meta charset=\"utf-8\">" +
      "<title>تقرير فحص — قبل لا تدفع</title><style>" +
      "body{font-family:Tahoma,Arial,sans-serif;line-height:1.8;color:#12233d;padding:32px}" +
      "h1{font-size:21px}.score{font-size:44px;font-weight:900}" +
      ".url{direction:ltr;text-align:left;word-break:break-all;background:#f0f4fa;padding:10px;border-radius:8px}" +
      "</style></head><body>" +
      "<h1>تقرير فحص رابط — قبل لا تدفع | CyberShield v" + CONFIG.version + "</h1>" +
      "<p>النطاق الفعلي: <b dir=\"ltr\">" + escapeHtml(decodeHost(current.effectiveDomain)) + "</b></p>" +
      "<p class=\"url\">" + escapeHtml(current.url) + "</p>" +
      "<p class=\"score\">" + current.score + "/100</p>" +
      "<p><b>" + escapeHtml(level.text) + "</b> — " + escapeHtml(level.verdict) + "</p>" +
      "<h2>المؤشرات</h2><ul>" + findings + "</ul>" +
      "<h2>ماذا تفعل</h2><ul>" + recs + "</ul>" +
      "<p>تاريخ الفحص: " + escapeHtml(fmtDateTime(current.date)) +
      " — تحليل محلي لنص الرابط، لا يضمن سلامة الموقع.</p>" +
      "</body></html>";
    download("cybershield-report-" + Date.now() + ".html", html, "text/html;charset=utf-8");
    toast("نُزّل تقرير HTML — افتحه واطبعه أو احفظه PDF من متصفحك");
  });

  /* ----- bulk scan ----- */
  $("bulkBtn").addEventListener("click", () => {
    const lines = $("bulkInput").value.split(/\r?\n/).map(s => s.trim()).filter(Boolean);
    if(!lines.length){ toast("الصق رابطًا واحدًا على الأقل"); return; }
    const capped = lines.slice(0, CONFIG.maxBulk);
    if(lines.length > CONFIG.maxBulk)
      toast("تم فحص أول " + CONFIG.maxBulk + " رابطًا فقط من " + lines.length);
    setLoading(true);
    setTimeout(() => {
      const rows = [];
      const reports = [];
      let high = 0, med = 0, low = 0, errors = 0;
      for(const line of capped){
        try{
          const parsed = normalizeURL(line);
          const report = scanEngine(parsed.url, parsed.assumedScheme);
          reports.push(report);
          if(report.score >= 60) high++;
          else if(report.score >= 30) med++;
          else low++;
          const level = riskLevel(report.score);
          const tr = el("tr",null,"clickable");
          tr.tabIndex = 0;
          const scoreCell = el("td");
          scoreCell.append(el("span",String(report.score),"score-pill " + level.cls));
          tr.append(el("td",decodeHost(report.effectiveDomain),"ltr"), scoreCell,
                    el("td",level.verdict));
          const open = () => { render(report,true); };
          tr.addEventListener("click", open);
          tr.addEventListener("keydown", e => {
            if(e.key === "Enter" || e.key === " "){ e.preventDefault(); open(); }
          });
          rows.push(tr);
        }catch(e){
          errors++;
          const tr = el("tr");
          const td = el("td","رابط غير صالح: " + line.slice(0,80) + " — " + e.message);
          td.colSpan = 3;
          td.className = "red";
          tr.append(td);
          rows.push(tr);
        }
      }
      $("bulkBody").replaceChildren(...rows);
      $("bulkResult").style.display = "block";
      $("bulkSummary").textContent =
        "تم فحص " + capped.length + ": " + high + " عالي الخطورة، " + med +
        " يحتاج انتباهًا، " + low + " منخفض" + (errors ? "، " + errors + " غير صالح" : "");
      if(reports.length){
        history_ = [...reports.reverse(), ...history_].slice(0, CONFIG.maxHistory);
        saveHistory();
        renderDashboard();
      }
      setLoading(false);
    }, 60);
  });
  $("bulkClearBtn").addEventListener("click", () => {
    $("bulkInput").value = "";
    $("bulkResult").style.display = "none";
    $("bulkSummary").textContent = "";
    $("bulkInput").focus();
  });

  /* ----- dashboard + history ----- */
  function renderDashboard(){
    const total = history_.length;
    const high = history_.filter(r => r.score >= 60).length;
    const med = history_.filter(r => r.score >= 30 && r.score < 60).length;
    const low = history_.filter(r => r.score < 30).length;
    $("totalScans").textContent = total;
    $("highRisk").textContent = high;
    $("mediumRisk").textContent = med;
    $("lowRisk").textContent = low;
    $("avgScore").textContent = total
      ? Math.round(history_.reduce((s,r) => s + r.score, 0) / total) : "—";
    const pct = n => total ? (n / total * 100) + "%" : "0";
    $("distHigh").style.width = pct(high);
    $("distMed").style.width = pct(med);
    $("distLow").style.width = pct(low);
    $("distBar").setAttribute("aria-label",
      "توزيع الخطورة: " + high + " عالي، " + med + " متوسط، " + low + " منخفض من " + total);
    $("historyCount").textContent = total;
    renderHistory();
  }
  function visibleHistory(){
    const query = $("historySearch").value.trim().toLowerCase();
    const filter = $("historyFilter").value;
    const sort = $("historySort").value;
    let rows = history_.filter(r => {
      if(filter === "high" && r.score < 60) return false;
      if(filter === "med" && (r.score < 30 || r.score >= 60)) return false;
      if(filter === "low" && r.score >= 30) return false;
      if(!query) return true;
      const hay = (r.host + " " + decodeHost(r.host) + " " + r.effectiveDomain + " " +
                   riskLevel(r.score).text + " " + riskLevel(r.score).verdict).toLowerCase();
      return hay.includes(query);
    });
    rows = rows.slice();
    if(sort === "old") rows.reverse();
    else if(sort === "scoreDesc") rows.sort((a,b) => b.score - a.score);
    else if(sort === "scoreAsc") rows.sort((a,b) => a.score - b.score);
    return rows;
  }
  function renderHistory(){
    const rows = visibleHistory().map(r => {
      const level = riskLevel(r.score);
      const tr = el("tr",null,"clickable");
      tr.tabIndex = 0;
      const scoreCell = el("td");
      scoreCell.append(el("span",String(r.score),"score-pill " + level.cls));
      const delCell = el("td");
      const del = el("button","×","icon-btn");
      del.type = "button";
      del.setAttribute("aria-label","حذف سجل " + decodeHost(r.effectiveDomain));
      del.addEventListener("click", e => {
        e.stopPropagation();
        history_ = history_.filter(x => x !== r);
        saveHistory();
        renderDashboard();
        toast("حُذف السجل");
      });
      delCell.append(del);
      tr.append(el("td",decodeHost(r.effectiveDomain),"ltr"), scoreCell,
                el("td",level.text), el("td",fmtDate(r.date),"hide-sm"), delCell);
      const open = () => {
        $("urlInput").value = r.url;
        updateHint();
        render(r,true);
      };
      tr.addEventListener("click", open);
      tr.addEventListener("keydown", e => {
        if(e.key === "Enter" || e.key === " "){ e.preventDefault(); open(); }
      });
      return tr;
    });
    if(!rows.length){
      const td = el("td", history_.length ? "لا توجد نتائج مطابقة للبحث أو الفلترة"
                                          : "لا توجد عمليات فحص بعد — افحص أول رابط في الأعلى","empty");
      td.colSpan = 5;
      const tr = el("tr");
      tr.append(td);
      rows.push(tr);
    }
    $("historyBody").replaceChildren(...rows);
  }
  $("historySearch").addEventListener("input", renderHistory);
  $("historyFilter").addEventListener("change", renderHistory);
  $("historySort").addEventListener("change", renderHistory);

  /* ----- in-page confirmation modal ----- */
  function askConfirm(title, text, action){
    $("modalTitle").textContent = title;
    $("modalText").textContent = text;
    modalAction = action;
    lastFocus = document.activeElement;
    $("modalBack").classList.add("show");
    $("modalCancel").focus();
  }
  function closeModal(){
    $("modalBack").classList.remove("show");
    modalAction = null;
    if(lastFocus && lastFocus.focus) lastFocus.focus();
  }
  $("modalCancel").addEventListener("click", closeModal);
  $("modalConfirm").addEventListener("click", () => {
    const action = modalAction;
    closeModal();
    if(action) action();
  });
  $("modalBack").addEventListener("click", e => {
    if(e.target === $("modalBack")) closeModal();
  });
  $("clearHistoryBtn").addEventListener("click", () => {
    if(!history_.length){ toast("السجل فارغ أصلًا"); return; }
    askConfirm("مسح سجل الفحص",
      "سيُحذف " + history_.length + " سجلًا من هذا الجهاز نهائيًا. هل تتابع؟",
      () => {
        history_ = [];
        saveHistory();
        renderDashboard();
        toast("تم مسح السجل");
      });
  });

  /* ----- history export / import ----- */
  $("exportCsvBtn").addEventListener("click", () => {
    if(!history_.length) return toast("السجل فارغ");
    const esc = v => '"' + String(v).replace(/"/g,'""') + '"';
    const lines = [["النطاق الفعلي","المضيف","الرابط","الدرجة","الحكم","التاريخ"].map(esc).join(",")];
    for(const r of history_)
      lines.push([decodeHost(r.effectiveDomain),r.host,r.url,r.score,
                  riskLevel(r.score).text,r.date].map(esc).join(","));
    download("cybershield-history-" + Date.now() + ".csv",
             "\ufeff" + lines.join("\r\n"), "text/csv;charset=utf-8");
    toast("تم تصدير السجل CSV");
  });
  $("exportAllJsonBtn").addEventListener("click", () => {
    if(!history_.length) return toast("السجل فارغ");
    download("cybershield-history-" + Date.now() + ".json",
             JSON.stringify(history_,null,2), "application/json");
    toast("تم تصدير السجل JSON");
  });
  $("importBtn").addEventListener("click", () => $("importFile").click());
  $("importFile").addEventListener("change", async e => {
    const file = e.target.files && e.target.files[0];
    e.target.value = "";
    if(!file) return;
    try{
      const data = JSON.parse(await file.text());
      const list = Array.isArray(data) ? data : [data];
      const valid = list.map(upgradeRecord).filter(Boolean);
      if(!valid.length){ toast("لم أجد سجلات صالحة في الملف"); return; }
      const seen = new Set(history_.map(r => r.url + "|" + r.date));
      const fresh = valid.filter(r => !seen.has(r.url + "|" + r.date));
      history_ = [...fresh, ...history_].slice(0, CONFIG.maxHistory);
      saveHistory();
      renderDashboard();
      toast("استُورد " + fresh.length + " سجلًا" +
            (valid.length - fresh.length ? " (وتُخطي المكرر)" : ""));
    }catch(err){
      toast("تعذر قراءة الملف — تأكد أنه JSON صالح من تصدير سابق");
    }
  });

  /* ----- pre-payment checklist ----- */
  const tasks = [...document.querySelectorAll("#checklistItems .check-task")];
  function updateChecklist(){
    const done = tasks.filter(t => t.querySelector("input").checked).length;
    tasks.forEach(t => t.classList.toggle("done", t.querySelector("input").checked));
    $("checklistCount").textContent = done + " / " + tasks.length;
    $("checklistBar").style.width = (done / tasks.length * 100) + "%";
    $("checklistBarWrap").setAttribute("aria-valuenow", String(done));
    $("checklistMsg").textContent = done === tasks.length
      ? "اكتملت القائمة — ما زال الحذر واجبًا، لكنك راجعت الأساسيات."
      : done ? "بقي " + (tasks.length - done) + " بنود للمراجعة." : "";
  }
  tasks.forEach(t => t.querySelector("input").addEventListener("change", updateChecklist));
  $("checklistReset").addEventListener("click", () => {
    tasks.forEach(t => { t.querySelector("input").checked = false; });
    updateChecklist();
  });
  updateChecklist();

  /* ----- keyboard shortcuts ----- */
  document.addEventListener("keydown", e => {
    const tag = (document.activeElement && document.activeElement.tagName) || "";
    const typing = tag === "INPUT" || tag === "TEXTAREA" || tag === "SELECT";
    if(e.key === "Escape"){
      if($("modalBack").classList.contains("show")) closeModal();
      else if(document.activeElement === $("urlInput")) clearInput();
      return;
    }
    if(e.key === "/" && !typing){
      e.preventDefault();
      $("urlInput").focus();
      $("scanner").scrollIntoView({behavior:"smooth"});
    }
  });

  /* ----- init ----- */
  $("versionTag").textContent = "SCAN v" + CONFIG.version;
  renderDashboard();
  if(history_.length) saveHistory(); /* persist whitelisted upgrades */
})();
</script>
</body>
</html>
