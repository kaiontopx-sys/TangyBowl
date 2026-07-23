<!-- Made by Sudaya Shrestha -->
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="author" content="Sudaya Shrestha">
<!-- 🍋 psst — made by Sudaya Shrestha -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tangy Bowl — Street Food, Tea & Bakery</title>
<!-- Security hardening for a static page: restricts what can load/run, limits referrer leakage -->
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; img-src 'self' data:; script-src 'self' 'unsafe-inline'; object-src 'none'; base-uri 'self'; frame-ancestors 'self'; frame-src https://www.google.com https://maps.google.com;">
<meta name="referrer" content="strict-origin-when-cross-origin">
<meta http-equiv="X-Content-Type-Options" content="nosniff">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300..700;1,9..144,400..600&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root{
    --cream: #FFF6EC;
    --peach: #FFD9BE;
    --coral: #FF7A54;
    --coral-deep: #E85D3A;
    --mint: #BFE8D2;
    --lemon: #FFDE7E;
    --berry: #E8536C;
    --ink: #3B2D26;
    --ink-soft: #7A6a60;
    --paper: #FFFDFA;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background: var(--cream);
    color: var(--ink);
    font-family: 'Plus Jakarta Sans', sans-serif;
    overflow-x: hidden;
    position: relative;
  }
  ::selection{ background: var(--berry); color: var(--paper); }

  /* Ambient drifting color field — shows through wherever a section has no solid background of its own */
  body::before{
    content:'';
    position: fixed;
    inset: -12%;
    z-index: -1;
    pointer-events: none;
    background:
      radial-gradient(circle at 12% 18%, rgba(255,122,84,0.38), transparent 42%),
      radial-gradient(circle at 88% 12%, rgba(191,232,210,0.42), transparent 40%),
      radial-gradient(circle at 78% 68%, rgba(255,222,126,0.36), transparent 44%),
      radial-gradient(circle at 15% 82%, rgba(232,83,108,0.3), transparent 42%);
    filter: blur(70px);
    animation: driftBg 34s ease-in-out infinite alternate;
  }
  @keyframes driftBg{
    0%{ transform: translate3d(0,0,0) scale(1); }
    50%{ transform: translate3d(-2.5%, 2%, 0) scale(1.06); }
    100%{ transform: translate3d(2.5%, -2%, 0) scale(1); }
  }
  @media (prefers-reduced-motion: reduce){ body::before{ animation:none; } }

  /* Fine film-grain overlay across the whole page for a premium, textured finish */
  body::after{
    content:'';
    position: fixed;
    inset: 0;
    z-index: 999;
    pointer-events: none;
    opacity: 0.045;
    mix-blend-mode: overlay;
    background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='140' height='140'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='2' stitchTiles='stitch'/></filter><rect width='100%25' height='100%25' filter='url(%23n)'/></svg>");
  }

  h1,h2,h3{ font-family:'Fraunces', serif; font-weight:600; line-height:1.05; }
  .eyebrow{
    font-family:'Space Mono', monospace;
    text-transform: uppercase;
    letter-spacing: 0.14em;
    font-size: 0.72rem;
    color: var(--coral-deep);
  }

  a{ color:inherit; text-decoration:none; }
  img{ max-width:100%; display:block; }

  /* ---------- NAV ---------- */
  header{
    position: sticky; top:0; z-index: 50;
    background: rgba(255,246,236,0.85);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid rgba(59,45,38,0.08);
  }
  nav{
    max-width: 1120px; margin:0 auto;
    display:flex; align-items:center; justify-content:space-between;
    padding: 1.1rem 1.5rem;
  }
  .logo{
    font-family:'Fraunces', serif; font-style:italic; font-weight:600;
    font-size: 1.4rem; display:flex; align-items:center; gap:0.5rem;
  }
  .logo .dot{
    width:10px; height:10px; border-radius:50%;
    background: conic-gradient(var(--lemon), var(--coral), var(--berry), var(--lemon));
  }
  .nav-links{ display:flex; gap:2rem; font-size:0.95rem; font-weight:500; }
  .nav-links a{ position:relative; padding-bottom:2px; }
  .nav-links a::after{
    content:''; position:absolute; left:0; bottom:-3px; width:0; height:2px;
    background: var(--coral); transition: width 0.25s ease;
  }
  .nav-links a:hover::after{ width:100%; }
  .nav-cta{
    background: var(--ink); color: var(--paper);
    padding: 0.55rem 1.25rem; border-radius: 100px;
    font-size:0.9rem; font-weight:600;
  }
  .menu-toggle{ display:none; font-size:1.5rem; background:none; border:none; cursor:pointer; color:var(--ink); }

  @media (max-width: 780px){
    .nav-links, .nav-cta{ display:none; }
    .menu-toggle{ display:block; }
  }

  /* ---------- HERO ---------- */
  .hero{
    position: relative;
    max-width: 1120px; margin: 0 auto;
    padding: 4.5rem 1.5rem 6rem;
    display:grid; grid-template-columns: 1.1fr 0.9fr; gap: 2rem;
    align-items:center;
  }
  .hero h1{
    font-size: clamp(2.6rem, 6vw, 4.2rem);
    letter-spacing: -0.01em;
  }
  .hero h1 em{ font-style:italic; color: var(--coral-deep); }
  .hero p.lede{
    font-size: 1.15rem; color: var(--ink-soft); max-width: 30rem; margin-top: 1.3rem;
  }
  .hero-actions{ display:flex; gap:1rem; margin-top: 2rem; align-items:center; }
  .btn-primary{
    background: var(--coral); color: var(--paper);
    padding: 0.9rem 1.8rem; border-radius: 100px; font-weight:700;
    box-shadow: 0 8px 24px -8px rgba(232,93,58,0.55);
    transition: transform 0.2s ease;
  }
  .btn-primary:hover{ transform: translateY(-2px); }
  .btn-text{ font-weight:600; border-bottom: 2px solid var(--ink); padding-bottom:2px; }

  .citrus-wrap{
    position: relative; display:flex; align-items:center; justify-content:center;
  }
  .citrus{
    width: min(420px, 90%);
    animation: spin 40s linear infinite;
    filter: drop-shadow(0 25px 40px rgba(232,93,58,0.28));
  }
  @keyframes spin{ from{ transform: rotate(0deg); } to{ transform: rotate(360deg); } }
  .citrus-center{
    position:absolute; font-family:'Space Mono', monospace; font-size:0.7rem;
    text-transform:uppercase; letter-spacing:0.08em; text-align:center; color: var(--coral-deep);
    font-weight:700;
  }
  @media (prefers-reduced-motion: reduce){ .citrus{ animation: none; } }

  @media (max-width: 900px){
    .hero{ grid-template-columns: 1fr; text-align:center; }
    .hero-actions{ justify-content:center; }
    .hero p.lede{ margin-left:auto; margin-right:auto; }
  }

  .segment-divider{ width:100%; height:34px; display:block; margin: -2px 0; }

  /* ---------- SECTION SHELL ---------- */
  section{ padding: 5rem 1.5rem; }
  .section-inner{ max-width: 1120px; margin:0 auto; }
  .section-head{ max-width: 40rem; margin-bottom: 2.5rem; }
  .section-head h2{ font-size: clamp(2rem, 4vw, 2.8rem); margin-top:0.5rem; }

  /* ---------- MENU ---------- */
  .menu{
    background: var(--paper);
    background-image:
      radial-gradient(circle at 100% 0%, rgba(255,122,84,0.05), transparent 45%),
      radial-gradient(circle at 0% 100%, rgba(191,232,210,0.06), transparent 40%);
  }
  .menu-tabs{
    display:flex; gap:0.6rem; margin-bottom: 2.8rem; flex-wrap:wrap;
  }
  .tab{
    font-family:'Space Mono', monospace; font-size:0.76rem; text-transform:uppercase;
    letter-spacing:0.06em; padding:0.55rem 1.1rem 0.55rem 0.85rem; border-radius:100px;
    border: 1.5px solid rgba(59,45,38,0.15); cursor:pointer; background:transparent;
    color: var(--ink); display:inline-flex; align-items:center; gap:0.5rem;
    transition: all 0.2s ease;
  }
  .tab-dot{ width:8px; height:8px; border-radius:50%; flex-shrink:0; box-shadow: 0 0 0 3px rgba(59,45,38,0.05); }
  .tab.active, .tab:hover{ background: var(--ink); color: var(--paper); border-color: var(--ink); }
  .tab.active .tab-dot, .tab:hover .tab-dot{ box-shadow: 0 0 0 3px rgba(255,253,250,0.15); }

  .menu-panel{ display:none; }
  .menu-panel.active{ display:block; animation: fadeIn 0.4s ease; }
  @keyframes fadeIn{ from{ opacity:0; transform:translateY(8px);} to{ opacity:1; transform:none; } }

  .panel-head{ display:flex; align-items:center; gap:1rem; margin-bottom: 0.4rem; }
  .panel-icon{
    width:48px; height:48px; border-radius:16px; flex-shrink:0;
    display:flex; align-items:center; justify-content:center; font-size:1.4rem;
    box-shadow: inset 0 0 0 1px rgba(59,45,38,0.06);
  }
  .panel-head h3{ font-size:1.7rem; }
  .panel-tagline{
    color: var(--ink-soft); font-size:0.95rem; margin: 0.4rem 0 2rem 64px;
    font-style: italic; font-family:'Fraunces', serif;
  }

  .menu-list{ display:grid; grid-template-columns: 1fr 1fr; gap: 0 3rem; }
  .menu-item{
    display:flex; align-items:baseline; gap:0.6rem;
    padding: 0.95rem 0.6rem; margin: 0 -0.6rem; border-radius: 12px;
    border-bottom: 1px solid rgba(59,45,38,0.08);
    transition: background 0.2s ease, transform 0.2s ease;
  }
  .menu-item:hover{ background: rgba(255,122,84,0.08); transform: translateX(2px); }
  .menu-item .name-col{ flex-shrink:0; max-width:62%; }
  .menu-item .name{ font-weight:600; }
  .menu-item .note{ display:block; font-size:0.8rem; color:var(--ink-soft); font-weight:400; margin-top:0.15rem; }
  .menu-item .leader{
    flex:1; min-width:16px; height:0; align-self:flex-end;
    border-bottom: 2px dotted rgba(59,45,38,0.22); margin-bottom:0.4em;
  }
  .menu-item .price{
    font-family:'Space Mono', monospace; font-weight:700; color: var(--coral-deep);
    white-space:nowrap; flex-shrink:0;
  }
  .menu-item .price.tbd{ color: var(--ink-soft); font-weight:400; font-style:italic; }

  @media (max-width: 760px){
    .menu-list{ grid-template-columns: 1fr; }
    .panel-tagline{ margin-left:0; }
  }

  /* ---------- ABOUT ---------- */
  .about{ display:grid; grid-template-columns: 0.9fr 1.1fr; gap:3rem; align-items:center; }
  .about-visual{
    aspect-ratio: 1/1; border-radius: 32px;
    background: radial-gradient(circle at 30% 30%, var(--lemon), var(--coral) 60%, var(--berry) 100%);
    position:relative; overflow:hidden;
  }
  .about-visual::after{
    content:''; position:absolute; inset:0;
    background: repeating-linear-gradient(115deg, rgba(255,255,255,0.15) 0 2px, transparent 2px 40px);
  }
  .about h2{ font-size: clamp(2rem, 4vw, 2.6rem); margin-bottom:1.2rem; }
  .about p{ color: var(--ink-soft); font-size:1.05rem; line-height:1.7; margin-bottom:1rem; max-width:34rem; }
  .stat-row{ display:flex; gap:2.5rem; margin-top:2rem; flex-wrap:wrap; }
  .stat b{ font-family:'Fraunces', serif; font-size:1.8rem; display:block; color:var(--coral-deep); }
  .stat span{ font-size:0.85rem; color: var(--ink-soft); }

  @media (max-width: 860px){ .about{ grid-template-columns: 1fr; } }

  /* ---------- FIND US ---------- */
  .find{
    background: var(--ink); color: var(--cream);
    background-image:
      radial-gradient(circle at 82% 0%, rgba(255,222,126,0.09), transparent 50%),
      radial-gradient(circle at 0% 100%, rgba(255,122,84,0.09), transparent 50%);
  }
  .find .section-head h2{ color: var(--cream); }
  .find .eyebrow{ color: var(--lemon); }
  .find-grid{ display:grid; grid-template-columns: 1fr 1fr; gap: 3rem; }
  .hours-card{
    background: rgba(255,246,236,0.06); border: 1px solid rgba(255,246,236,0.15);
    border-radius: 20px; padding: 1.8rem;
  }
  .hours-row{
    display:flex; justify-content:space-between; padding: 0.65rem 0;
    border-bottom: 1px dashed rgba(255,246,236,0.18);
    font-family:'Space Mono', monospace; font-size:0.9rem;
  }
  .hours-row:last-child{ border-bottom:none; }
  .addr{ font-size:1.1rem; margin-bottom:0.5rem; }
  .addr-sub{ color: rgba(255,246,236,0.6); font-size:0.9rem; margin-bottom:1.8rem; }

  @media (max-width: 780px){ .find-grid{ grid-template-columns:1fr; } }

  .map-wrap{
    grid-column: 1 / -1; margin-top: 1rem; border-radius: 20px; overflow:hidden;
    height: 340px; border: 1px solid rgba(255,246,236,0.15);
    filter: saturate(0.9);
  }
  .map-wrap iframe{ width:100%; height:100%; border:0; display:block; }

  /* ---------- FOOTER ---------- */
  footer{
    background: var(--ink); color: rgba(255,246,236,0.55);
    padding: 2rem 1.5rem; text-align:center; font-size:0.85rem;
    border-top: 1px solid rgba(255,246,236,0.12);
  }
  footer .logo{ color: var(--cream); justify-content:center; margin-bottom:0.8rem; }

  .reveal{ opacity:0; transform: translateY(18px); transition: opacity 0.6s ease, transform 0.6s ease; }
  .reveal.in{ opacity:1; transform:none; }

  /* ---------- CONTACT FAB + POPUP ---------- */
  .contact-fab{
    position: fixed; bottom: 1.8rem; right: 1.8rem; z-index: 200;
    display:flex; align-items:center; gap:0.6rem;
    padding: 0.6rem 1.3rem 0.6rem 0.6rem; border-radius: 100px;
    background: radial-gradient(circle at 30% 30%, var(--lemon), var(--coral) 65%, var(--berry) 100%);
    border: none; cursor: pointer;
    box-shadow: 0 12px 30px -8px rgba(232,93,58,0.55);
    animation: fabBounce 3.2s ease-in-out infinite;
  }
  .fab-icon{
    width: 42px; height: 42px; border-radius: 50%; flex-shrink:0;
    background: rgba(255,255,255,0.3);
    display:flex; align-items:center; justify-content:center;
    font-size: 1.35rem;
    transform: rotate(-8deg);
  }
  .fab-label{
    font-family:'Plus Jakarta Sans', sans-serif; font-weight:700; font-size:0.95rem;
    color: var(--paper); white-space:nowrap;
    text-shadow: 0 1px 2px rgba(59,45,38,0.2);
  }
  .contact-fab::before{
    content:''; position:absolute; inset:-8px; border-radius:100px;
    border: 2px solid var(--coral); opacity: 0.5;
    animation: fabPulse 2.6s ease-out infinite;
  }
  @keyframes fabPulse{
    0%{ transform: scale(0.94); opacity: 0.55; }
    100%{ transform: scale(1.12); opacity: 0; }
  }
  @keyframes fabBounce{
    0%, 100%{ transform: translateY(0); }
    50%{ transform: translateY(-5px); }
  }
  @media (prefers-reduced-motion: reduce){ .contact-fab, .contact-fab::before{ animation:none; } }

  .contact-modal{
    position: fixed; inset:0; z-index: 300;
    display:flex; align-items:center; justify-content:center;
    padding: 1.5rem;
    background: rgba(59,45,38,0.45);
    backdrop-filter: blur(6px);
    opacity:0; pointer-events:none;
    transition: opacity 0.25s ease;
  }
  .contact-modal.open{ opacity:1; pointer-events:auto; }

  .contact-card{
    position: relative; max-width: 380px; width:100%;
    background: var(--paper); border-radius: 28px;
    padding: 2.4rem 2rem 2rem;
    text-align:center;
    transform: scale(0.85) rotate(-2deg);
    transition: transform 0.35s cubic-bezier(0.34,1.56,0.64,1);
    box-shadow: 0 30px 60px -20px rgba(59,45,38,0.4);
    overflow: hidden;
  }
  .contact-modal.open .contact-card{ transform: scale(1) rotate(0deg); }
  .contact-card::before{
    content:''; position:absolute; top:-60px; right:-60px;
    width:160px; height:160px; border-radius:50%;
    background: radial-gradient(circle, var(--lemon), var(--coral) 70%);
    opacity:0.35;
  }
  .contact-close{
    position:absolute; top:1rem; right:1rem;
    width:32px; height:32px; border-radius:50%;
    border:none; background: rgba(59,45,38,0.08); cursor:pointer;
    font-size:1rem; color:var(--ink);
    display:flex; align-items:center; justify-content:center;
  }
  .contact-card .zest{ font-size:2.2rem; margin-bottom:0.6rem; display:block; }
  .contact-card h3{ font-size:1.5rem; margin-bottom:0.4rem; position:relative; }
  .contact-card p.sub{ color:var(--ink-soft); font-size:0.92rem; margin-bottom:1.6rem; position:relative; }
  .contact-number{
    font-family:'Space Mono', monospace; font-size:1.6rem; font-weight:700;
    color: var(--coral-deep); letter-spacing:0.03em;
    margin-bottom: 1.6rem; position:relative;
  }
  .contact-actions{ display:flex; gap:0.7rem; position:relative; }
  .contact-actions a, .contact-actions button{
    flex:1; padding:0.75rem 0.5rem; border-radius:100px; font-weight:700;
    font-size:0.85rem; border:none; cursor:pointer;
    font-family:'Plus Jakarta Sans', sans-serif;
  }
  .contact-call{ background: var(--coral); color: var(--paper); }
  .contact-copy{ background: rgba(59,45,38,0.08); color: var(--ink); }
  .contact-copy.copied{ background: var(--mint); color: var(--ink); }
