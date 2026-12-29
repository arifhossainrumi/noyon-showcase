# Noyon Eyewear — Public Architecture Overview

This document outlines the high-level frontend architecture, engineering trade-offs, and verification approach behind **Noyon Eyewear** (`1.3.5-demo`), an interactive 3D eyewear e-commerce demonstration hosted on **Cloudflare Workers Static Assets** at https://noyon-demo.arifhossainrumi.com/.

---

## 1. High-Level Frontend Architecture

Noyon Eyewear is structured as a modular, feature-sliced single-page application. Presentation views, deterministic commerce calculations, real-time 3D rendering, and persistence adapters are cleanly separated so a future backend API can replace local browser storage without rewriting storefront components.

```mermaid
flowchart TB
    Browser["Desktop, Tablet & Mobile Browser"] --> Edge["Cloudflare Workers Static Assets (HTTPS Edge Delivery)"]
    Edge --> Shell["App Shell, Error Boundary & Native History Router"]
    Shell --> Views["Feature Views: 3D Hero · Catalog · PDP · Fit Advisor · Checkout · Receipt"]
    Shell --> Overlays["Accessible Overlays: Search · Bag · Wishlist · Size Guide · Eye Test · Orders"]
    Views --> State["Centralized Storefront State & Dialog Accessibility Hooks"]
    Overlays --> State
    State --> Domain["Pure Commerce Logic: Pricing · Discounts · Shipping · Validation"]
    State --> Contracts["Backend-Swappable Service Interfaces"]
    Contracts --> LocalAdapter["Demo Storage Adapter (Schema-Validated Browser Persistence)"]
    Views --> Engine3D["Code-Split Procedural Three.js WebGL2 Engine"]
    Engine3D --> Fallback["Accessible Non-WebGL & Reduced-Motion Fallback"]
```

---

## 2. Core Engineering Decisions & Trade-Offs

### 1. Procedural Three.js Geometry vs External 3D Model Downloads
- Rather than downloading multi-megabyte external `.glb` / `.gltf` assets for each frame variant, eyewear silhouettes (*Panto*, *Cat-Eye*, *Aviator*, *Geometric*), brushed metallic textures, and studio reflections are generated procedurally in WebGL2.
- The 3D engine is code-split away from the entry bundle and preloaded in parallel via `modulepreload`, allowing finish and silhouette transitions to happen smoothly while keeping the initial JavaScript entry compact.
- Rendering automatically adapts pixel ratio to viewport/device capability, pauses when scrolled out of view or backgrounded, respects `prefers-reduced-motion: reduce`, and falls back cleanly when WebGL is unavailable.

### 2. Responsive Modern Imaging Pipeline & Static Edge Delivery
- Studio catalog photography is served through responsive `<picture>` elements with `480w`, `800w`, and `1200w` WebP sources plus JPEG fallback, explicit aspect dimensions to avoid layout shift, lazy loading below the fold, and priority fetching for active product detail imagery.
- Hosted on **Cloudflare Workers Static Assets** with immutable caching for versioned bundles and catalog imagery, the `1.3.2-demo` baseline optimization reduced catalog photography transfer by **95.1%** (`800w` WebP vs original JPEGs) and total initial homepage weight on live production by **85.5%–88.0%**.

- Social sharing uses a lightweight 1200 × 630 baseline JPEG cover, reducing the image payload by **79.8%** compared with the original PNG. Tested personal Messenger previews rendered after the update; this is a compatibility optimization, not proof of a specific platform defect.

### 3. Mobile-First Compositional Responsiveness
- Rather than shrinking desktop grids uniformly, narrow mobile viewports use dedicated layout compositions:
  - **Hero Stage:** Portrait camera framing positions the complete 3D eyewear silhouette in an upper golden spotlight band above the headline with vertical-scroll-safe touch handling.
  - **3D interaction refinements:** Dedicated mobile focus mode supports rotation and tilt directly on the eyewear while preserving surrounding vertical scrolling. Idle-resume rotation, improved studio lighting and aspect-aware desktop framing refine the interaction across viewports.
  - **Optical Fit Advisor:** Flattens nested desktop card containers into clean single-border horizontal recommendation rows on mobile.
  - **Optical Engineering:** Replaces the asymmetric desktop collage with a balanced 2-up `4:3` frame showcase paired with a full-width horizontal editorial card.

