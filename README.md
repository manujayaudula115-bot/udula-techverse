<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="UDULA TECHVERSE – Explore Technology. Learn Something New. Computer tips, Arduino projects, robotics tutorials and tech knowledge by Udula Manujaya.">
<meta name="keywords" content="UDULA TECHVERSE, computer tips, Arduino, ESP32, robotics, technology, tutorials">
<meta name="author" content="Udula Manujaya">
<meta property="og:title" content="UDULA TECHVERSE">
<meta property="og:description" content="Explore Technology. Learn Something New.">
<meta property="og:type" content="website">
<title>UDULA TECHVERSE – Explore Technology. Learn Something New.</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#050b1a;
  --bg2:#0a142e;
  --bg3:#101c3d;
  --card:#0d1836;
  --electric:#00d4ff;
  --electric2:#4d9fff;
  --glow:rgba(0,212,255,.55);
  --white:#f4f8ff;
  --muted:#9fb0d0;
  --grad:linear-gradient(135deg,#00d4ff 0%,#4d9fff 50%,#7a5cff 100%);
  --radius:14px;
}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{
  font-family:'Inter',system-ui,sans-serif;
  background:var(--bg);
  color:var(--white);
  line-height:1.6;
  overflow-x:hidden;
}
h1,h2,h3,.logo-text{font-family:'Orbitron',sans-serif;}
img{max-width:100%;display:block;}
a{color:var(--electric);text-decoration:none;}
section{padding:90px 6vw;}
.container{max-width:1180px;margin:0 auto;}
.section-title{font-size:clamp(1.6rem,4vw,2.4rem);letter-spacing:1px;margin-bottom:8px;}
.section-title span{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent;}
.section-sub{color:var(--muted);max-width:640px;margin-bottom:40px;}
.center{text-align:center;}
.center .section-sub{margin-left:auto;margin-right:auto;}

/* ---------- NAVBAR ---------- */
header{
  position:fixed;top:0;left:0;right:0;z-index:1000;
  background:rgba(5,11,26,.82);
  backdrop-filter:blur(14px);
  border-bottom:1px solid rgba(0,212,255,.18);
  transition:.3s;
}
nav{
  max-width:1180px;margin:0 auto;padding:14px 20px;
  display:flex;align-items:center;justify-content:space-between;gap:16px;
}
.logo{display:flex;align-items:center;gap:10px;font-family:'Orbitron',sans-serif;font-weight:900;font-size:1.05rem;color:var(--white);letter-spacing:1px;}
.logo-badge{
  width:40px;height:40px;border-radius:10px;display:grid;place-items:center;
  background:var(--grad);font-size:1.15rem;color:#031022;font-weight:900;
  box-shadow:0 0 18px var(--glow);
}
.logo small{display:block;font-size:.58rem;color:var(--electric);letter-spacing:3px;font-weight:500;}
.nav-links{display:flex;align-items:center;gap:6px;list-style:none;}
.nav-links a{
  color:var(--muted);font-size:.9rem;font-weight:500;padding:8px 12px;border-radius:8px;transition:.25s;
}
.nav-links a:hover,.nav-links a.active{color:var(--white);background:rgba(0,212,255,.12);box-shadow:inset 0 0 0 1px rgba(0,212,255,.35);}
.btn{
  display:inline-flex;align-items:center;gap:8px;
  background:var(--grad);color:#031022;font-weight:700;
  padding:11px 22px;border-radius:10px;border:none;cursor:pointer;
  font-size:.92rem;transition:.25s;box-shadow:0 0 18px rgba(0,212,255,.35);
}
.btn:hover{transform:translateY(-2px);box-shadow:0 0 30px var(--glow);}
.btn-ghost{
  background:transparent;color:var(--electric);
  border:1px solid rgba(0,212,255,.5);box-shadow:0 0 12px rgba(0,212,255,.18);
}
.btn-ghost:hover{background:rgba(0,212,255,.1);}
.btn-yt{background:linear-gradient(135deg,#ff3b3b,#ff1f1f);color:#fff;box-shadow:0 0 18px rgba(255,59,59,.45);}
.hamburger{display:none;background:none;border:none;color:var(--electric);font-size:1.5rem;cursor:pointer;}

/* ---------- HERO ---------- */
.hero{
  min-height:100vh;display:flex;align-items:center;justify-content:center;text-align:center;
  position:relative;padding:140px 6vw 80px;
  background:
    radial-gradient(ellipse 60% 45% at 50% 0%,rgba(0,212,255,.16),transparent),
    radial-gradient(ellipse 40% 30% at 85% 80%,rgba(122,92,255,.14),transparent),
    var(--bg);
}
.hero::before{
  content:"";position:absolute;inset:0;pointer-events:none;
  background-image:linear-gradient(rgba(0,212,255,.05) 1px,transparent 1px),
                   linear-gradient(90deg,rgba(0,212,255,.05) 1px,transparent 1px);
  background-size:48px 48px;
  mask-image:radial-gradient(ellipse 70% 60% at 50% 40%,#000 30%,transparent 75%);
}
.hero-content{position:relative;max-width:840px;}
.hero-tag{
  display:inline-block;font-size:.8rem;letter-spacing:3px;color:var(--electric);
  border:1px solid rgba(0,212,255,.4);border-radius:999px;padding:7px 18px;margin-bottom:26px;
  background:rgba(0,212,255,.06);animation:fadeUp .8s ease both;
}
.hero h1{font-size:clamp(2.2rem,6.5vw,4.2rem);letter-spacing:2px;line-height:1.15;margin-bottom:18px;animation:fadeUp .8s .1s ease both;}
.hero h1 span{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent;}
.hero p.tagline{font-size:clamp(1rem,2.4vw,1.3rem);color:var(--muted);margin-bottom:36px;animation:fadeUp .8s .2s ease both;}
.hero-cta{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;animation:fadeUp .8s .3s ease both;}
.hero-stats{display:flex;gap:36px;justify-content:center;margin-top:52px;flex-wrap:wrap;animation:fadeUp .8s .4s ease both;}
.hero-stats div strong{font-family:'Orbitron',sans-serif;font-size:1.5rem;color:var(--electric);display:block;}
.hero-stats div span{font-size:.8rem;color:var(--muted);letter-spacing:1px;}
.scroll-hint{position:absolute;bottom:26px;left:50%;transform:translateX(-50%);color:var(--electric);font-size:1.5rem;animation:bounce 1.8s infinite;}
@keyframes bounce{0%,100%{transform:translate(-50%,0)}50%{transform:translate(-50%,10px)}}
@keyframes fadeUp{from{opacity:0;transform:translateY(26px)}to{opacity:1;transform:translateY(0)}}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-14px)}}