</style>
</head>
<body>

<header>
  <nav>
    <div class="logo"><span class="dot"></span>Tangy Bowl</div>
    <div class="nav-links">
      <a href="#menu">Menu</a>
      <a href="#about">About</a>
      <a href="#find">Find Us</a>
    </div>
    <a href="#menu" class="nav-cta">See Menu</a>
    <button class="menu-toggle" aria-label="Menu">☰</button>
  </nav>
</header>

<!-- if found: this was Sudaya Shrestha's work -->
<section class="hero">
  <div>
    <p class="eyebrow">Street food · Tea · Bakery</p>
    <h1>Tangy, spicy, <em>unapologetic.</em></h1>
    <p class="lede">Panipuri, chatpate, and laphing served the way street stalls have always done it — sharp, sour, a little fiery. Plus tea, coffee, and something sweet from the bakery case.</p>
    <div class="hero-actions">
      <a href="#menu" class="btn-primary">See the menu</a>
      <a href="#find" class="btn-text">Find us</a>
    </div>
  </div>
  <div class="citrus-wrap">
    <svg class="citrus" viewBox="0 0 400 400" xmlns="http://www.w3.org/2000/svg">
      <title>Made by Sudaya Shrestha</title>
      <defs>
        <radialGradient id="rind" cx="50%" cy="50%" r="50%">
          <stop offset="78%" stop-color="#FF7A54"/>
          <stop offset="100%" stop-color="#E8536C"/>
        </radialGradient>
        <radialGradient id="flesh" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stop-color="#FFDE7E"/>
          <stop offset="100%" stop-color="#FFC15E"/>
        </radialGradient>
      </defs>
      <circle cx="200" cy="200" r="190" fill="url(#rind)"/>
      <circle cx="200" cy="200" r="160" fill="url(#flesh)"/>
      <g stroke="#FFF6EC" stroke-width="4" opacity="0.85">
        <line x1="200" y1="200" x2="200" y2="42"/>
        <line x1="200" y1="200" x2="331" y2="121"/>
        <line x1="200" y1="200" x2="358" y2="200"/>
        <line x1="200" y1="200" x2="331" y2="279"/>
        <line x1="200" y1="200" x2="200" y2="358"/>
        <line x1="200" y1="200" x2="69" y2="279"/>
        <line x1="200" y1="200" x2="42" y2="200"/>
        <line x1="200" y1="200" x2="69" y2="121"/>
      </g>
      <circle cx="200" cy="200" r="26" fill="#FFF6EC" opacity="0.9"/>
    </svg>
    <div class="citrus-center">Est.<br>2026</div>
  </div>
