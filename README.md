<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Needless64 - Developer Profile</title>
  <style>
    :root {
      --bg: #0d0d14;
      --bg-elevated: #14141f;
      --fg: #e8e8f0;
      --muted: #6b6b80;
      --accent: #ff6b35;
      --accent-dim: #ff6b3588;
      --safe: #00d4aa;
      --safe-dim: #00d4aa44;
      --lava: #ff3300;
      --card: #1a1a2e;
      --border: #2a2a3e;
      --glow-accent: 0 0 20px #ff6b3588;
      --glow-safe: 0 0 20px #00d4aa66;
      --glow-lava: 0 0 30px #ff330088;
      --pink: #ff6ec7;
      --purple: #b794f6;
      --cyan: #00f5d4;
      --yellow: #ffd700;
    }

    @media (prefers-color-scheme: light) {
      :root {
        --bg: #f8f8fc;
        --bg-elevated: #ffffff;
        --fg: #1a1a2e;
        --muted: #6b6b80;
        --card: #ffffff;
        --border: #e0e0eb;
      }
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'JetBrains Mono', 'Fira Code', 'Consolas', monospace;
      background: var(--bg);
      color: var(--fg);
      min-height: 100vh;
      line-height: 1.6;
    }

    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background:
        radial-gradient(ellipse 80% 50% at 20% 0%, #ff6b3515 0%, transparent 50%),
        radial-gradient(ellipse 60% 40% at 80% 100%, #b794f615 0%, transparent 50%),
        radial-gradient(ellipse 50% 30% at 50% 50%, #00d4aa10 0%, transparent 60%),
        var(--bg);
      pointer-events: none;
      z-index: -1;
      animation: bgShift 20s ease-in-out infinite;
    }

    @keyframes bgShift {
      0%, 100% { background-position: 20% 0%, 80% 100%, 50% 50%; }
      50% { background-position: 30% 10%, 70% 90%, 55% 45%; }
    }

    .cat-particle {
      position: fixed;
      pointer-events: none;
      font-size: 1.5rem;
      z-index: 0;
      animation: floatCat 15s linear infinite;
      opacity: 0.15;
    }

    @keyframes floatCat {
      0% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
      10% { opacity: 0.15; }
      90% { opacity: 0.15; }
      100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      padding: 2rem 1.5rem;
      position: relative;
      z-index: 1;
    }

    .header {
      text-align: center;
      margin-bottom: 3rem;
      position: relative;
    }

    .header::before {
      content: '🐱‍💻';
      position: absolute;
      top: -3rem;
      left: 50%;
      transform: translateX(-50%);
      font-size: 4rem;
      animation: bounce 2s ease-in-out infinite;
      filter: drop-shadow(0 0 20px #ff6ec788);
    }

    @keyframes bounce {
      0%, 100% { transform: translateX(-50%) translateY(0); }
      50% { transform: translateX(-50%) translateY(-15px); }
    }

    .name {
      font-size: clamp(2.5rem, 6vw, 4rem);
      font-weight: 800;
      letter-spacing: -0.03em;
      background: linear-gradient(135deg, var(--pink) 0%, var(--purple) 30%, var(--cyan) 60%, var(--yellow) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      display: inline-block;
    }

    .title {
      color: var(--muted);
      font-size: clamp(1rem, 2.5vw, 1.3rem);
      margin-top: 0.5rem;
      font-weight: 400;
    }

    .subtitle {
      margin-top: 1rem;
      font-size: 0.9rem;
      color: var(--accent);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      padding: 0.3rem 0.8rem;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 999px;
      font-size: 0.75rem;
      transition: all 0.2s;
    }

    .badge:hover {
      border-color: var(--accent);
      box-shadow: var(--glow-accent);
      transform: translateY(-2px);
    }

    .badge.pink { border-color: var(--pink); color: var(--pink); }
    .badge.purple { border-color: var(--purple); color: var(--purple); }
    .badge.cyan { border-color: var(--cyan); color: var(--cyan); }
    .badge.yellow { border-color: var(--yellow); color: var(--yellow); }
    .badge.accent { border-color: var(--accent); color: var(--accent); }

    .dashboard {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 1rem;
      margin-bottom: 3rem;
    }

    .stat-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.5rem;
      text-align: center;
      position: relative;
      overflow: hidden;
      transition: all 0.3s;
    }

    .stat-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
      background: linear-gradient(90deg, var(--pink), var(--purple), var(--cyan), var(--yellow));
      opacity: 0;
      transition: opacity 0.3s;
    }

    .stat-card:hover::before { opacity: 1; }
    .stat-card:hover { transform: translateY(-4px); box-shadow: 0 20px 40px -15px #0008; }

    .stat-icon { font-size: 2rem; margin-bottom: 0.5rem; display: block; }
    .stat-value { font-size: 2.5rem; font-weight: 800; background: linear-gradient(135deg, var(--pink), var(--cyan)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
    .stat-label { font-size: 0.8rem; color: var(--muted); margin-top: 0.3rem; text-transform: uppercase; letter-spacing: 0.05em; }

    .section { margin-bottom: 3rem; }
    .section-title {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      font-size: 1.5rem;
      font-weight: 700;
      margin-bottom: 1.5rem;
      padding-bottom: 0.5rem;
      border-bottom: 2px solid var(--border);
    }

    .section-title::before { content: '▸'; color: var(--accent); font-size: 1.2rem; }
    .section-title::after { content: ''; flex: 1; height: 1px; background: linear-gradient(90deg, var(--border), transparent); margin-left: 1rem; }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 1.5rem;
    }

    .project-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.5rem;
      position: relative;
      transition: all 0.3s;
      display: flex;
      flex-direction: column;
    }

    .project-card::after {
      content: '';
      position: absolute;
      bottom: 0; left: 0; right: 0;
      height: 2px;
      background: linear-gradient(90deg, var(--pink), var(--purple), var(--cyan));
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.4s;
    }

    .project-card:hover::after { transform: scaleX(1); }
    .project-card:hover { border-color: var(--accent); box-shadow: var(--glow-accent); transform: translateY(-4px); }

    .project-header {
      display: flex;
      align-items: flex-start;
      gap: 1rem;
      margin-bottom: 1rem;
    }

    .project-rank {
      font-size: 2.5rem;
      font-weight: 800;
      color: var(--accent);
      opacity: 0.3;
      line-height: 1;
      flex-shrink: 0;
    }

    .project-info { flex: 1; min-width: 0; }
    .project-name {
      font-size: 1.2rem;
      font-weight: 700;
      margin-bottom: 0.3rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .project-tag {
      font-size: 0.65rem;
      padding: 0.15rem 0.5rem;
      border-radius: 4px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.02em;
    }

    .tag-fullstack { background: var(--pink); color: #1a1a2e; }
    .tag-backend { background: var(--purple); color: #1a1a2e; }
    .tag-ai { background: var(--cyan); color: #1a1a2e; }
    .tag-game { background: var(--yellow); color: #1a1a2e; }
    .tag-infra { background: var(--accent); color: #1a1a2e; }
    .tag-private { background: var(--muted); color: var(--fg); opacity: 0.7; }

    .project-desc { color: var(--muted); font-size: 0.85rem; line-height: 1.5; margin-bottom: 1rem; flex: 1; }

    .tech-stack { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-bottom: 1rem; }
    .tech-tag {
      font-size: 0.7rem;
      padding: 0.2rem 0.5rem;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 6px;
      color: var(--fg);
      transition: all 0.2s;
    }

    .tech-tag:hover { border-color: var(--accent); color: var(--accent); }

    .project-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      font-size: 0.75rem;
      color: var(--muted);
      padding-top: 1rem;
      border-top: 1px solid var(--border);
    }

    .meta-item { display: flex; align-items: center; gap: 0.3rem; }

    .impact-section { margin-top: 1rem; padding-top: 1rem; border-top: 1px dashed var(--border); }
    .impact-title { font-size: 0.75rem; font-weight: 600; color: var(--muted); margin-bottom: 0.75rem; text-transform: uppercase; letter-spacing: 0.05em; }
    .impact-bars { display: flex; flex-direction: column; gap: 0.5rem; }
    .impact-bar { display: flex; align-items: center; gap: 0.75rem; }
    .impact-label { font-size: 0.7rem; color: var(--muted); min-width: 80px; text-transform: uppercase; letter-spacing: 0.02em; }
    .impact-track { flex: 1; height: 6px; background: var(--bg); border-radius: 3px; overflow: hidden; position: relative; }
    .impact-fill { height: 100%; border-radius: 3px; background: linear-gradient(90deg, var(--pink), var(--purple)); position: relative; transition: width 1s ease-out; }
    .impact-fill::after { content: ''; position: absolute; top: 0; left: 0; right: 0; bottom: 0; background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent); animation: shimmer 2s infinite; }
    @keyframes shimmer { 0% { transform: translateX(-100%); } 100% { transform: translateX(100%); } }
    .impact-value { font-size: 0.7rem; font-weight: 600; color: var(--fg); min-width: 35px; text-align: right; }

    .skills-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 0.75rem; }
    .skill-card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 1rem; text-align: center; transition: all 0.2s; }
    .skill-card:hover { border-color: var(--accent); transform: scale(1.02); box-shadow: var(--glow-accent); }
    .skill-icon { font-size: 2rem; margin-bottom: 0.5rem; }
    .skill-name { font-size: 0.8rem; font-weight: 600; }
    .skill-level { font-size: 0.7rem; color: var(--muted); margin-top: 0.25rem; }

    .timeline { position: relative; padding-left: 2rem; }
    .timeline::before { content: ''; position: absolute; left: 0; top: 0; bottom: 0; width: 2px; background: linear-gradient(180deg, var(--pink), var(--purple), var(--cyan)); border-radius: 1px; }
    .timeline-item { position: relative; padding-bottom: 2rem; }
    .timeline-item::before { content: ''; position: absolute; left: -2rem; top: 0.25rem; width: 12px; height: 12px; border-radius: 50%; background: var(--accent); border: 3px solid var(--bg); box-shadow: 0 0 0 2px var(--accent); }
    .timeline-date { font-size: 0.75rem; color: var(--muted); font-weight: 600; }
    .timeline-title { font-size: 0.9rem; font-weight: 600; margin-top: 0.25rem; }
    .timeline-desc { font-size: 0.8rem; color: var(--muted); margin-top: 0.25rem; }

    .cat-banner {
      text-align: center;
      margin: 2rem 0;
      font-size: 2rem;
      line-height: 1;
      animation: catWave 3s ease-in-out infinite;
    }

    @keyframes catWave {
      0%, 100% { transform: rotate(-5deg); }
      50% { transform: rotate(5deg); }
    }

    .footer {
      text-align: center;
      padding: 2rem;
      color: var(--muted);
      font-size: 0.8rem;
      border-top: 1px solid var(--border);
      margin-top: 3rem;
    }

    .footer-links { display: flex; justify-content: center; gap: 1.5rem; margin-bottom: 1rem; flex-wrap: wrap; }
    .footer-links a { color: var(--muted); text-decoration: none; transition: color 0.2s; display: flex; align-items: center; gap: 0.4rem; }
    .footer-links a:hover { color: var(--accent); }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
      .cat-particle { display: none; }
    }

    @media (max-width: 600px) {
      .container { padding: 1.5rem 1rem; }
      .project-card { padding: 1.25rem; }
      .project-rank { font-size: 2rem; }
      .dashboard { grid-template-columns: repeat(2, 1fr); }
    }

    .pinned-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.3rem;
      font-size: 0.65rem;
      padding: 0.1rem 0.4rem;
      background: var(--yellow);
      color: #1a1a2e;
      border-radius: 4px;
      font-weight: 700;
      margin-left: 0.5rem;
    }
  </style>
</head>
<body>
  <div id="cat-particles"></div>

  <div class="container">
    <header class="header">
      <h1 class="name">Needless64</h1>
      <p class="title">Full-Stack Developer × AI Engineer × Cat Enthusiast</p>
      <div class="subtitle">
        <span class="badge pink">🐱 Nya~</span>
        <span class="badge purple">TypeScript</span>
        <span class="badge cyan">Cloudflare</span>
        <span class="badge yellow">React</span>
        <span class="badge pink">Python</span>
        <span class="badge purple">Rust</span>
        <span class="badge accent">Go</span>
      </div>
    </header>

    <div class="dashboard" id="dashboard">
      <div class="stat-card">
        <span class="stat-icon">📦</span>
        <div class="stat-value" id="stat-repos">25</div>
        <div class="stat-label">Repositories</div>
      </div>
      <div class="stat-card">
        <span class="stat-icon">⭐</span>
        <div class="stat-value" id="stat-stars">—</div>
        <div class="stat-label">Total Stars</div>
      </div>
      <div class="stat-card">
        <span class="stat-icon">🍴</span>
        <div class="stat-value" id="stat-forks">—</div>
        <div class="stat-label">Total Forks</div>
      </div>
      <div class="stat-card">
        <span class="stat-icon">💚</span>
        <div class="stat-value" id="stat-contributions">—</div>
        <div class="stat-label">Contributions (2026)</div>
      </div>
      <div class="stat-card">
        <span class="stat-icon">🐱</span>
        <div class="stat-value" id="stat-cats">∞</div>
        <div class="stat-label">Cats Deployed</div>
      </div>
    </div>

    <section class="section">
      <h2 class="section-title">🌟 Pinned Projects <span class="pinned-badge">Customize on Profile →</span></h2>
      <div class="projects-grid" id="projects-grid"></div>
    </section>

    <section class="section">
      <h2 class="section-title">🤝 Notable Contributions</h2>
      <div class="projects-grid" id="contributions-grid"></div>
    </section>

    <section class="section">
      <h2 class="section-title">🛠️ Tech Stack</h2>
      <div class="skills-grid" id="skills-grid"></div>
    </section>

    <section class="section">
      <h2 class="section-title">📜 Journey</h2>
      <div class="timeline" id="timeline"></div>
    </section>

    <div class="cat-banner" id="cat-banner">
      🐱‍👤 🐱‍💻 🐱‍🏍 🐱‍👓 🐱‍🚀
    </div>

    <footer class="footer">
      <div class="footer-links">
        <a href="https://github.com/Needless64" target="_blank">🐙 GitHub</a>
        <a href="https://linkedin.com/in/kondal-rao" target="_blank">💼 LinkedIn</a>
        <a href="mailto:kondal.rao@example.com">📧 Email</a>
        <a href="https://twitter.com/Needless64" target="_blank">🐦 Twitter</a>
      </div>
      <p>Built with vanilla JS, CSS variables, and <span style="color: var(--pink);">lots of cat energy</span> ✨</p>
      <p style="margin-top: 0.5rem; font-size: 0.7rem;">Last updated: <span id="last-updated"></span> • Profile repo: <a href="https://github.com/Needless64/Needless64" style="color: var(--accent);">Needless64/Needless64</a></p>
    </footer>
  </div>

  <script>
    const projects = [
      {
        rank: 1,
        name: "aims-form-automation",
        tag: "fullstack",
        desc: "AIMS hospital admissions system — Next.js 16 + Cloudflare Pages + GitHub Actions cron + WhatsApp/Email/SMS. 163 tests, AES-256 sealed payloads, zero-downtime deploys.",
        tech: ["Next.js 16", "React 19", "TypeScript", "Cloudflare Pages", "GitHub Actions", "Nodemailer", "Vitest", "Zod", "Wrangler"],
        meta: { language: "TypeScript", updated: "Nov 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 95, production: 100, testing: 100, security: 95, innovation: 80 },
        url: "https://github.com/Needless64/aims-form-automation"
      },
      {
        rank: 2,
        name: "service-center-os",
        tag: "fullstack",
        desc: "Complete service center SaaS — booking Kanban, calendar scheduling, WhatsApp Business API, Google Sheets ledger, Sanity CMS, GitHub Actions cron (15min). Multi-role admin portal.",
        tech: ["Next.js 15", "React 19", "Sanity.io", "WhatsApp Cloud API", "Google Sheets", "Tailwind CSS", "bcryptjs", "date-fns", "lucide-react"],
        meta: { language: "TypeScript", updated: "Jun 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 90, production: 85, testing: 60, security: 80, innovation: 85 },
        url: "https://github.com/Needless64/service-center-os"
      },
      {
        rank: 3,
        name: "Balance_Unlimited",
        tag: "ai",
        desc: "Multi-provider LLM inference gateway on Cloudflare Workers — OpenAI/Anthropic/Ollama unified API, AES-256 encrypted credential pooling, virtual keys with rate limits, usage analytics. D1 SQLite backend.",
        tech: ["Cloudflare Workers", "Hono", "D1 SQLite", "WASM Crypto", "React 18", "Vite", "Ollama", "OpenAI SDK", "Anthropic SDK"],
        meta: { language: "TypeScript", updated: "Jul 2026", visibility: "private", stars: 0, forks: 0 },
        impact: { complexity: 88, production: 80, testing: 50, security: 95, innovation: 95 },
        url: "https://github.com/Needless64/Balance_Unlimited"
      },
      {
        rank: 4,
        name: "artemis",
        tag: "ai",
        desc: "Local-first autonomous agent runtime — TypeScript monorepo, Playwright browser automation, filesystem/process tools, OpenAI-compatible model adapters (Ollama/LM Studio/vLLM), SQLite storage, capability-based security.",
        tech: ["TypeScript", "Playwright", "SQLite", "Vite", "Vitest", "Ollama", "Model Adapters", "Capability Security"],
        meta: { language: "TypeScript", updated: "Sep 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 85, production: 60, testing: 70, security: 90, innovation: 90 },
        url: "https://github.com/Needless64/artemis"
      },
      {
        rank: 5,
        name: "thermal-lava-game",
        tag: "game",
        desc: "Floor is Lava: Thermal Edition — single-file HTML game, real-world temperature data from FortyGuard API generates lava maps. 11×11 grid, checkpoints, power-ups, particle system, 60fps Canvas.",
        tech: ["Vanilla JS", "Canvas 2D", "CSS Variables", "FortyGuard API", "Nominatim", "Simplex Noise", "localStorage"],
        meta: { language: "HTML", updated: "Dec 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 70, production: 100, testing: 40, security: 60, innovation: 85 },
        url: "https://github.com/Needless64/thermal-lava-game"
      },
      {
        rank: 6,
        name: "agentplace-workflow-intake",
        tag: "infra",
        desc: "Agentplace + n8n workflow automation — webhook intake, dedupe guard, dead-letter queue, retry sweep, Cloudflare Pages proxy. 22 test scenarios, 37 checks, zero request loss.",
        tech: ["JavaScript", "n8n", "Cloudflare Pages", "Node.js", "Google Sheets", "Gmail API", "OpenRouter"],
        meta: { language: "JavaScript", updated: "Dec 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 80, production: 85, testing: 90, security: 75, innovation: 80 },
        url: "https://github.com/Needless64/agentplace-workflow-intake"
      },
      {
        rank: 7,
        name: "Allo-ops-recurring-task-tracker",
        tag: "fullstack",
        desc: "Google Sheets + Apps Script recurring task tracker — employee/manager/admin panels, side-panel UI, leave workflow, audit log, grid-edit prevention, zero OAuth scope increase.",
        tech: ["Google Apps Script", "JavaScript", "Google Sheets API", "Gmail API", "HTML/CSS", "Clasp"],
        meta: { language: "JavaScript", updated: "Nov 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 75, production: 80, testing: 70, security: 80, innovation: 70 },
        url: "https://github.com/Needless64/Allo-ops-recurring-task-tracker"
      },
      {
        rank: 8,
        name: "Vistrack.AI",
        tag: "ai",
        desc: "Chrome Extension (MV3) — transparent overlay for UI element selection, semantic extraction (selector, computed styles, a11y), tools-based API pipeline with pluggable LLM providers for refactor prompts.",
        tech: ["TypeScript", "Chrome Extensions MV3", "Vite", "MediaPipe", "OpenAI/Anthropic SDK", "chrome.storage"],
        meta: { language: "TypeScript", updated: "Nov 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 78, production: 70, testing: 55, security: 80, innovation: 85 },
        url: "https://github.com/Needless64/Vistrack.AI"
      },
      {
        rank: 9,
        name: "pokecatch",
        tag: "game",
        desc: "Real-time hand-tracking Pokémon game — MediaPipe Hands (GPU), finger counting (1-4) + fist detection with hysteresis, Framer Motion animations, Cloudflare Workers leaderboard.",
        tech: ["React 18", "TypeScript", "Vite", "MediaPipe Tasks Vision", "Framer Motion", "Zustand", "Tailwind CSS", "Cloudflare Workers"],
        meta: { language: "TypeScript", updated: "Aug 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 82, production: 75, testing: 60, security: 65, innovation: 88 },
        url: "https://github.com/Needless64/pokecatch"
      },
      {
        rank: 10,
        name: "binance-futures-testnet-bot",
        tag: "backend",
        desc: "Async Python trading bot for Binance Futures testnet — WebSocket orderbook, risk management, MARKET/LIMIT/STOP orders, Prometheus metrics, Streamlit web UI, Docker deployment.",
        tech: ["Python 3.11", "asyncio", "websockets", "pandas", "python-binance", "Prometheus", "Streamlit", "Docker"],
        meta: { language: "Python", updated: "Jul 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 75, production: 70, testing: 55, security: 75, innovation: 70 },
        url: "https://github.com/Needless64/binance-futures-testnet-bot"
      }
    ];

    const contributions = [
      {
        rank: 1,
        name: "HealthFirst-Pharmacy",
        owner: "Dema-Akshay-Reddy",
        tag: "healthtech",
        desc: "AI-powered pharmacy inventory platform — FEFO SmartShelf, Holt-Winters demand forecasting (~75.7% accuracy), auto-categorisation, expiry/RTV workflows, supplier scorecards, inventory chat copilot. Built for ZENITH'25 HealthTech hackathon.",
        tech: ["Python 3.12", "FastAPI", "SQLite WAL", "Chart.js", "Docker", "Cloudflare D1", "Holt-Winters/SES", "Pytest (49 tests)"],
        meta: { language: "Python", updated: "Oct 2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 90, production: 80, testing: 85, security: 85, innovation: 92 },
        url: "https://github.com/Dema-Akshay-Reddy/HealthFirst-Pharmacy",
        myContribution: "Fixed FEFO dispensing test contract (expired batch handling); added Laya AI outlook to forecast page with editable order quantities"
      },
      {
        rank: 2,
        name: "mlrit-final",
        owner: "pranaya1106",
        tag: "fullstack",
        desc: "MLRIT Chronicles — college digital newspaper with live news automation, Cloudflare Workers scraper pipeline, broadsheet redesign.",
        tech: ["React", "TypeScript", "Cloudflare Workers", "Tailwind CSS"],
        meta: { language: "TypeScript", updated: "2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 80, production: 75, testing: 60, security: 70, innovation: 75 },
        url: "https://github.com/pranaya1106/mlrit-final",
        myContribution: "Live news automation, Cloudflare Workers scraper pipeline, broadsheet redesign (5 merged PRs)"
      },
      {
        rank: 3,
        name: "aws-cloud-trek-2026",
        owner: "hindujareddy27-web",
        tag: "infra",
        desc: "AWS Cloud Trek hackathon project — Kiro-themed dark chat widget redesign.",
        tech: ["React", "AWS", "TypeScript"],
        meta: { language: "TypeScript", updated: "2026", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 65, production: 70, testing: 50, security: 65, innovation: 70 },
        url: "https://github.com/hindujareddy27-web/aws-cloud-trek-2026",
        myContribution: "Redesigned chat widget as dark Kiro-themed panel (merged PR)"
      },
      {
        rank: 4,
        name: "Zignasa",
        owner: "Abhiram-pro",
        tag: "ai",
        desc: "Shiny Zing chatbot — conversational AI with page slicing.",
        tech: ["Python", "FastAPI", "LLM Integration"],
        meta: { language: "Python", updated: "2025", visibility: "public", stars: 0, forks: 0 },
        impact: { complexity: 70, production: 65, testing: 55, security: 60, innovation: 75 },
        url: "https://github.com/Abhiram-pro/Zignasa",
        myContribution: "Chatbot implementation, page slicing (2 PRs)"
      }
    ];

    const skills = [
      { name: "TypeScript", icon: "🔷", level: "Expert", color: "var(--cyan)" },
      { name: "React / Next.js", icon: "⚛️", level: "Expert", color: "var(--cyan)" },
      { name: "Cloudflare Workers", icon: "☁️", level: "Advanced", color: "var(--purple)" },
      { name: "Python", icon: "🐍", level: "Advanced", color: "var(--yellow)" },
      { name: "Rust", icon: "🦀", level: "Learning", color: "var(--accent)" },
      { name: "Go", icon: "🐹", level: "Intermediate", color: "var(--safe)" },
      { name: "PostgreSQL / SQLite", icon: "🗄️", level: "Advanced", color: "var(--safe)" },
      { name: "Docker / K8s", icon: "🐳", level: "Intermediate", color: "var(--pink)" },
      { name: "GitHub Actions", icon: "⚙️", level: "Advanced", color: "var(--purple)" },
      { name: "Playwright", icon: "🎭", level: "Advanced", color: "var(--pink)" },
      { name: "LLM Integration", icon: "🤖", level: "Advanced", color: "var(--cyan)" },
      { name: "System Design", icon: "🏗️", level: "Advanced", color: "var(--yellow)" },
      { name: "Security", icon: "🔐", level: "Advanced", color: "var(--accent)" },
      { name: "Google Apps Script", icon: "📊", level: "Advanced", color: "var(--safe)" }
    ];

    const timeline = [
      { date: "Dec 2026", title: "Thermal Lava Game Released", desc: "Single-file HTML game with real API integration — FortyGuard thermal data + Canvas 2D + particle systems" },
      { date: "Dec 2026", title: "Agentplace Workflow Intake", desc: "n8n workflow with dedupe, dead-letter queue, retry sweep — 22 test scenarios, Cloudflare Pages proxy" },
      { date: "Nov 2026", title: "AIMS Form Automation v1.0", desc: "Production hospital admissions system — 163 tests, Cloudflare Pages, GitHub Actions mail runner, AES-256 payload sealing" },
      { date: "Nov 2026", title: "Allo Ops Task Tracker", desc: "Google Sheets + Apps Script recurring task tracker with role-based panels, audit log, leave workflow" },
      { date: "Nov 2026", title: "Vistrack.AI Chrome Extension", desc: "MV3 extension for UI selection → semantic extraction → tools-based LLM prompt pipeline" },
      { date: "Sep 2026", title: "Artemis Runtime v0.1", desc: "Local-first agent framework — monorepo, Playwright tools, model adapters, capability-based security, SQLite storage" },
      { date: "Aug 2026", title: "PokéCatch Hand-Tracking Game", desc: "MediaPipe Hands GPU delegate, finger counting + fist hysteresis, Framer Motion, Cloudflare KV leaderboard" },
      { date: "Jul 2026", title: "Balance Unlimited Gateway", desc: "Multi-LLM inference gateway on Cloudflare Workers — encrypted credential pooling, virtual keys, D1 backend" },
      { date: "Jun 2026", title: "Service Center OS", desc: "Full SaaS for auto repair shops — WhatsApp Business API, Sanity CMS, Google Sheets, cron automation" },
      { date: "Jul 2026", title: "Binance Futures Testnet Bot", desc: "Async Python trading bot — WebSocket orderbook, risk management, Prometheus metrics, Streamlit UI" }
    ];

    function renderDashboard() {
      document.getElementById('last-updated').textContent = new Date().toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
    }

    function renderContributions() {
      const grid = document.getElementById('contributions-grid');
      grid.innerHTML = contributions.map(c => `
        <article class="project-card" data-url="${c.url}">
          <div class="project-header">
            <span class="project-rank">#${c.rank}</span>
            <div class="project-info">
              <h3 class="project-name">
                ${c.name}
                <span class="project-tag tag-${c.tag}">${c.tag}</span>
                <span class="project-tag tag-private" style="background: var(--purple); color: #1a1a2e;">Contributor</span>
                ${c.meta.visibility === 'private' ? '<span class="project-tag tag-private">Private</span>' : ''}
              </h3>
              <p class="project-desc">${c.desc}</p>
              <p class="project-desc" style="color: var(--accent); font-size: 0.8rem; font-style: italic;">My contribution: ${c.myContribution}</p>
              <div class="tech-stack">
                ${c.tech.map(t => `<span class="tech-tag">${t}</span>`).join('')}
              </div>
              <div class="project-meta">
                <span class="meta-item">💻 ${c.meta.language}</span>
                <span class="meta-item">📅 ${c.meta.updated}</span>
                <span class="meta-item">👤 ${c.owner}</span>
                <span class="meta-item">⭐ ${c.meta.stars}</span>
              </div>
            </div>
          </div>
          <div class="impact-section">
            <div class="impact-title">Impact Metrics</div>
            <div class="impact-bars">
              ${Object.entries(c.impact).map(([key, val]) => `
                <div class="impact-bar">
                  <span class="impact-label">${key}</span>
                  <div class="impact-track">
                    <div class="impact-fill" style="width: 0%;" data-value="${val}"></div>
                  </div>
                  <span class="impact-value">${val}%</span>
                </div>
              `).join('')}
            </div>
          </div>
        </article>
      `).join('');

      setTimeout(() => {
        document.querySelectorAll('#contributions-grid .impact-fill').forEach(el => {
          el.style.width = el.dataset.value + '%';
        });
      }, 100);

      document.querySelectorAll('#contributions-grid .project-card').forEach(card => {
        card.style.cursor = 'pointer';
        card.addEventListener('click', () => {
          window.open(card.dataset.url, '_blank');
        });
      });
    }

    function renderProjects() {
      const grid = document.getElementById('projects-grid');
      grid.innerHTML = projects.map(p => `
        <article class="project-card" data-url="${p.url}">
          <div class="project-header">
            <span class="project-rank">#${p.rank}</span>
            <div class="project-info">
              <h3 class="project-name">
                ${p.name}
                <span class="project-tag tag-${p.tag}">${p.tag}</span>
                ${p.meta.visibility === 'private' ? '<span class="project-tag tag-private">Private</span>' : ''}
              </h3>
              <p class="project-desc">${p.desc}</p>
              <div class="tech-stack">
                ${p.tech.map(t => `<span class="tech-tag">${t}</span>`).join('')}
              </div>
              <div class="project-meta">
                <span class="meta-item">💻 ${p.meta.language}</span>
                <span class="meta-item">📅 ${p.meta.updated}</span>
                <span class="meta-item">⭐ ${p.meta.stars}</span>
                <span class="meta-item">🍴 ${p.meta.forks}</span>
              </div>
            </div>
          </div>
          <div class="impact-section">
            <div class="impact-title">Impact Metrics</div>
            <div class="impact-bars">
              ${Object.entries(p.impact).map(([key, val]) => `
                <div class="impact-bar">
                  <span class="impact-label">${key}</span>
                  <div class="impact-track">
                    <div class="impact-fill" style="width: 0%;" data-value="${val}"></div>
                  </div>
                  <span class="impact-value">${val}%</span>
                </div>
              `).join('')}
            </div>
          </div>
        </article>
      `).join('');

      setTimeout(() => {
        document.querySelectorAll('.impact-fill').forEach(el => {
          el.style.width = el.dataset.value + '%';
        });
      }, 100);

      document.querySelectorAll('.project-card').forEach(card => {
        card.style.cursor = 'pointer';
        card.addEventListener('click', () => {
          window.open(card.dataset.url, '_blank');
        });
      });
    }

    function renderSkills() {
      const grid = document.getElementById('skills-grid');
      grid.innerHTML = skills.map(s => `
        <div class="skill-card" style="border-left: 3px solid ${s.color};">
          <div class="skill-icon">${s.icon}</div>
          <div class="skill-name">${s.name}</div>
          <div class="skill-level">${s.level}</div>
        </div>
      `).join('');
    }

    function renderTimeline() {
      const tl = document.getElementById('timeline');
      tl.innerHTML = timeline.map(t => `
        <div class="timeline-item">
          <div class="timeline-date">${t.date}</div>
          <div class="timeline-title">${t.title}</div>
          <div class="timeline-desc">${t.desc}</div>
        </div>
      `).join('');
    }

    function spawnCats() {
      const container = document.getElementById('cat-particles');
      const cats = ['🐱', '🐱‍👤', '🐱‍💻', '🐱‍🏍', '🐱‍👓', '🐱‍🚀', '😺', '😸', '😹', '😻', '😼', '😽', '🙀', '😿', '😾'];
      for (let i = 0; i < 12; i++) {
        const cat = document.createElement('div');
        cat.className = 'cat-particle';
        cat.textContent = cats[Math.floor(Math.random() * cats.length)];
        cat.style.left = Math.random() * 100 + 'vw';
        cat.style.animationDelay = Math.random() * 15 + 's';
        cat.style.animationDuration = (15 + Math.random() * 10) + 's';
        cat.style.fontSize = (1 + Math.random() * 1.5) + 'rem';
        container.appendChild(cat);
      }
    }

    async function fetchGitHubStats() {
      try {
        const response = await fetch('https://api.github.com/users/Needless64', {
          headers: { 'Accept': 'application/vnd.github.v3+json' }
        });
        if (response.ok) {
          const data = await response.json();
          document.getElementById('stat-repos').textContent = data.public_repos;
        }
      } catch (e) {
        console.log('GitHub API fetch failed - using static values');
      }
    }

    function init() {
      renderDashboard();
      renderProjects();
      renderContributions();
      renderSkills();
      renderTimeline();
      spawnCats();
      fetchGitHubStats();
    }

    if (document.readyState === 'loading') {
      document.addEventListener('DOMContentLoaded', init);
    } else {
      init();
    }
  </script>
</body>
</html>