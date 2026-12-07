# Needless64

**Full-Stack Developer · AI Engineer · Systems Builder**

Building production-grade systems at the intersection of AI, automation, and cloud infrastructure. 25+ repositories spanning TypeScript, Python, Rust, and Go — from LLM inference gateways to hand-tracking games.

---

## 🎯 Currently Focused On

```typescript
const focus = {
  primary: "LLM orchestration & multi-provider inference gateways",
  secondary: [
    "Agentic runtimes with capability-based security",
    "Real-time browser ML (MediaPipe, WebGPU)",
    "Edge computing on Cloudflare Workers/D1",
    "Production hardening: observability, security, CI/CD"
  ],
  learning: ["Rust async patterns", "Distributed systems", "GPU compute"]
};
```

---

## 📊 Repository Quality Metrics

![Quality Metrics](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Needless64/Needless64/main/metrics/quality.json)

| Project | Complexity | Production | Testing | Security | Innovation | **Overall** |
|---------|:----------:|:----------:|:-------:|:--------:|:----------:|:-----------:|
| **aims-form-automation** | ![95](https://img.shields.io/badge/95-2ea44f?style=flat-square) | ![100](https://img.shields.io/badge/100-2ea44f?style=flat-square) | ![100](https://img.shields.io/badge/100-2ea44f?style=flat-square) | ![95](https://img.shields.io/badge/95-2ea44f?style=flat-square) | ![80](https://img.shields.io/badge/80-fbca04?style=flat-square) | **95** |
| **service-center-os** | ![90](https://img.shields.io/badge/90-2ea44f?style=flat-square) | ![85](https://img.shields.io/badge/85-2ea44f?style=flat-square) | ![60](https://img.shields.io/badge/60-fbca04?style=flat-square) | ![80](https://img.shields.io/badge/80-2ea44f?style=flat-square) | ![85](https://img.shields.io/badge/85-2ea44f?style=flat-square) | **80** |
| **Balance_Unlimited** | ![88](https://img.shields.io/badge/88-2ea44f?style=flat-square) | ![80](https://img.shields.io/badge/80-2ea44f?style=flat-square) | ![50](https://img.shields.io/badge/50-d93f0b?style=flat-square) | ![95](https://img.shields.io/badge/95-2ea44f?style=flat-square) | ![95](https://img.shields.io/badge/95-2ea44f?style=flat-square) | **82** |
| **artemis** | ![85](https://img.shields.io/badge/85-2ea44f?style=flat-square) | ![60](https://img.shields.io/badge/60-fbca04?style=flat-square) | ![70](https://img.shields.io/badge/70-fbca04?style=flat-square) | ![90](https://img.shields.io/badge/90-2ea44f?style=flat-square) | ![90](https://img.shields.io/badge/90-2ea44f?style=flat-square) | **79** |
| **thermal-lava-game** | ![70](https://img.shields.io/badge/70-fbca04?style=flat-square) | ![100](https://img.shields.io/badge/100-2ea44f?style=flat-square) | ![40](https://img.shields.io/badge/40-d93f0b?style=flat-square) | ![60](https://img.shields.io/badge/60-fbca04?style=flat-square) | ![85](https://img.shields.io/badge/85-2ea44f?style=flat-square) | **71** |
| **agentplace-workflow-intake** | ![80](https://img.shields.io/badge/80-2ea44f?style=flat-square) | ![85](https://img.shields.io/badge/85-2ea44f?style=flat-square) | ![90](https://img.shields.io/badge/90-2ea44f?style=flat-square) | ![75](https://img.shields.io/badge/75-fbca04?style=flat-square) | ![80](https://img.shields.io/badge/80-2ea44f?style=flat-square) | **82** |

<details>
<summary><b>Metric Definitions</b></summary>

| Dimension | Weight | What It Measures |
|-----------|--------|------------------|
| **Complexity** | 25% | Architectural depth, module count, integration surface |
| **Production** | 25% | Deploy readiness, observability, hardening, uptime design |
| **Testing** | 20% | Coverage %, test types (unit/integration/e2e), isolation |
| **Security** | 15% | AuthZ, encryption, rate limiting, secrets mgmt, CSP |
| **Innovation** | 15% | Novel patterns, tech adoption, problem-solution fit |

</details>

---

## 🏗️ Featured Projects

### 1. `aims-form-automation` — Hospital Admissions Platform
**Stack:** `Next.js 16` `React 19` `TypeScript` `Cloudflare Pages` `GitHub Actions` `Nodemailer` `Vitest` `Zod`

```typescript
// Production-grade admissions system
interface AdmissionsSystem {
  frontend: "Next.js 16 App Router + React 19";
  hosting: "Cloudflare Pages (static export + Functions)";
  email: "GitHub Actions runner → SMTP (AES-256 sealed payloads)";
  validation: "Zod schemas + 163 test cases (Vitest)";
  security: {
    rateLimit: "5 req/10min per IP + 30/10min global";
    honeypot: true;
    csrf: "SameSite=Strict + Origin check";
    payload: "AES-256-GCM + random IV per request";
  };
  monitoring: "Structured logs + request IDs + health endpoints";
}
```

**Highlights:**
- ✅ 163 tests covering validation, email delivery, security, retry logic
- ✅ Zero-downtime deploys via Cloudflare Pages + GitHub Actions
- ✅ AES-256 payload encryption — student PII never in workflow logs
- ✅ Partial-failure handling: success only when **both** emails accepted

[**View Repository →**](https://github.com/Needless64/aims-form-automation)

---

### 2. `service-center-os` — Service Center SaaS
**Stack:** `Next.js 15` `Sanity.io` `WhatsApp Cloud API` `Google Sheets` `Tailwind CSS` `bcryptjs`

```typescript
// Full SaaS for automotive/general repair shops
interface ServiceCenterOS {
  customerPortal: {
    booking: "Multi-step flow with vehicle details, preferred slots";
    tracking: "Real-time status via WhatsApp + dashboard";
    history: "Complete service records per vehicle/customer";
  };
  adminPortal: {
    kanban: "Drag-drop: Pending → Confirmed → In Progress → Ready → Delivered";
    calendar: "Weekly/monthly, mechanic assignment, bay allocation";
    crm: "Search, filters, tags, communication log, LTV";
    analytics: "Revenue trends, service mix, tech efficiency, retention";
  };
  integrations: {
    whatsapp: "Session-aware conversations, template messages, media";
    sheets: "Append-only ledger, schema auto-migration on column changes";
    sanity: "Dynamic content (services, pricing, FAQs) with live preview";
    cron: "GitHub Actions every 15min → reminder notifications";
  };
  auth: "bcrypt + httpOnly cookies + role-based access (Admin/Manager/Tech/Reception)";
}
```

**Highlights:**
- ✅ WhatsApp Business API for conversational booking & notifications
- ✅ Google Sheets sync with auto-schema-migration on column changes
- ✅ GitHub Actions cron (15min) — no dedicated scheduler needed
- ✅ Sanity CMS embedded at `/admin/studio` for content management

[**View Repository →**](https://github.com/Needless64/service-center-os)

---

### 3. `Balance_Unlimited` — Multi-Provider LLM Gateway
**Stack:** `Cloudflare Workers` `Hono` `D1 SQLite` `WASM Crypto` `React 18` `Vite`

```typescript
// Unified OpenAI-compatible API for OpenAI + Anthropic + Ollama
interface LLMGateway {
  runtime: "Cloudflare Workers (V8 isolates, 0 cold start)";
  database: "D1 SQLite (global replication, ACID)";
  providers: {
    openai: "GPT-4o, GPT-4o-mini, o1-preview, embeddings";
    anthropic: "Claude 3.5 Sonnet/Haiku/Opus via Messages API";
    ollama: "Any local model (Llama 3.1, Qwen 2.5, Mistral, etc.)";
  };
  api: "OpenAI Chat Completions spec + streaming (SSE)";
  auth: {
    virtualKeys: "Scoped (sk-proj-*, sk-ant-*, sk-ollama-*)";
    hashing: "SHA-256 stored, prefix for identification";
    rateLimit: "Per-virtual-key daily token budgets";
    revocation: "Instant disable without deleting history";
  };
  credentials: {
    pooling: "AES-256-GCM encrypted at rest in D1";
    rotation: "Auto-cooldown on repeated failures";
    healthChecks: "Per-provider latency + error tracking";
  };
  analytics: "Real-time: req/min, token throughput, error rates, p50/p95/p99 latency";
}
```

**Highlights:**
- ✅ Single API for cloud + local models — no vendor lock-in
- ✅ AES-256-GCM credential pooling — keys never in plaintext
- ✅ Virtual keys with per-project rate limits & audit trails
- ✅ Cloudflare D1 backend — global, serverless, zero-ops

[**View Repository →**](https://github.com/Needless64/Balance_Unlimited)

---

### 4. `artemis` — Local-First Agent Runtime
**Stack:** `TypeScript` `Playwright` `SQLite` `Vite` `Vitest` `Ollama` `Capability Security`

```typescript
// Autonomous agents running entirely on your machine
interface ArtemisRuntime {
  philosophy: "Local-first • Secure by default • Auditable • Extensible";
  packages: {
    runtime: "Agent loop, storage, HTTP, retry, supervisor";
    environment: "Workspace discovery, context management, project detection";
    modelAdapters: "Unified interface for OpenAI-compatible (Ollama/LM Studio/vLLM)";
    tools: "Filesystem, Process, Schema validation, Verification";
    browser: "Playwright automation with permission guards";
    security: "Capability-based permissions, audit logging";
    tasks: "High-level task definitions, agent loop orchestration";
  };
  securityModel: {
    network: "Default deny; explicit allowlist per agent";
    filesystem: "Path sandboxing; symlink resolution with escape prevention";
    process: "Command allowlist; argument schema validation; no shell interpolation";
    browser: "Origin allowlist; no file:// access; cookie isolation per session";
    audit: "Append-only log (SQLite + signed Merkle tree); tamper-evident";
  };
  modelRegistry: "Capability detection (tools, vision, JSON mode, context window)";
}
```

**Highlights:**
- ✅ Zero cloud dependencies — models run via Ollama/local OpenAI-compatible servers
- ✅ Capability-based permissions — explicit allowlists for fs, net, process, browser
- ✅ Playwright browser automation with permission-gated actions
- ✅ SQLite storage with encrypted blobs for sensitive artifacts

[**View Repository →**](https://github.com/Needless64/artemis)

---

### 5. `thermal-lava-game` — Real-Time Thermal Game
**Stack:** `Vanilla JS` `Canvas 2D` `CSS Variables` `FortyGuard API` `Nominatim`

```typescript
// Single-file HTML game — real temperature data generates lava maps
interface ThermalGame {
  concept: "FortyGuard API → 11×11 thermal grid → tile types (Safe/Warm/Hot/Lava)";
  dataSource: {
    api: "FortyGuard Temperature Intelligence API";
    area: "~1.2km² polygon around selected location";
    date: "July 15, 2024 (summer peak)";
    granularity: "100m per tile";
  };
  tileMapping: {
    safe: "≤18°C  → 🧊 walk freely";
    warm: "18–22°C → 🔥 caution advised";
    hot: "22–26°C → 🌡️ risky";
    lava: "≥26°C   → ☠️ instant death";
  };
  gameplay: {
    start: "🏠 bottom-left";
    goal: "⭐ top-right";
    checkpoints: "4 required before goal";
    powerUps: "Shield/CoolDown/Teleport/SpeedBoost (keys 1–4)";
  };
  tech: "Zero deps • 60fps via requestAnimationFrame • particle pooling • mobile responsive";
  fallback: "Simplex noise procedural generation if API unavailable";
}
```

**Highlights:**
- ✅ Real-world temperature data → game mechanics
- ✅ Single HTML file — no build step, no dependencies
- ✅ 12 Florida presets + custom locations (Nominatim geocoding)
- ✅ 60fps Canvas rendering with particle system

[**View Repository →**](https://github.com/Needless64/thermal-lava-game)

---

### 6. `agentplace-workflow-intake` — n8n Workflow Automation
**Stack:** `JavaScript` `n8n` `Cloudflare Pages` `Node.js` `Google Sheets` `Gmail API` `OpenRouter`

```typescript
// Zero-request-loss workflow with dedupe + dead-letter + retry
interface WorkflowIntake {
  guarantee: "No request lost or duplicated under test";
  architecture: {
    entry: "Agentplace agent (Luna) + static form → same webhook";
    dedupe: "request_id guard BEFORE spreadsheet write";
    deadLetter: "3 retries → DLQ with full payload → replay sweep";
    priority: "Rule-based + LLM-evaluated (urgent > high > medium > low)";
  };
  testing: {
    scenarios: 22;
    checks: 37;
    coverage: "Success, repeat, concurrency, outage, stacked failures, replay";
  };
  deployment: {
    form: "Cloudflare Pages (static) + Pages Functions (/api/intake, /config)";
    proxy: "Browser same-origin → webhook path hidden from source";
    secrets: "REMOTE_WEBHOOK_URL as encrypted Pages secret";
  };
  limitations: [
    "Dedupe state in n8n static data (resets on workflow edit)",
    "LLM priority runs before dedupe guard (OpenRouter dependency)",
    "Public unauthenticated webhook (mitigated by Pages proxy)"
  ];
}
```

**Highlights:**
- ✅ 22 test scenarios / 37 checks — zero request loss verified
- ✅ Dedupe before write, not after — lock before first external call
- ✅ Dead-letter queue with idempotent replay on `request_id`
- ✅ Cloudflare Pages proxy hides webhook URL from browser

[**View Repository →**](https://github.com/Needless64/agentplace-workflow-intake)

---

## 🤝 Notable Contributions

| Project | Role | Contribution |
|---------|------|--------------|
| **HealthFirst-Pharmacy** (Dema-Akshay-Reddy) | Contributor | Fixed FEFO dispensing test contract (expired batch handling); added Laya AI outlook to forecast page with editable order quantities |
| **mlrit-final** (pranaya1106) | Contributor | Live news automation, Cloudflare Workers scraper pipeline, broadsheet redesign (5 merged PRs) |
| **aws-cloud-trek-2026** (hindujareddy27-web) | Contributor | Redesigned chat widget as dark Kiro-themed panel (merged PR) |
| **Zignasa** (Abhiram-pro) | Contributor | Chatbot implementation, page slicing (2 PRs) |

---

## 🛠️ Technical Toolbox

```typescript
const toolbox = {
  languages: {
    expert: ["TypeScript", "Python"],
    advanced: ["JavaScript", "Go", "Rust (learning)"],
    working: ["SQL", "HTML/CSS", "Bash"]
  },
  frameworks: {
    frontend: ["React 18/19", "Next.js 15/16", "Vite", "Tailwind CSS", "Framer Motion"],
    backend: ["Hono", "FastAPI", "Express", "Cloudflare Workers", "Node.js"],
    testing: ["Vitest", "Pytest", "Playwright", "ruff", "Oxlint"]
  },
  cloud: {
    primary: "Cloudflare (Workers, Pages, D1, KV, R2, Wrangler)",
    secondary: ["Vercel", "Docker", "GitHub Actions"],
    databases: ["SQLite (D1, better-sqlite3)", "PostgreSQL", "Google Sheets API"]
  },
  ai: {
    providers: ["OpenAI", "Anthropic", "Ollama", "Groq", "OpenRouter", "MediaPipe"],
    patterns: ["RAG", "Tool calling", "Streaming", "Structured output", "Agent loops"],
    local: ["Ollama", "LM Studio", "vLLM", "MediaPipe Tasks Vision"]
  },
  infrastructure: {
    ci: "GitHub Actions (lint, test, build, deploy)",
    monitoring: "Structured logging, request IDs, health endpoints",
    security: "CSP, HSTS, rate limiting, API key gates, AES-256 encryption",
    deployment: "Zero-downtime, immutable deploys, rollback capability"
  }
};
```

---

## 📅 Timeline

```
2026-12  ▸ Thermal Lava Game released — FortyGuard API + Canvas 2D + particles
2026-12  ▸ Agentplace Workflow Intake — n8n dedupe/DLQ/retry, 22 scenarios
2026-11  ▸ AIMS Form Automation v1.0 — 163 tests, Cloudflare Pages, AES-256
2026-11  ▸ Allo Ops Task Tracker — Apps Script + Sheets, role panels, audit
2026-11  ▸ Vistrack.AI Chrome Extension — MV3, semantic extraction, LLM pipeline
2026-09  ▸ Artemis Runtime v0.1 — Local-first agents, Playwright, capability security
2026-08  ▸ PokéCatch — MediaPipe Hands GPU, finger counting + fist hysteresis
2026-07  ▸ Balance Unlimited Gateway — Multi-LLM on Workers, D1, encrypted creds
2026-07  ▸ Binance Futures Testnet Bot — Async Python, WebSocket, Prometheus
2026-06  ▸ Service Center OS — WhatsApp API, Sanity CMS, Sheets, cron automation
```

---

## 🔗 Connect

| Platform | Link |
|----------|------|
| **GitHub** | [github.com/Needless64](https://github.com/Needless64) |
| **LinkedIn** | [linkedin.com/in/kondal-rao](https://linkedin.com/in/kondal-rao) |
| **Email** | kondal.rao@example.com |

---

> **"Systems, not demos."** — Every repository here runs in production or is production-ready. No tutorial code, no abandoned experiments.