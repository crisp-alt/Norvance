[Uploading Norvance Ltd — сайт.html…]()
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Norvance Ltd — Custom software development</title>
<meta name="claude:search" content="Company website for Norvance Ltd, a custom software development firm. One-page site with a blueprint-style green hero, service cards with icons, a four-stage project timeline and an enquiry form. Light and dark themes, lime-green accents.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#fbfcfa; --alt:#eff3ec; --ink:#14201b; --muted:#53615a; --line:#d9e1d6; --card:#fff;
  --green:#8bc01f; --green-d:#5f8a0c; --on-green:#10200a; --hero:#0c2620; --hero2:#12382e; --on-hero:#fff;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:#0e1311; --alt:#141b18; --ink:#eaf0ec; --muted:#9fada5; --line:#27322d; --card:#182019; --green-d:#a5d84a; --hero:#08181a;}}
:root[data-theme="dark"]{
  --bg:#0e1311; --alt:#141b18; --ink:#eaf0ec; --muted:#9fada5; --line:#27322d; --card:#182019; --green-d:#a5d84a; --hero:#08181a;}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:calc(72px + env(safe-area-inset-top,0px))}
body{margin:0;background:var(--bg);color:var(--ink);font-family:Manrope,system-ui,-apple-system,"Segoe UI",sans-serif;font-size:17px;line-height:1.65}
a{color:inherit}
:focus-visible{outline:3px solid var(--green);outline-offset:3px}
.wrap{max-width:1180px;margin:0 auto;padding:0 24px}
.bar{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--bg);border-bottom:1px solid var(--line)}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:30}
.bar .wrap{display:flex;align-items:center;justify-content:space-between;height:72px;gap:16px}
.logo{display:flex;align-items:center;gap:10px;font-weight:800;font-size:24px;letter-spacing:-.02em;text-decoration:none}
.logo svg{width:30px;height:30px}
nav{display:flex;align-items:center;gap:28px}
nav a:not(.btn){text-decoration:none;font-weight:600;font-size:15px;color:var(--muted)}
nav a:not(.btn):hover{color:var(--ink)}
.btn{display:inline-block;background:var(--green);color:var(--on-green);padding:14px 28px;border-radius:10px;text-decoration:none;font:inherit;font-weight:700;border:0;cursor:pointer;transition:background .15s,transform .15s}
.btn:hover{background:#a0d62a;transform:translateY(-1px)}
.btn.sm{padding:10px 18px;font-size:15px}
.btn.ghost{background:transparent;color:var(--on-hero);border:2px solid rgba(255,255,255,.45);padding:12px 26px;margin-left:10px}
.btn.ghost:hover{background:rgba(255,255,255,.12);transform:none}
.hero{color:var(--on-hero);position:relative;overflow:hidden;
  background:
   radial-gradient(520px 380px at 82% 30%,rgba(139,192,31,.28),transparent 70%),
   radial-gradient(700px 500px at 5% 110%,rgba(30,120,90,.45),transparent 70%),
   linear-gradient(rgba(255,255,255,.055) 1px,transparent 1px) 0 0/48px 48px,
   linear-gradient(90deg,rgba(255,255,255,.055) 1px,transparent 1px) 0 0/48px 48px,
   linear-gradient(160deg,var(--hero2),var(--hero))}
.hero .wrap{display:grid;grid-template-columns:1.1fr .9fr;gap:40px;align-items:center;padding-top:88px;padding-bottom:88px}
h1{font-size:clamp(38px,5.6vw,64px);line-height:1.06;letter-spacing:-.03em;margin:0 0 22px;font-weight:800}
.hero p{font-size:19px;color:#c3d6cc;max-width:30em;margin:0 0 34px}
.art{width:100%;height:auto;filter:drop-shadow(0 24px 40px rgba(0,0,0,.35))}
.art .pulse{animation:pulse 2.4s ease-in-out infinite}
@keyframes pulse{50%{opacity:.35}}
.trust{background:var(--card);border-bottom:1px solid var(--line)}
.trust ul{list-style:none;margin:0 auto;padding:22px 24px;max-width:1180px;display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}
.trust li{display:flex;align-items:center;gap:10px;font-weight:600;font-size:15px}
.trust svg{width:22px;height:22px;flex:none;stroke:var(--green-d);fill:none;stroke-width:2.4;stroke-linecap:round;stroke-linejoin:round}
section{padding:96px 0}
section.alt{background:var(--alt)}
#services{background:radial-gradient(var(--line) 1.2px,transparent 1.4px) 0 0/22px 22px,var(--alt)}
h2{font-size:clamp(28px,3.8vw,42px);letter-spacing:-.025em;line-height:1.12;margin:0 0 12px;text-align:center;font-weight:800}
.sub{text-align:center;color:var(--muted);max-width:34em;margin:0 auto 52px}
.cards{display:grid;grid-template-columns:repeat(2,1fr);gap:22px}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:30px 30px 28px;display:grid;grid-template-columns:56px 1fr;gap:20px;transition:border-color .2s,transform .2s}
.card:hover{border-color:var(--green);transform:translateY(-3px)}
.ico{width:56px;height:56px;border-radius:14px;background:var(--hero);display:grid;place-items:center}
.ico svg{width:28px;height:28px;stroke:var(--green);fill:none;stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round}
.card h3{margin:2px 0 8px;font-size:21px;letter-spacing:-.01em}
.card p{margin:0;color:var(--muted);font-size:16px}
.steps{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:repeat(4,1fr);gap:24px;counter-reset:s;position:relative}
.steps::before{content:"";position:absolute;top:27px;left:12%;right:12%;border-top:2px dashed var(--green)}
.steps li{counter-increment:s;text-align:center;padding:0 8px;position:relative}
.steps li::before{content:counter(s);display:flex;align-items:center;justify-content:center;width:56px;height:56px;margin:0 auto 20px;border-radius:50%;background:var(--green);color:var(--on-green);font-size:22px;font-weight:800;box-shadow:0 0 0 8px var(--bg)}
.steps h3{margin:0 0 6px;font-size:20px}
.steps p{margin:0;color:var(--muted);font-size:16px}
#contact{background:
  linear-gradient(var(--line) 1px,transparent 1px) 0 0/48px 48px,
  linear-gradient(90deg,var(--line) 1px,transparent 1px) 0 0/48px 48px,var(--alt)}
