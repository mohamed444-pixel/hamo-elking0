<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#080d18"><meta name="description" content="HAMO CALC PRO - حاسبة علمية تعمل دون إنترنت">
<link rel="manifest" href="manifest.webmanifest">
<title>HAMO CALC PRO</title>
<style>
:root{--bg:#080d18;--panel:#111a2b;--panel2:#19253a;--line:#263650;--blue:#2585ff;--cyan:#53d8ed;--txt:#f4f7ff;--muted:#9aaac2;--green:#40d69a;--red:#ff687e}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% -10%,#17335c 0,transparent 35%),var(--bg);color:var(--txt);font-family:system-ui,-apple-system,"Segoe UI",sans-serif;min-height:100vh}
header{position:sticky;top:0;z-index:5;background:#080d18ed;backdrop-filter:blur(12px);border-bottom:1px solid var(--line);padding:13px 16px;display:flex;align-items:center;justify-content:space-between}
.brand{font-weight:900;letter-spacing:.5px;font-size:18px}.brand b{color:var(--cyan)}.offline{font-size:11px;color:var(--green);border:1px solid #236b59;padding:5px 9px;border-radius:30px}
main{max-width:1050px;margin:auto;padding:15px 14px 90px}.tabs{display:flex;gap:7px;overflow:auto;padding:4px 0 13px;scrollbar-width:none}.tab{white-space:nowrap;border:1px solid var(--line);background:var(--panel);color:var(--muted);padding:9px 13px;border-radius:12px;font-weight:700}.tab.active{background:#173d6d;color:white;border-color:#287ad4}
.panel{background:linear-gradient(145deg,#121d30,#0e1727);border:1px solid var(--line);border-radius:20px;padding:15px;margin-bottom:14px;box-shadow:0 12px 35px #0003}.display{background:#080f1d;border:1px solid #263650;border-radius:16px;padding:15px;min-height:112px;display:flex;flex-direction:column;justify-content:end;gap:8px;margin-bottom:12px}.expr{color:var(--muted);font-size:16px;min-height:24px;direction:ltr;text-align:left;overflow-wrap:anywhere}.result{font-size:clamp(28px,7vw,40px);font-weight:800;direction:ltr;text-align:left;overflow-wrap:anywhere}.keys{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}.key{border:1px solid var(--line);background:var(--panel2);color:var(--txt);border-radius:13px;min-height:53px;font-size:18px;font-weight:750}.key:active,.action:active{transform:scale(.97)}.key.op{color:var(--cyan);background:#142b43}.key.fn{font-size:14px;color:#a9caff}.key.eq{background:linear-gradient(130deg,#1475df,#27a6d8);border:0}.key.danger{color:#ff8797}.section-title{font-size:18px;margin:2px 0 12px}.muted{color:var(--muted);font-size:13px}.grid2{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.field{display:flex;flex-direction:column;gap:6px;margin-bottom:10px}.field label{font-size:13px;color:var(--muted)}input,select,textarea{width:100%;background:#080f1d;border:1px solid var(--line);border-radius:11px;padding:12px;color:var(--txt);font:inherit;outline:none}input:focus,select:focus{border-color:var(--blue)}.action{border:0;border-radius:12px;padding:12px 15px;background:var(--blue);color:white;font-weight:800;font-size:15px}.action.secondary{background:#1a2a42;border:1px solid var(--line)}.output{background:#081321;border:1px solid var(--line);padding:13px;border-radius:12px;min-height:48px;direction:auto;overflow-wrap:anywhere;margin-top:10px}.hidden{display:none!important}.history-item{display:flex;justify-content:space-between;gap:12px;padding:10px 0;border-bottom:1px solid var(--line);direction:ltr;text-align:left}.history-item:last-child{border:0}canvas{width:100%;height:260px;background:#081321;border:1px solid var(--line);border-radius:14px;touch-action:pan-y}.hint{font-size:12px;color:var(--muted);line-height:1.7}footer{text-align:center;color:#65758d;font-size:11px;padding:15px}
@media(min-width:720px){.calc-layout{display:grid;grid-template-columns:1.1fr .9fr;gap:14px}.keys .key{min-height:58px}.panel{padding:18px}}
</style></head>
<body>
<header><div class="brand">HAMO <b>CALC</b> PRO</div><div class="offline">● يعمل دون إنترنت</div></header>
<main>
<nav class="tabs" id="tabs">
<button class="tab active" data-page="home">الرئيسية</button><button class="tab" data-page="calc">الحاسبة</button><button class="tab" data-page="equations">حل المعادلات</button><button class="tab" data-page="graph">الرسم البياني</button><button class="tab" data-page="geometry">الهندسة</button><button class="tab" data-page="convert">التحويلات</button><button class="tab" data-page="stats">الإحصاء</button><button class="tab" data-page="history">السجل</button><button class="tab" data-page="contact">تواصل معي</button>
</nav>
<section id="home" class="page">
<div class="panel" style="padding:24px;background:linear-gradient(145deg,#142d4d,#101a2c)">
  <div class="muted">مرحبًا بك في</div><h1 style="font-size:30px;margin:8px 0;color:#fff">HAMO <span style="color:var(--cyan)">CALC PRO</span></h1>
  <p style="color:#b7c8df;line-height:1.8">آلتك الحاسبة العلمية المتكاملة. احسب، حل المعادلات، وارسم الدوال — حتى بدون إنترنت.</p>
  <button class="action" onclick="openPage('calc')">ابدأ الحساب الآن ←</button>
</div>
<h2 class="section-title">الأقسام الرئيسية</h2>
<div class="grid2">
<button class="panel action secondary" onclick="openPage('calc')">🧮 الحاسبة العلمية</button>
<button class="panel action secondary" onclick="openPage('equations')">📐 حل المعادلات</button>
<button class="panel action secondary" onclick="openPage('graph')">📊 الرسم البياني</button>
<button class="panel action secondary" onclick="openPage('geometry')">📏 الهندسة</button>
<button class="panel action secondary" onclick="openPage('convert')">🔄 تحويل الوحدات</button>
<button class="panel action secondary" onclick="openPage('stats')">📈 الإحصاء</button>
</div>
<div class="panel"><h3 class="section-title">مصمم ليعمل دون إنترنت</h3><p class="muted">افتح التطبيق مرة بعد تثبيته ليتم حفظ الملفات، وبعدها استخدم أدوات الحساب دون الحاجة للاتصال.</p></div>
</section>
<section id="contact" class="page hidden">
<div class="panel">
<h2 class="section-title">تواصل معي</h2>
<p class="muted">اكتب اسمك ورسالتك، واضغط إرسال عبر واتساب. هتفتح محادثة واتساب برسالتك جاهزة للإرسال.</p>
<div class="field"><label for="contactName">اسمك</label><input id="contactName" type="text" maxlength="60" placeholder="اكتب اسمك هنا"></div>
<div class="field"><label for="contactMessage">رسالتك</label><textarea id="contactMessage" rows="5" maxlength="1500" placeholder="اكتب رسالتك أو اقتراحك هنا..."></textarea></div>
<div class="output" style="direction:ltr;text-align:center;font-size:20px;font-weight:800;color:var(--cyan)">WhatsApp: 01556673692</div>
<button class="action" style="width:100%;margin-top:12px" onclick="sendContactMessage()">إرسال عبر واتساب</button>
<p class="hint">سيتم فتح واتساب لإرسال الرسالة بعد مراجعتها. قد تحتاج إلى اتصال بالإنترنت لإرسالها.</p>
<div id="contactStatus" class="muted" aria-live="polite"></div>
</div>
</section>
<section id="calc" class="page hidden">
<div class="calc-layout">
<div class="panel">
<div class="display"><div class="expr" id="expr">0</div><div class="result" id="result">0</div></div>
<div class="keys" id="keys">
<button class="key danger" data-v="AC">AC</button><button class="key fn" data-v="(">(</button><button class="key fn" data-v=")">)</button><button class="key op" data-v="÷">÷</button>
<button class="key" data-v="7">7</button><button class="key" data-v="8">8</button><button class="key" data-v="9">9</button><button class="key op" data-v="×">×</button>
<button class="key" data-v="4">4</button><button class="key" data-v="5">5</button><button class="key" data-v="6">6</button><button class="key op" data-v="−">−</button>
<button class="key" data-v="1">1</button><button class="key" data-v="2">2</button><button class="key" data-v="3">3</button><button class="key op" data-v="+">+</button>
<button class="key fn" data-v="sin(">sin</button><button class="key fn" data-v="cos(">cos</button><button class="key fn" data-v="tan(">tan</button><button class="key op" data-v="=">=</button>
<button class="key fn" data-v="√(">√</button><button class="key fn" data-v="log(">log</button><button class="key fn" data-v="ln(">ln</button><button class="key op" data-v="^">xʸ</button>
<button class="key fn" data-v="π">π</button><button class="key fn" data-v="e">e</button><button class="key fn" data-v="%">%</button><button class="key" data-v="0">0</button>
<button class="key" data-v=".">.</button><button class="key fn" data-v="!">n!</button><button class="key danger" data-v="DEL">⌫</button><button class="key eq" data-v="ANS">ANS</button>
</div><p class="hint">الدوال المثلثية تستخدم الدرجات. استخدم الأقواس لتحديد ترتيب العمليات.</p>
</div>
<div class="panel"><h3 class="section-title">أدوات سريعة</h3><div class="grid2">
<button class="action secondary" onclick="quick('2^10')">2 أس 10</button><button class="action secondary" onclick="quick('√(144)')">جذر 144</button><button class="action secondary" onclick="quick('sin(30)')">جيب 30°</button><button class="action secondary" onclick="quick('log(100)')">لوغاريتم 100</button>
</div><h3 class="section-title" style="margin-top:20px">ملاحظات</h3><p class="muted">تقدر تستخدم لوحة المفاتيح كمان. النتائج محفوظة محليًا على جهازك.</p><div class="output" id="calcMessage">جاهز للحساب.</div></div>
</div></section>
<section id="equations" class="page hidden"><div class="panel"><h2 class="section-title">حل المعادلات</h2><p class="muted">حل معادلة خطية أو تربيعية على الصورة ax² + bx + c = 0</p><div class="grid2"><div class="field"><label>معامل a</label><input id="a" type="number" value="1" step="any"></div><div class="field"><label>معامل b</label><input id="b" type="number" value="-5" step="any"></div><div class="field"><label>معامل c</label><input id="c" type="number" value="6" step="any"></div></div><button class="action" onclick="solveEquation()">حل المعادلة</button><div class="output" id="eqOut">مثال جاهز: x² − 5x + 6 = 0</div><p class="hint">يدعم الجذور الحقيقية والمركبة، ويعرض خطوات الحل الأساسية.</p></div>
<div class="panel"><h3 class="section-title">حل معادلة خطية سريعة</h3><p class="muted">الصورة: ax + b = c</p><div class="grid2"><div class="field"><label>a</label><input id="la" type="number" value="2"></div><div class="field"><label>b</label><input id="lb" type="number" value="4"></div><div class="field"><label>c</label><input id="lc" type="number" value="10"></div></div><button class="action" onclick="solveLinear()">احسب x</button><div class="output" id="linOut"></div></div></section>
<section id="graph" class="page hidden"><div class="panel"><h2 class="section-title">رسم الدوال</h2><p class="muted">اكتب دالة في x مثل: x^2 أو sin(x) أو 2*x+1 (الزوايا بالدرجات).</p><div class="field"><label>f(x) =</label><input id="fn" value="x^2 - 4"></div><div class="grid2"><div class="field"><label>من x</label><input id="xmin" type="number" value="-10"></div><div class="field"><label>إلى x</label><input id="xmax" type="number" value="10"></div></div><button class="action" onclick="drawGraph()">ارسم الدالة</button><canvas id="plot" width="900" height="420"></canvas><div class="hint">الرسم تقريبي داخل المتصفح ولا يحتاج اتصالًا بالإنترنت.</div></div></section>
<section id="geometry" class="page hidden"><div class="panel"><h2 class="section-title">الهندسة والمساحات</h2><div class="field"><label>اختر الشكل</label><select id="shape"><option value="rect">مستطيل</option><option value="square">مربع</option><option value="circle">دائرة</option><option value="tri">مثلث (قاعدة وارتفاع)</option><option value="cube">مكعب</option><option value="box">متوازي مستطيلات</option><option value="cylinder">أسطوانة</option></select></div><div class="grid2"><div class="field"><label>الطول / نصف القطر / القاعدة</label><input id="g1" type="number" value="5"></div><div class="field"><label>العرض / الارتفاع</label><input id="g2" type="number" value="3"></div><div class="field"><label>البعد الثالث (إن لزم)</label><input id="g3" type="number" value="4"></div></div><button class="action" onclick="geometry()">احسب</button><div class="output" id="geoOut"></div></div></section>
<section id="convert" class="page hidden"><div class="panel"><h2 class="section-title">تحويل الوحدات</h2><div class="field"><label>نوع التحويل</label><select id="unitType" onchange="updateUnits()"><option value="length">الطول</option><option value="mass">الكتلة</option><option value="temp">الحرارة</option><option value="time">الزمن</option><option value="area">المساحة</option></select></div><div class="grid2"><div class="field"><label>القيمة</label><input id="unitVal" type="number" value="1"></div><div class="field"><label>من</label><select id="fromUnit"></select></div><div class="field"><label>إلى</label><select id="toUnit"></select></div></div><button class="action" onclick="convertUnit()">حوّل</button><div class="output" id="convOut"></div></div></section>
<section id="stats" class="page hidden"><div class="panel"><h2 class="section-title">الإحصاء</h2><p class="muted">اكتب أرقامًا وافصل بينها بفاصلة أو مسافة.</p><div class="field"><label>البيانات</label><textarea id="dataNums" rows="3">4, 7, 7, 9, 10</textarea></div><button class="action" onclick="statistics()">احسب الإحصائيات</button><div class="output" id="statsOut"></div></div></section>
<section id="history" class="page hidden"><div class="panel"><div style="display:flex;justify-content:space-between;align-items:center"><h2 class="section-title">سجل العمليات</h2><button class="action secondary" onclick="clearHistory()">مسح السجل</button></div><div id="historyList" class="muted">لا توجد عمليات بعد.</div></div></section>
<footer>HAMO CALC PRO · إصدار 1.0 · حساباتك تبقى على جهازك</footer>
</main>
<script>
const $=id=>document.getElementById(id);let expression='',answer=0,history=JSON.parse(localStorage.getItem('hcp_history')||'[]');
function safeEval(src,vars={}){let s=String(src).replace(/×/g,'*').replace(/÷/g,'/').replace(/−/g,'-').replace(/π/g,'Math.PI').replace(/\be\b/g,'Math.E').replace(/√\(/g,'Math.sqrt(').replace(/\bsin\(/g,'Math.sin(').replace(/\bcos\(/g,'Math.cos(').replace(/\btan\(/g,'Math.tan(').replace(/\blog\(/g,'Math.log10(').replace(/\bln\(/g,'Math.log(').replace(/\^/g,'**').replace(/(\d+(?:\.\d+)?)%/g,'($1/100)');
s=s.replace(/(\d+(?:\.\d+)?)!/g,'fact($1)');
if(!/^[0-9+\-*/().,\sA-Za-z_]*$/.test(s)||/(?:window|document|constructor|__proto__|eval|Function)/i.test(s))throw Error('صيغة غير صالحة');
const names={Math,dSin:n=>Math.sin(n*Math.PI/180),dCos:n=>Math.cos(n*Math.PI/180),dTan:n=>Math.tan(n*Math.PI/180), fact:n=>{if(n<0||n>170||!Number.isInteger(n))throw Error('المضروب يحتاج عددًا صحيحًا من 0 إلى 170');let r=1;for(let i=2;i<=n;i++)r*=i;return r;},...vars};
return Function(...Object.keys(names),'"use strict";return ('+s+')')(...Object.values(names));}
function render(){ $('expr').textContent=expression||'0';$('result').textContent=expression?'…':'0';}
function addHistory(e,r){history.unshift({e,r:String(r),t:new Date().toLocaleString('ar-EG')});history=history.slice(0,60);localStorage.setItem('hcp_history',JSON.stringify(history));renderHistory();}
function calculate(){if(!expression)return;try{let open=(expression.match(/\(/g)||[]).length,close=(expression.match(/\)/g)||[]).length;let readyExpression=expression+')'.repeat(Math.max(0,open-close));let r=safeEval(readyExpression);if(typeof r!=='number'||!Number.isFinite(r))throw Error('الناتج غير معرف');answer=r;$('result').textContent=Number(r.toPrecision(12)).toString();$('calcMessage').textContent=open>close?'تم إكمال الأقواس تلقائيًا والحساب بنجاح':'تم الحساب بنجاح';addHistory(expression,r);expression=String(r);$('expr').textContent=expression;}catch(e){$('result').textContent='خطأ';$('calcMessage').textContent=e.message;}}
function quick(s){expression=s;$('expr').textContent=s;calculate();}
$('keys').addEventListener('click',e=>{let b=e.target.closest('button');if(!b)return;let v=b.dataset.v;if(v==='AC'){expression='';$('result').textContent='0';$('expr').textContent='0';return}if(v==='DEL'){expression=expression.slice(0,-1)}else if(v==='='){calculate();return}else if(v==='ANS'){expression+=String(answer)}else expression+=v;$('expr').textContent=expression;$('result').textContent='…';});
document.addEventListener('keydown',e=>{if(!$('calc').classList.contains('hidden')){if(/[0-9.+\-*/()%()]/.test(e.key)&&e.key.length===1){expression+=e.key;$('expr').textContent=expression}else if(e.key==='Enter'){e.preventDefault();calculate()}else if(e.key==='Backspace'){expression=expression.slice(0,-1);$('expr').textContent=expression}}});
function openPage(page){document.querySelectorAll('.tab').forEach(x=>x.classList.toggle('active',x.dataset.page===page));document.querySelectorAll('.page').forEach(x=>x.classList.toggle('hidden',x.id!==page));if(page==='graph')drawGraph();if(page==='history')renderHistory();window.scrollTo({top:0,behavior:'smooth'});}
$('tabs').addEventListener('click',e=>{let b=e.target.closest('[data-page]');if(!b)return;openPage(b.dataset.page);});
function num(id){let v=Number($(id).value);if(!Number.isFinite(v))throw Error('أدخل رقمًا صحيحًا');return v}
function solveEquation(){let a=num('a'),b=num('b'),c=num('c'),o=$('eqOut');if(a===0){if(b===0)o.textContent=c===0?'كل الأعداد حلول':'لا يوجد حل';else o.textContent=`x = ${-c/b}`;return}let d=b*b-4*a*c;if(d>=0){let x1=(-b+Math.sqrt(d))/(2*a),x2=(-b-Math.sqrt(d))/(2*a);o.innerHTML=`<b>المعادلة:</b> ${a}x² + (${b})x + (${c}) = 0<br><b>المميز Δ:</b> ${d}<br><b>الحل الأول:</b> x₁ = ${x1}<br><b>الحل الثاني:</b> x₂ = ${x2}<br><b>الخطوة:</b> نستخدم القانون العام: (−b ± √Δ) ÷ 2a`;}else{let re=-b/(2*a),im=Math.sqrt(-d)/(2*a);o.innerHTML=`Δ = ${d}<br>الجذور مركبة:<br>x₁ = ${re} + ${im}i<br>x₂ = ${re} − ${im}i`;}}
function solveLinear(){let a=num('la'),b=num('lb'),c=num('lc');$('linOut').textContent=a===0?(b===c?'كل قيم x تحقق المعادلة':'لا يوجد حل'):`${a}x + ${b} = ${c} ⟹ x = (${c} − ${b}) ÷ ${a} = ${(c-b)/a}`;}
function drawGraph(){let cv=$('plot');if(!cv)return;let ctx=cv.getContext('2d'),w=cv.width,h=cv.height,xmin=Number($('xmin').value),xmax=Number($('xmax').value);ctx.clearRect(0,0,w,h);let ymin=-10,ymax=10;const X=x=>(x-xmin)/(xmax-xmin)*w,Y=y=>(ymax-y)/(ymax-ymin)*h;ctx.strokeStyle='#243650';ctx.lineWidth=1;for(let i=0;i<=10;i++){let x=i*w/10,y=i*h/10;ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,h);ctx.stroke();ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(w,y);ctx.stroke()}ctx.strokeStyle='#7791b5';ctx.beginPath();ctx.moveTo(0,Y(0));ctx.lineTo(w,Y(0));ctx.moveTo(X(0),0);ctx.lineTo(X(0),h);ctx.stroke();ctx.strokeStyle='#4bd8ee';ctx.lineWidth=3;ctx.beginPath();let started=false;for(let px=0;px<=w;px++){let x=xmin+px/w*(xmax-xmin),y;try{y=safeEval($('fn').value,{x});if(!Number.isFinite(y)||Math.abs(y)>1e4){started=false;continue}}catch{started=false;continue}let py=Y(y);if(!started){ctx.moveTo(px,py);started=true}else ctx.lineTo(px,py)}ctx.stroke();}
function geometry(){let s=$('shape').value,a=num('g1'),b=num('g2'),c=num('g3'),r;if(s==='rect')r=`المساحة = ${a*b} ، المحيط = ${2*(a+b)}`;if(s==='square')r=`المساحة = ${a*a} ، المحيط = ${4*a}`;if(s==='circle')r=`المساحة = ${(Math.PI*a*a).toFixed(6)} ، المحيط = ${(2*Math.PI*a).toFixed(6)}`;if(s==='tri')r=`المساحة = ${a*b/2}`;if(s==='cube')r=`الحجم = ${a**3} ، المساحة الكلية = ${6*a*a}`;if(s==='box')r=`الحجم = ${a*b*c} ، المساحة الكلية = ${2*(a*b+a*c+b*c)}`;if(s==='cylinder')r=`الحجم = ${(Math.PI*a*a*b).toFixed(6)} ، المساحة الجانبية = ${(2*Math.PI*a*b).toFixed(6)}`;$('geoOut').textContent=r;}
const units={length:{متر:1,كيلومتر:1000,سنتيمتر:.01,مليمتر:.001,ميل:1609.344,قدم:.3048,بوصة:.0254},mass:{كيلوجرام:1,جرام:.001,ملليجرام:.000001,طن:1000,رطل:.45359237},time:{ثانية:1,دقيقة:60,ساعة:3600,يوم:86400},area:{'متر مربع':1,'كيلومتر مربع':1e6,'سنتيمتر مربع':.0001,'هكتار':10000,'فدان':4200.833}};
function sendContactMessage(){
  const name=$('contactName').value.trim(), message=$('contactMessage').value.trim();
  if(!name){$('contactStatus').textContent='من فضلك اكتب اسمك أولًا.';$('contactName').focus();return;}
  if(!message){$('contactStatus').textContent='من فضلك اكتب رسالتك أولًا.';$('contactMessage').focus();return;}
  const text=`مرحبًا، أنا ${name}.\\n\\n${message}`;
  const url='https://wa.me/201556673692?text='+encodeURIComponent(text);
  window.location.href=url;
  $('contactStatus').textContent='تم تجهيز رسالتك في واتساب. اضغط إرسال داخل واتساب لإتمام الإرسال.';
}
function updateUnits(){let t=$('unitType').value,opts=t==='temp'?['سيلسيوس','فهرنهايت','كلفن']:Object.keys(units[t]);$('fromUnit').innerHTML=opts.map(x=>`<option>${x}</option>`).join('');$('toUnit').innerHTML=opts.map(x=>`<option>${x}</option>`).join('');if(opts[1])$('toUnit').selectedIndex=1;}
function convertUnit(){let v=num('unitVal'),t=$('unitType').value,f=$('fromUnit').value,to=$('toUnit').value,r;if(t==='temp'){let c=f==='فهرنهايت'?(v-32)*5/9:f==='كلفن'?v-273.15:v;r=to==='فهرنهايت'?c*9/5+32:to==='كلفن'?c+273.15:c;}else r=v*units[t][f]/units[t][to];$('convOut').textContent=`${v} ${f} = ${Number(r.toPrecision(12))} ${to}`;}
function statistics(){let a=$('dataNums').value.split(/[,\s،;]+/).filter(Boolean).map(Number);if(!a.length||a.some(x=>!Number.isFinite(x))){$('statsOut').textContent='راجع الأرقام المدخلة';return}let s=[...a].sort((x,y)=>x-y),mean=a.reduce((x,y)=>x+y,0)/a.length,mid=Math.floor(s.length/2),median=s.length%2?s[mid]:(s[mid-1]+s[mid])/2,variance=a.reduce((z,x)=>z+(x-mean)**2,0)/a.length;$('statsOut').innerHTML=`العدد: ${a.length}<br>المجموع: ${a.reduce((x,y)=>x+y,0)}<br>المتوسط: ${mean}<br>الوسيط: ${median}<br>أصغر قيمة: ${s[0]}<br>أكبر قيمة: ${s.at(-1)}<br>الانحراف المعياري: ${Math.sqrt(variance)}`;}
function renderHistory(){$('historyList').innerHTML=history.length?history.map(x=>`<div class="history-item"><span>${escapeHtml(x.e)} = <b>${escapeHtml(x.r)}</b></span><small>${escapeHtml(x.t)}</small></div>`).join(''):'لا توجد عمليات بعد.'}
function escapeHtml(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function clearHistory(){history=[];localStorage.removeItem('hcp_history');renderHistory()}
updateUnits();renderHistory();
if('serviceWorker' in navigator)window.addEventListener('load',()=>navigator.serviceWorker.register('./sw.js').catch(()=>{}));
</script></body></html>
