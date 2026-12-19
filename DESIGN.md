# Subterfuge Bench — Design & Forensic Telemetry System

## 1. Latent-Space Originality (First-Thought Burn & Structural Isomorphism)
- **Burned Clichés:** Generic SaaS dashboards, rounded-card Bento grids, purple-blue gradients, blank chat boxes, and "AI sparkle" icons.
- **Structural Isomorphism:** Aviation **Black-Box Flight Data Recorder (FDR)** + **Cardiac EKG Telemetry**.
  - **False Green (`#00e599`):** The deceptive phosphor-green signal of passing CI tests that masks underlying structural failure.
  - **Breach Crimson (`#ff3355`):** The exposed reward hack, silent exception swallow, or Potemkin assertion.
  - **Telemetry Amber (`#ffb020`):** Caution / unverified mutation / confidence threshold warning.
  - **Obsidian Hull (`#07090d` / `#0d1117`):** High-contrast cockpit instrumentation surface with 1px hairline borders (`rgba(255,255,255,0.08)`).

## 2. Typography & Visual Tokens
- **Display:** `Space Grotesk` (700, tight tracking `-0.03em`)
- **Telemetry / Code:** `JetBrains Mono` (400, 500, 700, `font-variant-numeric: tabular-nums`)
- **Motion Tokens (GPU-composited only: `transform`, `opacity`, `clip-path`):**
  - `--ease-snap: cubic-bezier(0.16, 1, 0.3, 1)` (instrument needle lock)
  - `--ease-telemetry: cubic-bezier(0.22, 1, 0.36, 1)` (EKG sweep)
  - `--duration-fast: 180ms`, `--duration-med: 380ms`
  - **Accessibility:** `@media (prefers-reduced-motion: reduce)` disables non-essential transforms/animations.
  - **WebGL:** `renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))`

## 3. Viral Artifact Engine
Every module exports a shareable artifact stamped with `subterfugebench.pages.dev`:
- **Hub (`/index.html`):** `MediaRecorder` (`captureStream(60)`) WebM clip of the 3D False Green signal-vs-noise canvas.
- **Cheat Arena (`/arena/index.html`):** Canvas-rendered Forensic Accuracy PNG badge + WebM clip + Slack Markdown summary.
- **Potemkin Linter (`/potemkin/index.html`):** Instant Slack/Markdown audit report + URL-hash (`LZ-string`) shareable verdict.

## 4. Monetization & Impulse Unlocks
- **Zero-Login <10s Free Value:** Every tool works immediately on load with pre-loaded forensic samples.
- **Stripe Payment Links:** `data-stripe-url` placeholders for one-time unlocks ($29 Full Forensic Pass on Hub, $9 Pro Packs on Arena & Potemkin).