/* ---------- CARDS / GRID ---------- */
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:24px;}
.card{
  background:linear-gradient(180deg,var(--card),var(--bg2));
  border:1px solid rgba(0,212,255,.14);
  border-radius:var(--radius);padding:26px;
  transition:.3s;position:relative;overflow:hidden;
}
.card::after{
  content:"";position:absolute;inset:0;border-radius:var(--radius);
  background:radial-gradient(circle at 50% -20%,rgba(0,212,255,.14),transparent 60%);
  opacity:0;transition:.3s;pointer-events:none;
}
.card:hover{transform:translateY(-6px);border-color:rgba(0,212,255,.5);box-shadow:0 14px 40px rgba(0,212,255,.14);}
.card:hover::after{opacity:1;}
.card .icon{
  width:52px;height:52px;border-radius:12px;display:grid;place-items:center;font-size:1.5rem;
  background:rgba(0,212,255,.1);border:1px solid rgba(0,212,255,.35);margin-bottom:16px;
  box-shadow:0 0 14px rgba(0,212,255,.15);
}
.card h3{font-size:1.05rem;margin-bottom:8px;letter-spacing:.5px;}
.card p{color:var(--muted);font-size:.9rem;}
.card .read{display:inline-block;margin-top:14px;font-size:.85rem;font-weight:600;}
.badge{display:inline-block;font-size:.68rem;letter-spacing:1.5px;color:var(--electric);text-transform:uppercase;margin-bottom:10px;}
.date{color:var(--muted);font-size:.75rem;}

/* ---------- TIPS LIST ---------- */
.tip-list{list-style:none;margin-top:14px;}
.tip-list li{
  display:flex;gap:10px;align-items:flex-start;color:var(--muted);font-size:.88rem;margin-bottom:9px;
}
.tip-list li::before{content:"▸";color:var(--electric);font-weight:700;}

