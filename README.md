<div align="center">

<img src="https://raw.githubusercontent.com/Swastik45/Swastik45/main/cyberpunk_hacker_avatar.svg" width="220" alt="Swastik Paudel Avatar" />

# SWASTIK PAUDEL

**Systems Builder · Full-Stack Developer · Problem Solver**

> *"I don't just build projects. I build systems that prove themselves."*

<a href="https://swastik45.github.io/Portfolio/"><img src="https://img.shields.io/badge/PORTFOLIO-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
<a href="mailto:psamarpaudel@gmail.com"><img src="https://img.shields.io/badge/EMAIL-111111?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://github.com/Swastik45"><img src="https://img.shields.io/badge/GITHUB-111111?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>

</div>

<br/>

## About Me

> *I design and build practical systems that work properly in the real world.*

| Spec | Details |
| :--- | :--- |
| **Education** | BCA student at **Pokhara University** |
| **Production Role** | Full-stack engineer on a production exam-prep platform (**Next.js**, **Prisma**, **PostgreSQL**, Android via **Capacitor**) |
| **Range** | Comfortable from low-level **C** and **Rust** up to AI-powered **TypeScript** web apps |
| **Focus** | Automation, audits, and data-driven tools — always optimizing, always improving |

---

## Featured Work: PrepNep (Padhum)

```mermaid
flowchart LR
  A["Web & Android<br/>(Next.js + Capacitor)"] --> B["Test Engine<br/>(Signed Sessions + Integrity)"]
  B --> C["Data & Cache<br/>(PostgreSQL + Prisma + Redis)"]
  C --> D["AI RAG Tutor<br/>(pgvector Study Notes)"]
```

<details open>
<summary><b>PrepNep (Padhum) · Next.js / TypeScript</b> — Multi-track entrance-exam preparation &amp; assessment platform <i>(Source is private)</i></summary>

<br/>

A multi-track entrance-exam preparation and assessment platform for Nepali students, available on web and Android.

- Built core features: isolated exam tracks, chapter practice, timed mock tests, mistake review, dashboards, streaks, XP, and leaderboards
- Designed a server-authoritative test flow with signed sessions and integrity checks
- Built an AI tutor with retrieval-augmented generation (RAG) over study notes using `pgvector`
- Shipped a hybrid Android app with **Capacitor**

</details>

---

## Project Highlights

<table>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Swastik45/share-auditor">ShareAudit</a> · <code>TypeScript</code></h3>
  <p>NEPSE portfolio auditor and risk engine — upload a MeroShare CSV for live prices, Nepal capital gains tax forecasts, sector exposure, concentration-risk alerts, and growth charts.</p>
  <details>
    <summary><b>Engineering Breakdown</b></summary>
    <ul>
      <li><b>Self-healing market data pipeline:</b> Sharesansar scraped first, with a fallback API and offline safe-mode data</li>
      <li><b>Tax and P&amp;L engine:</b> CGT (<code>5%</code> long-term, <code>7.5%</code> short-term), tiered broker fees, weighted-average cost basis</li>
      <li>Parses all MeroShare transaction types (<code>IPO</code>, <code>bonus</code>, <code>right</code>, <code>secondary</code>) and stores data locally in IndexedDB</li>
      <li>Built with <b>Next.js 16</b>, <b>React 19</b>, <b>Tailwind 4</b>, <b>Tremor</b>, <b>Cheerio</b>, <b>PapaParse</b>, and <b>Dexie</b></li>
    </ul>
  </details>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Swastik45/GovaAuditNP">GovaAuditNP</a> · <code>TypeScript</code> · <code>Python</code></h3>
  <p>Reform-monitoring tool tracking progress on Nepal's 100-point government reform agenda with automated source verification and snapshot archives.</p>
  <details>
    <summary><b>Engineering Breakdown</b></summary>
    <ul>
      <li>Python backend auditor searches public sources through the <b>Tavily API</b>, extracts article text with <b>Trafilatura</b>, and classifies each mission as <code>DONE</code>, <code>IN_PROGRESS</code>, <code>OVERDUE</code>, or <code>NO_DATA</code></li>
      <li><b>Next.js</b> dashboard with search, filters, source references, and PDF report export</li>
      <li>Every run is archived as a snapshot, so past audits can be reviewed</li>
    </ul>
  </details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Swastik45/CarbonCredit">CarbonCredit</a> · <code>TypeScript</code> · <a href="https://carbon-credit1.vercel.app/">Live</a></h3>
  <p>Nepal-first voluntary carbon credit exchange with real GPS plot capture and Sentinel-2 satellite measurement.</p>
  <details>
    <summary><b>Engineering Breakdown</b></summary>
    <ul>
      <li>Farmers draw GPS plot boundaries on a map; the API measures mean NDVI from free <b>Sentinel-2</b> imagery via <b>Microsoft Planetary Computer</b></li>
      <li>Admins approve plantations from stored measurements (NDVI and cloud-cover gates), and businesses buy offsets with certificates showing scene date, NDVI, and cloud fraction</li>
      <li>Role-based workflows (<code>farmer</code>, <code>admin</code>, <code>business</code>), a purchase ledger, OTP email verification, and JWT cookie sessions</li>
      <li>Built with <b>Next.js</b>, <b>Prisma</b>, <b>PostgreSQL (Supabase)</b>, <b>Leaflet</b>, and <b>Nodemailer</b>, deployed on <b>Vercel</b></li>
    </ul>
  </details>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Swastik45/Ghost-Track">Ghost-Track</a> · <code>C</code></h3>
  <p>High-performance OSINT network auditor built in C using a multithreaded architecture.</p>
  <details>
    <summary><b>Engineering Breakdown</b></summary>
    <ul>
      <li>Multithreaded architecture with <code>pthreads</code> and raw TCP sockets to scan and verify digital footprints across specified domains</li>
    </ul>
  </details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Swastik45/Lumino">Lumino</a> · <code>TypeScript</code> · <a href="https://lumino-five.vercel.app/">Live</a></h3>
  <p>AI-powered image discovery platform combining curated Unsplash photography with AI-generated imagery.</p>
  <details>
    <summary><b>Engineering Breakdown</b></summary>
    <ul>
      <li><b>Browse mode:</b> Unsplash search, quick filters, responsive masonry grid, and a lightbox with photographer credits</li>
      <li><b>AI Studio:</b> Text-to-image generation with style presets (<code>cinematic</code>, <code>oil painting</code>, <code>watercolor</code>, <code>neon noir</code>, and more) and variation control</li>
      <li>Server-side API proxies for <b>Unsplash</b> and <b>Pollinations.ai</b>, dark/light theme with system detection, fully responsive</li>
      <li>Built with <b>Next.js 15</b>, <b>React 19</b>, and <b>Tailwind</b>, deployed on <b>Vercel</b></li>
    </ul>
  </details>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Swastik45/2D-Shooting-Game">2D-Shooting-Game</a> · <code>Rust (Bevy)</code></h3>
  <p>Top-down wave survival action game built on Bevy's Entity Component System.</p>
  <details>
    <summary><b>Engineering Breakdown</b></summary>
    <ul>
      <li>Built on <b>Bevy's ECS</b>: player movement with directional animation states, weapons with cooldowns and muzzle flash, enemy spawning, and chase-and-shoot AI</li>
      <li>Per-frame collision detection, health and score systems, game states (<code>playing</code>, <code>game over</code>, <code>restart</code>), and a HUD</li>
      <li>Tile-based world with walkable and blocked terrain, plus a camera that follows the player</li>
    </ul>
  </details>