</section>

<svg class="segment-divider" viewBox="0 0 1200 34" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg">
  <path d="M0,0 Q30,34 60,0 T120,0 T180,0 T240,0 T300,0 T360,0 T420,0 T480,0 T540,0 T600,0 T660,0 T720,0 T780,0 T840,0 T900,0 T960,0 T1020,0 T1080,0 T1140,0 T1200,0 V34 H0 Z" fill="#FFFDFA"/>
</svg>

<!-- tangy AND handcrafted by Sudaya Shrestha -->
<section class="menu" id="menu">
  <div class="section-inner">
    <div class="section-head">
      <p class="eyebrow">The Menu</p>
      <h2>Nine ways to get tangy.</h2>
    </div>

    <div class="menu-tabs">
      <button class="tab active" data-tab="keema"><span class="tab-dot" style="background:var(--coral)"></span>Keema Noodles</button>
      <button class="tab" data-tab="panipuri"><span class="tab-dot" style="background:var(--mint)"></span>Panipuri</button>
      <button class="tab" data-tab="chatpate"><span class="tab-dot" style="background:var(--berry)"></span>Chatpate</button>
      <button class="tab" data-tab="laphing"><span class="tab-dot" style="background:var(--lemon)"></span>Laphing</button>
      <button class="tab" data-tab="snacks"><span class="tab-dot" style="background:var(--coral)"></span>Snacks</button>
      <button class="tab" data-tab="specials"><span class="tab-dot" style="background:var(--berry)"></span>Specials</button>
      <button class="tab" data-tab="tea"><span class="tab-dot" style="background:var(--mint)"></span>Tea & Coffee</button>
      <button class="tab" data-tab="drinks"><span class="tab-dot" style="background:var(--coral)"></span>Drinks</button>
      <button class="tab" data-tab="bakery"><span class="tab-dot" style="background:var(--lemon)"></span>Bakery</button>
    </div>

    <div class="menu-panel active" data-panel="keema">
      <div class="panel-head"><span class="panel-icon" style="background:var(--peach)">🍜</span><h3>Keema Noodles</h3></div>
      <p class="panel-tagline">Comfort in a bowl, keema-style.</p>
      <div class="menu-list">
        <div class="menu-item"><div class="name-col"><span class="name">Tofu Keema Noodles</span></div><span class="leader"></span><span class="price">Rs. 120</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Chicken Keema Noodles</span></div><span class="leader"></span><span class="price">Rs. 180</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Egg Keema Noodles</span></div><span class="leader"></span><span class="price">Rs. 150</span></div>
      </div>
    </div>

    <div class="menu-panel" data-panel="panipuri">
      <div class="panel-head"><span class="panel-icon" style="background:var(--mint)">🥟</span><h3>Panipuri</h3></div>
      <p class="panel-tagline">Crisp, tangy, one bite at a time.</p>
      <div class="menu-list">
        <div class="menu-item"><div class="name-col"><span class="name">Normal Panipuri</span></div><span class="leader"></span><span class="price">Rs. 100</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Dahi Puri</span></div><span class="leader"></span><span class="price">Rs. 130</span></div>
      </div>
    </div>

    <div class="menu-panel" data-panel="chatpate">
      <div class="panel-head"><span class="panel-icon" style="background:var(--peach)">🌶️</span><h3>Chatpate</h3></div>
      <p class="panel-tagline">Nepal's favorite tangy toss-up.</p>
      <div class="menu-list">
        <div class="menu-item"><div class="name-col"><span class="name">Normal Chatpate</span></div><span class="leader"></span><span class="price">Rs. 80</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Gilo Chatpate</span></div><span class="leader"></span><span class="price">Rs. 80</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Wai-Wai Chatpate</span></div><span class="leader"></span><span class="price">Rs. 100</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Chicken Chatpate</span></div><span class="leader"></span><span class="price">Rs. 140</span></div>
      </div>
    </div>

    <div class="menu-panel" data-panel="laphing">
      <div class="panel-head"><span class="panel-icon" style="background:var(--lemon)">🍥</span><h3>Laphing</h3></div>
      <p class="panel-tagline">Cold, chewy, chili-loaded.</p>
      <div class="menu-list">
        <div class="menu-item"><div class="name-col"><span class="name">Normal Laphing</span></div><span class="leader"></span><span class="price">Rs. 50</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Chau-Chau Laphing</span></div><span class="leader"></span><span class="price">Rs. 60</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Chips Laphing</span></div><span class="leader"></span><span class="price">Rs. 60</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Peanut Laphing</span></div><span class="leader"></span><span class="price">Rs. 60</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Kurkure Laphing</span></div><span class="leader"></span><span class="price">Rs. 60</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Chicken Laphing</span></div><span class="leader"></span><span class="price">Rs. 100</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Mixed Laphing</span></div><span class="leader"></span><span class="price">Rs. 90</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Combo Laphing</span><span class="note">Combination of two ingredients</span></div><span class="leader"></span><span class="price">Rs. 80</span></div>
      </div>
    </div>

    <div class="menu-panel" data-panel="snacks">
      <div class="panel-head"><span class="panel-icon" style="background:var(--peach)">🍟</span><h3>Snacks</h3></div>
      <p class="panel-tagline">Something to share (or not).</p>
      <div class="menu-list">
        <div class="menu-item"><div class="name-col"><span class="name">Chau-Chau Sadheko</span></div><span class="leader"></span><span class="price">Rs. 120</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Peanuts Sadheko</span></div><span class="leader"></span><span class="price">Rs. 120</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Masala Corn</span></div><span class="leader"></span><span class="price">Rs. 120</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">French Fries</span></div><span class="leader"></span><span class="price">Rs. 150</span></div>
      </div>
    </div>

    <div class="menu-panel" data-panel="specials">
      <div class="panel-head"><span class="panel-icon" style="background:var(--lemon)">⭐</span><h3>Specials</h3></div>
      <p class="panel-tagline">The extras worth asking about.</p>
      <div class="menu-list">
        <div class="menu-item"><div class="name-col"><span class="name">Juju Dhau</span></div><span class="leader"></span><span class="price tbd">Ask in store</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Toast with Dry Yogurt</span></div><span class="leader"></span><span class="price tbd">Ask in store</span></div>
      </div>
    </div>

    <div class="menu-panel" data-panel="tea">
      <div class="panel-head"><span class="panel-icon" style="background:var(--mint)">☕</span><h3>Tea & Coffee</h3></div>
      <p class="panel-tagline">Slow down with a cup.</p>
      <div class="menu-list">
        <div class="menu-item"><div class="name-col"><span class="name">Milk Tea</span></div><span class="leader"></span><span class="price">Rs. 50</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Black Tea</span></div><span class="leader"></span><span class="price">Rs. 30</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Masala Tea</span><span class="note">Black or milk</span></div><span class="leader"></span><span class="price">Rs. 80</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Special Tea</span><span class="note">Milk tea with masala, coconut</span></div><span class="leader"></span><span class="price">Rs. 120</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Green Tea</span></div><span class="leader"></span><span class="price">Rs. 100</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Black Coffee</span></div><span class="leader"></span><span class="price">Rs. 50</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Milk Coffee</span></div><span class="leader"></span><span class="price">Rs. 80</span></div>
      </div>
    </div>

    <div class="menu-panel" data-panel="drinks">
      <div class="panel-head"><span class="panel-icon" style="background:var(--peach)">🥤</span><h3>Drinks</h3></div>
      <p class="panel-tagline">Cold, citrusy, refreshing.</p>
      <div class="menu-list">
        <div class="menu-item"><div class="name-col"><span class="name">Soft Drinks</span><span class="note">Coke, Fanta, Sprite, Nimbu Pani</span></div><span class="leader"></span><span class="price">Rs. 100</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Warm Wellness</span><span class="note">Hot lemon with honey and ginger</span></div><span class="leader"></span><span class="price">Rs. 150</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Mint Lemonade</span><span class="note">Cold water, sprite, mint and lemon</span></div><span class="leader"></span><span class="price">Rs. 150</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Lassi</span><span class="note">Plain, sweet</span></div><span class="leader"></span><span class="price">Rs. 120</span></div>
      </div>
    </div>

    <div class="menu-panel" data-panel="bakery">
      <div class="panel-head"><span class="panel-icon" style="background:var(--lemon)">🥐</span><h3>Bakery</h3></div>
      <p class="panel-tagline">Sweet finishes only.</p>
      <div class="menu-list">
        <div class="menu-item"><div class="name-col"><span class="name">Chocolate Donut</span></div><span class="leader"></span><span class="price tbd">Ask in store</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">White Chocolate Donut</span></div><span class="leader"></span><span class="price tbd">Ask in store</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Cinnamon Roll</span></div><span class="leader"></span><span class="price tbd">Ask in store</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Chocolate Muffin</span></div><span class="leader"></span><span class="price tbd">Ask in store</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Vanilla Muffin</span></div><span class="leader"></span><span class="price tbd">Ask in store</span></div>
        <div class="menu-item"><div class="name-col"><span class="name">Brownie</span></div><span class="leader"></span><span class="price tbd">Ask in store</span></div>
      </div>
    </div>

  </div>
