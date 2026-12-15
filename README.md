<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="sagarelectronic - reliable electronics sales and service.">
  <title>sagarelectronic | Electronics Store</title>
  <style>
    :root { --navy:#0b1633; --blue:#2563eb; --cyan:#38bdf8; --ink:#172033; --muted:#64748b; --paper:#f7f9fc; }
    * { box-sizing:border-box; }
    html { scroll-behavior:smooth; }
    body { margin:0; font-family:Arial, Helvetica, sans-serif; color:var(--ink); background:white; }
    header { background:var(--navy); color:white; }
    nav { max-width:1100px; margin:auto; height:72px; display:flex; align-items:center; justify-content:space-between; padding:0 24px; }
    .brand { font-size:22px; font-weight:800; letter-spacing:-.5px; }
    .brand span { color:var(--cyan); }
    nav a { color:white; text-decoration:none; margin-left:20px; font-size:14px; }
    .hero { max-width:1100px; margin:auto; min-height:520px; display:grid; grid-template-columns:1.1fr .9fr; align-items:center; gap:48px; padding:64px 24px; }
    .eyebrow { color:var(--cyan); font-weight:800; letter-spacing:1.5px; font-size:13px; }
    h1 { margin:14px 0 20px; font-size:58px; line-height:1.02; letter-spacing:-3px; }
    h1 span { color:var(--cyan); }
    .hero p { max-width:590px; color:#cbd5e1; font-size:18px; line-height:1.7; }
    .actions { display:flex; gap:12px; margin-top:30px; }
    .button { display:inline-block; border-radius:8px; padding:14px 20px; background:var(--cyan); color:var(--navy); font-weight:800; text-decoration:none; }
    .button.secondary { background:transparent; color:white; border:1px solid #334155; }
    .device { aspect-ratio:1; border-radius:28px; background:linear-gradient(145deg,#1d4ed8,#38bdf8); display:grid; place-items:center; box-shadow:0 30px 70px rgba(0,0,0,.28); }
    .device-inner { width:68%; height:68%; border-radius:22px; border:14px solid white; display:grid; place-items:center; font-size:56px; box-shadow:inset 0 0 30px rgba(11,22,51,.15); }
    section { padding:74px 24px; }
    .container { max-width:1100px; margin:auto; }
    h2 { margin:8px 0 38px; font-size:38px; letter-spacing:-1.5px; }
    .grid { display:grid; grid-template-columns:repeat(3,1fr); gap:20px; }
    .card { background:var(--paper); border:1px solid #e8edf5; border-radius:16px; padding:28px; }
    .icon { width:44px; height:44px; border-radius:10px; background:#dbeafe; color:#1d4ed8; display:grid; place-items:center; font-size:22px; }
    .card h3 { margin:18px 0 10px; }
    .card p { color:var(--muted); line-height:1.6; }
    .cta { background:var(--navy); color:white; text-align:center; }
    .cta h2 { margin:0 0 14px; }
    .cta p { color:#cbd5e1; margin:0 0 24px; }
    footer { padding:24px; text-align:center; color:#94a3b8; background:#070d20; font-size:14px; }
    @media (max-width:760px) {
      nav a { display:none; }
      .hero { grid-template-columns:1fr; min-height:auto; padding-top:48px; }
      h1 { font-size:44px; }
      .device { max-width:330px; width:100%; margin:auto; }
      .grid { grid-template-columns:1fr; }
    }
  </style>
</head>
<body>
  <header>
    <nav>
      <div class="brand">sagar<span>electronic</span></div>
      <div><a href="#services">Services</a><a href="#contact">Contact</a></div>
    </nav>
    <div class="hero">
      <div>
        <div class="eyebrow">SMART TECHNOLOGY • RELIABLE SERVICE</div>
        <h1>Powering your <span>digital life.</span></h1>
        <p>Discover quality electronics, dependable support, and practical solutions for your home or business.</p>
        <div class="actions">
          <a class="button" href="#services">Explore services</a>
          <a class="button secondary" href="#contact">Get in touch</a>
        </div>
      </div>
      <div class="device" aria-label="Electronic device illustration"><div class="device-inner">⚡</div></div>
    </div>
  </header>

  <section id="services">
    <div class="container">
      <div class="eyebrow" style="color:#2563eb">WHAT WE OFFER</div>
      <h2>Reliable electronics solutions</h2>
      <div class="grid">
        <article class="card"><div class="icon">▣</div><h3>Products</h3><p>Find useful electronics and accessories selected for quality and value.</p></article>
        <article class="card"><div class="icon">⌁</div><h3>Repair & Support</h3><p>Friendly guidance and professional support for everyday technology needs.</p></article>
        <article class="card"><div class="icon">◆</div><h3>Business Solutions</h3><p>Practical technology solutions to help homes and small businesses grow.</p></article>
      </div>
    </div>
  </section>

  <section class="cta" id="contact">
    <div class="container">
      <h2>Have a question?</h2>
      <p>We are ready to help you find the right solution.</p>
      <a class="button" href="mailto:hello@sagarelectronic.com">Contact us</a>
    </div>
  </section>

  <footer>© 2026 sagarelectronic. All rights reserved.</footer>
</body>
</html>
