<div align="center">
  <img src="assets/profile-banner.svg" alt="Awais Soomro — AI Infrastructure, Enterprise Security & Local-First Systems" width="100%" />
</div>

<br />

<div align="center">

[**Executive Profile**](https://awais-soomro.vercel.app) · [**LinkedIn**](https://www.linkedin.com/in/awais-soomro-ai/) · [**LocalPDF Live App**](https://xity4uu-a11y.github.io/localpdf/) · [**Nexus Protocol Sandbox**](https://xity4uu-a11y.github.io/nexus-protocol/)

</div>

---

I am **Awais Soomro** — Founder & Systems Architect building **autonomous AI infrastructure, agent security firewalls, browser-local document engines, and zero-telemetry desktop systems** in **Rust, Go, TypeScript, and Python**.

Every system listed below is engineered to run with real cryptographic guarantees, zero bloat, and full local ownership — from in-browser PDF editing with automatic font matching to HTTP 402 agent payment clearing, MCP security proxies, and Argon2id + AES-256-GCM encrypted local memory.

---

### Core Engineering Experience & Capabilities

| Domain | Production Systems & Technical Depth |
| --- | --- |
| **Document & Browser Engines** | Zero-upload PDF parsing, font-descriptor matching, canvas ink/background sampling, non-destructive `pdf-lib` export, pure-TypeScript GIF89a/WebM encoding, and Urdu/Arabic/Persian RTL Unicode/Bidi recovery |
| **AI Infrastructure & Governance** | HTTP 402 agent micro-payment clearing, cryptographic capability firewalls, dynamic taint tracking, MCP JSON-RPC 2.0 traffic proxies, prompt-injection/PII reverse proxies, and multi-agent DAG replay orchestration |
| **Security & Applied Cryptography** | Argon2id + AES-256-GCM local vaults, Ed25519 Merkle flight recorders & signed release certificates, pre-release secret/adversarial code gates, and EU Cyber Resilience Act (CRA) CycloneDX/SPDX compliance |
| **High-Performance Systems** | Native Rust + Tauri v2 desktop tools, 575-byte WebAssembly DOM mutators, pure-Rust Postgres v3 streaming wire drivers (`1.4M rows/sec`), single-binary Go services (`~1.5ms` native PDF 1.4 generation), and SQLite WAL / FTS5 / `sqlite-vec` |

---

### 1. Browser-Local Document, Media & Privacy Engines

| Project | Engineering Summary | Stack |
| --- | --- | --- |
| **[localpdf](https://github.com/xity4uu-a11y/localpdf)** ([Live App](https://xity4uu-a11y.github.io/localpdf/)) | 100% browser-local PDF editor with automatic embedded-font matching, inline text replacement, logo swapping, whiteout, signatures, page merging, and validated JSON preset packs — zero uploads, zero paywalls | TypeScript · React 19 · PDF.js · `pdf-lib` |
| **[frameloop](https://github.com/xity4uu-a11y/frameloop)** | Browser-only screen recorder & product demo studio with spring cursor zoom, timeline trimming, and a pure-TypeScript GIF89a/WebM exporter | TypeScript · Canvas · WebCodecs |
| **[bidistudio](https://github.com/xity4uu-a11y/bidistudio)** | Browser-side Urdu, Arabic & Persian RTL subtitle repair, Unicode normalization, reversed PDF text recovery, and offline Roman-Urdu workbench | TypeScript · Unicode Bidi · Offline Web |
| **[scrubpaste](https://github.com/xity4uu-a11y/scrubpaste)** | Client-side PDF copy-paste line-break repair, reversible AI-prompt PII scrubber, URL tracker stripper, and messy table to CSV/Markdown/JSON converter | TypeScript · Local-First Privacy |

---

### 2. Autonomous AI Infrastructure, MCP & Security Engineering

| Project | Engineering Summary | Stack |
| --- | --- | --- |
| **[nexus-protocol](https://github.com/xity4uu-a11y/nexus-protocol)** ([Live Sandbox](https://xity4uu-a11y.github.io/nexus-protocol/)) | Cryptographic HTTP 402 micro-payment clearing rail for autonomous AI agents (`$0` fee floor), spend guardrails, and TrustRank-402 verification | Python · TypeScript · HTTP 402 |
| **[verimandate](https://github.com/xity4uu-a11y/verimandate)** | Cryptographic capability firewall, dynamic information-flow taint engine, MCP JSON-RPC 2.0 proxy, and tamper-evident Ed25519 Merkle flight recorder for autonomous AI agents | TypeScript · Ed25519 · MCP |
| **[bastion](https://github.com/xity4uu-a11y/bastion)** | Three-stage pre-release security gate combining secret scanning, adversarial Hunter/Verifier diff audits, build hardening, and Ed25519 signed release certificates | Python · FastAPI · Next.js 15 |
| **[nexus-agent-os](https://github.com/xity4uu-a11y/nexus-agent-os)** | Local multi-agent graph orchestrator with a visual DAG editor, SQLite replay checkpoints, 28-tool MCP server, and deterministic eval suite | Python · SQLite · MCP |
| **[prompt-firewall](https://github.com/xity4uu-a11y/prompt-firewall)** | Local reverse proxy in front of OpenAI, Anthropic, and Ollama that intercepts prompt injections and tokenizes PII before traffic leaves your machine | Python · HTTP Proxy · DLP |
| **[mcp-forge](https://github.com/xity4uu-a11y/mcp-forge)** | JSON-RPC 2.0 traffic inspector, stdio proxy, and SHA-256 lockfile auditor for verifying Model Context Protocol servers | TypeScript · JSON-RPC 2.0 · MCP |
| **[cra-desk](https://github.com/xity4uu-a11y/cra-desk)** | Zero-upload EU Cyber Resilience Act (CRA) compliance workbench: CycloneDX/SPDX BSI TR-03183-2 audits, 24h Article 14 ENISA notices, and Annex VII packs | JavaScript · CycloneDX · SPDX |

---

### 3. High-Performance Rust & Go Systems

| Project | Engineering Summary | Stack |
| --- | --- | --- |
| **[sovereign-memory](https://github.com/xity4uu-a11y/sovereign-memory)** | Encrypted 100% offline digital memory with `dHash` screen OCR, Git/doc/PDF ingestors, SQLite FTS5/`sqlite-vec`, Argon2id + AES-256-GCM vault, and local Ollama Q&A | Rust · Tauri v2 · SQLite · Ollama |
| **[morph-os](https://github.com/xity4uu-a11y/morph-os)** | Local runtime stream, loopback HTTP reverse proxy, and 575-byte `.wasm` DOM mutator with circuit-broken Ollama/WebLLM fallback | Rust · WebAssembly · Tauri v2 · Axum |
| **[db-vanguard](https://github.com/xity4uu-a11y/db-vanguard)** | Native SQL studio with a pure-Rust Postgres v3 wire driver, SQL safety linter, and flat-memory streaming exports (`1.4M rows/sec`) | Rust · Tauri v2 · React 19 |
| **[vault-zero](https://github.com/xity4uu-a11y/vault-zero)** | Argon2id + AES-256-GCM secret vault that injects env vars directly into child processes without writing plaintext `.env` files to disk | Go · Argon2id · AES-256-GCM |
| **[clipcrypt](https://github.com/xity4uu-a11y/clipcrypt)** | Encrypted local clipboard manager with automatic 30-second secret expiry, URL tracker stripping, and instant fuzzy search | Rust · Tauri v2 · AES-256-GCM |
| **[ghostmetrics](https://github.com/xity4uu-a11y/ghostmetrics)** | Single-binary (`2.44 MB`) cookie-free web analytics featuring an `826 B` tracker, local columnar partitions, and optional ClickHouse sync | Rust · Axum · ClickHouse |
| **[billzero](https://github.com/xity4uu-a11y/billzero)** | Single-binary offline freelance invoicing with SQLite WAL storage and `~1.5ms` pure-Go PDF 1.4 rendering | Go · SQLite WAL · Native PDF 1.4 |

---

### Ventures & Digital Flagships

- **[Awais Soomro — Executive Founder Profile](https://awais-soomro.vercel.app)** ([Repo](https://github.com/xity4uu-a11y/awais-soomro-profile)) — Editorial monograph covering AI ventures, security systems, and product architecture.
- **[AlQasmi](https://github.com/xity4uu-a11y/alqasmi)** & **Paragon Falcon** — Custom Next.js direct-to-consumer fashion storefronts and founder operations hubs.

---

### Technical Stack

- **Systems & Backend:** Rust, Go, Python, TypeScript, Node.js, FastAPI, Axum, Tauri v2, WebAssembly
- **AI & Agent Engineering:** Model Context Protocol (MCP), HTTP 402 Payment Rails, Multi-Agent DAGs, Prompt/PII Firewalls, Local LLM Inference (Ollama / WebLLM), `sqlite-vec`
- **Frontend & Document Engines:** Next.js 15, React 19, Tailwind CSS, `pdfjs-dist`, `pdf-lib`, Canvas / WebCodecs, RTL Unicode & Bidi Processing
- **Security & Data:** Argon2id, AES-256-GCM, Ed25519, Merkle Audit Logs, SQLite WAL / FTS5, PostgreSQL, Docker