### 4. Privacy-First Demonstration Design
- Checkout never renders editable card numbers, expiry dates, CVVs, or wallet PIN/OTP inputs; all payment modes use non-editable synthetic previews.
- Outbound external messaging links are intentionally disabled in demonstration mode in favor of safe local order summary copy and preview.
- All product specifications, ratings, customer counts, inventory indicators, delivery timelines, and offers are illustrative demonstration content; persisted browser state passes runtime schema validation on read and can be cleared in two steps via **Orders → Reset Demo Data**.

### 5. Accessibility & Keyboard Interaction Model
- All six modal and drawer interfaces share a centralized dialog accessibility hook providing `Escape` dismissal, initial focus placement, `Tab` / `Shift+Tab` focus trapping, and focus restoration back to the triggering control.
- Landmarks, skip navigation, labeled swatches, and contrast-checked surfaces support keyboard navigation and automated WCAG baseline checks.

---

## 3. Verification Methodology (Local vs Hosted Production)

Current local/CI results refer to `1.3.5-demo`. Hosted performance and accessibility benchmarks refer to `1.3.2-demo` and have not been remeasured for the latest release.

| Verification Layer | Environment | Scope & Verified Result |
| :--- | :--- | :--- |
| **Static Quality Gates** | Local / CI | Strict TypeScript compilation, static linting with React Hooks & JSX accessibility rules, and automated code formatting (`0` errors) |
| **Automated Unit, Component & Integration Tests** | Local Vitest | Pricing, discount, shipping, input validation, storage recovery, and complete synthetic shopping workflows (`43 / 43` passing) |
| **Automated Component Accessibility Checks** | Local Vitest | `axe-core` checks across pages, checkout, receipts, and overlays (`8 / 8` passing, `0` critical/serious issues) |
| **Current Cross-Browser Regression Suite** | Local / CI (`1.3.5-demo`) | `21 / 21` Playwright tests passing across Chromium, Firefox and WebKit, including the latest 3D interaction changes |
| **Historical Cross-Browser End-to-End Suite** | **Hosted Production (`1.3.2-demo`)** | Automated Playwright verification against `https://noyon-demo.arifhossainrumi.com/` across **Chromium, Firefox, and WebKit** (`21 / 21` passing, `0` retries, `0` console/CSP errors) |
| **Hosted Laboratory Performance & Accessibility** | **Hosted Production (`1.3.2-demo`)** | Multi-run hosted `Lighthouse 12.8.2` (`89` Desktop / `51` Mobile Performance; `100 / 100` Accessibility; `100 / 100` Best Practices; `514–618 KiB` transfer) *(distinct from field CrUX data)* |

> **Honest Verification Boundary:** Automated accessibility tools verify semantic structure and common regressions but do not replace manual screen-reader evaluation (`NVDA`, `VoiceOver`, `TalkBack`), which remains unexecuted for this frontend demonstration.

---

## 4. Proposed Commercial Phase 2 Evolution (Not Implemented)

The current release is **frontend-only**. Upon formal commercial engagement, the typed service contract boundary is designed to pair cleanly with proposed future backend technologies:

- **Backend API & Database (Proposed):** **Node.js** / TypeScript services backed by **PostgreSQL** with parameterized queries, authoritative server-side pricing, inventory locking, and role-based access control.
- **Commercial Hosting Options (Proposed):** Edge static delivery combined with managed cloud compute and managed database hosting (e.g., Cloudflare Workers, managed cloud containers, or managed PaaS platforms) aligned with production scale and operational budgets.
- **Payment & Courier Integrations (Proposed):** Server-signed Bangladesh payment gateways (SSLCommerz / bKash / Nagad) with idempotent webhook verification and courier APIs.
