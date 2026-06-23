<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Luduvino João — Sales & Marketing</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300..900&family=Inter:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap');

  :root{
    --black:#0A0A0A;
    --black-2:#141414;
    --black-3:#1C1C1C;
    --gold:#C2A36B;
    --gold-bright:#D9BE85;
    --gold-soft:rgba(194,163,107,0.14);
    --ivory:#F2EEE6;
    --muted:rgba(242,238,230,0.62);
    --line: rgba(242,238,230,0.10);
    --line-strong: rgba(242,238,230,0.18);
  }

  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--black);
    color:var(--ivory);
    font-family:'Inter',sans-serif;
    -webkit-font-smoothing:antialiased;
  }
  ::selection{background:var(--gold); color:var(--black);}
  svg{display:block;}

  .wrap{max-width:1100px; margin:0 auto; padding:0 32px;}
  a{color:inherit; text-decoration:none;}

  /* ---------- LOGO MARK ---------- */
  .logo-mark{
    display:flex;
    align-items:center;
    gap:10px;
  }
  .logo-glyph{
    font-family:'Fraunces', serif;
    font-weight:500;
    font-size:26px;
    line-height:0.8;
    color:var(--gold);
    letter-spacing:-0.02em;
    position:relative;
  }
  .logo-glyph .accent{
    position:relative;
    top:-2px;
  }
  .logo-text{
    display:flex;
    flex-direction:column;
    line-height:1.05;
  }
  .logo-text .nm{
    font-family:'Inter', sans-serif;
    font-weight:500;
    font-size:13px;
    letter-spacing:0.18em;
    color:var(--ivory);
  }
  .logo-text .tag{
    font-family:'Inter', sans-serif;
    font-size:9px;
    letter-spacing:0.14em;
    color:var(--muted);
    margin-top:3px;
  }

  /* ---------- NAV ---------- */
  nav{
    position:sticky; top:0; z-index:50;
    background:rgba(10,10,10,0.85);
    backdrop-filter:blur(10px);
    border-bottom:1px solid var(--line);
  }
  nav .wrap{
    display:flex; align-items:center; justify-content:space-between;
    padding:14px 32px;
  }
  .nav-links{display:flex; gap:28px; font-size:13px; font-weight:500;}
  .nav-links a{
    color:var(--muted);
    transition:color .2s;
  }
  .nav-links a:hover{color:var(--ivory);}
  .nav-cta{
    display:inline-flex; align-items:center; gap:8px;
    background:var(--gold);
    color:var(--black);
    font-size:13px;
    font-weight:600;
    padding:9px 18px;
    border-radius:999px;
    transition:transform .2s, box-shadow .2s;
  }
  .nav-cta:hover{transform:translateY(-1px); box-shadow:0 8px 20px rgba(194,163,107,0.35);}

  @media (max-width:760px){
    .nav-links{display:none;}
  }

  /* ---------- HERO ---------- */
  header.hero{
    background:
      radial-gradient(circle at 78% 8%, rgba(194,163,107,0.16), transparent 45%),
      radial-gradient(circle at 8% 90%, rgba(194,163,107,0.08), transparent 50%),
      var(--black);
    padding:30px 0 0;
    position:relative;
    overflow:hidden;
  }
  .hero-watermark{
    position:absolute;
    right:-4%;
    top:0;
    bottom:0;
    width:46%;
    background:linear-gradient(160deg, rgba(255,255,255,0.025), rgba(255,255,255,0.06));
    clip-path:polygon(28% 0, 100% 0, 100% 100%, 0% 100%);
    pointer-events:none;
  }
  .hero-inner{
    position:relative; z-index:1;
    display:grid;
    grid-template-columns:1.25fr 0.75fr;
    gap:40px;
    align-items:center;
    padding:64px 0 64px;
  }

  .eyebrow{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    letter-spacing:0.18em;
    text-transform:uppercase;
    color:var(--gold);
    margin-bottom:24px;
    display:flex;
    align-items:center;
    gap:10px;
  }
  .eyebrow .dot{width:6px;height:6px;border-radius:50%;background:var(--gold); box-shadow:0 0 0 4px var(--gold-soft);}

  h1.name{
    font-family:'Fraunces', serif;
    font-weight:500;
    font-size:clamp(38px, 5.6vw, 64px);
    line-height:1.04;
    letter-spacing:-0.01em;
    text-transform:uppercase;
  }
  h1.name .line-gold{color:var(--gold);}

  .role-line{
    margin-top:22px;
    font-size:13px;
    letter-spacing:0.18em;
    text-transform:uppercase;
    color:var(--muted);
    display:flex;
    align-items:center;
    gap:14px;
  }
  .role-line .sep{color:var(--gold);}

  .hero-summary{
    margin-top:28px;
    max-width:540px;
    font-size:16px;
    line-height:1.75;
    color:var(--muted);
  }

  .hero-buttons{
    margin-top:38px;
    display:flex;
    gap:14px;
    flex-wrap:wrap;
  }
  .btn{
    display:inline-flex;
    align-items:center;
    gap:9px;
    font-size:14px;
    font-weight:600;
    padding:13px 24px;
    border-radius:999px;
    transition:transform .2s ease, box-shadow .2s ease, background .2s ease, color .2s ease, border-color .2s ease;
    cursor:pointer;
    border:1px solid transparent;
  }
  .btn svg{width:16px; height:16px;}
  .btn-primary{
    background:var(--gold);
    color:var(--black);
  }
  .btn-primary:hover{transform:translateY(-2px); box-shadow:0 10px 24px rgba(194,163,107,0.35); background:var(--gold-bright);}
  .btn-ghost{
    background:rgba(242,238,230,0.04);
    color:var(--ivory);
    border-color:var(--line-strong);
  }
  .btn-ghost:hover{background:rgba(242,238,230,0.08); border-color:var(--gold); transform:translateY(-2px);}

  .hero-photo-wrap{
    position:relative;
    justify-self:center;
  }
  .hero-photo{
    width:280px;
    height:280px;
    border-radius:8px;
    overflow:hidden;
    border:1px solid var(--line-strong);
    box-shadow:0 30px 70px -20px rgba(0,0,0,0.8);
    position:relative;
  }
  .hero-photo img{
    width:100%; height:100%;
    object-fit:cover;
    display:block;
  }
  .hero-photo-ring{
    position:absolute;
    inset:-14px;
    border:1px solid rgba(194,163,107,0.45);
    border-radius:14px;
    pointer-events:none;
  }
  .hero-badge{
    position:absolute;
    bottom:-20px;
    left:-20px;
    background:var(--black-2);
    border:1px solid var(--line-strong);
    color:var(--ivory);
    border-radius:10px;
    padding:13px 17px;
    box-shadow:0 16px 30px -10px rgba(0,0,0,0.7);
    display:flex;
    align-items:center;
    gap:11px;
    min-width:175px;
  }
  .hero-badge .ico{
    width:32px; height:32px;
    border-radius:7px;
    background:var(--gold-soft);
    display:flex; align-items:center; justify-content:center;
    flex-shrink:0;
  }
  .hero-badge .ico svg{width:16px; height:16px; stroke:var(--gold);}
  .hero-badge .num{font-family:'Fraunces',serif; font-weight:600; font-size:17px; line-height:1; color:var(--gold);}
  .hero-badge .lbl{font-size:10.5px; color:var(--muted); margin-top:2px;}

  @media (max-width:820px){
    .hero-inner{grid-template-columns:1fr; padding-bottom:48px;}
    .hero-photo-wrap{justify-self:flex-start; margin-top:8px;}
    .hero-photo{width:220px; height:220px;}
    .hero-watermark{display:none;}
  }

  /* ---------- TICKER ---------- */
  .ticker-band{
    background:var(--gold);
    color:var(--black);
    overflow:hidden;
    white-space:nowrap;
  }
  .ticker-track{
    display:inline-flex;
    animation:scroll 32s linear infinite;
  }
  .ticker-track span{
    font-family:'IBM Plex Mono', monospace;
    font-size:13px;
    font-weight:500;
    padding:13px 32px;
    border-right:1px solid rgba(10,10,10,0.2);
    white-space:nowrap;
    display:inline-flex;
    align-items:center;
    gap:8px;
  }
  @keyframes scroll{
    0%{transform:translateX(0);}
    100%{transform:translateX(-50%);}
  }
  @media (prefers-reduced-motion: reduce){
    .ticker-track{animation:none;}
  }

  /* ---------- SECTION SHARED ---------- */
  section{padding:84px 0;}
  .section-head{
    display:flex;
    align-items:baseline;
    justify-content:space-between;
    margin-bottom:48px;
    border-bottom:1px solid var(--line);
    padding-bottom:18px;
  }
  .section-head h2{
    font-family:'Fraunces', serif;
    font-size:clamp(24px,3.4vw,32px);
    font-weight:500;
    text-transform:uppercase;
    letter-spacing:0.01em;
  }
  .section-head .tag{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    letter-spacing:0.14em;
    text-transform:uppercase;
    color:var(--gold);
  }

  /* ---------- EXPERIENCE ---------- */
  .job{
    display:grid;
    grid-template-columns:190px 1fr;
    gap:28px;
    padding:30px 0;
    border-bottom:1px solid var(--line);
  }
  .job:first-of-type{padding-top:0;}
  .job:last-of-type{border-bottom:none;}
  .job-period{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    color:var(--gold);
    padding-top:4px;
  }
  .job-period .current{
    display:inline-block;
    margin-top:8px;
    font-size:10px;
    letter-spacing:0.08em;
    background:var(--gold);
    color:var(--black);
    padding:3px 9px;
    border-radius:999px;
  }
  .job-head{display:flex; align-items:center; gap:12px; margin-bottom:14px;}
  .job-ico{
    width:36px; height:36px;
    border-radius:8px;
    background:var(--gold-soft);
    display:flex; align-items:center; justify-content:center;
    flex-shrink:0;
    border:1px solid var(--line-strong);
  }
  .job-ico svg{width:18px; height:18px; stroke:var(--gold);}
  .job-title{
    font-family:'Fraunces', serif;
    font-size:20px;
    font-weight:500;
  }
  .job-org{
    font-size:13px;
    color:var(--muted);
    font-weight:500;
    letter-spacing:0.02em;
  }
  .job ul{
    list-style:none;
    display:flex;
    flex-direction:column;
    gap:9px;
  }
  .job ul li{
    font-size:14.5px;
    line-height:1.6;
    padding-left:18px;
    position:relative;
    color:rgba(242,238,230,0.78);
  }
  .job ul li::before{
    content:"";
    position:absolute;
    left:0;
    top:9px;
    width:6px; height:1.5px;
    background:var(--gold);
  }

  /* ---------- RESULTS ---------- */
  .results{
    background:var(--black-2);
  }
  .results-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:1px;
    background:var(--line);
    border:1px solid var(--line);
    border-radius:10px;
    overflow:hidden;
  }
  .result-card{
    background:var(--black-2);
    padding:32px 26px;
  }
  .result-card .ico{
    width:34px; height:34px;
    border-radius:7px;
    background:var(--gold-soft);
    display:flex; align-items:center; justify-content:center;
    margin-bottom:18px;
  }
  .result-card .ico svg{width:17px; height:17px; stroke:var(--gold);}
  .result-card .num{
    font-family:'Fraunces', serif;
    font-size:clamp(22px,2.8vw,28px);
    font-weight:500;
    color:var(--gold);
    line-height:1;
  }
  .result-card .desc{
    margin-top:10px;
    font-size:13.5px;
    line-height:1.55;
    color:var(--muted);
  }
  @media (max-width:820px){
    .results-grid{grid-template-columns:repeat(2,1fr);}
  }

  /* ---------- SKILLS ---------- */
  .skills-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:1px;
    background:var(--line);
    border:1px solid var(--line);
    border-radius:10px;
    overflow:hidden;
  }
  .skill-cat{background:var(--black); padding:28px 26px;}
  .skill-cat .cat-head{display:flex; align-items:center; gap:10px; margin-bottom:16px;}
  .skill-cat .cat-ico{
    width:30px; height:30px;
    border-radius:7px;
    background:var(--gold-soft);
    display:flex; align-items:center; justify-content:center;
    flex-shrink:0;
  }
  .skill-cat .cat-ico svg{width:15px; height:15px; stroke:var(--gold);}
  .skill-cat h3{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    letter-spacing:0.08em;
    text-transform:uppercase;
    color:var(--ivory);
  }
  .skill-cat ul{list-style:none;}
  .skill-cat li{
    font-size:13.5px;
    padding:7px 0;
    border-bottom:1px solid var(--line);
    color:var(--muted);
  }
  .skill-cat li:last-child{border-bottom:none;}
  @media (max-width:820px){
    .skills-grid{grid-template-columns:repeat(2,1fr);}
  }
  @media (max-width:520px){
    .skills-grid{grid-template-columns:1fr;}
  }

  /* ---------- TOOLS ---------- */
  .tools-wrap{
    background:var(--black-2);
    padding:84px 0;
    border-top:1px solid var(--line);
    border-bottom:1px solid var(--line);
  }
  .tools-grid{
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:20px;
  }
  .tool-group{
    background:var(--black-3);
    border:1px solid var(--line);
    border-radius:10px;
    padding:20px;
  }
  .tool-group .t-ico{
    width:28px; height:28px;
    border-radius:7px;
    background:var(--gold-soft);
    display:flex; align-items:center; justify-content:center;
    margin-bottom:12px;
  }
  .tool-group .t-ico svg{width:14px; height:14px; stroke:var(--gold);}
  .tool-group h4{
    font-size:12px;
    font-weight:700;
    margin-bottom:12px;
    color:var(--ivory);
    letter-spacing:0.02em;
  }
  .tool-group ul{list-style:none;}
  .tool-group li{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    padding:4px 0;
    color:var(--muted);
  }
  @media (max-width:900px){
    .tools-grid{grid-template-columns:repeat(2,1fr);}
  }

  /* ---------- TRAITS ---------- */
  .traits{
    display:flex;
    flex-wrap:wrap;
    gap:10px;
  }
  .traits span{
    display:inline-flex;
    align-items:center;
    gap:7px;
    font-size:13px;
    padding:10px 16px;
    border:1px solid var(--line-strong);
    border-radius:999px;
    font-weight:500;
    color:var(--ivory);
    transition:background .2s, border-color .2s;
  }
  .traits span:hover{background:var(--gold-soft); border-color:var(--gold);}
  .traits span::before{
    content:"";
    width:6px; height:6px;
    border-radius:50%;
    background:var(--gold);
  }

  /* ---------- EDU / CERT / LANG ---------- */
  .grid-3{
    display:grid;
    grid-template-columns:1.1fr 1fr 0.7fr;
    gap:48px;
  }
  .block h3{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    letter-spacing:0.12em;
    text-transform:uppercase;
    color:var(--gold);
    margin-bottom:18px;
  }
  .edu-item .deg{font-family:'Fraunces',serif; font-weight:500; font-size:17px; color:var(--ivory);}
  .edu-item .org{font-size:13.5px; color:var(--muted); font-weight:500; margin:4px 0 4px;}
  .edu-item .period{font-family:'IBM Plex Mono', monospace; font-size:11px; color:rgba(242,238,230,0.45);}

  .cert-list{list-style:none; display:flex; flex-direction:column; gap:14px;}
  .cert-list li{font-size:13.5px; line-height:1.5; display:flex; gap:10px; color:rgba(242,238,230,0.8);}
  .cert-list li .c-ico{flex-shrink:0; width:18px; height:18px; margin-top:1px;}
  .cert-list li .c-ico svg{width:18px; height:18px; stroke:var(--gold);}
  .cert-list .org{color:var(--gold); font-weight:600;}

  .lang-item{margin-bottom:18px;}
  .lang-item .lang-name{font-size:14px; font-weight:600; color:var(--ivory);}
  .lang-item .lang-level{
    font-family:'IBM Plex Mono', monospace;
    font-size:10.5px;
    color:var(--gold);
    text-transform:uppercase;
    letter-spacing:0.06em;
  }
  .bar{height:3px; background:var(--line); border-radius:2px; margin-top:8px; overflow:hidden;}
  .bar > div{height:100%; background:var(--gold);}

  /* ---------- CONTACT CTA ---------- */
  .cta-section{
    background:
      radial-gradient(circle at 50% 0%, rgba(194,163,107,0.14), transparent 60%),
      var(--black);
    text-align:center;
    padding:90px 0;
    position:relative;
    overflow:hidden;
    border-top:1px solid var(--line);
  }
  .cta-inner{position:relative; z-index:1;}
  .cta-section h2{
    font-family:'Fraunces', serif;
    font-size:clamp(26px,4vw,40px);
    font-weight:500;
    max-width:620px;
    margin:0 auto 18px;
    text-transform:uppercase;
    line-height:1.2;
  }
  .cta-section h2 .accent{color:var(--gold);}
  .cta-section p{
    color:var(--muted);
    font-size:15.5px;
    max-width:460px;
    margin:0 auto 36px;
  }
  .cta-buttons{display:flex; gap:14px; justify-content:center; flex-wrap:wrap;}

  /* ---------- FOOTER ---------- */
  footer{
    background:var(--black-2);
    color:var(--muted);
    padding:32px 0;
    border-top:1px solid var(--line);
  }
  footer .foot-inner{
    display:flex;
    justify-content:space-between;
    align-items:center;
    flex-wrap:wrap;
    gap:18px;
  }
  footer .foot-links{
    display:flex;
    gap:22px;
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
  }
  footer .foot-links a{
    border-bottom:1px solid transparent;
    transition:border-color .2s, color .2s;
  }
  footer .foot-links a:hover{color:var(--gold); border-color:var(--gold);}

  a:focus-visible, button:focus-visible{
    outline:2px solid var(--gold);
    outline-offset:3px;
  }

  /* ---------- RESPONSIVE ---------- */
  @media (max-width:860px){
    .job{grid-template-columns:1fr; gap:10px;}
    .grid-3{grid-template-columns:1fr; gap:40px;}
  }
  @media (max-width:520px){
    .wrap{padding:0 20px;}
    section{padding:60px 0;}
    .cta-buttons{flex-direction:column; align-items:stretch;}
  }
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="logo-mark">
      <div class="logo-glyph">L<span class="accent">j</span></div>
      <div class="logo-text">
        <div class="nm">LUDUVINO JOÃO</div>
        <div class="tag">SALES &amp; MARKETING</div>
      </div>
    </div>
    <div class="nav-links">
      <a href="#experiencia">Experiência</a>
      <a href="#habilidades">Habilidades</a>
      <a href="#formacao">Formação</a>
    </div>
    <a class="nav-cta" href="mailto:luduvinomjoao@gmail.com">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 6 12 13 2 6"/><path d="M2 6h20v12H2z"/></svg>
      Contactar
    </a>
  </div>
