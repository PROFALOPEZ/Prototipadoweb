<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Taller: Diseño y Prototipado Web</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,700;1,9..144,300&display=swap" rel="stylesheet">
<style>
  :root {
    --purple: #6C5CE7;
    --purple-light: #A29BFE;
    --purple-dark: #2D3436;
    --teal: #00CEC9;
    --coral: #E17055;
    --amber: #FDCB6E;
    --green: #55EFC4;
    --bg: #0F0E17;
    --bg2: #1A1927;
    --bg3: #22203A;
    --text: #FFFFFE;
    --text-muted: #B8B5CC;
    --border: rgba(108,92,231,0.25);
    --step-done: #55EFC4;
    --step-active: #A29BFE;
    --step-todo: #44415A;
  }

  * { margin:0; padding:0; box-sizing:border-box; }

  body {
    font-family: 'Space Grotesk', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* HEADER */
  header {
    position: relative;
    padding: 3rem 2rem 4rem;
    text-align: center;
    overflow: hidden;
    background: var(--bg2);
    border-bottom: 1px solid var(--border);
  }

  .header-grid {
    position: absolute; inset:0;
    background-image: 
      linear-gradient(rgba(108,92,231,0.08) 1px, transparent 1px),
      linear-gradient(90deg, rgba(108,92,231,0.08) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
  }

  .badge {
    display: inline-block;
    background: rgba(108,92,231,0.2);
    border: 1px solid rgba(108,92,231,0.4);
    color: var(--purple-light);
    font-size: 0.75rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 0.3rem 1rem;
    border-radius: 100px;
    margin-bottom: 1.2rem;
  }

  header h1 {
    font-family: 'Fraunces', serif;
    font-size: clamp(2rem, 5vw, 3.5rem);
    font-weight: 700;
    line-height: 1.15;
    margin-bottom: 1rem;
    position: relative;
  }

  header h1 span {
    color: var(--purple-light);
  }

  header p.subtitle {
    color: var(--text-muted);
    font-size: 1.05rem;
    max-width: 640px;
    margin: 0 auto 2rem;
    line-height: 1.7;
    position: relative;
  }

  .meta-chips {
    display: flex; flex-wrap: wrap; gap: 0.6rem;
    justify-content: center; position: relative;
  }

  .chip {
    display: flex; align-items: center; gap: 0.4rem;
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 100px;
    padding: 0.35rem 0.9rem;
    font-size: 0.82rem;
    color: var(--text-muted);
  }
  .chip .dot { width:7px; height:7px; border-radius:50%; }
  .chip .dot.purple { background: var(--purple-light); }
  .chip .dot.teal { background: var(--teal); }
  .chip .dot.amber { background: var(--amber); }
  .chip .dot.coral { background: var(--coral); }

  /* NAV CONTENIDOS */
  nav.topics {
    background: var(--bg2);
    border-bottom: 1px solid var(--border);
    padding: 0.75rem 2rem;
    display: flex; flex-wrap: wrap; gap: 0.5rem;
    justify-content: center;
    position: sticky; top:0; z-index: 100;
  }

  nav.topics a {
    text-decoration: none;
    font-size: 0.8rem;
    color: var(--text-muted);
    padding: 0.3rem 0.8rem;
    border-radius: 6px;
    border: 1px solid transparent;
    transition: all 0.2s;
  }
  nav.topics a:hover {
    color: var(--purple-light);
    border-color: var(--border);
    background: rgba(108,92,231,0.1);
  }

  /* MAIN LAYOUT */
  main {
    max-width: 960px;
    margin: 0 auto;
    padding: 3rem 1.5rem 6rem;
  }

  /* SECCIONES */
  section { margin-bottom: 4rem; }

  .section-header {
    display: flex; align-items: center; gap: 1rem;
    margin-bottom: 2rem;
  }

  .section-icon {
    width: 42px; height: 42px;
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.3rem;
    flex-shrink: 0;
  }
  .icon-purple { background: rgba(108,92,231,0.2); }
  .icon-teal { background: rgba(0,206,201,0.2); }
  .icon-coral { background: rgba(225,112,85,0.2); }
  .icon-amber { background: rgba(253,203,110,0.2); }
  .icon-green { background: rgba(85,239,196,0.2); }

  .section-title {
    font-size: 1.4rem;
    font-weight: 600;
    color: var(--text);
  }
  .section-title small {
    display: block;
    font-size: 0.82rem;
    font-weight: 400;
    color: var(--text-muted);
    margin-top: 0.2rem;
  }

  /* CARDS GRID */
  .cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1rem;
  }

  .card {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 1.4rem;
  }

  .card-icon {
    font-size: 1.6rem;
    margin-bottom: 0.8rem;
  }

  .card h3 {
    font-size: 1rem;
    font-weight: 600;
    margin-bottom: 0.5rem;
    color: var(--text);
  }

  .card p {
    font-size: 0.87rem;
    color: var(--text-muted);
    line-height: 1.65;
  }

  .card.highlight {
    border-color: rgba(108,92,231,0.5);
    background: rgba(108,92,231,0.08);
  }

  /* INFO BOX */
  .info-box {
    background: rgba(0,206,201,0.06);
    border: 1px solid rgba(0,206,201,0.25);
    border-left: 4px solid var(--teal);
    border-radius: 10px;
    padding: 1.2rem 1.4rem;
    margin-bottom: 1.5rem;
  }

  .info-box.warning {
    background: rgba(253,203,110,0.06);
    border-color: rgba(253,203,110,0.25);
    border-left-color: var(--amber);
  }

  .info-box.tip {
    background: rgba(85,239,196,0.06);
    border-color: rgba(85,239,196,0.25);
    border-left-color: var(--green);
  }

  .info-box p {
    font-size: 0.9rem;
    color: var(--text-muted);
    line-height: 1.65;
  }

  .info-box strong {
    color: var(--text);
    display: block;
    margin-bottom: 0.3rem;
    font-size: 0.92rem;
  }

  /* MAPA DEL SITIO */
  .sitemap-visual {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 2rem;
    text-align: center;
    overflow-x: auto;
  }

  .sm-row {
    display: flex;
    justify-content: center;
    gap: 1.5rem;
    position: relative;
    margin-top: 1.5rem;
  }

  .sm-box {
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 1rem;
    font-size: 0.82rem;
    color: var(--text-muted);
    position: relative;
    min-width: 90px;
  }

  .sm-box.root {
    background: rgba(108,92,231,0.2);
    border-color: rgba(108,92,231,0.5);
    color: var(--purple-light);
    font-weight: 600;
    font-size: 0.9rem;
    padding: 0.7rem 1.4rem;
  }

  .sm-connector {
    width: 1px;
    height: 24px;
    background: var(--border);
    margin: 0 auto;
  }

  .sm-row-connector {
    display: flex;
    justify-content: center;
    position: relative;
  }

  .sm-row-connector::before {
    content: '';
    position: absolute;
    top: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 1px;
    height: 100%;
    background: var(--border);
  }

  /* CSS DEMO */
  .css-demo {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    margin-top: 1rem;
  }

  @media (max-width: 600px) {
    .css-demo { grid-template-columns: 1fr; }
  }

  .code-block {
    background: #0D0C18;
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 1.2rem;
    font-family: 'Courier New', monospace;
    font-size: 0.82rem;
    line-height: 1.8;
    overflow-x: auto;
    color: var(--text-muted);
  }

  .code-block .k { color: var(--purple-light); }
  .code-block .v { color: var(--teal); }
  .code-block .s { color: var(--coral); }
  .code-block .c { color: #555; font-style: italic; }

  .preview-box {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 1.2rem;
    display: flex; align-items: center; justify-content: center;
  }

  .preview-card {
    background: #5C4AB3;
    color: white;
    font-family: Georgia, serif;
    font-size: 1.1rem;
    padding: 1rem 1.5rem;
    border-radius: 8px;
    text-align: center;
    box-shadow: 0 8px 24px rgba(0,0,0,0.4);
    max-width: 200px;
  }

  .preview-card .preview-title {
    font-size: 0.75rem;
    opacity: 0.7;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin-bottom: 0.3rem;
  }

  /* COLOR PALETTE */
  .palette-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
    gap: 0.75rem;
    margin-top: 1rem;
  }

  .color-chip {
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid var(--border);
  }

  .color-swatch {
    height: 60px;
  }

  .color-info {
    background: var(--bg2);
    padding: 0.5rem 0.6rem;
    font-size: 0.73rem;
  }

  .color-info .name { color: var(--text); font-weight: 600; }
  .color-info .hex { color: var(--text-muted); }

  /* TYPOGRAPHY */
  .type-samples {
    display: flex; flex-direction: column; gap: 1rem;
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 1.5rem;
  }

  .type-row {
    display: flex; align-items: baseline; gap: 1rem;
    border-bottom: 1px solid var(--border);
    padding-bottom: 1rem;
  }
  .type-row:last-child { border-bottom: none; padding-bottom: 0; }

  .type-label {
    min-width: 80px;
    font-size: 0.72rem;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.08em;
  }

  /* TALLER - PASOS */
  .steps-container {
    position: relative;
  }

  .step {
    display: flex; gap: 1.5rem;
    margin-bottom: 1.5rem;
  }

  .step-left {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0;
  }

  .step-number {
    width: 40px; height: 40px;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.9rem;
    font-weight: 700;
    flex-shrink: 0;
    z-index: 1;
    border: 2px solid;
    transition: all 0.3s;
  }

  .step-number.done {
    background: rgba(85,239,196,0.15);
    border-color: var(--step-done);
    color: var(--step-done);
  }
  .step-number.active {
    background: rgba(162,155,254,0.15);
    border-color: var(--step-active);
    color: var(--step-active);
  }
  .step-number.todo {
    background: transparent;
    border-color: var(--step-todo);
    color: var(--step-todo);
  }

  .step-line {
    width: 2px;
    flex: 1;
    min-height: 20px;
    background: var(--border);
    margin: 4px 0;
  }

  .step-content {
    flex: 1;
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.3rem 1.5rem;
    margin-bottom: 0.25rem;
    transition: border-color 0.3s;
  }

  .step-content.active {
    border-color: rgba(162,155,254,0.4);
  }

  .step-header {
    display: flex; align-items: center; gap: 0.6rem;
    margin-bottom: 0.75rem;
  }

  .step-tag {
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    padding: 0.15rem 0.6rem;
    border-radius: 4px;
    font-weight: 600;
  }

  .tag-purple { background: rgba(108,92,231,0.2); color: var(--purple-light); }
  .tag-teal { background: rgba(0,206,201,0.2); color: var(--teal); }
  .tag-coral { background: rgba(225,112,85,0.2); color: var(--coral); }
  .tag-amber { background: rgba(253,203,110,0.2); color: var(--amber); }
  .tag-green { background: rgba(85,239,196,0.2); color: var(--green); }

  .step-time {
    font-size: 0.75rem;
    color: var(--text-muted);
    margin-left: auto;
  }

  .step-content h3 {
    font-size: 1.02rem;
    font-weight: 600;
    margin-bottom: 0.6rem;
    color: var(--text);
  }

  .step-content p {
    font-size: 0.88rem;
    color: var(--text-muted);
    line-height: 1.7;
    margin-bottom: 0.8rem;
  }

  .step-content p:last-child { margin-bottom: 0; }

  /* INSTRUCCIONES NUMERADAS */
  .instructions {
    background: var(--bg3);
    border-radius: 8px;
    padding: 1rem 1.2rem;
    margin-top: 0.8rem;
  }

  .instructions ol {
    list-style: none;
    counter-reset: instr;
  }

  .instructions ol li {
    counter-increment: instr;
    display: flex;
    gap: 0.7rem;
    font-size: 0.86rem;
    color: var(--text-muted);
    line-height: 1.6;
    padding: 0.4rem 0;
    border-bottom: 1px solid rgba(255,255,255,0.04);
  }

  .instructions ol li:last-child { border-bottom: none; }

  .instructions ol li::before {
    content: counter(instr);
    width: 20px; height: 20px;
    border-radius: 50%;
    background: rgba(108,92,231,0.2);
    color: var(--purple-light);
    font-size: 0.72rem;
    font-weight: 700;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    margin-top: 2px;
  }

  .instructions ul {
    list-style: none;
    padding: 0;
  }

  .instructions ul li {
    font-size: 0.86rem;
    color: var(--text-muted);
    line-height: 1.6;
    padding: 0.35rem 0;
    padding-left: 1rem;
    border-bottom: 1px solid rgba(255,255,255,0.04);
    position: relative;
  }

  .instructions ul li:last-child { border-bottom: none; }
  .instructions ul li::before {
    content: '→';
    position: absolute;
    left: 0;
    color: var(--purple-light);
  }

  .instructions strong {
    color: var(--text);
  }

  /* ENTREGABLE */
  .deliverable {
    display: flex; align-items: flex-start; gap: 0.8rem;
    margin-top: 1rem;
    background: rgba(85,239,196,0.06);
    border: 1px solid rgba(85,239,196,0.2);
    border-radius: 8px;
    padding: 0.9rem 1rem;
  }

  .deliverable-icon { font-size: 1.2rem; flex-shrink:0; }

  .deliverable p {
    font-size: 0.84rem;
    color: var(--text-muted);
    margin: 0;
    line-height: 1.6;
  }

  .deliverable strong { color: var(--step-done); }

  /* RECURSOS */
  .resources-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1rem;
    margin-top: 1rem;
  }

  .resource-card {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.2rem;
    text-decoration: none;
    display: block;
    transition: border-color 0.2s;
  }

  .resource-card:hover {
    border-color: rgba(108,92,231,0.5);
  }

  .resource-card .r-tag {
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--purple-light);
    margin-bottom: 0.4rem;
  }

  .resource-card h4 {
    font-size: 0.95rem;
    color: var(--text);
    margin-bottom: 0.3rem;
  }

  .resource-card p {
    font-size: 0.82rem;
    color: var(--text-muted);
    line-height: 1.5;
  }

  /* EVALUACIÓN */
  .rubric {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 14px;
    overflow: hidden;
  }

  .rubric-header {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 0;
    background: var(--bg3);
    border-bottom: 1px solid var(--border);
  }

  .rubric-header span, .rubric-row span {
    padding: 0.7rem 1rem;
    font-size: 0.8rem;
  }

  .rubric-header span {
    color: var(--text-muted);
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    font-size: 0.72rem;
  }

  .rubric-row {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    border-bottom: 1px solid var(--border);
    transition: background 0.15s;
  }

  .rubric-row:last-child { border-bottom: none; }
  .rubric-row:hover { background: rgba(108,92,231,0.04); }

  .rubric-row span:first-child {
    font-size: 0.86rem;
    color: var(--text);
  }

  .rubric-row span:not(:first-child) {
    text-align: center;
    color: var(--text-muted);
    font-size: 0.84rem;
  }

  /* FOOTER */
  footer {
    background: var(--bg2);
    border-top: 1px solid var(--border);
    padding: 2rem;
    text-align: center;
    color: var(--text-muted);
    font-size: 0.84rem;
  }

  footer .school { color: var(--purple-light); font-weight: 600; }

  /* PROGRESS BAR */
  .progress-bar-wrap {
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 1.4rem;
    margin-bottom: 2.5rem;
  }

  .progress-label {
    display: flex; justify-content: space-between;
    font-size: 0.83rem;
    color: var(--text-muted);
    margin-bottom: 0.7rem;
  }

  .progress-track {
    height: 6px;
    background: var(--bg);
    border-radius: 100px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    border-radius: 100px;
    background: linear-gradient(90deg, var(--purple), var(--teal));
  }

  .phases {
    display: flex; gap: 0.5rem;
    margin-top: 0.9rem;
    flex-wrap: wrap;
  }

  .phase {
    font-size: 0.75rem;
    padding: 0.25rem 0.7rem;
    border-radius: 100px;
    border: 1px solid var(--border);
    color: var(--text-muted);
  }
  .phase.done { border-color: rgba(85,239,196,0.4); color: var(--step-done); background: rgba(85,239,196,0.07); }
  .phase.active { border-color: rgba(162,155,254,0.4); color: var(--step-active); background: rgba(162,155,254,0.07); }

  /* PROTOTYPE WIREFRAME */
  .wireframe {
    background: #1C1A2E;
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 1.2rem;
    font-family: 'Courier New', monospace;
    font-size: 0.78rem;
    color: #666;
    line-height: 1.5;
  }

  .wireframe .w-header {
    border: 1px dashed #444;
    padding: 0.4rem 0.6rem;
    margin-bottom: 0.4rem;
    color: #888;
  }

  .wireframe .w-nav {
    display: flex; gap: 0.5rem;
    border: 1px dashed #444;
    padding: 0.3rem 0.6rem;
    margin-bottom: 0.4rem;
  }
  .wireframe .w-nav span { color: #666; }

  .wireframe .w-hero {
    border: 1px dashed #555;
    padding: 0.8rem;
    text-align: center;
    background: rgba(108,92,231,0.06);
    color: #888;
    margin-bottom: 0.4rem;
  }

  .wireframe .w-cols {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 0.4rem;
    margin-bottom: 0.4rem;
  }

  .wireframe .w-col {
    border: 1px dashed #444;
    padding: 0.5rem 0.4rem;
    color: #555;
    text-align: center;
  }

  .wireframe .w-footer {
    border: 1px dashed #444;
    padding: 0.3rem 0.6rem;
    color: #555;
    text-align: center;
  }

  @media (max-width: 600px) {
    .rubric-header, .rubric-row {
      grid-template-columns: 1.5fr 0.8fr 0.8fr 0.8fr;
    }
    .step { flex-direction: column; gap: 0.5rem; }
    .step-left { flex-direction: row; align-items: center; }
    .step-line { display: none; }
  }
</style>
</head>
<body>

<!-- HEADER -->
<header>
  <div class="header-grid"></div>
  <div class="badge">Licenciatura en Sistemas y Programación</div>
  <h1>Diseño Visual y<br><span>Prototipado Web</span></h1>
  <p class="subtitle">Taller guiado para aprender a analizar, planificar y construir la estructura visual de un sitio web desde cero, paso a paso.</p>
  <div class="meta-chips">
    <div class="chip"><div class="dot purple"></div> Diseño Web I</div>
    <div class="chip"><div class="dot teal"></div> Nivel Principiante</div>
    <div class="chip"><div class="dot amber"></div> 4 horas de taller</div>
    <div class="chip"><div class="dot coral"></div> Actividad práctica</div>
  </div>
</header>

<!-- NAV -->
<nav class="topics">
  <a href="#contenidos">📚 Contenidos</a>
  <a href="#mapa">🗺️ Mapa del sitio</a>
  <a href="#prototipo">✏️ Prototipos</a>
  <a href="#css">🎨 CSS</a>
  <a href="#colores">🌈 Colores y tipografía</a>
  <a href="#taller">🛠️ Taller guiado</a>
  <a href="#evaluacion">✅ Evaluación</a>
</nav>

<main>

  <!-- INTRO CONTENIDOS -->
  <section id="contenidos">
    <div class="section-header">
      <div class="section-icon icon-purple">📚</div>
      <div class="section-title">
        Temas del módulo
        <small>¿Qué vamos a aprender hoy?</small>
      </div>
    </div>

    <div class="info-box">
      <strong>🎯 Objetivo general</strong>
      <p>Al finalizar este módulo podrás diseñar la estructura visual de un sitio web, crear prototipos básicos, aplicar estilos CSS y organizar visualmente tus páginas de forma profesional.</p>
    </div>

    <div class="cards-grid">
      <div class="card highlight">
        <div class="card-icon">🔍</div>
        <h3>Análisis y diseño web</h3>
        <p>Aprende a identificar el propósito de un sitio, su audiencia y los requisitos visuales antes de escribir una sola línea de código.</p>
      </div>
      <div class="card">
        <div class="card-icon">📐</div>
        <h3>Estructura de páginas</h3>
        <p>Comprende las secciones fundamentales: encabezado, navegación, contenido principal, columnas laterales y pie de página.</p>
      </div>
      <div class="card">
        <div class="card-icon">✏️</div>
        <h3>Prototipos y bocetos</h3>
        <p>Crea bocetos rápidos a mano o en herramientas digitales para visualizar tu diseño antes de codificarlo.</p>
      </div>
      <div class="card">
        <div class="card-icon">🎨</div>
        <h3>Introducción a CSS</h3>
        <p>Descubre cómo CSS da vida visual a tus páginas HTML: colores, tamaños, fuentes y posicionamiento básico.</p>
      </div>
      <div class="card">
        <div class="card-icon">🌈</div>
        <h3>Colores y tipografía</h3>
        <p>Aprende a elegir paletas de colores armoniosas y pares de fuentes que comuniquen la personalidad de tu sitio.</p>
      </div>
      <div class="card">
        <div class="card-icon">🗺️</div>
        <h3>Mapa del sitio web</h3>
        <p>Diseña el diagrama que muestra todas las páginas de tu sitio y cómo se conectan entre sí.</p>
      </div>
    </div>
  </section>

  <!-- MAPA DEL SITIO -->
  <section id="mapa">
    <div class="section-header">
      <div class="section-icon icon-teal">🗺️</div>
      <div class="section-title">
        Mapa del sitio web (Sitemap)
        <small>Planifica antes de construir</small>
      </div>
    </div>

    <p style="color:var(--text-muted); font-size:0.9rem; line-height:1.7; margin-bottom:1.2rem;">
      Un <strong style="color:var(--text)">mapa del sitio</strong> es un diagrama que muestra todas las páginas de tu sitio web y cómo están organizadas. Es lo primero que debes hacer antes de diseñar o programar. Piensa en él como el "plano de tu casa" antes de construirla.
    </p>

    <div class="info-box">
      <strong>💡 ¿Por qué hacerlo primero?</strong>
      <p>El mapa del sitio te ayuda a visualizar cuántas páginas necesitarás, qué información irá en cada una y cómo el usuario navegará de una página a otra.</p>
    </div>

    <div class="sitemap-visual">
      <p style="font-size:0.75rem; color:var(--text-muted); margin-bottom:0.5rem; text-transform:uppercase; letter-spacing:0.08em;">Ejemplo — Sitio de una panadería</p>
      <div class="sm-box root" style="margin:0 auto; display:inline-block;">🏠 Inicio (Home)</div>
      <div class="sm-connector"></div>
      <div class="sm-row">
        <div class="sm-box">📋 Menú</div>
        <div class="sm-box">ℹ️ Nosotros</div>
        <div class="sm-box">📸 Galería</div>
        <div class="sm-box">📞 Contacto</div>
      </div>
      <div style="margin-top:0.5rem; display:flex; justify-content:center;">
        <div class="sm-connector" style="height:16px;"></div>
      </div>
      <div class="sm-row" style="margin-top:0;">
        <div class="sm-box" style="font-size:0.74rem;">🥐 Panes</div>
        <div class="sm-box" style="font-size:0.74rem;">🎂 Pasteles</div>
      </div>
    </div>

    <div class="info-box tip" style="margin-top:1rem;">
      <strong>✏️ Herramientas para hacer tu mapa</strong>
      <p>Puedes usar: papel y lápiz (¡perfectamente válido!), <strong style="color:var(--text)">Canva</strong> (gratis, en español), <strong style="color:var(--text)">draw.io</strong> (gratuito en línea) o incluso cuadros de texto en Word/Presentaciones.</p>
    </div>
  </section>

  <!-- PROTOTIPOS -->
  <section id="prototipo">
    <div class="section-header">
      <div class="section-icon icon-amber">✏️</div>
      <div class="section-title">
        Prototipos y bocetos (Wireframes)
        <small>Del papel a la pantalla</small>
      </div>
    </div>

    <p style="color:var(--text-muted); font-size:0.9rem; line-height:1.7; margin-bottom:1.2rem;">
      Un <strong style="color:var(--text)">prototipo o boceto (wireframe)</strong> es un dibujo simple que muestra dónde irá cada elemento en una página web: el menú, las imágenes, los botones, el texto. No necesitas ser artista, solo trazar cajas y líneas.
    </p>

    <div class="css-demo" style="margin-bottom:1.2rem;">
      <div>
        <p style="color:var(--text-muted); font-size:0.78rem; text-transform:uppercase; letter-spacing:0.08em; margin-bottom:0.6rem;">Ejemplo de wireframe</p>
        <div class="wireframe">
          <div class="w-header">[ LOGO ]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[ MENÚ ]</div>
          <div class="w-hero">
            ██████ TÍTULO PRINCIPAL ██████<br>
            ▒▒ texto de bienvenida ▒▒<br>
            [&nbsp;&nbsp;BOTÓN&nbsp;&nbsp;]
          </div>
          <div class="w-cols">
            <div class="w-col">📦<br>Sección 1</div>
            <div class="w-col">📦<br>Sección 2</div>
            <div class="w-col">📦<br>Sección 3</div>
          </div>
          <div class="w-footer">Pie de página — © 2025</div>
        </div>
      </div>
      <div>
        <p style="color:var(--text-muted); font-size:0.78rem; text-transform:uppercase; letter-spacing:0.08em; margin-bottom:0.6rem;">Partes de una página web</p>
        <div style="display:flex; flex-direction:column; gap:0.5rem;">
          <div style="background:rgba(108,92,231,0.15); border:1px solid rgba(108,92,231,0.3); border-radius:6px; padding:0.5rem 0.8rem; font-size:0.82rem; color:var(--purple-light);">🔷 Header — Encabezado (logo, nombre)</div>
          <div style="background:rgba(0,206,201,0.1); border:1px solid rgba(0,206,201,0.25); border-radius:6px; padding:0.5rem 0.8rem; font-size:0.82rem; color:var(--teal);">🔹 Nav — Menú de navegación</div>
          <div style="background:rgba(85,239,196,0.1); border:1px solid rgba(85,239,196,0.2); border-radius:6px; padding:0.5rem 0.8rem; font-size:0.82rem; color:var(--green);">📄 Main — Contenido principal</div>
          <div style="background:rgba(253,203,110,0.1); border:1px solid rgba(253,203,110,0.2); border-radius:6px; padding:0.5rem 0.8rem; font-size:0.82rem; color:var(--amber);">📊 Section/Article — Secciones</div>
          <div style="background:rgba(225,112,85,0.1); border:1px solid rgba(225,112,85,0.2); border-radius:6px; padding:0.5rem 0.8rem; font-size:0.82rem; color:var(--coral);">🔻 Footer — Pie de página</div>
        </div>
      </div>
    </div>

    <div class="info-box warning">
      <strong>⚠️ Recuerda: el wireframe es SIMPLE</strong>
      <p>No pongas colores ni imágenes reales en el wireframe. Solo cajas (□) para imágenes, líneas onduladas (~~~) para texto y etiquetas para identificar cada área. El objetivo es planificar el espacio, no el diseño final.</p>
    </div>
  </section>

  <!-- CSS -->
  <section id="css">
    <div class="section-header">
      <div class="section-icon icon-coral">🎨</div>
      <div class="section-title">
        Introducción a CSS
        <small>Dale estilo a tus páginas</small>
      </div>
    </div>

    <p style="color:var(--text-muted); font-size:0.9rem; line-height:1.7; margin-bottom:1.2rem;">
      <strong style="color:var(--text)">CSS (Cascading Style Sheets)</strong> es el lenguaje que le da apariencia visual a tus páginas HTML. Si HTML es el esqueleto de tu página, CSS es la ropa y el maquillaje.
    </p>

    <div class="info-box">
      <strong>📝 Sintaxis básica de CSS</strong>
      <p>selector { propiedad: valor; } — Así de simple es la estructura de cada regla CSS.</p>
    </div>

    <div class="css-demo" style="margin-top:1.2rem;">
      <div>
        <p style="color:var(--text-muted); font-size:0.78rem; text-transform:uppercase; letter-spacing:0.08em; margin-bottom:0.5rem;">Código CSS</p>
        <div class="code-block">
<span class="c">/* Estilo para el título */</span>
<span class="k">h1</span> {
  <span class="k">color</span>: <span class="v">#5C4AB3</span>;
  <span class="k">font-size</span>: <span class="v">2rem</span>;
  <span class="k">font-family</span>: <span class="s">'Georgia'</span>, serif;
  <span class="k">text-align</span>: <span class="v">center</span>;
}

<span class="c">/* Estilo para la tarjeta */</span>
<span class="k">.tarjeta</span> {
  <span class="k">background-color</span>: <span class="v">#5C4AB3</span>;
  <span class="k">color</span>: <span class="v">white</span>;
  <span class="k">padding</span>: <span class="v">20px</span>;
  <span class="k">border-radius</span>: <span class="v">8px</span>;
}
        </div>
      </div>
      <div>
        <p style="color:var(--text-muted); font-size:0.78rem; text-transform:uppercase; letter-spacing:0.08em; margin-bottom:0.5rem;">Resultado visual</p>
        <div class="preview-box" style="height:100%;">
          <div class="preview-card">
            <div class="preview-title">Mi primera tarjeta CSS</div>
            <div style="font-size:1.3rem; margin:0.3rem 0;">¡Hola Mundo!</div>
            <div style="font-size:0.75rem; opacity:0.7;">Texto con estilo aplicado</div>
          </div>
        </div>
      </div>
    </div>

    <div style="margin-top:1.2rem;">
      <p style="color:var(--text-muted); font-size:0.78rem; text-transform:uppercase; letter-spacing:0.08em; margin-bottom:0.8rem;">Propiedades CSS esenciales para principiantes</p>
      <div class="cards-grid">
        <div class="card">
          <h3 style="font-size:0.88rem;">🖌️ Colores</h3>
          <p>color (texto), background-color (fondo). Valores: nombres en inglés (red, blue), o códigos HEX (#FF0000).</p>
        </div>
        <div class="card">
          <h3 style="font-size:0.88rem;">🔤 Texto</h3>
          <p>font-size (tamaño), font-family (fuente), font-weight (negrita), text-align (alineación).</p>
        </div>
        <div class="card">
          <h3 style="font-size:0.88rem;">📏 Espacio</h3>
          <p>margin (espacio afuera), padding (espacio adentro), width (ancho), height (alto).</p>
        </div>
        <div class="card">
          <h3 style="font-size:0.88rem;">🔲 Bordes</h3>
          <p>border (borde), border-radius (esquinas redondeadas), box-shadow (sombra).</p>
        </div>
      </div>
    </div>
  </section>

  <!-- COLORES Y TIPOGRAFÍA -->
  <section id="colores">
    <div class="section-header">
      <div class="section-icon icon-green">🌈</div>
      <div class="section-title">
        Colores, tipografías y organización visual
        <small>La identidad de tu sitio</small>
      </div>
    </div>

    <p style="color:var(--text-muted); font-size:0.9rem; line-height:1.7; margin-bottom:1.5rem;">
      La elección de colores y fuentes no es solo estética: <strong style="color:var(--text)">comunica el carácter y propósito</strong> de tu sitio. Un hospital necesita colores que transmitan calma; una tienda infantil, colores alegres. La tipografía también "habla" antes de que el usuario lea una sola palabra.
    </p>

    <p style="color:var(--text-muted); font-size:0.78rem; text-transform:uppercase; letter-spacing:0.08em; margin-bottom:0.8rem;">Paleta recomendada para un proyecto — mínimo 4 colores</p>

    <div class="palette-grid">
      <div class="color-chip">
        <div class="color-swatch" style="background:#2D3748;"></div>
        <div class="color-info"><div class="name">Principal</div><div class="hex">#2D3748 — Textos, fondos oscuros</div></div>
      </div>
      <div class="color-chip">
        <div class="color-swatch" style="background:#6C5CE7;"></div>
        <div class="color-info"><div class="name">Acento</div><div class="hex">#6C5CE7 — Botones, links</div></div>
      </div>
      <div class="color-chip">
        <div class="color-swatch" style="background:#F7FAFC;"></div>
        <div class="color-info"><div class="name">Fondo</div><div class="hex">#F7FAFC — Fondo principal</div></div>
      </div>
      <div class="color-chip">
        <div class="color-swatch" style="background:#00CEC9;"></div>
        <div class="color-info"><div class="name">Complementario</div><div class="hex">#00CEC9 — Detalles, íconos</div></div>
      </div>
    </div>

    <div class="info-box" style="margin-top:1.2rem;">
      <strong>🎨 Regla del 60-30-10</strong>
      <p>Usa el color principal en el 60% del sitio (fondos, secciones grandes), el color secundario en el 30% (menú, encabezados) y el color acento en el 10% (botones, destacados). Esta proporción garantiza armonía visual.</p>
    </div>

    <p style="color:var(--text-muted); font-size:0.78rem; text-transform:uppercase; letter-spacing:0.08em; margin:1.5rem 0 0.8rem;">Combinaciones de tipografía recomendadas</p>

    <div class="type-samples">
      <div class="type-row">
        <div class="type-label">Opción 1</div>
        <div>
          <div style="font-family:'Fraunces',serif; font-size:1.3rem; color:var(--text);">Georgia — para títulos</div>
          <div style="font-size:0.84rem; color:var(--text-muted); margin-top:0.2rem;">Arial — para texto del cuerpo</div>
        </div>
      </div>
      <div class="type-row">
        <div class="type-label">Opción 2</div>
        <div>
          <div style="font-size:1.3rem; font-weight:700; color:var(--text);">Roboto Bold — para títulos</div>
          <div style="font-size:0.84rem; color:var(--text-muted); margin-top:0.2rem; font-weight:400;">Roboto Regular — para párrafos</div>
        </div>
      </div>
      <div class="type-row">
        <div class="type-label">Google Fonts</div>
        <div style="font-size:0.86rem; color:var(--text-muted); line-height:1.7;">Entra a <strong style="color:var(--teal)">fonts.google.com</strong> para elegir fuentes gratuitas. Puedes filtrar por idioma, estilo y popularidad. ¡Son gratis para usar en tus proyectos!</div>
      </div>
    </div>
  </section>

  <!-- TALLER GUIADO -->
  <section id="taller">
    <div class="section-header">
      <div class="section-icon icon-purple">🛠️</div>
      <div class="section-title">
        Taller guiado — Actividad práctica
        <small>Crea el diseño visual de tu proyecto final</small>
      </div>
    </div>

    <div class="progress-bar-wrap">
      <div class="progress-label">
        <span>Progreso del taller</span>
        <span style="color:var(--purple-light);">6 pasos — 4 horas</span>
      </div>
      <div class="progress-track">
        <div class="progress-fill" style="width:100%;"></div>
      </div>
      <div class="phases">
        <div class="phase done">✓ Investigación</div>
        <div class="phase done">✓ Mapa del sitio</div>
        <div class="phase active">→ Wireframes</div>
        <div class="phase">CSS base</div>
        <div class="phase">Paleta y fuentes</div>
        <div class="phase">Ensamble final</div>
      </div>
    </div>

    <div class="info-box warning">
      <strong>📋 Antes de comenzar</strong>
      <p>Para este taller necesitarás: papel y lápiz (¡o cualquier cuaderno!), una computadora con Bloc de notas o Notepad++, un navegador web (Chrome o Firefox) y acceso a internet para Google Fonts y Canva.</p>
    </div>

    <div class="steps-container">

      <!-- PASO 1 -->
      <div class="step">
        <div class="step-left">
          <div class="step-number done">1</div>
          <div class="step-line"></div>
        </div>
        <div class="step-content">
          <div class="step-header">
            <span class="step-tag tag-purple">Investigación</span>
            <span class="step-time">⏱ 25 min</span>
          </div>
          <h3>Define tu proyecto: ¿Qué sitio web vas a crear?</h3>
          <p>Antes de diseñar cualquier cosa necesitas conocer muy bien el propósito de tu sitio y a quién va dirigido. Esta etapa se llama <strong style="color:var(--text)">análisis de requerimientos</strong>.</p>
          <div class="instructions">
            <ol>
              <li><strong>Elige un tema</strong> para tu sitio web. Puede ser: un negocio local de tu comunidad (restaurante, salón de belleza, ferretería), un proyecto escolar, un portafolio personal, o una organización (club deportivo, iglesia, escuela).</li>
              <li><strong>Responde estas 5 preguntas</strong> en tu cuaderno (son tus requerimientos):<br>
                <ul style="margin-top:0.4rem; list-style:none;">
                  <li>→ ¿Cuál es el nombre del sitio?</li>
                  <li>→ ¿Cuál es su objetivo principal?</li>
                  <li>→ ¿Quiénes visitarán el sitio? (edad, intereses)</li>
                  <li>→ ¿Qué información debe tener?</li>
                  <li>→ ¿Qué quieres que hagan los usuarios al visitarlo?</li>
                </ul>
              </li>
              <li><strong>Busca 2 sitios web reales</strong> similares al tuyo como referencia. Anota qué te gusta y qué no te gusta de cada uno.</li>
              <li>Escribe un <strong>párrafo de descripción</strong> de tu sitio con las respuestas anteriores.</li>
            </ol>
          </div>
          <div class="deliverable">
            <div class="deliverable-icon">📄</div>
            <p><strong>Entregable 1:</strong> Hoja de análisis con las 5 preguntas respondidas y el párrafo de descripción del sitio.</p>
          </div>
        </div>
      </div>

      <!-- PASO 2 -->
      <div class="step">
        <div class="step-left">
          <div class="step-number done">2</div>
          <div class="step-line"></div>
        </div>
        <div class="step-content">
          <div class="step-header">
            <span class="step-tag tag-teal">Arquitectura</span>
            <span class="step-time">⏱ 30 min</span>
          </div>
          <h3>Crea el mapa de tu sitio web (Sitemap)</h3>
          <p>Ahora define cuántas páginas tendrá tu sitio y cómo se relacionan entre ellas. Esto es el <strong style="color:var(--text)">mapa del sitio</strong>.</p>
          <div class="instructions">
            <ol>
              <li>Toma una hoja en blanco y dibuja un <strong>rectángulo en el centro arriba</strong>. Escribe "Inicio" o "Home" adentro. Esta es tu página principal.</li>
              <li>Dibuja <strong>entre 3 y 5 rectángulos debajo</strong>, conectados al de Inicio con líneas. Estas son tus páginas secundarias. Ejemplos comunes: Inicio, Sobre nosotros, Servicios/Productos, Galería, Contacto.</li>
              <li>Si alguna página tiene <strong>subpáginas</strong> (por ejemplo, "Servicios" tiene "Servicio 1" y "Servicio 2"), dibuja esas también conectadas con líneas.</li>
              <li>Pon el nombre de cada página dentro de cada rectángulo y agrega un pequeño ícono o descripción de qué contenido irá ahí.</li>
              <li><strong>Opcional:</strong> Pasa tu mapa a Canva.com o draw.io para hacerlo más presentable digitalmente.</li>
            </ol>
          </div>
          <div class="info-box tip" style="margin-top:0.8rem;">
            <strong>💡 Consejo</strong>
            <p>Para un primer proyecto, 4 o 5 páginas es ideal. No hagas tu sitio demasiado grande; es mejor pocas páginas bien hechas que muchas páginas a medias.</p>
          </div>
          <div class="deliverable">
            <div class="deliverable-icon">🗺️</div>
            <p><strong>Entregable 2:</strong> Mapa del sitio dibujado (en papel o digital) con todas las páginas identificadas y conectadas.</p>
          </div>
        </div>
      </div>

      <!-- PASO 3 -->
      <div class="step">
        <div class="step-left">
          <div class="step-number active">3</div>
          <div class="step-line"></div>
        </div>
        <div class="step-content active">
          <div class="step-header">
            <span class="step-tag tag-amber">Diseño</span>
            <span class="step-time">⏱ 40 min</span>
          </div>
          <h3>Dibuja los wireframes (bocetos) de tus páginas</h3>
          <p>Ahora crearás el boceto de la estructura visual de <strong style="color:var(--text)">al menos 2 páginas</strong> de tu sitio: la página de inicio y una página interior.</p>
          <div class="instructions">
            <ol>
              <li>Para cada página, toma una hoja y <strong>dibuja un rectángulo grande</strong> que represente la ventana del navegador.</li>
              <li>Dentro del rectángulo, dibuja el <strong>Header</strong> arriba: un rectángulo pequeño para el logo y otro para el menú de navegación.</li>
              <li>Debajo del header dibuja la <strong>zona hero</strong> (la zona principal): un rectángulo grande con líneas onduladas (~~~~~) para indicar que habrá texto y un rectángulo gris para indicar una imagen.</li>
              <li>Agrega secciones de contenido con <strong>cajas rectangulares</strong>. Si habrá 3 columnas, dibuja 3 cajas lado a lado.</li>
              <li>Al final del rectángulo, dibuja el <strong>Footer</strong> con una línea horizontal.</li>
              <li>Etiqueta cada zona con su nombre: Header, Nav, Hero, Section, Footer, etc.</li>
              <li><strong>Repite</strong> este proceso para tu segunda página (puede ser la página de Contacto o Productos).</li>
            </ol>
          </div>
          <div style="margin-top:1rem; padding:0.8rem; background:var(--bg3); border-radius:8px; font-size:0.84rem; color:var(--text-muted);">
            <strong style="color:var(--text);">📌 Símbolos para tu wireframe:</strong><br>
            ░░░ = imagen &nbsp;|&nbsp; ~~~ = texto &nbsp;|&nbsp; [ ] = botón &nbsp;|&nbsp; □ = ícono &nbsp;|&nbsp; ——— = línea divisoria
          </div>
          <div class="deliverable">
            <div class="deliverable-icon">✏️</div>
            <p><strong>Entregable 3:</strong> Bocetos de 2 páginas (Inicio + 1 página interior) claramente etiquetados con todas sus secciones.</p>
          </div>
        </div>
      </div>

      <!-- PASO 4 -->
      <div class="step">
        <div class="step-left">
          <div class="step-number todo">4</div>
          <div class="step-line"></div>
        </div>
        <div class="step-content">
          <div class="step-header">
            <span class="step-tag tag-coral">CSS</span>
            <span class="step-time">⏱ 45 min</span>
          </div>
          <h3>Crea tu hoja de estilos CSS base</h3>
          <p>Es momento de traducir tu wireframe a código. Abre el <strong style="color:var(--text)">Bloc de Notas</strong> de tu computadora y crea dos archivos: index.html y estilos.css.</p>
          <div class="instructions">
            <ol>
              <li>Crea un archivo llamado <strong>index.html</strong> y pega esta estructura básica:
                <div class="code-block" style="margin-top:0.5rem; font-size:0.77rem;">
&lt;!DOCTYPE html&gt;<br>
&lt;<span class="k">html</span> lang=<span class="s">"es"</span>&gt;<br>
&lt;<span class="k">head</span>&gt;<br>
&nbsp;&nbsp;&lt;<span class="k">meta</span> charset=<span class="s">"UTF-8"</span>&gt;<br>
&nbsp;&nbsp;&lt;<span class="k">title</span>&gt;Mi Sitio Web&lt;/<span class="k">title</span>&gt;<br>
&nbsp;&nbsp;&lt;<span class="k">link</span> rel=<span class="s">"stylesheet"</span> href=<span class="s">"estilos.css"</span>&gt;<br>
&lt;/<span class="k">head</span>&gt;<br>
&lt;<span class="k">body</span>&gt;<br>
&nbsp;&nbsp;&lt;<span class="k">header</span>&gt;Mi Logo&lt;/<span class="k">header</span>&gt;<br>
&nbsp;&nbsp;&lt;<span class="k">nav</span>&gt;Menú&lt;/<span class="k">nav</span>&gt;<br>
&nbsp;&nbsp;&lt;<span class="k">main</span>&gt;Contenido&lt;/<span class="k">main</span>&gt;<br>
&nbsp;&nbsp;&lt;<span class="k">footer</span>&gt;Pie de página&lt;/<span class="k">footer</span>&gt;<br>
&lt;/<span class="k">body</span>&gt;<br>
&lt;/<span class="k">html</span>&gt;
                </div>
              </li>
              <li>Crea un archivo llamado <strong>estilos.css</strong> y escribe los estilos para body, header, nav, main y footer. Aplica color de fondo, colores de texto y tamaños de fuente.</li>
              <li>Abre el archivo index.html en tu navegador (clic derecho → Abrir con → Chrome). Verifica que se cargue correctamente.</li>
              <li>Modifica los colores en el CSS y recarga el navegador para ver los cambios. Experimenta con diferentes valores.</li>
              <li>Agrega la propiedad <strong>font-family</strong> al body para cambiar la fuente de todo el sitio.</li>
            </ol>
          </div>
          <div class="deliverable">
            <div class="deliverable-icon">💻</div>
            <p><strong>Entregable 4:</strong> Dos archivos funcionales (index.html + estilos.css) que muestren en el navegador la estructura básica con estilos aplicados.</p>
          </div>
        </div>
      </div>

      <!-- PASO 5 -->
      <div class="step">
        <div class="step-left">
          <div class="step-number todo">5</div>
          <div class="step-line"></div>
        </div>
        <div class="step-content">
          <div class="step-header">
            <span class="step-tag tag-green">Identidad visual</span>
            <span class="step-time">⏱ 30 min</span>
          </div>
          <h3>Define tu paleta de colores y tipografía</h3>
          <p>Ahora le darás identidad visual a tu sitio eligiendo colores y fuentes que representen el carácter de tu proyecto.</p>
          <div class="instructions">
            <ol>
              <li>Ve a <strong>coolors.co</strong> en tu navegador. Presiona la barra espaciadora para generar paletas aleatorias. Cuando encuentres una que te guste, guárdala o cópiala.</li>
              <li>Elige <strong>4 colores de la paleta</strong>: uno para fondos, uno para texto principal, uno para el acento (botones, links) y uno complementario.</li>
              <li>Anota los códigos HEX de cada color (ejemplo: #3A86FF). Escríbelos en tu cuaderno con su propósito.</li>
              <li>Ve a <strong>fonts.google.com</strong> y elige 2 fuentes: una para títulos (puedes elegir algo con personalidad) y una para el cuerpo del texto (algo legible y simple).</li>
              <li>Copia el código <strong>&lt;link&gt;</strong> que Google Fonts te da y pégalo en el &lt;head&gt; de tu HTML. Luego aplica las fuentes en tu CSS con font-family.</li>
              <li>Aplica tu paleta de colores al CSS: colorea el header con tu color acento, el body con tu color de fondo, etc.</li>
            </ol>
          </div>
          <div class="info-box tip">
            <strong>🌐 Herramientas gratuitas recomendadas</strong>
            <p>coolors.co — generador de paletas | fonts.google.com — fuentes gratis | color.adobe.com — rueda de colores | paletton.com — paletas armoniosas</p>
          </div>
          <div class="deliverable">
            <div class="deliverable-icon">🎨</div>
            <p><strong>Entregable 5:</strong> Ficha de identidad visual con paleta de 4 colores (códigos HEX anotados) y 2 tipografías elegidas, aplicadas en el sitio.</p>
          </div>
        </div>
      </div>

      <!-- PASO 6 -->
      <div class="step">
        <div class="step-left">
          <div class="step-number todo">6</div>
        </div>
        <div class="step-content">
          <div class="step-header">
            <span class="step-tag tag-purple">Prototipo final</span>
            <span class="step-time">⏱ 50 min</span>
          </div>
          <h3>Ensambla el prototipo completo de tu sitio</h3>
          <p>Es la etapa final del taller: conectarás todo lo aprendido para tener un prototipo funcional y visualmente coherente de tu proyecto.</p>
          <div class="instructions">
            <ol>
              <li>Expande tu HTML para que refleje tu wireframe: agrega las secciones, contenido de ejemplo (texto ficticio está bien), y la estructura completa del Inicio.</li>
              <li>Agrega el menú de navegación con los nombres reales de tus páginas (aunque aún no lleven a ningún lado, escríbelos).</li>
              <li>Aplica todos tus estilos CSS: fondos, colores, fuentes, márgenes y el espaciado entre secciones usando <strong>padding</strong> y <strong>margin</strong>.</li>
              <li>Agrega al menos <strong>un botón estilizado</strong> en el CSS con background-color, color, padding y border-radius.</li>
              <li>Verifica que el sitio se vea bien en el navegador. Pregúntate: ¿Se ven bien los colores juntos? ¿El texto es legible? ¿Hay suficiente espacio entre elementos?</li>
              <li><strong>Presentación (5 minutos por grupo):</strong> Muestra tu mapa del sitio, tus wireframes y tu prototipo en el navegador. Explica tus decisiones de diseño: ¿Por qué elegiste esos colores? ¿A quién va dirigido?</li>
            </ol>
          </div>
          <div class="info-box">
            <strong>🎤 Preguntas para tu presentación</strong>
            <p>¿Cuál es el propósito de tu sitio? → ¿Quién es tu audiencia? → ¿Por qué elegiste esos colores y fuentes? → ¿Qué desafío tuviste y cómo lo resolviste?</p>
          </div>
          <div class="deliverable">
            <div class="deliverable-icon">🏆</div>
            <p><strong>Entregable final:</strong> Carpeta de proyecto con index.html + estilos.css + mapa del sitio + wireframes + ficha de identidad visual. ¡Tu primer prototipo web completo!</p>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- RECURSOS -->
  <section id="recursos">
    <div class="section-header">
      <div class="section-icon icon-teal">🔗</div>
      <div class="section-title">
        Herramientas y recursos
        <small>Todo gratuito y en español</small>
      </div>
    </div>

    <div class="resources-grid">
      <a class="resource-card" href="https://www.canva.com" target="_blank">
        <div class="r-tag">Diseño</div>
        <h4>Canva</h4>
        <p>Para crear tu mapa del sitio y elementos visuales. Tiene plantillas de wireframes.</p>
      </a>
      <a class="resource-card" href="https://app.diagrams.net" target="_blank">
        <div class="r-tag">Diagramas</div>
        <h4>draw.io (diagrams.net)</h4>
        <p>Ideal para crear mapas del sitio y diagramas de flujo. Gratis y sin registro.</p>
      </a>
      <a class="resource-card" href="https://fonts.google.com" target="_blank">
        <div class="r-tag">Tipografía</div>
        <h4>Google Fonts</h4>
        <p>Más de 1000 fuentes gratuitas para usar en tus proyectos web.</p>
      </a>
      <a class="resource-card" href="https://coolors.co" target="_blank">
        <div class="r-tag">Colores</div>
        <h4>Coolors</h4>
        <p>Generador de paletas de colores. Presiona espacio para generar combinaciones.</p>
      </a>
      <a class="resource-card" href="https://developer.mozilla.org/es/docs/Web/CSS" target="_blank">
        <div class="r-tag">Referencia</div>
        <h4>MDN Web Docs (ES)</h4>
        <p>Documentación oficial de CSS en español. Tu referencia definitiva.</p>
      </a>
      <a class="resource-card" href="https://www.w3schools.com/css/" target="_blank">
        <div class="r-tag">Aprendizaje</div>
        <h4>W3Schools CSS</h4>
        <p>Tutoriales interactivos de CSS. Puedes editar el código y ver el resultado en tiempo real.</p>
      </a>
    </div>
  </section>

  <!-- EVALUACIÓN -->
  <section id="evaluacion">
    <div class="section-header">
      <div class="section-icon icon-green">✅</div>
      <div class="section-title">
        Rúbrica de evaluación
        <small>¿Cómo se calificará tu proyecto?</small>
      </div>
    </div>

    <div class="info-box" style="margin-bottom:1.2rem;">
      <strong>📊 Total: 100 puntos</strong>
      <p>El proyecto se evalúa en 5 dimensiones. Cada entregable cuenta. La presentación oral también forma parte de la nota final.</p>
    </div>

    <div class="rubric">
      <div class="rubric-header">
        <span>Criterio</span>
        <span>Excelente (100%)</span>
        <span>Bueno (70%)</span>
        <span>Mínimo (50%)</span>
      </div>
      <div class="rubric-row">
        <span>Análisis de requerimientos<br><small style="color:var(--text-muted); font-size:0.76rem;">(20 pts)</small></span>
        <span>5 preguntas completas y detalladas con referencias</span>
        <span>4 preguntas con respuestas básicas</span>
        <span>Menos de 4 preguntas respondidas</span>
      </div>
      <div class="rubric-row">
        <span>Mapa del sitio<br><small style="color:var(--text-muted); font-size:0.76rem;">(15 pts)</small></span>
        <span>4+ páginas, jerarquía clara, presentación limpia</span>
        <span>3 páginas, jerarquía comprensible</span>
        <span>Solo 2 páginas o sin conexiones</span>
      </div>
      <div class="rubric-row">
        <span>Wireframes<br><small style="color:var(--text-muted); font-size:0.76rem;">(25 pts)</small></span>
        <span>2 páginas con todas las secciones etiquetadas y legibles</span>
        <span>2 páginas con etiquetado parcial</span>
        <span>Solo 1 página o muy incompleto</span>
      </div>
      <div class="rubric-row">
        <span>Código HTML y CSS<br><small style="color:var(--text-muted); font-size:0.76rem;">(25 pts)</small></span>
        <span>Código funcional, bien estructurado, con paleta y fuentes aplicadas</span>
        <span>Código funcional con estilos básicos aplicados</span>
        <span>Código con errores o sin estilos</span>
      </div>
      <div class="rubric-row">
        <span>Presentación oral<br><small style="color:var(--text-muted); font-size:0.76rem;">(15 pts)</small></span>
        <span>Explica propósito, audiencia y decisiones de diseño con claridad</span>
        <span>Explica el proyecto con apoyo del docente</span>
        <span>Presentación muy breve o no realizada</span>
      </div>
    </div>
  </section>

</main>

<footer>
  <p>📐 Taller de Diseño Web — <span class="school">Licenciatura en Sistemas y Programación</span></p>
  <p style="margin-top:0.4rem; opacity:0.6;">Maestra Isela López &nbsp;·&nbsp; Diseño Visual y Estructura de Páginas Web</p>
</footer>

</body>
</html>
