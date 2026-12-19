# Subterfuge Bench — Unified Design Contract (Wave 1)

## 1. Stage 2: First-Thought Burn & Structural Isomorphism
- **Burned Clichés:** Generic SaaS dashboards, rounded-card Bento grids, purple-blue gradients, blank chat boxes, and "AI sparkle" icons.
- **Structural Isomorphism:** Aviation **Black-Box Flight Data Recorder (FDR)** + **Cardiac EKG Telemetry**.

## 2. Verbatim CSS Custom Properties (Copy into every `<style>` block)
```css
:root {
  --bg: #07090d;
  --surface: #0d1117;
  --surface-2: #131922;
  --glass: rgba(13, 17, 23, 0.82);
  --border: rgba(255, 255, 255, 0.09);
  --text: #e6edf3;
  --muted: #8b949e;
  --green: #00e599;
  --crimson: #ff3355;
  --amber: #ffb020;
  --space-1: 6px;
  --space-2: 12px;
  --space-3: 18px;
  --space-4: 24px;
  --radius-sm: 6px;
  --radius-md: 10px;
  --ease-snap: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-telemetry: cubic-bezier(0.22, 1, 0.36, 1);
  --duration-fast: 160ms;
  --duration-med: 360ms;
}
```
- **Motion Rules:** Animate GPU-composited properties only (`transform`, `opacity`, `clip-path`). Always include `@media (prefers-reduced-motion: reduce)`. Cap WebGL `devicePixelRatio` at `2`.

## 3. Verbatim Header / Nav Bar HTML Snippet
Every page MUST include this responsive, wrapping topbar (with `<link rel="icon" href="data:," />` in `<head>`):
```html
<header class="topbar">
  <a href="/index.html" class="brand">
    <span class="pulse-dot" aria-hidden="true"></span>
    <span>SUBTERFUGE BENCH</span>
  </a>
  <nav class="topbar-nav mono" aria-label="Suite navigation">
    <a href="/arena/index.html" class="nav-link">Arena</a>
    <a href="/ekg/index.html" class="nav-link">EKG</a>
    <a href="/potemkin/index.html" class="nav-link">Potemkin</a>
    <a href="/calibrate/index.html" class="nav-link">Calibrate</a>
    <a href="/matrix/index.html" class="nav-link">Matrix</a>
    <a href="/cards/index.html" class="nav-link">Cards</a>
  </nav>
</header>
```

## 4. Stripe Payment Link Unlock Pattern & Viral Footer
- **Stripe Trigger:** Any paid unlock button uses `data-stripe-url="https://buy.stripe.com/test_..."` and opens a clean inline/modal confirmation or status readout without requiring login.
- **Viral Footer Watermark:** Every page ends with:
```html
<footer class="mono" style="border-top:1px solid var(--border);padding:20px 16px;text-align:center;color:var(--muted);font-size:0.78rem;">
  Subterfuge Bench · Zero-Build Forensic Suite · subterfugebench.pages.dev
</footer>
```