</nav>

<header class="hero">
  <div class="hero-watermark"></div>
  <div class="wrap hero-inner">
    <div>
      <div class="eyebrow"><span class="dot"></span>Luanda, Angola — Disponível para novos desafios</div>
      <h1 class="name">Driving Growth<br>Through <span class="line-gold">Strategy</span><br>and Execution</h1>
      <div class="role-line">Sales <span class="sep">•</span> Marketing <span class="sep">•</span> Strategy <span class="sep">•</span> Execution</div>
      <p class="hero-summary">Profissional de Marketing e Vendas com mais de 4 anos de experiência em Growth Marketing, Performance e Desenvolvimento Comercial. Responsável pela geração de mais de 150 milhões Kz em vendas digitais e pela gestão de equipas multidisciplinares.</p>
      <div class="hero-buttons">
        <a class="btn btn-primary" href="mailto:luduvinomjoao@gmail.com">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 6 12 13 2 6"/><path d="M2 6h20v12H2z"/></svg>
          Enviar email
        </a>
        <a class="btn btn-ghost" href="tel:+244976341261">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
          +244 976 341 261
        </a>
        <a class="btn btn-ghost" href="#" target="_blank">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/></svg>
          LinkedIn
        </a>
      </div>
    </div>

    <div class="hero-photo-wrap">
      <div class="hero-photo-ring"></div>
      <div class="hero-photo">
        <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAQDAwMDAgQDAwMEBAQFBgoGBgUFBgwICQcKDgwPDg4MDQ0PERYTDxAVEQ0NExoTFRcYGRkZDxIbHRsYHRYYGRj/2wBDAQQEBAYFBgsGBgsYEA0QGBgYGBgYGBg