</section>

<!-- built with citrus and care — Sudaya Shrestha -->
<section class="about" id="about">
  <div class="about-visual"></div>
  <div>
    <p class="eyebrow">Our Story</p>
    <h2>Sour first, sweet second.</h2>
    <p>Tangy Bowl started as a street cart menu we couldn't stop craving — panipuri, chatpate, and laphing, the kind of food that hits sour, spicy, and salty all at once. We built a proper spot around it, then added the things that make it a full stop: tea and coffee to slow down with, and a bakery case for when you need something sweet after all that tang.</p>
    <p>Everything's made fresh to order — no pre-mixed chatpate sitting around going soggy, no laphing plated hours in advance.</p>
    <div class="stat-row">
      <div class="stat"><b>9</b><span>menu categories</span></div>
      <div class="stat"><b>50+</b><span>items to try</span></div>
      <div class="stat"><b>Rs.30</b><span>gets you started</span></div>
    </div>
  </div>
</section>

<!-- you'll find Sudaya Shrestha's fingerprints all over this page -->
<section class="find" id="find">
  <div class="section-inner find-grid">
    <div>
      <p class="eyebrow">Find Us</p>
      <h2>Track down the tang.</h2>
      <p class="addr" style="margin-top:1.5rem;">Nayabazar, Kathmandu</p>
      <p class="addr-sub">Just off the main Nayabazar road — look for the citrus-yellow awning.</p>
      <a href="https://www.google.com/maps?q=27.72273553093145,85.30281421903992" target="_blank" rel="noopener noreferrer" class="btn-primary">Get directions</a>
    </div>
    <div class="hours-card">
      <div class="hours-row"><span>Sun – Thu</span><span>8:00 AM – 8:00 PM</span></div>
      <div class="hours-row"><span>Fri – Sat</span><span>8:00 AM – 9:30 PM</span></div>
      <div class="hours-row"><span>Public holidays</span><span>10:00 AM – 6:00 PM</span></div>
    </div>
    <div class="map-wrap">
      <iframe
        src="https://www.google.com/maps?q=27.72273553093145,85.30281421903992&output=embed"
        loading="lazy"
        referrerpolicy="no-referrer-when-downgrade"
        title="Tangy Bowl location map">
      </iframe>
    </div>
  </div>
