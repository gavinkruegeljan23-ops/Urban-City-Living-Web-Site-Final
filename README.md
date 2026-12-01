<!DOCTYPE html>
<html lang="en">
<head>
  <!-- Google tag (gtag.js) -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=GTM-PSJBFR4C"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'GTM-PSJBFR4C');
  </script>

  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Urban City Living – Homepage</title>
  <meta name="author" content="Gavin Kruegel">

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      max-width: 1024px;
      margin: 0 auto;
      padding: 36px 20px 50px;
      background-color: #f4f4f4;
      color: #222222;
      font-family: Constantia, "Lucida Bright", "DejaVu Serif", Georgia, serif;
    }

    /* Top Navigation Boxes Bar */
    .top-nav-boxes {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin: 0 auto 28px;
      padding: 12px;
      max-width: 1024px;
      background-color: #111827;
      border: 2px solid #E033FF;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
      font-family: Arial, Helvetica, sans-serif;
    }

    .nav-box {
      display: inline-block;
      padding: 8px 14px;
      background-color: #1f2937;
      color: #ffffff;
      text-decoration: none;
      font-size: 13px;
      font-weight: bold;
      border: 2px solid rgba(224, 51, 255, 0.6);
      box-shadow: 3px 3px 0px #000000;
      transition: all 0.18s ease;
    }

    .nav-box:hover,
    .nav-box.active {
      background-color: #E033FF;
      color: #ffffff;
      border-color: #ffffff;
      transform: translate(-1px, -1px);
      box-shadow: 4px 4px 0px #000000;
    }

    .page-card {
      background-color: #ffffff;
      padding: 36px 28px;
      border: 3px solid #111827;
      border-top: 6px solid #E033FF;
      box-shadow: 8px 8px 0px rgba(17, 24, 39, 0.15);
    }

    .hero {
      text-align: center;
      margin-bottom: 32px;
    }

    h1 {
      font-size: 48pt;
      color: #000000;
      text-shadow:
        0 0 6px #E033FF,
        0 0 12px #E033FF,
        0 0 24px #E033FF;
      margin-bottom: 14px;
      line-height: 1.05;
    }

    .hero p {
      max-width: 720px;
      margin: 0 auto;
      font-size: 14pt;
      line-height: 1.65;
      color: #333333;
    }

    .sections-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .page-tile {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 20px;
      background-color: #fafafa;
      border: 2px solid #111827;
      box-shadow: 5px 5px 0px #111827;
      text-decoration: none;
      color: #111827;
      transition: transform 0.18s ease, box-shadow 0.18s ease, border-color 0.18s ease;
    }

    .page-tile:hover {
      transform: translate(-2px, -2px);
      border-color: #E033FF;
      box-shadow: 7px 7px 0px #E033FF;
    }

    .page-tile h2 {
      font-size: 16pt;
      margin-bottom: 8px;
      color: #111827;
    }

    .page-tile p {
      font-family: Arial, Helvetica, sans-serif;
      font-size: 13px;
      line-height: 1.5;
      color: #4b5563;
      margin-bottom: 14px;
    }

    .tile-link {
      font-family: Arial, Helvetica, sans-serif;
      font-size: 12px;
      font-weight: bold;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: #9333ea;
    }

    @media screen and (max-width: 820px) {
      h1 {
        font-size: 32pt;
      }

      .sections-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media screen and (max-width: 560px) {
      .sections-grid {
        grid-template-columns: 1fr;
      }

      .page-card {
        padding: 24px 18px;
      }
    }

    .site-footer {
      max-width: 1024px;
      margin: 28px auto 0;
      padding: 16px 20px;
      background: #111827;
      color: #e5e7eb;
      text-align: center;
      border: 2px solid #E033FF;
      font-family: Arial, Helvetica, sans-serif;
      font-size: 13px;
    }
  </style>
</head>
<body>
  <nav class="top-nav-boxes">
    <a class="nav-box active" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Homepage/">Homepage</a>
    <a class="nav-box" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Basic-Info/">Basic Info</a>
    <a class="nav-box" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Video/">Intro Video</a>
    <a class="nav-box" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Form-Fillout/">Form Fillout</a>
    <a class="nav-box" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Responsive-Design/">Responsive</a>
    <a class="nav-box" href="https://gavinkruegeljan23-ops.github.io/Website-FInal-Grid-Layout/">Grid Layout</a>
    <a class="nav-box" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Animation/">Animation</a>
  </nav>

  <main class="page-card">
    <section class="hero">
      <h1>Urban City Living</h1>
      <p>
        Explore the rhythm, architecture, photography, and motion of city life across six dedicated pages—from skyline reflections and an intro video to responsive layouts, a CSS grid gallery, an interactive contact form, and a night-city animation.
      </p>
    </section>
    <div class="sections-grid">
      <a class="page-tile" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Basic-Info/">
        <div>
          <h2>Basic Info</h2>
          <p>Skyline photography, drop-cap typography, and reflections on everyday city routines and evening calm.</p>
        </div>
        <span class="tile-link">Open Basic Info &rarr;</span>
      </a>
      <a class="page-tile" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Video/">
        <div>
          <h2>Intro Video</h2>
          <p>A widescreen introduction to the Urban City Living theme and metropolitan pace.</p>
        </div>
        <span class="tile-link">Open Intro Video &rarr;</span>
      </a>
      <a class="page-tile" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Form-Fillout/">
        <div>
          <h2>Form Fillout</h2>
          <p>Interactive contact form featuring contact fields, OS choices, service checkboxes, and timeframe options.</p>
        </div>
        <span class="tile-link">Open Form Fillout &rarr;</span>
      </a>
      <a class="page-tile" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Responsive-Design/">
        <div>
          <h2>Responsive</h2>
          <p>Desktop and mobile media queries (&le; 750px) paired with vertical city architecture photography.</p>
        </div>
        <span class="tile-link">Open Responsive &rarr;</span>
      </a>
      <a class="page-tile" href="https://gavinkruegeljan23-ops.github.io/Website-FInal-Grid-Layout/">
        <div>
          <h2>Grid Layout</h2>
          <p>A 2&times;2 square CSS Grid photo showcase displaying four urban photos cleanly aligned.</p>
        </div>
        <span class="tile-link">Open Grid Layout &rarr;</span>
      </a>
      <a class="page-tile" href="https://gavinkruegeljan23-ops.github.io/Website-Final-Animation/">
        <div>
          <h2>Animation</h2>
          <p>A layered night skyline stage with a red sports car driving forward across the street.</p>
        </div>
        <span class="tile-link">Open Animation &rarr;</span>
      </a>
    </div>
  </main>

  <footer class="site-footer">
    &copy; 2026 Gavin Kruegel | Urban City Living
  </footer>
</body>
</html>