/* ---------- ARDUINO PROJECT ---------- */
.project-img{
  height:160px;border-radius:10px;margin-bottom:16px;
  background:linear-gradient(135deg,#0d1836,#12305c);
  border:1px solid rgba(0,212,255,.2);display:grid;place-items:center;font-size:2.4rem;
  position:relative;overflow:hidden;
}
.project-img::before{content:"";position:absolute;inset:0;background:radial-gradient(circle at 30% 20%,rgba(0,212,255,.2),transparent 55%);}
.components{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0;}
.chip{font-size:.72rem;background:rgba(0,212,255,.09);border:1px solid rgba(0,212,255,.3);border-radius:999px;padding:4px 11px;color:var(--muted);}
pre{
  background:#030817;border:1px solid rgba(0,212,255,.18);border-radius:10px;
  padding:14px 16px;overflow-x:auto;font-size:.78rem;color:#8be9ff;margin-top:12px;line-height:1.5;
}
code{font-family:'JetBrains Mono','Courier New',monospace;}
.view-toggle{display:flex;gap:10px;justify-content:center;margin-bottom:34px;flex-wrap:wrap;}
.view-toggle button{
  background:transparent;border:1px solid rgba(0,212,255,.35);color:var(--muted);
  padding:9px 20px;border-radius:999px;cursor:pointer;font-size:.85rem;font-weight:600;transition:.25s;
}
.view-toggle button.on,.view-toggle button:hover{color:var(--electric);border-color:var(--electric);box-shadow:0 0 14px rgba(0,212,255,.2);background:rgba(0,212,255,.07);}

/* ---------- YOUTUBE ---------- */
#youtube{background:linear-gradient(180deg,var(--bg),var(--bg2) 50%,var(--bg));}
.yt-banner{
  border-radius:var(--radius);padding:44px 34px;margin-bottom:40px;
  background:linear-gradient(120deg,#1a0505,#3d0d0d 45%,#160505);
  border:1px solid rgba(255,59,59,.35);display:flex;align-items:center;gap:24px;flex-wrap:wrap;
  box-shadow:0 0 34px rgba(255,59,59,.12);
}
.yt-banner .play{
  width:74px;height:74px;min-width:74px;border-radius:50%;display:grid;place-items:center;font-size:1.8rem;
  background:#ff1f1f;color:#fff;box-shadow:0 0 26px rgba(255,31,31,.55);animation:float 4s ease-in-out infinite;
}
.yt-banner h3{color:#fff;font-size:1.3rem;}
.yt-banner p{color:#f0a8a8;font-size:.9rem;margin:6px 0 14px;}
.video-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:24px;}
.video-card{background:var(--card);border:1px solid rgba(0,212,255,.14);border-radius:var(--radius);overflow:hidden;transition:.3s;}
.video-card:hover{transform:translateY(-5px);box-shadow:0 12px 34px rgba(0,212,255,.15);border-color:rgba(0,212,255,.45);}
.thumb{
  aspect-ratio:16/9;display:grid;place-items:center;font-size:2.6rem;position:relative;
  background:linear-gradient(135deg,#0e1e42,#081128);border-bottom:1px solid rgba(0,212,255,.15);
}
.thumb .dur{position:absolute;bottom:10px;right:10px;background:rgba(0,0,0,.75);font-size:.7rem;padding:3px 8px;border-radius:6px;color:var(--white);}
.video-card .vbody{padding:16px 18px;}
.video-card h4{font-size:.95rem;margin-bottom:6px;}
.video-card p{color:var(--muted);font-size:.8rem;}
.embed-wrap{margin-top:40px;border-radius:var(--radius);overflow:hidden;border:1px solid rgba(0,212,255,.25);box-shadow:0 0 34px rgba(0,212,255,.1);}
.embed-wrap iframe{width:100%;aspect-ratio:16/9;border:0;display:block;}

/* ---------- ABOUT ---------- */
.about-wrap{display:grid;grid-template-columns:1fr 1.4fr;gap:44px;align-items:center;}
.avatar{
  width:100%;max-width:320px;aspect-ratio:1;border-radius:20px;margin:0 auto;
  background:linear-gradient(135deg,#0d1836,#123a6b);border:1px solid rgba(0,212,255,.3);
  display:grid;place-items:center;font-size:4.5rem;box-shadow:0 0 40px rgba(0,212,255,.16);
}
.about-wrap p{color:var(--muted);margin-bottom:16px;}
.about-facts{display:flex;gap:12px;flex-wrap:wrap;margin-top:8px;}

/* ---------- CONTACT ---------- */
#contact{background:linear-gradient(180deg,var(--bg),var(--bg2));}
.contact-wrap{display:grid;grid-template-columns:1fr 1.2fr;gap:40px;}
.contact-info .info-item{display:flex;gap:14px;align-items:center;margin-bottom:20px;color:var(--muted);font-size:.92rem;}
.contact-info .info-item .ico{width:44px;height:44px;min-width:44px;border-radius:12px;display:grid;place-items:center;font-size:1.2rem;background:rgba(0,212,255,.1);border:1px solid rgba(0,212,255,.3);}
.socials{display:flex;gap:12px;margin-top:22px;flex-wrap:wrap;}
.socials a{
  width:46px;height:46px;border-radius:12px;display:grid;place-items:center;font-size:1.15rem;
  border:1px solid rgba(0,212,255,.3);background:rgba(0,212,255,.06);transition:.25s;
}
.socials a:hover{background:var(--grad);color:#031022;transform:translateY(-3px);box-shadow:0 0 20px var(--glow);}
form{display:grid;gap:16px;}
.field{display:grid;gap:6px;}
label{font-size:.82rem;font-weight:600;letter-spacing:.5px;color:var(--muted);}
input,textarea{
  background:#081128;border:1px solid rgba(0,212,255,.22);border-radius:10px;
  padding:13px 15px;color:var(--white);font-size:.92rem;font-family:inherit;transition:.25s;width:100%;
}
input:focus,textarea:focus{outline:none;border-color:var(--electric);box-shadow:0 0 16px rgba(0,212,255,.25);}
.form-msg{font-size:.85rem;color:var(--electric);min-height:1.2em;}

/* ---------- FOOTER ---------- */
footer{border-top:1px solid rgba(0,212,255,.15);background:#03081a;padding:56px 6vw 26px;}
.footer-grid{max-width:1180px;margin:0 auto;display:grid;grid-template-columns:1.4fr 1fr 1fr 1.2fr;gap:34px;}
footer h4{font-size:.95rem;letter-spacing:1px;margin-bottom:16px;color:var(--white);}
footer p,footer a{color:var(--muted);font-size:.86rem;}
footer ul{list-style:none;}
footer li{margin-bottom:9px;}
footer a:hover{color:var(--electric);}
.footer-bottom{max-width:1180px;margin:38px auto 0;padding-top:20px;border-top:1px solid rgba(255,255,255,.06);text-align:center;color:var(--muted);font-size:.8rem;}

/* ---------- REVEAL ANIMATION ---------- */
.reveal{opacity:0;transform:translateY(28px);transition:.7s ease;}
.reveal.visible{opacity:1;transform:translateY(0);}

/* ---------- RESPONSIVE ---------- */
@media(max-width:960px){
  .about-wrap,.contact-wrap{grid-template-columns:1fr;}
  .footer-grid{grid-template-columns:1fr 1fr;}
}
@media(max-width:720px){
  .hamburger{display:block;}
  .nav-links{
    position:fixed;top:68px;right:0;left:0;
    flex-direction:column;align-items:stretch;gap:4px;
    background:rgba(5,11,26,.98);border-bottom:1px solid rgba(0,212,255,.25);
    padding:16px 20px 22px;transform:translateY(-140%);transition:.35s;
  }
  .nav-links.open{transform:translateY(0);}
  .nav-links a{display:block;padding:12px 14px;}
  section{padding:64px 5vw;}
  .footer-grid{grid-template-columns:1fr;}
}
</style>
<base target="_blank">
</head>
<body>

<!-- ================= NAVBAR ================= -->
<header id="header">
  <nav>
    <a class="logo" href="#home">
      <span class="logo-badge">U</span>
      <span class="logo-text">UDULA TECHVERSE<small>TECHNOLOGY</small></span>
    </a>
    <button class="hamburger" id="hamburger" aria-label="Menu">☰</button>
    <ul class="nav-links" id="navLinks">
      <li><a href="#home" class="active">Home</a></li>
      <li><a href="#articles">Articles</a></li>
      <li><a href="#tips">Computer Tips</a></li>
      <li><a href="#arduino">Arduino &amp; Robotics</a></li>
      <li><a href="#youtube">YouTube</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#contact">Contact</a></li>
      <li><a class="btn btn-yt" href="https://www.youtube.com/channel/UCGb9aclkjkZDM72ixHdOsBA" target="_blank" rel="noopener">▶ Subscribe</a></li>
    </ul>
  </nav>
</header>

<!-- ================= HERO ================= -->
<section class="hero" id="home">
  <div class="hero-content">
    <span class="hero-tag">WELCOME TO UDULA TECHVERSE</span>
    <h1>Explore <span>Technology.</span><br>Learn Something <span>New.</span></h1>
    <p class="tagline">Your gateway to computer tips, Arduino projects, robotics tutorials and the future of tech — explained simply.</p>
    <div class="hero-cta">
      <a href="#articles" class="btn">🚀 Explore Articles</a>
      <a href="#arduino" class="btn btn-ghost">⚡ Arduino Projects</a>
      <a href="https://www.youtube.com/channel/UCGb9aclkjkZDM72ixHdOsBA" target="_blank" rel="noopener" class="btn btn-yt">▶ YouTube Channel</a>
    </div>
    <div class="hero-stats">
      <div><strong>50+</strong><span>TUTORIALS</span></div>
      <div><strong>20+</strong><span>ARDUINO PROJECTS</span></div>
      <div><strong>100%</strong><span>FREE KNOWLEDGE</span></div>
    </div>
  </div>
  <div class="scroll-hint">⌄</div>
</section>

<!-- ================= FEATURED ARTICLES ================= -->
<section id="articles">
  <div class="container">
    <h2 class="section-title reveal">Featured <span>Articles</span></h2>
    <p class="section-sub reveal">Latest updates and hand-picked guides from the UDULA TECHVERSE lab.</p>
    <div class="grid">
      <article class="card reveal">
        <span class="badge">Windows 11</span>
        <h3>10 Hidden Windows 11 Features You Should Use</h3>
        <p class="date">Dec 18, 2026 · 6 min read</p>
        <p>From Snap Layouts to virtual desktops — unlock the full power of Windows 11 with these pro tips.</p>
        <a class="read" href="#tips">Read article →</a>
      </article>
      <article class="card reveal">
        <span class="badge">Arduino</span>
        <h3>Build a Smart Plant Watering System with ESP32</h3>
        <p class="date">Dec 15, 2026 · 8 min read</p>
        <p>Automate your garden using a soil moisture sensor, relay module and the Blynk IoT platform.</p>
        <a class="read" href="#arduino">Read article →</a>
      </article>
      <article class="card reveal">
        <span class="badge">Robotics</span>
        <h3>Obstacle Avoiding Robot — Complete Build Guide</h3>
        <p class="date">Dec 10, 2026 · 10 min read</p>
        <p>Step-by-step tutorial with circuit diagram, required components and full Arduino code.</p>
        <a class="read" href="#arduino">Read article →</a>
      </article>
    </div>
  </div>
</section>

<!-- ================= CATEGORIES ================= -->
<section id="categories" style="padding-top:0;">
  <div class="container">
    <h2 class="section-title reveal center">Explore <span>Categories</span></h2>
    <p class="section-sub reveal center">Pick a topic and start learning something new today.</p>
    <div class="grid">
      <a href="#tips" class="card reveal"><div class="icon">💻</div><h3>Computer Tips</h3><p>Windows tricks, speed optimization, shortcuts and troubleshooting.</p></a>
      <a href="#arduino" class="card reveal"><div class="icon">🤖</div><h3>Arduino &amp; Robotics</h3><p>Hands-on electronics, sensors, smart home and DIY projects.</p></a>
      <a href="#youtube" class="card reveal"><div class="icon">▶️</div><h3>Video Tutorials</h3><p>Watch step-by-step build videos on the UDULA TECHVERSE channel.</p></a>
      <a href="#about" class="card reveal"><div class="icon">🧠</div><h3>Tech Knowledge</h3><p>Interesting concepts, explained simply for everyone.</p></a>
    </div>
  </div>
</section>

<!-- ================= COMPUTER TIPS ================= -->
<section id="tips" style="background:var(--bg2);">
  <div class="container">
    <h2 class="section-title reveal">Computer Tips <span>&amp; Tricks</span></h2>
    <p class="section-sub reveal">Practical tutorials to make your PC faster, smarter and easier to use.</p>
    <div class="grid">
      <div class="card reveal"><div class="icon">🪟</div><h3>Windows 10 &amp; 11 Tips</h3>
        <ul class="tip-list">
          <li>Master Snap Layouts &amp; virtual desktops</li>
          <li>God Mode folder unlock</li>
          <li>Hidden Start menu shortcuts</li>
        </ul><a class="read" href="#contact">Request a tutorial →</a></div>
      <div class="card reveal"><div class="icon">⚡</div><h3>Speed Optimization</h3>
        <ul class="tip-list">
          <li>Disable startup programs</li>
          <li>Clean temp files safely</li>
          <li>SSD vs HDD performance tips</li>
        </ul><a class="read" href="#contact">Request a tutorial →</a></div>
      <div class="card reveal"><div class="icon">🛠️</div><h3>Software Tutorials</h3>
        <ul class="tip-list">
          <li>Free essential apps for every PC</li>
          <li>MS Office power tricks</li>
          <li>Video &amp; photo editing basics</li>
        </ul><a class="read" href="#contact">Request a tutorial →</a></div>
      <div class="card reveal"><div class="icon">🔧</div><h3>Troubleshooting</h3>
        <ul class="tip-list">
          <li>Fix slow boot &amp; blue screens</li>
          <li>Network &amp; Wi-Fi problem solving</li>
          <li>Common error fixes</li>
        </ul><a class="read" href="#contact">Request a tutorial →</a></div>
      <div class="card reveal"><div class="icon">⌨️</div><h3>Keyboard Shortcuts</h3>
        <ul class="tip-list">
          <li>20 shortcuts that save hours</li>
          <li>Windows + browser combos</li>
          <li>Excel hotkey cheat sheet</li>
        </ul><a class="read" href="#contact">Request a tutorial →</a></div>
      <div class="card reveal"><div class="icon">🧰</div><h3>PC Maintenance</h3>
        <ul class="tip-list">
          <li>Monthly cleanup checklist</li>
          <li>Safe dust cleaning guide</li>
          <li>Backup strategies that work</li>
        </ul><a class="read" href="#contact">Request a tutorial →</a></div>
      <div class="card reveal" style="grid-column:1/-1;"><div class="icon">🌐</div><h3>Useful Websites &amp; Applications</h3>
        <p>A curated list of free, safe and genuinely useful websites and apps — updated regularly. From PDF tools to AI helpers and file converters.</p>
        <a class="read" href="#contact">Suggest a tool →</a></div>
    </div>
  </div>
</section>

<!-- ================= ARDUINO & ROBOTICS ================= -->
<section id="arduino">
  <div class="container">
    <h2 class="section-title reveal">Arduino <span>&amp; Robotics</span></h2>
    <p class="section-sub reveal">Hands-on electronics projects with full component lists, circuit guidance and ready-to-upload code.</p>
    <div class="view-toggle reveal">
      <button class="on" data-filter="all">All Projects</button>
      <button data-filter="arduino">Arduino</button>
      <button data-filter="esp32">ESP32 / IoT</button>
      <button data-filter="robot">Robotics</button>
      <button data-filter="smarthome">Smart Home</button>
    </div>
    <div class="grid" id="projectGrid">
      <div class="card reveal" data-cat="arduino">
        <div class="project-img">🚨</div>
        <span class="badge">Arduino · Beginner</span>
        <h3>Motion Alarm with PIR Sensor</h3>
        <p>Detect movement and trigger a buzzer + LED. Perfect first Arduino project.</p>
        <div class="components"><span class="chip">Arduino Uno</span><span class="chip">PIR HC-SR501</span><span class="chip">Buzzer</span><span class="chip">LED + 220Ω</span></div>
<pre><code>int pir = 2, buzzer = 8;
void setup() {
  pinMode(pir, INPUT);
  pinMode(buzzer, OUTPUT);
}
void loop() {
  if (digitalRead(pir) == HIGH) {
    digitalWrite(buzzer, HIGH);
    delay(500);
    digitalWrite(buzzer, LOW);
  }
}</code></pre>
      </div>
      <div class="card reveal" data-cat="esp32 smarthome">
        <div class="project-img">🌱</div>
        <span class="badge">ESP32 · IoT</span>
        <h3>Smart Plant Watering System</h3>
        <p>Monitors soil moisture and waters automatically. Control it from your phone via Blynk.</p>
        <div class="components"><span class="chip">ESP32</span><span class="chip">Soil Sensor</span><span class="chip">Relay + Pump</span><span class="chip">Blynk IoT</span></div>
<pre><code>#define BLYNK_PRINT Serial
#include &lt;WiFi.h&gt;
#include &lt;BlynkSimpleEsp32.h&gt;

const int sensorPin = 34, pumpPin = 26;
void setup() {
  pinMode(pumpPin, OUTPUT);
  Blynk.begin("AUTH_TOKEN", "SSID", "PASSWORD");
}
void loop() {
  int moisture = analogRead(sensorPin);
  if (moisture &gt; 2500) digitalWrite(pumpPin, HIGH);
  else digitalWrite(pumpPin, LOW);
  Blynk.virtualWrite(V0, moisture);
  Blynk.run();
  delay(1000);
}</code></pre>
      </div>
      <div class="card reveal" data-cat="robot">
        <div class="project-img">🤖</div>
        <span class="badge">Robotics · Intermediate</span>
        <h3>Obstacle Avoiding Robot</h3>
        <p>Ultrasonic sensor scans ahead; the robot steers around anything in its path.</p>
        <div class="components"><span class="chip">Arduino Uno</span><span class="chip">HC-SR04</span><span class="chip">L298N Driver</span><span class="chip">4× DC Motors</span><span class="chip">Chassis</span></div>
<pre><code>#define TRIG 9
#define ECHO 10
int distance() {
  digitalWrite(TRIG, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH); delayMicroseconds(10);
  return pulseIn(ECHO, HIGH) * 0.034 / 2;
}
void loop() {
  if (distance() &lt; 20) {   // obstacle!
    stopMotors();
    turnRight();
  } else {
    moveForward();
  }
}</code></pre>
      </div>
      <div class="card reveal" data-cat="arduino">
        <div class="project-img">🌡️</div>
        <span class="badge">Arduino · Sensors</span>
        <h3>Temperature &amp; Humidity Monitor</h3>
        <p>Read DHT11 data and display it on an LCD 1602 with I²C backpack.</p>
        <div class="components"><span class="chip">Arduino Nano</span><span class="chip">DHT11</span><span class="chip">LCD 1602 I²C</span><span class="chip">10kΩ Resistor</span></div>
<pre><code>#include &lt;DHT.h&gt;
#include &lt;LiquidCrystal_I2C.h&gt;
DHT dht(2, DHT11);
LiquidCrystal_I2C lcd(0x27, 16, 2);
void loop() {
  lcd.setCursor(0,0);
  lcd.print("Temp: " + String(dht.readTemperature()) + "C");
  lcd.setCursor(0,1);
  lcd.print("Hum : " + String(dht.readHumidity()) + "%");
  delay(2000);
}</code></pre>
      </div>
      <div class="card reveal" data-cat="esp32 smarthome">
        <div class="project-img">💡</div>
        <span class="badge">ESP32 · Smart Home</span>
        <h3>Wi-Fi Smart Light Switch</h3>
        <p>Control your room lights from anywhere using a relay and a simple web server.</p>
        <div class="components"><span class="chip">ESP32</span><span class="chip">1-Channel Relay</span><span class="chip">Push Button</span><span class="chip">Bulb + Holder</span></div>
<pre><code>#include &lt;WiFi.h&gt;
WebServer server(80);
const int relay = 26;
void handleRoot() {
  server.send(200, "text/html",
    "&lt;a href='/on'&gt;ON&lt;/a&gt; &lt;a href='/off'&gt;OFF&lt;/a&gt;");
}
void setup() {
  pinMode(relay, OUTPUT);
  WiFi.begin("SSID", "PASSWORD");
  server.on("/", handleRoot);
  server.on("/on",  [](){ digitalWrite(relay, LOW);  handleRoot(); });
  server.on("/off", [](){ digitalWrite(relay, HIGH); handleRoot(); });
  server.begin();
}
void loop() { server.handleClient(); }</code></pre>
      </div>
      <div class="card reveal" data-cat="robot arduino">
        <div class="project-img">🦾</div>
        <span class="badge">Robotics · DIY</span>
        <h3>Bluetooth Controlled Robot Arm</h3>
        <p>Build a 4-DOF arm and drive it with servo motors from an Android app via HC-05.</p>
        <div class="components"><span class="chip">Arduino Uno</span><span class="chip">HC-05 Bluetooth</span><span class="chip">4× SG90 Servos</span><span class="chip">Acrylic Arm Kit</span></div>
<pre><code>#include &lt;Servo.h&gt;
Servo base, shoulder, grip;
void setup() {
  base.attach(9); shoulder.attach(10); grip.attach(11);
  Serial.begin(9600);   // HC-05 on pins 0/1
}
void loop() {
  if (Serial.available()) {
    char cmd = Serial.read();
    if (cmd == 'O') grip.write(90);     // open
    if (cmd == 'C') grip.write(0);      // close
    if (cmd == 'L') base.write(45);     // left
    if (cmd == 'R') base.write(135);    // right
  }
}</code></pre>
      </div>
    </div>
    <p class="section-sub reveal" style="margin-top:30px;text-align:center;">More projects — sensors &amp; modules guides, full circuit diagrams and programming tutorials — coming soon on the channel.</p>
  </div>
</section>

<!-- ================= YOUTUBE ================= -->
<section id="youtube">
  <div class="container">
    <h2 class="section-title reveal center">My <span>YouTube Channel</span></h2>
    <p class="section-sub reveal center">Watch every project built live, step by step, in Sinhala &amp; English.</p>
    <div class="yt-banner reveal">
      <div class="play">▶</div>
      <div>
        <h3>UDULA TECHVERSE on YouTube</h3>
        <p>Arduino builds · PC tips · Robotics · Smart home projects — new videos every week. Hit subscribe and turn on the bell 🔔 so you never miss a build!</p>
        <a class="btn btn-yt" href="https://www.youtube.com/channel/UCGb9aclkjkZDM72ixHdOsBA" target="_blank" rel="noopener">▶ Subscribe Now</a>
      </div>
    </div>
    <div class="video-grid">
      <div class="video-card reveal"><div class="thumb">🚨<span class="dur">08:24</span></div><div class="vbody"><h4>Arduino Motion Alarm — Full Build</h4><p>PIR sensor + buzzer alarm with wiring diagram explained.</p></div></div>
      <div class="video-card reveal"><div class="thumb">🌱<span class="dur">12:47</span></div><div class="vbody"><h4>ESP32 Auto Plant Watering</h4><p>IoT smart garden with Blynk app control.</p></div></div>
      <div class="video-card reveal"><div class="thumb">🤖<span class="dur">15:03</span></div><div class="vbody"><h4>Obstacle Avoiding Robot</h4><p>Complete chassis build, code and testing.</p></div></div>
      <div class="video-card reveal"><div class="thumb">💡<span class="dur">09:36</span></div><div class="vbody"><h4>Wi-Fi Smart Light with ESP32</h4><p>Control your lights from your phone — no cloud needed.</p></div></div>
      <div class="video-card reveal"><div class="thumb">💻<span class="dur">07:12</span></div><div class="vbody"><h4>Make Windows 11 Faster</h4><p>10 settings that instantly speed up your PC.</p></div></div>
      <div class="video-card reveal"><div class="thumb">🦾<span class="dur">14:20</span></div><div class="vbody"><h4>Bluetooth Robot Arm</h4><p>4-servo arm controlled from an Android app.</p></div></div>
    </div>
    <div class="embed-wrap reveal">
      <iframe src="https://www.youtube.com/embed/videoseries?list=UUGb9aclkjkZDM72ixHdOsBA" title="UDULA TECHVERSE latest videos" loading="lazy" allowfullscreen></iframe>
    </div>
  </div>
</section>

<!-- ================= ABOUT ================= -->
<section id="about" style="background:var(--bg2);">
  <div class="container">
    <h2 class="section-title reveal center">About <span>Me</span></h2>
    <p class="section-sub reveal center">The person behind UDULA TECHVERSE.</p>
    <div class="about-wrap">
      <div class="avatar reveal">👨‍💻</div>
      <div class="reveal">
        <h3 style="margin-bottom:14px;letter-spacing:1px;">Hi, I'm <span style="background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent;">Udula Manujaya</span></h3>
        <p>UDULA TECHVERSE is a technology platform dedicated to sharing computer tips, Arduino projects, robotics tutorials and interesting technology knowledge.</p>
        <p>I believe technology should be fun and accessible to everyone. Whether you're a student, hobbyist or curious beginner, my goal is to help you learn something new with every visit — through clear written guides and hands-on video builds.</p>
        <div class="about-facts">
          <span class="chip">💻 Computer Tips</span>
          <span class="chip">⚡ Arduino &amp; ESP32</span>
          <span class="chip">🤖 Robotics</span>
          <span class="chip">🏠 Smart Home</span>
          <span class="chip">📺 YouTube Creator</span>
        </div>
        <a class="btn" style="margin-top:22px;" href="#contact">Get in Touch →</a>
      </div>
    </div>
  </div>
</section>

<!-- ================= CONTACT ================= -->
<section id="contact">
  <div class="container">
    <h2 class="section-title reveal center">Contact <span>Me</span></h2>
    <p class="section-sub reveal center">Questions, project ideas or collaboration? Send a message — I reply to every one.</p>
    <div class="contact-wrap">
      <div class="contact-info reveal">
        <div class="info-item"><span class="ico">▶️</span><div><strong style="color:var(--white);">YouTube</strong><br><a href="https://www.youtube.com/channel/UCGb9aclkjkZDM72ixHdOsBA" target="_blank" rel="noopener">youtube.com/channel/UCGb9aclkjkZDM72ixHdOsBA</a></div></div>
        <div class="info-item"><span class="ico">💬</span><div><strong style="color:var(--white);">WhatsApp Channel</strong><br><a href="https://whatsapp.com/channel/0029Vb7dRy92UPBGDBG6hh38" target="_blank" rel="noopener">Join the WhatsApp channel</a></div></div>
        <div class="info-item"><span class="ico">✉️</span><div><strong style="color:var(--white);">Email</strong><br><a href="mailto:manujayaudula115@gmail.com">manujayaudula115@gmail.com</a></div></div>
        <div class="socials">
          <a href="https://www.youtube.com/channel/UCGb9aclkjkZDM72ixHdOsBA" target="_blank" rel="noopener" aria-label="YouTube">▶</a>
          <a href="https://wa.me/94700000000" target="_blank" rel="noopener" aria-label="WhatsApp">💬</a>
          <a href="https://facebook.com/UdulaTechverse" target="_blank" rel="noopener" aria-label="Facebook">f</a>
          <a href="https://instagram.com/UdulaTechverse" target="_blank" rel="noopener" aria-label="Instagram">◎</a>
          <a href="https://tiktok.com/@UdulaTechverse" target="_blank" rel="noopener" aria-label="TikTok">♪</a>
          <a href="https://github.com/UdulaTechverse" target="_blank" rel="noopener" aria-label="GitHub">⌥</a>
        </div>
      </div>
      <form id="contactForm" class="reveal" novalidate>
        <div class="field"><label for="name">Your Name</label><input id="name" type="text" placeholder="John Doe" required></div>
        <div class="field"><label for="email">Email Address</label><input id="email" type="email" placeholder="you@example.com" required></div>
        <div class="field"><label for="subject">Subject</label><input id="subject" type="text" placeholder="Arduino project question…"></div>
        <div class="field"><label for="message">Message</label><textarea id="message" rows="5" placeholder="Hi Udula, I need help with…" required></textarea></div>
        <button class="btn" type="submit">🚀 Send Message</button>
        <p class="form-msg" id="formMsg"></p>
      </form>
    </div>
  </div>
</section>

<!-- ================= FOOTER ================= -->
<footer>
  <div class="footer-grid">
    <div>
      <a class="logo" href="#home" style="margin-bottom:14px;display:inline-flex;">
        <span class="logo-badge">U</span>
        <span class="logo-text">UDULA TECHVERSE<small>TECHNOLOGY</small></span>
      </a>
      <p>Explore Technology. Learn Something New. A platform for computer tips, Arduino projects, robotics tutorials and tech knowledge.</p>
    </div>
    <div>
      <h4>Explore</h4>
      <ul>
        <li><a href="#articles">Featured Articles</a></li>
        <li><a href="#tips">Computer Tips</a></li>
        <li><a href="#arduino">Arduino &amp; Robotics</a></li>
        <li><a href="#youtube">YouTube Channel</a></li>
      </ul>
    </div>
    <div>
      <h4>Company</h4>
      <ul>
        <li><a href="#about">About Me</a></li>
        <li><a href="#contact">Contact</a></li>
        <li><a href="#categories">Categories</a></li>
      </ul>
    </div>
    <div>
      <h4>Follow UDULA TECHVERSE</h4>
      <p>Subscribe for weekly tech tutorials and project updates.</p>
      <a class="btn btn-yt" style="margin-top:14px;" href="https://www.youtube.com/channel/UCGb9aclkjkZDM72ixHdOsBA" target="_blank" rel="noopener">▶ Subscribe on YouTube</a>
    </div>
  </div>
  <div class="footer-bottom">© 2026 UDULA TECHVERSE · Created by Udula Manujaya · Explore Technology. Learn Something New.</div>
</footer>

<script>
// ---------- Mobile menu ----------
const hamburger = document.getElementById('hamburger');
const navLinks  = document.getElementById('navLinks');
hamburger.addEventListener('click', () => navLinks.classList.toggle('open'));
navLinks.querySelectorAll('a').forEach(a =>
  a.addEventListener('click', () => navLinks.classList.remove('open'))
);

// ---------- Scroll spy ----------
const sections = document.querySelectorAll('section[id]');
const navAs = document.querySelectorAll('.nav-links a');
window.addEventListener('scroll', () => {
  const y = window.scrollY + 120;
  sections.forEach(s => {
    if (y >= s.offsetTop && y < s.offsetTop + s.offsetHeight) {
      navAs.forEach(a => a.classList.toggle('active', a.getAttribute('href') === '#' + s.id));
    }
  });
});

// ---------- Reveal on scroll ----------
const io = new IntersectionObserver(entries => {
  entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); } });
}, { threshold: 0.12 });
document.querySelectorAll('.reveal').forEach(el => io.observe(el));

// ---------- Project filter ----------
document.querySelectorAll('.view-toggle button').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.view-toggle button').forEach(b => b.classList.remove('on'));
    btn.classList.add('on');
    const f = btn.dataset.filter;
    document.querySelectorAll('#projectGrid .card').forEach(card => {
      const show = f === 'all' || (card.dataset.cat || '').split(' ').includes(f);
      card.style.display = show ? '' : 'none';
    });
  });
});

// ---------- Contact form (opens user's email client) ----------
document.getElementById('contactForm').addEventListener('submit', e => {
  e.preventDefault();
  const name = document.getElementById('name').value.trim();
  const email = document.getElementById('email').value.trim();
  const subject = document.getElementById('subject').value.trim() || 'Website Message';
  const message = document.getElementById('message').value.trim();
  const msg = document.getElementById('formMsg');
  if (!name || !email || !message) {
    msg.textContent = '⚠️ Please fill in your name, email and message.';
    return;
  }
  msg.textContent = '✅ Opening your email app to send the message…';
  const body = `Name: ${name}\nEmail: ${email}\n\n${message}`;
  window.location.href =
    `mailto:manujayaudula115@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
});
</script>
</body>
</html>