.contact{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:start}
.contact h2,.contact .sub{text-align:left;margin-left:0}
.mail{display:inline-flex;align-items:center;gap:10px;font-weight:700;text-decoration:none;color:var(--green-d)}
form{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:32px}
label{display:block;font-weight:700;font-size:15px;margin-bottom:6px}
input,textarea,select{width:100%;font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:12px 14px;margin-bottom:18px}
input:focus,textarea:focus,select:focus{border-color:var(--green);outline:2px solid var(--green);outline-offset:0}
textarea{min-height:120px;resize:vertical}
form .btn{width:100%}
#sent{margin-top:14px;color:var(--green-d);font-weight:600;min-height:1.5em}
footer{background:var(--hero);color:#a9bdb2;font-size:15px;padding:40px 0}
footer .wrap{display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;align-items:center}
footer strong{color:var(--green);font-size:20px}
@media(max-width:860px){
  .hero .wrap,.contact{grid-template-columns:1fr}.hero .wrap{padding-top:52px;padding-bottom:56px}
  .art{max-width:380px;margin:0 auto}.steps{grid-template-columns:1fr 1fr;row-gap:36px}.steps::before{display:none}
  section{padding:60px 0}.btn.ghost{margin:12px 0 0}.trust ul{justify-content:flex-start}
}
@media(max-width:620px){.cards{grid-template-columns:1fr}nav a:not(.btn){display:none}.steps{grid-template-columns:1fr}form{padding:22px}}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}.art .pulse{animation:none}.btn,.card{transition:none}}
</style>
</head>
<body>
<div class="bar"><div class="wrap">
  <a class="logo" href="#top"><svg viewBox="0 0 32 32" aria-hidden="true"><rect width="32" height="32" rx="8" fill="#8bc01f"/><path d="M9 23V9l14 14V9" fill="none" stroke="#10200a" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/></svg>norvance</a>
  <nav><a href="#services">Services</a><a href="#process">Process</a><a href="#contact">Contact</a><a class="btn sm" href="#contact">Start a project</a></nav>
</div></div>

<div class="hero" id="top"><div class="wrap">
  <div>
    <h1>Custom software, built around your business.</h1>
    <p>Norvance Ltd designs and develops web, mobile and back-office software to order.</p>
    <a class="btn" href="#contact">Start a project</a><a class="btn ghost" href="#services">Our services</a>
  </div>
  <svg class="art" viewBox="0 0 420 360" role="img" aria-label="Illustration of a web app and a mobile app connected by data links">
    <rect x="20" y="40" width="300" height="210" rx="14" fill="#0a1d19" stroke="#2f5a4b"/>
    <path d="M20 54a14 14 0 0 1 14-14h272a14 14 0 0 1 14 14v18H20z" fill="#143a30"/>
    <circle cx="40" cy="56" r="5" fill="#8bc01f"/><circle cx="58" cy="56" r="5" fill="#2f5a4b"/><circle cx="76" cy="56" r="5" fill="#2f5a4b"/>
    <rect x="40" y="96" width="90" height="12" rx="6" fill="#8bc01f"/>
    <rect x="40" y="120" width="170" height="8" rx="4" fill="#2f5a4b"/><rect x="40" y="138" width="140" height="8" rx="4" fill="#2f5a4b"/>
    <rect x="40" y="170" width="76" height="60" rx="8" fill="#143a30"/><rect x="128" y="170" width="76" height="60" rx="8" fill="#143a30"/><rect x="216" y="170" width="76" height="60" rx="8" fill="#143a30"/>
    <path d="M50 214l16-18 14 10 22-24" fill="none" stroke="#8bc01f" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <rect x="260" y="130" width="130" height="210" rx="22" fill="#0a1d19" stroke="#8bc01f" stroke-width="2"/>
    <rect x="320" y="140" width="10" height="4" rx="2" fill="#2f5a4b"/>
    <rect x="276" y="162" width="98" height="40" rx="8" fill="#143a30"/><rect x="276" y="212" width="98" height="14" rx="7" fill="#2f5a4b"/><rect x="276" y="236" width="60" height="14" rx="7" fill="#2f5a4b"/>
    <rect x="276" y="288" width="98" height="30" rx="15" fill="#8bc01f"/>
    <path d="M170 250v50h90" fill="none" stroke="#8bc01f" stroke-width="2" stroke-dasharray="5 6"/>
    <circle class="pulse" cx="170" cy="300" r="7" fill="#8bc01f"/>
    <circle cx="30" cy="300" r="22" fill="#143a30" stroke="#2f5a4b"/><path d="M22 300l6 6 11-12" fill="none" stroke="#8bc01f" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M52 300h111" stroke="#2f5a4b" stroke-width="2"/>
  </svg>
