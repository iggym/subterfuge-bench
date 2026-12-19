# Subterfuge Bench — Workspace Guardrails

## Architecture & Stack
- **Zero Build:** Pure vanilla HTML5, CSS3, and ES6+ JS. Never use npm, `package.json`, React, Vite, TypeScript, or Tailwind.
- **Single-File Modules:** Each tool lives in its own subfolder as a standalone `index.html` (`arena/`, `ekg/`, `potemkin/`, `calibrate/`, `matrix/`, `cards/`) plus the root hub `index.html`.
- **Pinned CDNs Only:** Three.js `0.170.0` (via `<script type="importmap">`), GSAP `3.12.5` + ScrollTrigger, D3 `7`, or Anime.js via `cdn.jsdelivr.net` / `esm.sh`.
- **Zero-Backend Persistence:** Use `localStorage` and URL-hash compression (`LZ-string` via CDN) for sharing calibration sessions and verdicts.

## UX, Motion & Skill Routing
- **Mandatory Skill:** Route all ideation, UX, monetization, and motion through `nextgen-ux-venture-architect` (Stages 2–5).
- **Beyond-Chat Mandate:** Zero blank chat boxes. Use direct-manipulation sidecars, scrubbable timelines, Ghost State previews, and confidence routing.
- **Motion Physics:** Animate GPU-composited properties only (`transform`, `opacity`, `clip-path`). Respect `prefers-reduced-motion`. Cap WebGL `devicePixelRatio` at `2`.
- **Viral Artifact Engine:** Every tool must export a shareable artifact (Slack-ready Markdown, URL-hash link, or `MediaRecorder` `captureStream(60)` WebM video) stamped with `subterfugebench.pages.dev`.

## Monetization & Verification
- **Impulse Unlocks:** Wire Stripe Payment Links (`data-stripe-url` placeholders) for cheap one-time unlocks ($9–$29). Free tier must deliver instant value in under 10 seconds with zero login.
- **Verification Gate:** Before marking any milestone complete, serve via `python3 -m http.server 8000` and verify zero console errors at `390px` and `1440px` viewports.