</td>
</tr>
</table>

---

## Skills

| Domain | Capabilities & Tools |
| :--- | :--- |
| **Languages** | TypeScript · JavaScript · Python · C · Rust · SQL |
| **Frontend** | Next.js (App Router) · React · Tailwind CSS · Tremor dashboards · KaTeX / Markdown rendering · Masonry and responsive layouts · Dark/light theming · PDF export (jsPDF) |
| **Backend & APIs** | Next.js route handlers · Middleware route guards · REST design · API proxying · Streaming (SSE) responses · Server-side validation and grading logic · Fallback and circuit-breaker patterns |
| **Databases & Caching** | PostgreSQL · Supabase · Prisma ORM · IndexedDB (Dexie) · Schema and index design (B-Tree, GIN, HNSW) · Redis (Upstash) caching · stale-while-revalidate caching |
| **AI & Retrieval** | RAG pipelines · Embeddings and `pgvector` similarity search · Markdown-aware text chunking · BM25 / TF-IDF fallback ranking · Multi-provider LLM orchestration with fallbacks (Gemini, Groq, OpenAI) · Text-to-image generation APIs · Search-API-driven automated analysis (Tavily) |
| **Auth & Security** | JWT sessions in HTTP-only cookies · WebAuthn passkeys and biometrics · Device binding · Rate limiting · Tamper-resistant submission checks |
| **Mobile** | Capacitor (Android) · Static export builds · Native biometric integration |
| **Systems & Game Dev** | Multithreading (`pthreads`) · Raw TCP sockets · Bevy ECS · Game loops, collision detection, sprite animation, and game state management |
| **Geospatial & Remote Sensing** | Sentinel-2 satellite imagery · NDVI computation via Microsoft Planetary Computer · GeoJSON polygons · Geodesic area calculation · Leaflet maps and drawing tools · Reverse geocoding (Nominatim) · Region-bounds validation |
| **Data & Automation** | Web scraping (Cheerio, Trafilatura) · CSV parsing (PapaParse) · OSINT collection · Auditing tools · Measurement-based verification workflows · Archived audit snapshots |
| **Finance & Domain Logic** | Portfolio P&L and weighted-average cost basis · Capital gains tax and broker-fee modelling · Concentration and sector risk analysis |
| **Product & Platform Features** | Role-based access (`farmer` / `admin` / `business`) · Marketplace purchase ledger and receipts · Certificate generation · OTP email verification and password reset (Nodemailer) · Anti-fraud checks (duplicate parcel IDs, area matching) |
| **Tooling** | Git · pnpm · Cargo · Vitest · ESLint · Vercel · Android Studio |

---

## Core Mindset

```mermaid
flowchart LR
  BUILD --> TEST --> BREAK --> IMPROVE --> REPEAT --> BUILD
```

*Never giving up. Always in that building-and-fixing mindset.*

---

<div align="center">

**Email:** [psamarpaudel@gmail.com](mailto:psamarpaudel@gmail.com) · **Status:** Open for freelance & collaboration

<br/>

<a href="https://komarev.com/ghpvc/?username=swastik45&color=111111&style=flat-square">
  <img src="https://komarev.com/ghpvc/?username=swastik45&color=111111&style=flat-square&label=PROFILE+VIEWS" alt="Profile Views"/>
</a>

</div>
