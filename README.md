# MadeEasy Studio for Salesforce

> **Salesforce architecture, code, bulk data, packages & live events — made easy.**

**MadeEasy Studio for Salesforce** is a 100% free, MIT open-source, local-first, zero-credential Chrome Extension (Manifest V3) built on Salesforce API `v68.0` to fill the architectural and diagnostic gaps left by native Salesforce Setup and traditional record inspectors.

## Key Principles
- **100% Free & Open Source (MIT):** Zero paywalls, zero accounts, zero telemetry, zero license servers.
- **Local-First & Zero-Credential:** All HTTPS traffic flows strictly between your browser and your Salesforce org. Never stores usernames, passwords, or security tokens.
- **Chrome Web Store 2026 Compliant:** Explicit first-run consent gate, versioned re-consent, 1-click consent revocation & full local data wipe, zero idle `content_scripts`, and strict Phase-1-only MV3 permissions.
- **Enterprise Scale:** Dedicated ES Web Worker (`data-worker.ts`) + IndexedDB (`tracedeck_local_db`) with 24h schema TTL, 250 MB LRU eviction, per-org concurrency caps, and 75%/90% daily API circuit breakers.

## Phase 1 (v1.0) Flagship Modules
1. **Save Order & Automation Map** — Unified 10-stage execution map across Record-Triggered Flows, Apex Triggers, Validation Rules, Duplicate Rules, Assignment Rules, and Roll-Ups with progressive two-stage hydration, Read/Write/Condition attribution, and conflict highlighting.
2. **Code Hub (Search, Coverage, Radar & `@RestResource`)** — Delta-synced org-wide Code & Flow XML search, Apex test coverage line inspection, 100% offline Static Code & Tech-Debt Radar, inline Save & Deploy, and `@RestResource` Auto-Explorer with OpenAPI 3.0 export.
3. **Bulk API 2.0 Query & Ingest Studio** — Streams 100,000+ rows via `Sforce-Locator` into IndexedDB pages, resizable vertical split workspace with 2D virtualised grid (`TanStack Table + Virtual`), zero-OOM streaming CSV/NDJSON exports, and pre-flight validated CSV ingest gated by `WriteSafetyGate`.
4. **Package Creator** — Force.com Migration Tool (`package.xml` / destructive changes) builder with object-scoped & lazy-folder optimization for huge orgs, presets, XML import/export, and `sf` CLI commands.
5. **API & Platform Events** — Visual Composite & Graph Builder (`@{ref.id}` tree + rollback visualization) plus live CometD Platform Event / CDC Subscriber, Payload Inspector (`JSON` / `Table`), and deterministic Replay Library.
6. **Shell-Wide Developer Ergonomics** — Integrated Deployment Console (`Ctrl+\``), 1-click modern `sf` v2 CLI copier, Light/Dark themes, and `Cmd/Ctrl + K` Command Palette with offline 15↔18 ID converter, 3-char Key Prefix lookup, SOQL Date-Literal evaluator, and 7-field Salesforce CRON builder.

## Local Build & Load Unpacked
```bash
npm install
npm run typecheck
npm test
npm run build
```
1. Open `chrome://extensions` in Chrome (version 116+).
2. Enable **Developer mode**.
3. Click **Load unpacked** and select `c:\Project\TraceDeck\dist`.

## Architecture Overview
- **Side Panel (`sidepanel.html`) + Full-Tab Pop-Out (`workspace.html`):** Shared React 18 + TypeScript shell.
- **Lightweight MV3 Service Worker (`src/background/service-worker.ts`):** Consent-checked active tab resolution, `sid` cookie bridge, and OAuth 2.0 Web Server Flow + PKCE (`chrome.identity.launchWebAuthFlow`).
- **Dedicated ES Web Worker (`src/core/workers/data-worker.ts`):** Handles heavy REST/Tooling/Bulk 2.0 network streaming, RFC-4180 CSV parsing, IndexedDB paging, code indexing, regex search, static radar, and Stage 2 Save Order hydration without blocking UI frames.

## 3-Phase Open-Source Roadmap
- **Phase 1 (v1.0 — Core Launch):** Save Order Map, Code Hub, Bulk API 2.0 Studio, Offline Dev Utils.
- **Phase 2 (v1.5 — Governance, Apex & Release Safety):** Dry-Run Anonymous Apex Scratchpad (`Savepoint` + `Database.rollback`), Record Access & Sharing Debugger, Cross-Org Pre-Deploy XML Diff & Manifest Chunker, Screen Flow Version Diff. (Typed interfaces scaffolded under `src/modules/_roadmap-stubs/`.)
- **Phase 3 (v2.0 — Deep Diagnostics & QA):** LWC/Aura Network Sniffer (`devtools_page`), Flight Recorder Event Bus, LWS Inspector, Relational Data Seeder.