</div></div>

<div class="trust"><ul>
  <li><svg viewBox="0 0 24 24"><path d="M5 12l4 4 10-10"/></svg>You review every stage</li>
  <li><svg viewBox="0 0 24 24"><path d="M5 12l4 4 10-10"/></svg>Working software every cycle</li>
  <li><svg viewBox="0 0 24 24"><path d="M5 12l4 4 10-10"/></svg>We reply within two working days</li>
</ul></div>

<main>
<section id="services"><div class="wrap">
  <h2>What we build</h2>
  <p class="sub">Software made to fit how your company works, not the other way round.</p>
  <div class="cards">
    <div class="card"><div class="ico"><svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="14" rx="2"/><path d="M3 9h18M8 21h8"/></svg></div><div><h3>Web applications</h3><p>Customer portals, dashboards and internal tools that work in any browser.</p></div></div>
    <div class="card"><div class="ico"><svg viewBox="0 0 24 24"><rect x="7" y="2" width="10" height="20" rx="2"/><path d="M11 18h2"/></svg></div><div><h3>Mobile apps</h3><p>iOS and Android apps for your customers or your team.</p></div></div>
    <div class="card"><div class="ico"><svg viewBox="0 0 24 24"><circle cx="6" cy="12" r="3"/><circle cx="18" cy="6" r="3"/><circle cx="18" cy="18" r="3"/><path d="M9 11l6-4M9 13l6 4"/></svg></div><div><h3>Integrations and APIs</h3><p>Connect your existing systems so data moves without manual work.</p></div></div>
    <div class="card"><div class="ico"><svg viewBox="0 0 24 24"><path d="M21 12a9 9 0 1 1-3-6.7M21 4v5h-5"/><path d="M9 12l2 2 4-4"/></svg></div><div><h3>Automation</h3><p>Replace repetitive manual processes with software that runs reliably.</p></div></div>
  </div>
</div></section>

<section id="process"><div class="wrap">
  <h2>How a project runs</h2>
  <p class="sub">Four clear stages, with your review at each one.</p>
  <ol class="steps">
    <li><h3>Discover</h3><p>We learn your process and agree what the software must do.</p></li>
    <li><h3>Design</h3><p>You review the plan and the screens before development starts.</p></li>
    <li><h3>Build</h3><p>We develop in short cycles and show working software each time.</p></li>
    <li><h3>Support</h3><p>We launch, monitor and keep improving it after release.</p></li>
  </ol>
</div></section>

<section id="contact"><div class="wrap contact">
  <div>
    <h2>Tell us what you need</h2>
    <p class="sub">Describe your project in a few lines. We reply within two working days.</p>
    <a class="mail" href="mailto:hello@norvance.example">hello@norvance.example</a>
  </div>
  <form id="f">
    <label for="n">Your name</label><input id="n" required autocomplete="name">
    <label for="e">Email</label><input id="e" type="email" required autocomplete="email">
    <label for="t">What do you need?</label>
    <select id="t"><option>Web application</option><option>Mobile app</option><option>Integration or API</option><option>Automation</option><option>Not sure yet</option></select>
    <label for="m">About your project</label><textarea id="m" required></textarea>
    <button class="btn" type="submit">Send message</button>
    <div id="sent" role="status"></div>
  </form>
</div></section>
</main>

<footer><div class="wrap"><strong>norvance</strong><span>© 2026 Norvance Ltd. Custom software development.</span></div></footer>

<script>
document.getElementById('f').addEventListener('submit',function(ev){
  ev.preventDefault();
  var g=function(i){return document.getElementById(i).value},n=g('n'),e=g('e'),t=g('t'),m=g('m');
  window.location.href='mailto:hello@norvance.example?subject='+encodeURIComponent('Project enquiry: '+t+' ('+n+')')+'&body='+encodeURIComponent(m+'\n\n'+n+' ('+e+')');
  document.getElementById('sent').textContent='Opening your email app to send the message.';
});
</script>
</body>
</html>
