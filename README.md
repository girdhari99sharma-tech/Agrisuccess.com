<!--
Simple Website Starter (Single-file)
Open this file in a browser to see the site. Save as index.html.
Instructions:
 1. Save this content into a file named `index.html` on your computer.
 2. Open it in any browser (double-click the file).
 3. To make changes, edit the HTML/CSS/JS sections below and refresh the browser.

Quick deploy options:
 - GitHub Pages: create a repo, push this file as index.html to the main branch, enable Pages.
 - Netlify / Vercel: drag-and-drop the file in their dashboard for instant hosting.

If you want, I can customize this template (colors, logo, extra pages) — tell me what to change.
-->

<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Krishi Guide - Starter Website</title>
  <meta name="description" content="All-in-one agriculture guide for students">
  <style>
    /* Simple, modern responsive styles */
    :root{
      --bg:#f6f7fb; --card:#ffffff; --accent:#2b8a8a; --muted:#666;
      --radius:12px; --gap:18px; font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:#111}
    .container{max-width:1000px;margin:32px auto;padding:0 20px}

    header{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,var(--accent), #0b6b6b);display:flex;align-items:center;justify-content:center;color:white;font-weight:700}
    nav a{margin-left:16px;text-decoration:none;color:var(--muted);font-weight:600}

    .hero{margin-top:28px;background:linear-gradient(180deg, rgba(43,138,138,0.08), transparent);padding:28px;border-radius:var(--radius);display:grid;grid-template-columns:1fr 320px;gap:20px;align-items:center}
    .hero h1{margin:0 0 8px 0;font-size:28px}
    .hero p{margin:0;color:var(--muted)}
    .cta{margin-top:16px}
    .btn{display:inline-block;padding:10px 16px;border-radius:10px;background:var(--accent);color:white;text-decoration:none;font-weight:700}

    .card{background:var(--card);padding:18px;border-radius:12px;box-shadow:0 6px 18px rgba(2,6,23,0.06)}
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-top:20px}
    .feature h3{margin:0 0 8px 0}
    .muted{color:var(--muted)}

    footer{margin:32px 0 80px 0;color:var(--muted);font-size:14px}

    /* Responsive */
    @media (max-width:880px){
      .hero{grid-template-columns:1fr;}
      .grid{grid-template-columns:repeat(2,1fr)}
    }
    @media (max-width:520px){
      nav a{display:none}
      .grid{grid-template-columns:1fr}
      .logo{width:40px;height:40px}
    }

    /* Simple form styles */
    form input, form textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #edf0f5;margin-top:8px}
    form button{margin-top:10px}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">KG</div>
        <div>
          <div style="font-weight:800">Krishi Guide</div>
          <div class="muted" style="font-size:13px">All-in-one Agriculture Guide</div>
        </div>
      </div>
      <nav>
        <a href="#about">About</a>
        <a href="#courses">Topics</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <section class="hero card" aria-labelledby="hero-heading">
      <div>
        <h1 id="hero-heading">Complete Agriculture Guide — पढ़ें, समझें, सफलता पाएं</h1>
        <p>Short and clear notes, diagrams, and practice tests for all agriculture competitive exams — JAT, AFO, Supervisor और और.</p>
        <div class="cta">
          <a class="btn" href="#courses">Start Learning</a>
        </div>

        <div class="grid" style="margin-top:18px">
          <div class="card feature">
            <h3>किसान और फसल</h3>
            <p class="muted">Soil, Cropping Systems, Irrigation</p>
          </div>
          <div class="card feature">
            <h3>पशुपालन</h3>
            <p class="muted">Dairy, Breeds, Health</p>
          </div>
          <div class="card feature">
            <h3>कीट एवं रोग</h3>
            <p class="muted">IPM, Plant Pathology, Biological Control</p>
          </div>
        </div>
      </div>

      <aside class="card" style="padding:20px">
        <h3 style="margin-top:0">Quick Links</h3>
        <ul class="muted">
          <li>Chapter-wise Notes</li>
          <li>MCQs & Model Tests</li>
          <li>Past Year Papers</li>
        </ul>
        <hr style="margin:12px 0">
        <div>
          <strong>Get free PDF</strong>
          <p class="muted">Enter email below to get a starter PDF (demo only).</p>
          <form id="lead-form" onsubmit="leadSubmit(event)">
            <input type="email" id="email" placeholder="your@email.com" required>
            <button class="btn" type="submit">Send PDF</button>
          </form>
          <p id="lead-msg" class="muted" style="font-size:13px;margin-top:8px"></p>
        </div>
      </aside>
    </section>

    <section id="about" style="margin-top:22px">
      <div class="card">
        <h2>About</h2>
        <p class="muted">This template is a starting point. Add chapters, diagrams, and practice sets. Files are static — perfect for GitHub Pages or Netlify.</p>
      </div>
    </section>

    <section id="courses" style="margin-top:18px">
      <h2>Topics</h2>
      <div class="grid">
        <div class="card">
          <h3>Agronomy</h3>
          <p class="muted">Soil prep, cropping systems, nutrient management.</p>
        </div>
        <div class="card">
          <h3>Horticulture</h3>
          <p class="muted">Fruits, Vegetables, Post-harvest.</p>
        </div>
        <div class="card">
          <h3>Entomology</h3>
          <p class="muted">Pests and IPM strategies.</p>
        </div>
      </div>
    </section>

    <section id="contact" style="margin-top:18px">
      <div class="card">
        <h2>Contact</h2>
        <p class="muted">Send a message to request chapters or ask for custom changes.</p>
        <form onsubmit="contactSubmit(event)">
          <label class="muted">Name</label>
          <input type="text" id="name" placeholder="Your name" required>
          <label class="muted">Message</label>
          <textarea id="message" rows="4" placeholder="What do you want?" required></textarea>
          <button class="btn" type="submit">Send</button>
        </form>
        <p id="contact-msg" class="muted" style="margin-top:8px"></p>
      </div>
    </section>

    <footer>
      © Krishi Guide • Built with simple HTML/CSS • Need help deploying? Ask Raj.
    </footer>
  </div>

  <script>
    function leadSubmit(e){
      e.preventDefault();
      const email = document.getElementById('email').value;
      document.getElementById('lead-msg').textContent = `Thanks! (Demo) We would send starter PDF to ${email} — for now, save this page.`;
      e.target.reset();
    }
    function contactSubmit(e){
      e.preventDefault();
      const name = document.getElementById('name').value;
      document.getElementById('contact-msg').textContent = `Thanks ${name}! Message received (demo).`;
      e.target.reset();
    }
  </script>
</body>
</html>
