<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>NEAT™ – Automatic Bed Maker</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="description" content="NEAT is a minimal automatic bed-making system that straightens your sheets using hidden air channels built into the bedding." />

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <style>
    :root {
      --bg: #f5f5f7;
      --bg-card: #ffffff;
      --primary: #111111;
      --accent: #0071e3;
      --muted: #7d7d7d;
      --border: #e1e1e5;
      --radius-lg: 24px;
      --radius-md: 16px;
      --shadow-soft: 0 18px 40px rgba(0,0,0,0.04);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Inter", system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      background: radial-gradient(circle at top left, #ffffff 0, #f1f1f5 45%, #e9edf2 100%);
      color: var(--primary);
      line-height: 1.5;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    img {
      max-width: 100%;
      display: block;
    }

    .page {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* NAVBAR */
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(18px);
      background: rgba(245,245,247,0.9);
      border-bottom: 1px solid rgba(225,225,229,0.7);
    }

    .nav {
      max-width: 1120px;
      margin: 0 auto;
      padding: 14px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .nav-left {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo-mark {
      width: 26px;
      height: 26px;
      border-radius: 50%;
      background: #ffffff;
      box-shadow: 0 8px 20px rgba(0,0,0,0.05);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      font-weight: 700;
    }

    .logo-text {
      font-weight: 600;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      font-size: 13px;
    }

    .nav-links {
      display: flex;
      gap: 18px;
      font-size: 14px;
      color: var(--muted);
    }

    .nav-links a {
      position: relative;
      padding-bottom: 2px;
    }

    .nav-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      height: 1px;
      width: 0;
      background: var(--primary);
      transition: width 0.2s;
    }

    .nav-links a:hover::after {
      width: 100%;
    }

    .nav-cta {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .btn {
      border-radius: 999px;
      padding: 8px 20px;
      font-size: 14px;
      font-weight: 500;
      border: 1px solid transparent;
      cursor: pointer;
      background: transparent;
      transition: all 0.18s ease;
    }

    .btn-outline {
      border-color: rgba(0,0,0,0.12);
      background: rgba(255,255,255,0.8);
    }

    .btn-outline:hover {
      background: #ffffff;
      border-color: rgba(0,0,0,0.18);
      box-shadow: 0 10px 25px rgba(0,0,0,0.06);
    }

    .btn-primary {
      background: var(--accent);
      color: #ffffff;
      box-shadow: 0 12px 26px rgba(0,113,227,0.35);
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 18px 36px rgba(0,113,227,0.45);
    }

    main {
      flex: 1;
    }

    section {
      padding: 64px 20px;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
    }

    /* HERO */
    .hero {
      padding-top: 40px;
      padding-bottom: 72px;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
      gap: 40px;
      align-items: center;
    }

    .eyebrow {
      font-size: 13px;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--muted);
      margin-bottom: 14px;
    }

    .hero h1 {
      font-size: clamp(32px, 4vw, 44px);
      line-height: 1.1;
      margin-bottom: 16px;
    }

    .hero-sub {
      font-size: 16px;
      color: var(--muted);
      max-width: 460px;
      margin-bottom: 22px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 18px;
    }

    .hero-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 8px;
      font-size: 13px;
      color: var(--muted);
    }

    .pill {
      padding: 5px 12px;
      border-radius: 999px;
      border: 1px solid rgba(0,0,0,0.08);
      background: rgba(255,255,255,0.7);
    }

    .hero-media {
      background: rgba(255,255,255,0.9);
      border-radius: var(--radius-lg);
      padding: 18px;
      box-shadow: var(--shadow-soft);
      border: 1px solid rgba(255,255,255,0.9);
    }

    .hero-bed {
      border-radius: var(--radius-md);
      overflow: hidden;
      background: linear-gradient(145deg,#f7f7fa,#e9ecf2);
      position: relative;
      padding: 26px;
    }

    .bed-shape {
      background: #ffffff;
      height: 220px;
      border-radius: 22px;
      position: relative;
      box-shadow: 0 28px 80px rgba(0,0,0,0.07);
      overflow: hidden;
    }

    .bed-top {
      position: absolute;
      inset: 0;
      background: linear-gradient(to bottom,#ffffff,#f1f1f6);
    }

    .bed-device {
      position: absolute;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%);
      width: 55%;
      height: 54px;
      border-radius: 20px;
      background: #fdfdfd;
      box-shadow: 0 14px 40px rgba(0,0,0,0.07);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
      font-weight: 600;
      color: #4b4b4f;
    }

    .device-tubes {
      position: absolute;
      bottom: 46px;
      left: 10%;
      right: 10%;
      height: 28px;
      background: radial-gradient(circle at 0 0, #e6e7ec 0, transparent 65%);
      opacity: 0.9;
    }

    .hero-tagline {
      margin-top: 14px;
      font-size: 13px;
      color: var(--muted);
    }

    /* SECTIONS */

    .sec-header {
      text-align: center;
      margin-bottom: 36px;
    }

    .sec-header h2 {
      font-size: 26px;
      margin-bottom: 8px;
    }

    .sec-header p {
      color: var(--muted);
      font-size: 15px;
      max-width: 480px;
      margin: 0 auto;
    }

    .feature-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 22px;
    }

    .card {
      background: var(--bg-card);
      border-radius: var(--radius-md);
      padding: 20px 20px 18px;
      box-shadow: var(--shadow-soft);
      border: 1px solid var(--border);
    }

    .card h3 {
      font-size: 17px;
      margin-bottom: 6px;
    }

    .card p {
      font-size: 14px;
      color: var(--muted);
    }

    .card small {
      display: block;
      margin-top: 8px;
      font-size: 12px;
      color: #a0a0aa;
    }

    /* HOW IT WORKS */

    .how-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
      gap: 32px;
      align-items: center;
    }

    .steps {
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .step {
      display: flex;
      gap: 12px;
      align-items: flex-start;
    }

    .step-index {
      width: 26px;
      height: 26px;
      border-radius: 999px;
      border: 1px solid rgba(0,0,0,0.14);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 12px;
      font-weight: 500;
      background: #fff;
      flex-shrink: 0;
    }

    .step h3 {
      font-size: 15px;
      margin-bottom: 4px;
    }

    .step p {
      font-size: 14px;
      color: var(--muted);
    }

    .diagram {
      background: var(--bg-card);
      border-radius: var(--radius-lg);
      padding: 22px;
      box-shadow: var(--shadow-soft);
      border: 1px solid var(--border);
      font-size: 13px;
    }

    .diagram-title {
      font-weight: 600;
      margin-bottom: 8px;
    }

    .diagram-bed {
      margin-top: 12px;
      border-radius: 16px;
      border: 1px dashed #d1d1dc;
      padding: 18px;
      background: #fafbff;
    }

    .diagram-row {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      color: var(--muted);
    }

    /* PRICING */

    .pricing-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
      gap: 28px;
      align-items: center;
    }

    .price-card {
      background: #111111;
      color: #ffffff;
      border-radius: var(--radius-lg);
      padding: 28px 24px;
      box-shadow: 0 30px 80px rgba(0,0,0,0.35);
    }

    .price-card h3 {
      font-size: 22px;
      margin-bottom: 8px;
    }

    .price-tag {
      font-size: 32px;
      font-weight: 600;
      margin: 8px 0 4px;
    }

    .price-tag span {
      font-size: 15px;
      font-weight: 400;
      opacity: 0.9;
    }

    .price-note {
      font-size: 13px;
      color: #c0c0c8;
      margin-bottom: 16px;
    }

    .price-list {
      list-style: none;
      margin: 14px 0 20px;
      font-size: 14px;
    }

    .price-list li {
      margin-bottom: 6px;
      display: flex;
      gap: 8px;
      align-items: flex-start;
    }

    .price-dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #ffffff;
      margin-top: 6px;
      flex-shrink: 0;
    }

    .price-cta {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 12px;
    }

    .btn-light {
      background: #ffffff;
      color: #111111;
      border-radius: 999px;
      border: none;
      padding: 9px 20px;
      font-size: 14px;
      font-weight: 500;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
      box-shadow: 0 16px 40px rgba(0,0,0,0.35);
    }

    .btn-light:hover {
      transform: translateY(-1px);
      box-shadow: 0 22px 50px rgba(0,0,0,0.5);
    }

    .company-copy p {
      font-size: 14px;
      color: var(--muted);
      margin-bottom: 10px;
    }

    /* FAQ */

    .faq-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
      gap: 30px;
    }

    .faq-item {
      margin-bottom: 18px;
    }

    .faq-item h3 {
      font-size: 15px;
      margin-bottom: 4px;
    }

    .faq-item p {
      font-size: 14px;
      color: var(--muted);
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 10px;
      border-radius: 999px;
      background: rgba(0,113,227,0.09);
      color: #004a9e;
      font-size: 12px;
      margin-top: 8px;
    }

    /* FOOTER */

    footer {
      border-top: 1px solid var(--border);
      padding: 24px 20px 32px;
      color: var(--muted);
      font-size: 13px;
      background: rgba(248,248,250,0.8);
    }

    .footer-inner {
      max-width: 1120px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 10px;
    }

    .footer-links {
      display: flex;
      gap: 12px;
    }

    .footer-links a:hover {
      color: #444;
    }

    /* RESPONSIVE */

    @media (max-width: 880px) {
      .hero-grid,
      .how-grid,
      .pricing-grid,
      .faq-grid {
        grid-template-columns: minmax(0, 1fr);
      }
      .hero {
        padding-top: 24px;
      }
    }

    @media (max-width: 720px) {
      .nav {
        flex-wrap: wrap;
      }
      .nav-links {
        display: none;
      }
      .nav-cta {
        margin-left: auto;
      }
      section {
        padding: 52px 16px;
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <header>
      <nav class="nav">
        <div class="nav-left">
          <div class="logo-mark">N</div>
          <div class="logo-text">NEAT</div>
        </div>
        <div class="nav-links">
          <a href="#how">How it works</a>
          <a href="#features">Features</a>
          <a href="#pricing">Pricing</a>
          <a href="#company">Company</a>
        </div>
        <div class="nav-cta">
          <button class="btn btn-outline" onclick="scrollToId('pricing')">Pre-order</button>
          <button class="btn btn-primary" onclick="scrollToId('hero')">Watch demo</button>
        </div>
      </nav>
    </header>

    <main>
      <!-- HERO -->
      <section class="hero" id="hero">
        <div class="container hero-grid">
          <div>
            <div class="eyebrow">Automatic bed maker</div>
            <h1>Make your bed<br />without making it.</h1>
            <p class="hero-sub">
              NEAT™ is a minimal device that connects to hidden air channels in your sheets.
              Press one button and your bed straightens itself in seconds.
            </p>
            <div class="hero-actions">
              <button class="btn btn-primary" onclick="scrollToId('pricing')">Pre-order NEAT</button>
              <button class="btn btn-outline" onclick="scrollToId('how')">See how it works</button>
            </div>
            <div class="hero-meta">
              <div class="pill">Ships 2026 &bull; Limited first batch</div>
              <div>⏱ Under 30 seconds per bed</div>
            </div>
          </div>

          <div class="hero-media">
            <div class="hero-bed" aria-hidden="true">
              <div class="bed-shape">
                <div class="bed-top"></div>
                <div class="device-tubes"></div>
                <div class="bed-device">Neat</div>
              </div>
            </div>
            <p class="hero-tagline">
              A low-profile unit sits at the foot of your bed, feeding air through soft tubes
              into channels sewn inside NEAT bedding to flatten and smooth your sheets.
            </p>
          </div>
        </div>
      </section>

      <!-- FEATURES -->
      <section id="features">
        <div class="container">
          <div class="sec-header">
            <h2>Built to disappear into your bedroom.</h2>
            <p>Minimal hardware, invisible tubes, and bedding that looks perfectly normal until you press the button.</p>
          </div>

          <div class="feature-grid">
            <div class="card">
              <h3>Hidden air channels</h3>
              <p>Our fitted sheet and duvet include ultra-thin air channels that sit inside the fabric, so you don’t see or feel the tech while you sleep.</p>
              <small>Compatible with most queen and king mattresses.</small>
            </div>
            <div class="card">
              <h3>Single-button control</h3>
              <p>Tap the top of the NEAT unit or use the app to trigger a full bed-make cycle, a quick refresh, or a scheduled daily tidy.</p>
              <small>Optional haptic feedback for night-time use.</small>
            </div>
            <div class="card">
              <h3>Whisper-quiet motor</h3>
              <p>Engineered for early mornings. The pressure system is tuned to run under 35 dB, quieter than a typical bedroom fan.</p>
              <small>“Silent Mode” for shared rooms and apartments.</small>
            </div>
            <div class="card">
              <h3>Hotel-level finish</h3>
              <p>Corner channels tighten the edges while the main channels stretch the top surface, leaving your bed smooth, crisp, and photo-ready.</p>
              <small>Choose Relaxed, Crisp, or Hotel profiles in the app.</small>
            </div>
          </div>
        </div>
      </section>

      <!-- HOW IT WORKS -->
      <section id="how">
        <div class="container how-grid">
          <div>
            <div class="sec-header" style="text-align:left;margin-bottom:22px;">
              <h2>How NEAT works.</h2>
              <p>Inside the bedding, a network of soft channels inflates and deflates in a precise sequence to pull every wrinkle flat.</p>
            </div>

            <div class="steps">
              <div class="step">
                <div class="step-index">1</div>
                <div>
                  <h3>Attach the tubes once.</h3>
                  <p>Connect the flexible tubes from the NEAT unit to discreet ports at the foot of your NEAT sheets and duvet. They lock in with a soft, magnetic click.</p>
                </div>
              </div>
              <div class="step">
                <div class="step-index">2</div>
                <div>
                  <h3>Press the button.</h3>
                  <p>NEAT sends controlled air pressure into the bedding channels. The fabric stretches tight, lifting and straightening the sheets and duvet.</p>
                </div>
              </div>
              <div class="step">
                <div class="step-index">3</div>
                <div>
                  <h3>Sheets fall perfectly into place.</h3>
                  <p>Air slowly releases, allowing your bedding to settle flat. Corner channels hold the edges in place for a clean, hotel-style finish.</p>
                </div>
              </div>
              <div class="step">
                <div class="step-index">4</div>
                <div>
                  <h3>Set it and forget it.</h3>
                  <p>Use the app to schedule NEAT to make your bed after you leave for the day, or run a quick refresh before guests arrive.</p>
                </div>
              </div>
            </div>
          </div>

          <div>
            <div class="diagram">
              <div class="diagram-title">System overview</div>
              <p>NEAT combines a silent pressure unit, flexible tubing, and custom bedding to automate the bed-making process without adding visible clutter.</p>
              <div class="diagram-bed">
                <div class="diagram-row">
                  <span>Top layer</span>
                  <span>NEAT duvet with internal channels</span>
                </div>
                <div class="diagram-row" style="margin-top:6px;">
                  <span>Middle layer</span>
                  <span>Standard comforter or insert</span>
                </div>
                <div class="diagram-row" style="margin-top:6px;">
                  <span>Base layer</span>
                  <span>NEAT fitted sheet with edge channels</span>
                </div>
                <div class="diagram-row" style="margin-top:10px;">
                  <span>Foot of bed</span>
                  <span>Low-profile NEAT unit + tubes</span>
                </div>
              </div>
              <p style="margin-top:10px;">
                Everything is designed so your bed still looks like a normal bed—only impossibly neat.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- PRICING + COMPANY -->
      <section id="pricing">
        <div class="container pricing-grid">
          <div class="price-card">
            <h3>NEAT Starter Set</h3>
            <div class="price-tag">$349 <span>USD</span></div>
            <p class="price-note">Special early pre-order pricing for the first production run.</p>

            <ul class="price-list">
              <li>
                <div class="price-dot"></div>
                <span>1 × NEAT bed-side air unit</span>
              </li>
              <li>
                <div class="price-dot"></div>
                <span>1 × NEAT fitted sheet with internal air channels</span>
              </li>
              <li>
                <div class="price-dot"></div>
                <span>1 × NEAT duvet cover with integrated channels</span>
              </li>
              <li>
                <div class="price-dot"></div>
                <span>Magnetic tube connection kit</span>
              </li>
              <li>
                <div class="price-dot"></div>
                <span>iOS + Android app access</span>
              </li>
            </ul>

            <div class="price-cta">
              <button class="btn-light" onclick="fakeCheckout()">Pre-order NEAT</button>
              <button class="btn btn-outline" style="background:transparent;border-color:#ffffff;color:#ffffff;" onclick="scrollToId('faq')">
                Questions? Read FAQ
              </button>
            </div>
          </div>

          <div id="company" class="company-copy">
            <div class="sec-header" style="text-align:left;margin-bottom:14px;">
              <h2>About Neat Home.</h2>
              <p>We build home automation that disappears into the background so you can focus on living, not maintaining.</p>
            </div>
            <p>
              NEAT Home is a small team of designers and engineers obsessed with the quiet details of everyday life.
              We started with the most obvious visual signal of a “put together” room: a made bed.
            </p>
            <p>
              Instead of adding another loud robot to your home, we designed NEAT to feel like part of your bedding—
              soft, minimal, and nearly invisible when not in use.
            </p>
            <p>
              Our mission is simple: reduce tiny daily chores so your space resets itself with as little input as possible.
              One button. One habit. A room that takes care of itself.
            </p>
            <div class="badge">
              <span>🏠</span> Designed for real bedrooms, not showrooms.
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section id="faq">
        <div class="container">
          <div class="sec-header">
            <h2>FAQ</h2>
            <p>Quick answers to the most common questions about NEAT.</p>
          </div>

          <div class="faq-grid">
            <div>
              <div class="faq-item">
                <h3>Will I feel the channels while I sleep?</h3>
                <p>
                  No. The channels are ultra-thin and embedded inside padded layers of the sheet and duvet.
                  In testing, users reported that NEAT bedding feels like a standard premium cotton set.
                </p>
              </div>
              <div class="faq-item">
                <h3>Does NEAT work with any bed frame?</h3>
                <p>
                  NEAT is designed for most platform and box-spring beds. The unit sits at the foot of the bed or slightly under it,
                  with tubes routed discreetly beneath the duvet.
                </p>
              </div>
              <div class="faq-item">
                <h3>What happens if a tube disconnects?</h3>
                <p>
                  The system automatically pauses and alerts you in the app. Re-attaching the magnetic connector takes a few seconds,
                  and you can restart the cycle instantly.
                </p>
              </div>
            </div>
            <div>
              <div class="faq-item">
                <h3>How loud is NEAT?</h3>
                <p>
                  In normal mode, NEAT runs at under 35 dB—quieter than most white-noise machines.
                  “Night Mode” further reduces motor speed for ultra-quiet operation.
                </p>
              </div>
              <div class="faq-item">
                <h3>Do I have to use the app?</h3>
                <p>
                  No. You can trigger a full bed-make cycle using the physical button on the unit.
                  The app simply adds scheduling, profiles, and customization options.
                </p>
              </div>
              <div class="faq-item">
                <h3>When will pre-orders ship?</h3>
                <p>
                  Our first production run is targeting early 2026. We’ll send regular updates as we finalize manufacturing and certifications.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FINAL CTA -->
      <section>
        <div class="container" style="text-align:center;">
          <div class="sec-header">
            <h2>Ready to wake up to a made bed?</h2>
            <p>Reserve your NEAT unit today and be part of the first homes to automate the simplest daily chore.</p>
          </div>
          <button class="btn btn-primary" onclick="fakeCheckout()">Reserve my NEAT</button>
          <p style="margin-top:10px;font-size:13px;color:var(--muted);">
            No charge today. You’ll be notified before units ship.
          </p>
        </div>
      </section>
    </main>

    <footer>
      <div class="footer-inner">
        <span>© 2025 NEAT Home Automation, Inc.</span>
        <div class="footer-links">
          <a href="#hero">Top</a>
          <a href="#company">Company</a>
          <a href="#faq">FAQ</a>
        </div>
      </div>
    </footer>
  </div>

  <script>
    function scrollToId(id) {
      const el = document.getElementById(id);
      if (el) {
        el.scrollIntoView({ behavior: 'smooth' });
      }
    }

    function fakeCheckout() {
      alert("This is a demo site.\nIn a real launch, this button would take you to a secure checkout for NEAT™.");
    }
  </script>
</body>
</html>
