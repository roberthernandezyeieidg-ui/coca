<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>Coca‑Cola – Sabor Original</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <!-- TIPOGRAFÍA -->
  <link href="https://fonts.googleapis.com/css2?family=Anton&family=DM+Sans:wght@300;400;500;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --coke-red: #e50914;
      --coke-dark: #170406;
      --coke-cream: #fff5e8;
      --coke-white: #ffffff;
      --coke-accent: #ffcc4d;
      --shadow-soft: 0 18px 40px rgba(0, 0, 0, 0.45);
      --radius-xl: 32px;
      --radius-lg: 20px;
      --radius-pill: 999px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
    }

    body {
      font-family: "DM Sans", system-ui, -apple-system, BlinkMacSystemFont;
      background:
        radial-gradient(circle at top left, #ff4b4b 0, transparent 55%),
        radial-gradient(circle at bottom right, #8b0000 0, #000000 68%);
      color: var(--coke-cream);
      -webkit-font-smoothing: antialiased;
    }

    /* TEXTOS GENERALES */

    h1, h2, h3 {
      font-family: "Anton", system-ui, sans-serif;
      letter-spacing: 0.06em;
      text-transform: uppercase;
    }

    p {
      line-height: 1.7;
      font-size: clamp(0.95rem, 0.9rem + 0.25vw, 1.05rem);
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    img {
      max-width: 100%;
      display: block;
    }

    /* CONTENEDOR PRINCIPAL */

    .page {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      color: var(--coke-cream);
    }

    .noise-overlay {
      pointer-events: none;
      position: fixed;
      inset: 0;
      opacity: 0.22;
      mix-blend-mode: soft-light;
      background-image: url("https://images.unsplash.com/photo-1557682224-5b8590cd9ec5?auto=format&fit=crop&w=1200&q=40");
      background-size: cover;
      z-index: -1;
    }

    /* NAVBAR */

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(14px);
      background: linear-gradient(to bottom, rgba(0,0,0,0.7), transparent);
      border-bottom: 1px solid rgba(255,255,255,0.08);
    }

    .nav {
      max-width: 1120px;
      margin: 0 auto;
      padding: 1.1rem 1.2rem 0.6rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 0.65rem;
    }

    .logo-mark {
      width: 34px;
      height: 34px;
      border-radius: 12px;
      border: 2px solid var(--coke-white);
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
      background: radial-gradient(circle at 20% 0, #ffffff 0, #ff4545 40%, #7b0000 100%);
      box-shadow: 0 0 0 2px rgba(0, 0, 0, 0.35);
    }

    .logo-wave {
      position: absolute;
      width: 140%;
      height: 80%;
      border-radius: 60%;
      border: 2px solid rgba(255,255,255,0.85);
      transform: rotate(-22deg) translateY(8%);
    }

    .logo-text-main {
      font-family: "Anton", sans-serif;
      font-size: 1.2rem;
      text-transform: uppercase;
      letter-spacing: 0.18em;
    }

    .logo-text-sub {
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.3em;
      opacity: 0.7;
    }

    .nav-links {
      display: flex;
      gap: 1.2rem;
      font-size: 0.9rem;
      text-transform: uppercase;
      letter-spacing: 0.16em;
    }

    .nav-links a {
      position: relative;
      padding-bottom: 0.35rem;
    }

    .nav-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 0;
      height: 1.5px;
      background: linear-gradient(90deg, var(--coke-accent), var(--coke-white));
      transition: width 0.25s ease-out;
    }

    .nav-links a:hover::after {
      width: 100%;
    }

    .nav-cta {
      display: none;
    }

    /* HERO */

    main {
      flex: 1;
    }

    .hero {
      max-width: 1120px;
      margin: 0 auto;
      padding: 1.8rem 1.2rem 3.5rem;
      display: grid;
      grid-template-columns: minmax(0, 1.15fr);
      gap: 2.2rem;
      align-items: center;
    }

    .hero-copy {
      position: relative;
      z-index: 1;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.2rem 0.9rem;
      border-radius: var(--radius-pill);
      border: 1px solid rgba(255,255,255,0.24);
      background: rgba(0,0,0,0.55);
      box-shadow: 0 12px 30px rgba(0,0,0,0.45);
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.24em;
      margin-bottom: 1.3rem;
    }

    .eyebrow-dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: radial-gradient(circle, var(--coke-accent), #ff7a00);
      box-shadow: 0 0 16px rgba(255, 204, 77, 0.9);
    }

    .hero h1 {
      font-size: clamp(2.7rem, 2rem + 3vw, 3.9rem);
      line-height: 0.98;
      margin-bottom: 0.9rem;
      text-shadow: 0 22px 40px rgba(0,0,0,0.6);
    }

    .hero h1 span {
      display: block;
    }

    .hero-tagline {
      font-size: clamp(1rem, 0.95rem + 0.4vw, 1.15rem);
      max-width: 30rem;
      opacity: 0.9;
      margin-bottom: 1.8rem;
    }

    .hero-highlights {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
      margin-bottom: 1.7rem;
    }

    .pill {
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.25);
      background: radial-gradient(circle at 0 0, rgba(255,255,255,0.22), rgba(0,0,0,0.65));
      font-size: 0.75rem;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      white-space: nowrap;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.85rem;
      align-items: center;
      margin-bottom: 1.6rem;
    }

    .btn {
      border-radius: 999px;
      padding: 0.75rem 1.6rem;
      border: none;
      cursor: pointer;
      font-family: inherit;
      font-weight: 600;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      font-size: 0.8rem;
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      transition: transform 0.18s ease, box-shadow 0.18s ease, background 0.18s ease, color 0.18s ease;
    }

    .btn-primary {
      background: radial-gradient(circle at 0 0, #ffffff 0, #ffe6e6 15%, #ff1a1a 55%, #7a0000 100%);
      color: #1a0000;
      box-shadow: var(--shadow-soft);
      position: relative;
      overflow: hidden;
    }

    .btn-primary::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(120deg, rgba(255,255,255,0.18), transparent 40%, rgba(255,255,255,0.18));
      mix-blend-mode: screen;
      opacity: 0;
      transition: opacity 0.3s ease;
    }

    .btn-primary:hover::after {
      opacity: 1;
    }

    .btn-outline {
      background: transparent;
      border: 1px solid rgba(255,255,255,0.42);
      color: var(--coke-cream);
    }

    .btn:hover {
      transform: translateY(-1px) scale(1.02);
      box-shadow: 0 18px 40px rgba(0,0,0,0.65);
    }

    .btn:active {
      transform: translateY(0) scale(0.99);
      box-shadow: 0 10px 20px rgba(0,0,0,0.7);
    }

    .hero-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 1.1rem;
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      opacity: 0.9;
    }

    .meta-item {
      display: flex;
      align-items: center;
      gap: 0.55rem;
    }

    .meta-line {
      width: 32px;
      height: 1px;
      background: linear-gradient(90deg, rgba(255,255,255,0.3), rgba(255,255,255,0));
    }

    /* HERO LAT DERECHA: BOTELLA */

    .hero-visual {
      position: relative;
      align-self: stretch;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .bottle-card {
      position: relative;
      width: min(320px, 80vw);
      aspect-ratio: 3 / 5;
      border-radius: var(--radius-xl);
      background:
        radial-gradient(circle at 10% 0, rgba(255,255,255,0.55), transparent 55%),
        radial-gradient(circle at 90% 100%, rgba(255,0,0,0.7), rgba(0,0,0,0.8) 65%);
      box-shadow: var(--shadow-soft);
      padding: 1rem 1.4rem 1.4rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      overflow: hidden;
      border: 1px solid rgba(255,255,255,0.18);
      backdrop-filter: blur(10px);
    }

    .bottle-top-label {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.68rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      opacity: 0.9;
    }

    .sparkles {
      display: flex;
      gap: 0.3rem;
    }

    .sparkle-dot {
      width: 7px;
      height: 7px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.7);
      background: radial-gradient(circle, #ffffff, #ffe6a3);
      box-shadow: 0 0 10px rgba(255,204,77,0.9);
    }

    .bottle-image-wrap {
      position: absolute;
      inset: 10%;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: none;
    }

    .bottle-glow {
      position: absolute;
      width: 140%;
      height: 140%;
      background: radial-gradient(circle at 50% 0, rgba(255,255,255,0.65), transparent 45%);
      opacity: 0.9;
      mix-blend-mode: screen;
    }

    .bottle-img {
      position: relative;
      z-index: 1;
      max-height: 100%;
      filter: drop-shadow(0 22px 32px rgba(0,0,0,0.85));
    }

    .bottle-meta {
      margin-top: auto;
      position: relative;
      z-index: 2;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      font-size: 0.68rem;
      text-transform: uppercase;
      letter-spacing: 0.18em;
    }

    .bottle-meta span {
      display: block;
    }

    .badge-cal {
      padding: 0.35rem 0.7rem;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.75);
      background: rgba(0,0,0,0.65);
      font-size: 0.7rem;
    }

    /* SECCIÓN SABORES */

    .section {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 1.2rem 3.2rem;
    }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 1rem;
      margin-bottom: 1.4rem;
    }

    .section-title {
      font-size: 1.4rem;
    }

    .section-sub {
      font-size: 0.9rem;
      opacity: 0.8;
      max-width: 26rem;
    }

    .flavors-grid {
      display: grid;
      gap: 1rem;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
    }

    .flavor-card {
      position: relative;
      border-radius: var(--radius-lg);
      padding: 1rem 1rem 1.1rem;
      background: radial-gradient(circle at 0 0, rgba(255,255,255,0.12), rgba(0,0,0,0.9));
      border: 1px solid rgba(255,255,255,0.16);
      box-shadow: 0 14px 32px rgba(0,0,0,0.65);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
      cursor: default;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }

    .flavor-card::before {
      content: "";
      position: absolute;
      inset: -40%;
      background: radial-gradient(circle at 10% 0, rgba(255,255,255,0.3), transparent 55%);
      opacity: 0;
      transition: opacity 0.25s ease;
    }

    .flavor-card:hover {
      transform: translateY(-3px) scale(1.01);
      box-shadow: 0 20px 45px rgba(0,0,0,0.75);
      border-color: rgba(255,255,255,0.3);
    }

    .flavor-card:hover::before {
      opacity: 1;
    }

    .flavor-tag {
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      opacity: 0.9;
    }

    .flavor-name {
      font-family: "Anton", sans-serif;
      letter-spacing: 0.16em;
      font-size: 1.1rem;
      text-transform: uppercase;
    }

    .flavor-desc {
      font-size: 0.85rem;
      opacity: 0.9;
    }

    .flavor-meta-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.8rem;
      opacity: 0.9;
      margin-top: 0.2rem;
    }

    .flavor-dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: var(--coke-accent);
      box-shadow: 0 0 12px rgba(255,204,77,0.9);
    }

    /* SECCIÓN MOMENTOS */

    .moments-layout {
      display: grid;
      gap: 1.8rem;
      grid-template-columns: minmax(0, 1.2fr) minmax(0, 1.1fr);
      align-items: center;
    }

    .moments-visual {
      position: relative;
      border-radius: var(--radius-xl);
      overflow: hidden;
      box-shadow: var(--shadow-soft);
      transform: translateY(0);
    }

    .moments-visual img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transform: scale(1.04);
      filter: saturate(1.1) contrast(1.05);
    }

    .moments-label {
      position: absolute;
      left: 1rem;
      bottom: 1rem;
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      background: rgba(0,0,0,0.7);
      border: 1px solid rgba(255,255,255,0.6);
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.22em;
    }

    .moments-copy h2 {
      margin-bottom: 0.6rem;
      font-size: 1.6rem;
    }

    .moments-copy p {
      opacity: 0.92;
      margin-bottom: 1rem;
    }

    .moments-list {
      list-style: none;
      display: grid;
      gap: 0.4rem;
      margin-bottom: 1.2rem;
    }

    .moments-list li {
      display: flex;
      align-items: center;
      gap: 0.55rem;
      font-size: 0.9rem;
    }

    .bullet {
      width: 12px;
      height: 12px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.8);
      background: radial-gradient(circle, var(--coke-accent), transparent 70%);
      box-shadow: 0 0 14px rgba(255,204,77,0.9);
    }

    /* FOOTER */

    footer {
      border-top: 1px solid rgba(255,255,255,0.1);
      background: radial-gradient(circle at 100% 0, rgba(255,255,255,0.12), rgba(0,0,0,0.95));
    }

    .footer-inner {
      max-width: 1120px;
      margin: 0 auto;
      padding: 1.2rem 1.2rem 1.6rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      font-size: 0.75rem;
      opacity: 0.85;
    }

    .footer-links {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .footer-links a {
      text-transform: uppercase;
      letter-spacing: 0.16em;
      font-size: 0.7rem;
    }

    /* ANIMACIONES INICIALES */

    .reveal {
      opacity: 0;
      transform: translateY(18px);
      animation: fadeUp 0.7s ease forwards;
    }

    .delay-1 { animation-delay: 0.1s; }
    .delay-2 { animation-delay: 0.22s; }
    .delay-3 { animation-delay: 0.34s; }
    .delay-4 { animation-delay: 0.46s; }
    .delay-5 { animation-delay: 0.58s; }

    @keyframes fadeUp {
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* SCROLL FADE-IN */

    .fade-section {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }

    .fade-section.visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* RESPONSIVE */

    @media (min-width: 720px) {
      .hero {
        grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
        padding-top: 2.4rem;
      }
      .nav-cta {
        display: inline-flex;
      }
      .nav {
        padding-bottom: 0.9rem;
      }
    }

    @media (max-width: 719px) {
      .hero {
        padding-top: 1.4rem;
      }
      .hero-visual {
        order: -1;
      }
      .section-header {
        flex-direction: column;
        align-items: flex-start;
      }
      .moments-layout {
        grid-template-columns: minmax(0, 1fr);
      }
    }
  </style>
</head>
<body>
<div class="page">
  <div class="noise-overlay" aria-hidden="true"></div>

  <!-- HEADER / NAV -->
  <header>
    <nav class="nav">
      <a href="#inicio" class="logo">
        <div class="logo-mark" aria-hidden="true">
          <div class="logo-wave"></div>
        </div>
        <div>
          <div class="logo-text-main">Coca‑Cola</div>
          <div class="logo-text-sub">Sabor Original</div>
        </div>
      </a>
      <div class="nav-links">
        <a href="#sabores">Sabores</a>
        <a href="#momentos">Momentos</a>
        <a href="#contacto">Contacto</a>
      </div>
      <button class="btn btn-outline nav-cta" type="button">
        Encontrar cerca
      </button>
    </nav>
  </header>

  <main id="inicio">
    <!-- HERO -->
    <section class="hero">
      <div class="hero-copy">
        <div class="eyebrow reveal delay-1">
          <span class="eyebrow-dot"></span>
          <span>Desde 1886</span>
        </div>
        <h1 class="reveal delay-2">
          <span>La chispa</span>
          <span>que une</span>
        </h1>
        <p class="hero-tagline reveal delay-3">
          Un sabor inconfundible, millones de momentos compartidos. Abre una
          Coca‑Cola y deja que las burbujas hagan el resto.
        </p>

        <div class="hero-highlights reveal delay-3">
          <div class="pill">Sabor Clásico</div>
          <div class="pill">Cero Azúcar</div>
          <div class="pill">Sin Cafeína</div>
        </div>

        <div class="hero-actions reveal delay-4">
          <button class="btn btn-primary" type="button">
            Abrir una ahora
          </button>
          <button class="btn btn-outline" type="button">
            Ver todos los sabores
          </button>
        </div>

        <div class="hero-meta reveal delay-5">
          <div class="meta-item">
            <div class="meta-line"></div>
            <span>Mejor fría, siempre</span>
          </div>
          <div class="meta-item">
            <div class="meta-line"></div>
            <span>Compartida sabe más</span>
          </div>
        </div>
      </div>

      <!-- VISUAL BOTELLA -->
      <div class="hero-visual reveal delay-3" aria-hidden="true">
        <article class="bottle-card">
          <header class="bottle-top-label">
            <span>Original</span>
            <div class="sparkles">
              <span class="sparkle-dot"></span>
              <span class="sparkle-dot"></span>
            </div>
          </header>

          <div class="bottle-image-wrap">
            <div class="bottle-glow"></div>
            <!-- Placeholder de botella Coca‑Cola -->
            <img
              class="bottle-img"
              src="https://images.unsplash.com/photo-1612198527510-1d76e8704612?auto=format&fit=crop&w=600&q=80"
              alt="Botella de Coca‑Cola con gotas de frío"
            />
          </div>

          <footer class="bottle-meta">
            <div>
              <span>350 ml</span>
              <span>Perfecta para uno</span>
            </div>
            <div class="badge-cal">139 kcal*</div>
          </footer>
        </article>
      </div>
    </section>

    <!-- SABORES -->
    <section id="sabores" class="section fade-section" aria-label="Sabores Coca‑Cola">
      <header class="section-header">
        <h2 class="section-title">Elige tu Coca‑Cola</h2>
        <p class="section-sub">
          Distintos sabores, misma esencia. Encuentra la Coca‑Cola ideal para cada momento,
          desde el clásico de siempre hasta opciones sin azúcar.
        </p>
      </header>

      <div class="flavors-grid">
        <article class="flavor-card">
          <div class="flavor-tag">Sabor original</div>
          <div class="flavor-name">Clásica</div>
          <p class="flavor-desc">
            El equilibrio perfecto entre dulzor, burbujas y frescura. Una receta
            única y reconocible en todo el mundo.
          </p>
          <div class="flavor-meta-row">
            <span>La de siempre.</span>
            <span class="flavor-dot"></span>
          </div>
        </article>

        <article class="flavor-card">
          <div class="flavor-tag">Sin Azúcar</div>
          <div class="flavor-name">Coca‑Cola Zero</div>
          <p class="flavor-desc">
            Cero azúcar, mismo sabor intenso. Ideal para quienes quieren
            disfrutar sin renunciar al sabor.
          </p>
          <div class="flavor-meta-row">
            <span>0 kcal por porción.</span>
            <span class="flavor-dot"></span>
          </div>
        </article>

        <article class="flavor-card">
          <div class="flavor-tag">Sin Cafeína</div>
          <div class="flavor-name">Sin Cafeína</div>
          <p class="flavor-desc">
            Perfecta para la noche o para quienes prefieren evitar la cafeína
            sin perder el sabor Coca‑Cola.
          </p>
          <div class="flavor-meta-row">
            <span>Sabor suave.</span>
            <span class="flavor-dot"></span>
          </div>
        </article>

        <article class="flavor-card">
          <div class="flavor-tag">Especial</div>
          <div class="flavor-name">Ediciones Limitadas</div>
          <p class="flavor-desc">
            Sabores sorprendentes que aparecen por tiempo limitado. Saborea
            colaboraciones y lanzamientos únicos.
          </p>
          <div class="flavor-meta-row">
            <span>Según temporada.</span>
            <span class="flavor-dot"></span>
          </div>
        </article>
      </div>
    </section>

    <!-- MOMENTOS -->
    <section id="momentos" class="section fade-section" aria-label="Momentos para compartir Coca‑Cola">
      <div class="moments-layout">
        <figure class="moments-visual">
          <img
            src="https://images.unsplash.com/photo-1534447677768-be436bb09401?auto=format&fit=crop&w=1200&q=80"
            alt="Grupo de amigos compartiendo Coca‑Cola al aire libre"
          />
          <figcaption class="moments-label">
            Momentos que saben mejor juntos
          </figcaption>
        </figure>

        <div class="moments-copy">
          <h2>Más que una bebida, un momento</h2>
          <p>
            Una Coca‑Cola está en las pequeñas pausas, en las comidas en familia,
            en los brindis improvisados y en los planes que nunca se olvidan.
          </p>
          <ul class="moments-list">
            <li>
              <span class="bullet"></span>
              <span>Conecta con amigos en una tarde cualquiera.</span>
            </li>
            <li>
              <span class="bullet"></span>
              <span>Acompaña tus comidas favoritas.</span>
            </li>
            <li>
              <span class="bullet"></span>
              <span>Celebra logros grandes o pequeños.</span>
            </li>
          </ul>

          <button class="btn btn-outline" type="button">
            Inspirarte con más momentos
          </button>
        </div>
      </div>
    </section>

    <!-- CONTACTO SIMPLE -->
    <section id="contacto" class="section fade-section" aria-label="Contacto Coca‑Cola (ficticio)">
      <header class="section-header">
        <h2 class="section-title">¿Quieres saber más?</h2>
        <p class="section-sub">
          Esta es una página sencilla inspirada en Coca‑Cola, creada solo con
          fines demostrativos. No es un sitio oficial.
        </p>
      </header>

      <p>
        Para información real, visita el sitio oficial de Coca‑Cola en tu país.
      </p>
    </section>
  </main>

  <!-- FOOTER -->
  <footer>
    <div class="footer-inner">
      <div>
        Página demostrativa creada en HTML y CSS. Marca Coca‑Cola perteneciente a The Coca‑Cola Company.
      </div>
      <div class="footer-links">
        <a href="#inicio">Inicio</a>
        <a href="#sabores">Sabores</a>
        <a href="#momentos">Momentos</a>
      </div>
    </div>
  </footer>
</div>

<script>
  // Scroll fade-in para secciones
  const sections = document.querySelectorAll(".fade-section");

  const observer = new IntersectionObserver(
    entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.16 }
  );

  sections.forEach(s => observer.observe(s));
</script>
</body>
</html>