</section>

<footer>
  <div class="logo"><span class="dot"></span>Tangy Bowl</div>
  <p>© 2026 Tangy Bowl. Sour first, sweet second.</p>
</footer>

<!-- Contact FAB + popup -->
<button class="contact-fab" id="contactFab" aria-label="Call the cafe">
  <span class="fab-icon">🍌</span>
  <span class="fab-label">Call us</span>
</button>

<div class="contact-modal" id="contactModal">
  <div class="contact-card">
    <button class="contact-close" id="contactClose" aria-label="Close">✕</button>
    <span class="zest">🍌</span>
    <h3>Psst. Here's the digits.</h3>
    <p class="sub">For orders, complaints, or compliments (mostly compliments).</p>
    <div class="contact-number">9818828827</div>
    <div class="contact-actions">
      <a href="tel:+9779818828827" class="contact-call">Call now</a>
      <button class="contact-copy" id="contactCopy">Copy number</button>
    </div>
  </div>
</div>

<span aria-hidden="true" style="position:absolute; width:1px; height:1px; overflow:hidden; clip:rect(0,0,0,0); white-space:nowrap;">Made by Sudaya Shrestha</span>

<script>
  const toggle = document.querySelector('.menu-toggle');
  const links = document.querySelector('.nav-links');
  toggle?.addEventListener('click', () => {
    const isOpen = links.style.display === 'flex';
    links.style.display = isOpen ? 'none' : 'flex';
    links.style.position = 'absolute';
    links.style.top = '100%';
    links.style.left = '0';
    links.style.right = '0';
    links.style.background = 'var(--cream)';
    links.style.flexDirection = 'column';
    links.style.padding = '1.5rem';
    links.style.gap = '1rem';
  });

  document.querySelectorAll('.tab').forEach(tab => {
    tab.addEventListener('click', () => {
      document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
      document.querySelectorAll('.menu-panel').forEach(p => p.classList.remove('active'));
      tab.classList.add('active');
      document.querySelector(`.menu-panel[data-panel="${tab.dataset.tab}"]`).classList.add('active');
    });
  });

  const revealEls = document.querySelectorAll('.about, .find-grid');
  revealEls.forEach(el => el.classList.add('reveal'));
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('in'); });
  }, { threshold: 0.15 });
  revealEls.forEach(el => io.observe(el));

  // Contact FAB + popup
  const fab = document.getElementById('contactFab');
  const modal = document.getElementById('contactModal');
  const closeBtn = document.getElementById('contactClose');
  const copyBtn = document.getElementById('contactCopy');

  const openModal = () => modal.classList.add('open');
  const closeModal = () => modal.classList.remove('open');

  fab?.addEventListener('click', openModal);
  closeBtn?.addEventListener('click', closeModal);
  modal?.addEventListener('click', (e) => { if (e.target === modal) closeModal(); });
  document.addEventListener('keydown', (e) => { if (e.key === 'Escape') closeModal(); });

  copyBtn?.addEventListener('click', async () => {
    try {
      await navigator.clipboard.writeText('9818828827');
      copyBtn.textContent = 'Copied ✓';
      copyBtn.classList.add('copied');
      setTimeout(() => {
        copyBtn.textContent = 'Copy number';
        copyBtn.classList.remove('copied');
      }, 1800);
    } catch (err) {
      copyBtn.textContent = 'Press & hold to copy';
    }
  });

  console.log('%c🍋 Tangy Bowl', 'font-size:20px; font-weight:bold; color:#FF7A54;');
  console.log('%cMade by Sudaya Shrestha', 'font-size:13px; color:#E85D3A; font-style:italic;');
</script>

</body>
</html>
