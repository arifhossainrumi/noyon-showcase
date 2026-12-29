# Noyon Eyewear — Interactive 3D Commerce

> **See Life Differently.**  
> Interactive Frontend E-Commerce Demonstration (`1.3.5-demo`)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-noyon--demo.arifhossainrumi.com-c6a065?style=for-the-badge)](https://noyon-demo.arifhossainrumi.com/)
[![Classification](https://img.shields.io/badge/Status-Interactive%20Frontend%20Demo-121216?style=for-the-badge)](#demonstration-scope--boundaries)
[![Release](https://img.shields.io/badge/Release-1.3.5--demo-2c2c34?style=for-the-badge)](#verified-engineering-highlights)

<p align="center">
  <img src="./assets/screenshots/01-hero-desktop.png" alt="Noyon Eyewear desktop interactive 3D hero showcase" width="100%" />
</p>

**Live Interactive Demo:** https://noyon-demo.arifhossainrumi.com/

**Portfolio Case Study:** [Noyon Eyewear](https://arifhossainrumi.com/projects/noyon-eyewear)

> **Demonstration Notice:** Noyon Eyewear is an independent, non-commercial frontend proof-of-concept and interactive e-commerce demonstration tailored for the Bangladesh market. There is no live backend server, real payment processing, live merchant order fulfillment, or external WhatsApp/SMS dispatch. All product specifications, ratings, customer counts, stock indicators, delivery promises, and commercial claims displayed in the interface are **illustrative demonstration content**. All cart, wishlist, review, and simulated order data remain local to the visitor's browser and can be erased at any time via **Orders → Reset Demo Data**.

---

## Project Overview

**Noyon Eyewear** demonstrates how luxury optical retail can combine real-time interactive 3D eyewear inspection, guided optical lens configuration, editorial storytelling, and localized Bangladesh checkout ergonomics in a fast, accessible web storefront.

Built as a portfolio and pre-sales engineering showcase, the application focuses on:

- **Tactile Digital Merchandising:** Real-time procedural 3D eyewear rendering with finish and silhouette switching directly in the browser—no heavy external 3D model downloads.
- **Mobile-First Luxury UX:** Intentionally composed responsive layouts tailored across phone (`320px–430px`), tablet (`768px–1024px`), and desktop (`1280px–1920px`) viewports rather than shrunk desktop grids.
- **Privacy-First Demonstration Safety:** Synthetic demo data workflows, read-only payment previews with zero credential inputs, disabled outbound messaging, and one-action local demo reset.
- **Production Frontend Engineering Discipline:** Strict TypeScript, automated unit/integration/accessibility testing, cross-browser end-to-end verification, responsive WebP imaging, and static edge delivery on **Cloudflare Workers Static Assets**.

---

## Visual Showcase

These approved screenshots were captured from `1.3.2-demo`. Explore the live demo for the latest 3D framing, lighting, interaction refinements and footer attribution.

### Interactive 3D Hero — Desktop & Mobile

| Desktop (`1440×900`) — Ring-Free 3D Stage | Mobile (`390×844`) — Upper-Band 3D Framing |
| :---: | :---: |
| <img src="./assets/screenshots/01-hero-desktop.png" alt="Desktop 3D hero showcase" width="560" /> | <img src="./assets/screenshots/02-hero-mobile.png" alt="Mobile 3D hero showcase" width="230" /> |

### Product Discovery, Studio Details & Interactive 360° Viewer

| Signature Eyewear Collection | Product Details & Lens Configurator |
| :---: | :---: |
| <img src="./assets/screenshots/03-collection-desktop.png" alt="Signature Eyewear catalog with filters" width="460" /> | <img src="./assets/screenshots/04-pdp-desktop.png" alt="Product detail page with optical lens configurator" width="460" /> |

| Interactive 360° 3D Product Viewer | Synthetic Bangladesh Checkout Preview |
| :---: | :---: |
| <img src="./assets/screenshots/05-pdp-3d-desktop.png" alt="Product detail page 360-degree 3D viewer" width="460" /> | <img src="./assets/screenshots/10-checkout-synthetic.png" alt="Simulated Bangladesh checkout with synthetic payment preview" width="460" /> |

### Editorial Storytelling & Responsive Mobile Refinements

| Optical Fit Advisor (Desktop) | Optical Fit Advisor (Mobile) |
| :---: | :---: |
| <img src="./assets/screenshots/06-advisor-desktop.png" alt="Desktop face shape fit advisor" width="560" /> | <img src="./assets/screenshots/07-advisor-mobile.png" alt="Mobile face shape fit advisor" width="230" /> |

| Optical Engineering (Desktop) | Optical Engineering (Mobile) |
| :---: | :---: |
| <img src="./assets/screenshots/08-engineering-desktop.png" alt="Desktop optical engineering editorial showcase" width="560" /> | <img src="./assets/screenshots/09-engineering-mobile.png" alt="Mobile optical engineering 2-up frame showcase and 42 Stages card" width="230" /> |

---

## Key Capabilities

### Interactive Frontend & 3D Experience
- **Real-Time Procedural 3D Eyewear Studio:** Custom Three.js WebGL2 geometry covering four frame silhouettes (*Panto*, *Cat-Eye*, *Aviator*, *Geometric*) and four luxury finishes (*Obsidian Gold*, *Havana Amber*, *Crystal Titanium*, *Emerald Noir*), with 360° drag rotation, smooth left-to-right fade-in entrance, Full 3D Focus mode, reduced-motion awareness, visibility-aware render pausing, and an accessible WebGL fallback. The latest release refines touch gestures, idle-resume rotation, studio lighting and desktop framing; mobile focus mode supports direct eyewear rotation and tilt while preserving scrolling around the interactive object.
- **Catalog Discovery & Face-Shape Fit Advisor:** Category filtering (*Optical*, *Sunglasses*, *Blue-Light*, *Titanium*), sorting, instant modal search, wishlist drawer, and interactive face-shape recommendations (*Round*, *Square*, *Oval*, *Heart*).
- **Optical Product Details Page (PDP):** Interactive optical hover zoom, keyboard-accessible fullscreen photo lightbox, finish-synced 360° 3D inspection tab, frame sizing guide, four illustrative lens tiers (*Frame Only*, *German Blue-Cut*, *Single Vision Rx*, *Photochromic*), optical prescription selectors, and local customer reviews.
- **Native Browser Routing & Slide-Over Shopping Bag:** Clean shareable URLs with native browser Back/Forward history navigation, illustrative free-shipping progress tracker (`৳3,500` threshold), care-kit upsell, and validated demo promo codes (`WELCOME10`, `NOYON500`).

### Intentionally Simulated Demonstration Workflows
- **Localized Bangladesh Checkout:** Bangladesh mobile format validation, illustrative Dhaka Metro / Suburbs / Nationwide delivery zone pricing, one-click **Fill Demo Details** synthetic autofill, and strictly read-only synthetic payment previews (Cash on Delivery, bKash, Nagad, and Card—no editable card numbers, expiry dates, CVVs, or OTPs).
- **Receipts & Privacy Controls:** Printable non-commercial demonstration receipts (`#NYN-2026-XXXX`), local order summary copy/preview (outbound WhatsApp links disabled), session-only eye-exam booking preview, and two-step **Reset Demo Data** storage cleanup.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Core Framework** | React 19, TypeScript 7 (Strict Mode) |
| **Build & Bundling** | Vite 8 (Code-split vendor bundles, `modulepreload` for 3D chunks, sourcemaps disabled in production) |
| **Styling & Typography** | Tailwind CSS v4, Cormorant Garamond, Plus Jakarta Sans, JetBrains Mono |
| **3D Graphics** | Three.js WebGL2 with procedural PBR materials and lightweight studio environment reflections |
| **Imaging & Media** | Responsive `<picture>` WebP (`480w` / `800w` / `1200w`) with JPEG fallback and explicit aspect dimensions; optimized JPEG social cover |
| **Quality & Testing** | Vitest, React Testing Library, `axe-core`, Playwright (Chromium, Firefox, WebKit), Oxlint, ESLint, Prettier |
| **Current Demo Hosting** | Cloudflare Workers Static Assets (global static edge delivery over HTTPS with hardened security headers and immutable asset caching) |

---

## Architecture Overview

Noyon Eyewear uses a modular, feature-based frontend architecture separating UI slices, deterministic commerce logic, schema-validated browser persistence contracts, and the procedural Three.js engine so a future commercial backend can plug in cleanly without rewriting storefront views.

Read the public architecture summary and system diagram in **[`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md)**.

---

## Verified Engineering Highlights

Verification results are separated clearly between **local/CI automated test suites** for `1.3.5-demo` and **historical hosted benchmarks** from `1.3.2-demo` against https://noyon-demo.arifhossainrumi.com/. Earlier benchmark results have not been remeasured for the latest release.

### Local Automated Test & Quality Suites
- **Unit, Component, Integration & `axe-core` Accessibility Suites (Local Vitest):** `43 / 43` automated tests passing, including `8 / 8` `axe-core` checks (`0` critical or serious violations) and verified keyboard focus containment, `Escape` dismissal, and focus restoration across all six modal and drawer dialogs.
- **Static Analysis & Responsive Imaging:** `0` strict TypeScript or linter errors; catalog studio photography reduced by **95.1%** (`800w` WebP vs original JPEGs).

- **Cross-Browser Regression (Local / CI, `1.3.5-demo`):** `21 / 21` Playwright tests passing across Chromium, Firefox and WebKit, covering the latest 3D interaction refinements.
- **Social Preview Optimization (`1.3.4-demo`):** 1200 × 630 baseline JPEG reduced social cover transfer by **79.8%** (529.22 KiB → 107.12 KiB). Correct previews were observed in tested personal Messenger conversations after the update; the exact earlier failure cause was not isolated.

### Historical Hosted Production Verification (`1.3.2-demo`)
- **Hosted Cross-Browser End-to-End Suite (Playwright):** `21 / 21` E2E tests passing (`0` retries, `0` console or CSP errors) directly against the live production URL across **Chromium, Firefox, and WebKit**, covering 3D controls, WebGL fallback, shopping flow, promo codes, synthetic payment privacy assertions, native Back/Forward history navigation, and responsive layouts.
- **Hosted Asset Transfer Reduction:** Total initial homepage transfer reduced by **88.0% on Desktop** (`4,268 KiB → 514 KiB`) and **85.5% on Mobile** (`4,268 KiB → 618 KiB`) compared to the initial unoptimized baseline, with immutable edge caching verified on versioned bundles and WebP catalog images.
- **Hosted Laboratory Lighthouse Results (`Lighthouse 12.8.2`, 3-Run Median on Live Production):**

| Environment (Live Production) | Performance | Accessibility | Best Practices | LCP | TBT | CLS | Transfer |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Desktop (`--preset=desktop`)** | **89** *(86–90)* | **100** *(0 failed)* | **100** | **1.1s** | **210ms** | **0.004** | **514 KiB** |
| **Mobile (Simulated 4G / 4× CPU)** | **51** *(48–56)* | **100** *(0 failed)* | **100** | **4.8s** | **900ms** | **0.004** | **618 KiB** |

> **Measurement Notes & Limitations:**
> - Lighthouse scores above are **hosted laboratory measurements** using simulated throttling—**not** real-user field Core Web Vitals (`CrUX`), which are unavailable for this publicly accessible, non-indexed demonstration.
> - Mobile laboratory performance reflects an intentional product trade-off: preserving the automatically mounted interactive 3D eyewear hero on mobile rather than replacing initial load with a static click-to-3D image.
> - Achieving `100 / 100` in automated Lighthouse Accessibility and `0` `axe-core` violations confirms strong baseline semantics and keyboard support, **not** formal full WCAG 2.2 AA certification; manual assistive-technology screen-reader testing (`NVDA`, `VoiceOver`, `TalkBack`) has not yet been executed.

---

## Demonstration Scope & Boundaries

- **Non-Commercial Frontend Preview:** No real orders, billing, customer accounts, or optical prescriptions are processed or transmitted to any server.
- **Illustrative Demonstration Content:** All displayed product specifications, customer ratings, review/order counts, inventory availability labels, delivery timeframes, and commercial offers are synthetic showcase content created solely to illustrate an optical storefront experience.
- **Intentional Non-Indexing:** The hosted demo serves `noindex, nofollow` directives so demonstration pages do not compete as a live commercial store while allowing rich link previews when shared.
- **Demonstration Imagery:** Product studio visuals in this demonstration use AI-generated renders produced for pre-sales visualization; any future commercial storefront would replace them with client-owned or licensed photography.
- **Private Source Repository:** Application source code, internal tests, and operational tooling are maintained in a separate private repository. This repository contains only public-safe showcase documentation and approved demonstration visuals.

---

## Proposed Future Commercial Evolution (Not Implemented)

The current live release (`1.3.5-demo`) is **frontend-only**. Should the project transition into a commissioned full-stack commercial storefront, proposed future technologies and capabilities include:

1. **Backend & Data Layer (Proposed):** A dedicated **Node.js** / TypeScript API paired with **PostgreSQL** enforcing authoritative server-side pricing, inventory reservation, and parameterized data access.
2. **Commercial Hosting Options (Proposed):** Static frontend edge delivery paired with managed cloud hosting for backend services and databases (such as Cloudflare Workers, managed cloud containers, or managed PaaS infrastructure) selected to fit commercial traffic and compliance needs.
3. **Payment & Logistics Integrations (Proposed):** Server-verified Bangladesh payment gateways (SSLCommerz, bKash, Nagad) and automated courier dispatch.
4. **Optical Lab & Store Operations (Proposed):** Authenticated customer accounts, encrypted prescription document handling, and role-based optical lab / merchant administration.

---

## Ownership & Usage Notice

Copyright © 2026 Arif Hossain Rumi. All rights reserved.

This repository is published strictly as a public portfolio and demonstration showcase for viewing and evaluation. No open-source license, source-code distribution right, or commercial asset reuse permission is granted unless explicitly authorized in writing by the owner.
