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
  <nav class="top-nav-boxes" aria-label="Page Navigation">
    <a href="index.html" class="nav-box active">Homepage</a>
    <a href="basic.html" class="nav-box">Basic Info</a>
    <a href="video.html" class="nav-box">Intro Video</a>
    <a href="form.html" class="nav-box">Form Fillout</a>
    <a href="responsive.html" class="nav-box">Responsive</a>
    <a href="grid.html" class="nav-box">Grid Layout</a>
    <a href="animation.html" class="nav-box">Animation</a>
  </nav>

  <main class="page-card">
    <section class="hero">
      <h1>Urban City Living</h1>
      <p>
        Explore the rhythm, architecture, photography, and motion of city life across six dedicated pages—from skyline reflections and an intro video to responsive layouts, a CSS grid gallery, an interactive contact form, and a night-city animation.
      </p>
    </section>
    <div class="sections-grid">
      <a href="basic.html" class="page-tile">
        <div>
          <h2>Basic Info</h2>
          <p>Skyline photography, drop-cap typography, and reflections on everyday city routines and evening calm.</p>
        </div>
        <span class="tile-link">Open Basic Info &rarr;</span>
      </a>
      <a href="video.html" class="page-tile">
        <div>
          <h2>Intro Video</h2>
          <p>A widescreen introduction to the Urban City Living theme and metropolitan pace.</p>
        </div>
        <span class="tile-link">Open Intro Video &rarr;</span>
      </a>
      <a href="form.html" class="page-tile">
        <div>
          <h2>Form Fillout</h2>
          <p>Interactive contact form featuring contact fields, OS choices, service checkboxes, and timeframe options.</p>
        </div>
        <span class="tile-link">Open Form Fillout &rarr;</span>
      </a>
      <a href="responsive.html" class="page-tile">
        <div>
          <h2>Responsive</h2>
          <p>Desktop and mobile media queries (&le; 750px) paired with vertical city architecture photography.</p>
        </div>
        <span class="tile-link">Open Responsive &rarr;</span>
      </a>
      <a href="grid.html" class="page-tile">
        <div>
          <h2>Grid Layout</h2>
          <p>A 2&times;2 square CSS Grid photo showcase displaying four urban photos cleanly aligned.</p>
        </div>
        <span class="tile-link">Open Grid Layout &rarr;</span>
      </a>
      <a href="animation.html" class="page-tile">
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
  <title>Urban City Living | Photography &amp; Reflections on Everyday City Life</title>
  <meta name="description" content="Explore the energy, quiet evening moments, and daily rhythms of urban city living through original skyline photography and personal reflections.">
  <meta name="keywords" content="urban city living, city skyline photography, city life, urban lifestyle, night skyline">

  <style>
    /* Top Navigation Boxes Bar */
    .top-nav-boxes {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-bottom: 28px;
      padding: 12px;
      background-color: #111827;
      border: 2px solid #E033FF;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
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

    body {
      width: 1024px;
      margin: auto;
      padding: 40px;
      background-color: #f4f4f4;
      font-family: Baskerville, 'Book Antiqua', Palatino, 'Century Schoolbook L', 'Times New Roman', serif;
    }

    /* Title */
    h1 {
      font-size: 48pt;
      color: #000000;
      text-align: center;
      text-shadow:
        0 0 6px #E033FF,
        0 0 12px #E033FF,
        0 0 24px #E033FF;
      margin-bottom: 10px;
      line-height: 0.8;
      font-family: Constantia, "Lucida Bright", "DejaVu Serif", Georgia, "serif";
    }

    /* Big U for paragraph */
    .big-letter {
      font-size: 70pt;
      color: #000000;
      line-height: 0.6; /* allows big U to dip into second line */
      -webkit-text-stroke: 3px black;
    }

    /* Credit line */
    .credit {
      text-align: center;
      font-size: 16pt;
      color: #333;
      margin-top: 0;
      margin-bottom: 20px;
      font-style: italic;
    }

    /* Banner image */
    #banner {
      width: 100%;
      height: 350px;
      object-fit: cover;
      display: block;
      margin: 30px 0;
      border: 3px solid #333;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
    }

    /* Inline photo */
    .city-photo {
      width: 320px;
      float: left;
      margin: 0 25px 20px 0;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
      border: 3px solid #333;
    }

    p {
      color: #222;
      font-size: 14pt;
      line-height: 1.6em;
    }
  </style>
</head>

<body>

  <nav class="top-nav-boxes" aria-label="Page Navigation">
    <a href="Unnamed Site 3/index.html" class="nav-box">Homepage</a>
    <a href="Unnamed Site 3/basic.html" class="nav-box active">Basic Info</a>
    <a href="Unnamed Site 3/video.html" class="nav-box">Intro Video</a>
    <a href="Unnamed Site 3/form.html" class="nav-box">Form Fillout</a>
    <a href="Unnamed Site 3/responsive.html" class="nav-box">Responsive</a>
    <a href="Unnamed Site 3/grid.html" class="nav-box">Grid Layout</a>
    <a href="Unnamed Site 3/animation.html" class="nav-box">Animation</a>
  </nav>

  <h1><span class="big-letter">U</span>rban City Living</h1>

  <p class="credit">Made with Copilot for text and Myself with photos</p>

  <!-- Banner image -->
  <img id="banner" src="Unnamed Site 3/IMG_3516 (1) (1).jpeg" alt="Wide panoramic view of a downtown urban city skyline">

  <!-- Inline photo -->
  <img class="city-photo" src="Unnamed Site 3/IMG_3517 (1) (1).jpeg" alt="Illuminated city skyline buildings glowing at night">

  <p>Urban city living has a certain energy that you feel the moment you step outside. The streets are always moving, whether it’s people heading to work, buses rolling by, or the sound of traffic echoing between tall buildings. Living in the city means being surrounded by places to go and things to do. Coffee shops, restaurants, stores, and parks are all close enough that you can walk or take a quick ride to get there. Even simple routines like grabbing breakfast or running errands feel different because everything is happening around you at once. The city has a rhythm that becomes part of your daily life, and you start to notice how each neighborhood has its own personality and pace.</p>

  <p>At the same time, urban living also has quieter moments that make the experience feel balanced. There are evenings when the sun sets behind the buildings and the whole skyline lights up, creating a view that makes you stop and take it in. You might hear music from a nearby rooftop or see people walking their dogs after work. Late at night, the city feels different, almost peaceful, with fewer cars and a softer glow from the streetlights. Living in the city teaches you how to find calm in the middle of all the activity. It becomes a place where you can explore, meet new people, and feel connected to everything happening around you while still carving out your own space within it.</p>

  <p>Living in the city also changes the way you see everyday life. You start to appreciate small details that you might overlook in quieter places. The way people gather at bus stops in the morning, the smell of food coming from street vendors, and the sound of conversations echoing from open storefronts all become part of your routine. There are moments when you notice how different groups of people share the same space, each with their own story and destination. You might pass someone heading to work, someone meeting friends, or someone simply enjoying a walk. The city becomes a place where you feel connected to a larger community, even if you do not know everyone personally. It teaches you how to navigate busy environments, stay aware of your surroundings, and find comfort in the constant movement that defines urban life.</p>

</body>
</html>
