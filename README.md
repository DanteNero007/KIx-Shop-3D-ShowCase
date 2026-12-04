# KIX 3D — Headless 3D Sneaker E-commerce with Interactive WebGL Customizer

🌐 **🇺🇸 English** | [🇧🇷 Português (Brasil)](./README.pt-BR.md)

![Status](https://img.shields.io/badge/Status-Portfolio%20%7C%20Complete%20MVP-2F6B3A?style=for-the-badge)
![Code Visibility](https://img.shields.io/badge/Source%20Code-Private%20Repository-111111?style=for-the-badge)
![Astro](https://img.shields.io/badge/Astro-5.x%20SSR-E10600?style=for-the-badge)
![React](https://img.shields.io/badge/React-18.3-111111?style=for-the-badge)
![Three.js](https://img.shields.io/badge/Three.js%20%2B%20R3F-WebGL%203D-111111?style=for-the-badge)
![Wix Headless](https://img.shields.io/badge/Wix-Headless%20%2B%20CLI-2563EB?style=for-the-badge)
![PostHog](https://img.shields.io/badge/PostHog-Analytics%20%2B%20SSR%20Proxy-F6A21A?style=for-the-badge)

> **🔒 Repository Notice:** This is the **public showcase repository** for **KIX 3D**. The complete source code lives in a **private repository**, as this architecture also serves as the commercial foundation for an upcoming custom-made sneaker store. Here you will find the live walkthrough video, full system architecture, technology stack, and key engineering decisions (ADRs).

---

## 🎥 Video Walkthrough

_Full end-to-end store walkthrough: Home Storefront → Catalog & Filters → Product Detail → 360° Interactive 3D Viewer (including outsole inspection) → Per-Part 3D Customizer → Proportional Color Swatches & Saved Designs → Cart with `Design code` → Wix Hosted Checkout → Order Confirmation & Order History._

https://github.com/user-attachments/assets/58f9fee6-6ece-400c-a850-68cf131c0a5d

---

## 🚀 Overview

**KIX 3D** is a headless print-on-demand / custom-made sneaker e-commerce platform engineered for **fast SSR delivery, editorial UI fidelity, interactive browser 3D, server-side security, and full-funnel observability**.

### Core Shopper Experience
- **Real Catalog & Server-Driven Filtering:** 12 original sneaker silhouettes across 11 nested categories with search, price range, color facets, and live sorting.
- **Interactive 360° 3D Sneaker Viewer (Including Outsole):** Switch seamlessly between studio photos and a lazy-loaded **React Three Fiber / Three.js** WebGL viewer with automatic fallback to photography if WebGL is unavailable.
- **Real-Time Per-Part 3D Customizer:** Recolor individual sneaker zones (**Upper, Sole, Accent, Laces**) starting from the selected colorway, displayed beside standard color options as **proportional circular swatches**, with member-owned design persistence.
- **End-to-End `Design code` Order Pipeline:** Every custom colorway generates a `KIX-XXXXXX` code synced to the product's native free-text modifier, displayed alongside its proportional swatch in `/cart`, and carried straight through **Wix Hosted Checkout** into the final order.
- **Member Accounts & Order History:** Full authentication (email/password, Google OAuth, email verification, password recovery), saved custom designs, and authenticated order history at `/account`.

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Client["Browser Client (Astro Islands + React 18)"]
        UI["Kix Design System\n(Centralized CSS Tokens + Astro/React Primitives)"]
        PDP["PDP + 3D Viewer & Customizer\n(Lazy R3F + Local MeshoptDecoder)"]
        CartUI["Cart (/cart), /thank-you & Account (/account)"]
    end

    subgraph AstroSSR["SSR Layer (Astro 5 + Wix Hosting Adapter)"]
        Pages["SSR Routes\n/, /shop, /category/[slug], /products/[slug],\n/cart, /thank-you, /signin, /signup, /account"]
        OrdersAPI["Secure /api/orders Route\n(Verifies Member session before auth.elevate)"]
        PHProxy["PostHog SSR Reverse Proxy /kx/*\n(Adblocker resilient + PII masking)"]
        Middleware["Session Recovery Middleware\n(Auto-clears revoked 403 wixSession cookies)"]
    end

    subgraph WixPlatform["Headless Backend (Wix Stores, CMS, Members & CLI)"]
        Stores["Wix Stores V3 & Categories\n(12 Sneakers, Variants, Design code Modifier)"]
        Media["Wix Media CDN\n(24 Studio Photos + 12 Optimized GLBs < 5 MB)"]
        CMS["Wix CMS\nProductModels (public) + SavedDesigns (per-member)"]
        Members["Wix Members & OAuth\n(Login, Google OAuth, Verification & Recovery)"]
        Ecom["Wix eCommerce Cart V2,\nHosted Checkout & Orders"]
        EventExt["Wix CLI Backend Event\norder-paid-posthog (onOrderPaymentStatusUpdated)"]
    end

    subgraph Analytics["Product Analytics & Observability"]
        PostHog["PostHog Cloud\n(Product Funnel + 3D Error Tracking + order_paid)"]
    end

    Pages --> Stores
    Pages --> CMS
    PDP --> Media
    PDP --> CMS
    CartUI --> Ecom
    CartUI --> OrdersAPI
    OrdersAPI --> Members
    OrdersAPI --> Ecom
    Client --> PHProxy --> PostHog
    Ecom --> EventExt --> PostHog
```

---

## 🛠️ Tech Stack

| Layer | Technologies | Role |
|---|---|---|
| **Frontend & SSR** | **Astro 5** (`output: "server"`) + **React 18.3** + **TypeScript 5.8** | Server-rendered pages hydrated selectively with React islands only where rich interactivity is required. |
| **Design System & UI** | **Tailwind CSS v4** (`@tailwindcss/vite`) + **Lucide React** | Single source of truth for design tokens (`global.css`), isolated page layouts (`site.css`), and live `/design-system` showcase. |
| **3D / WebGL** | **Three.js 0.175** + **React Three Fiber 8** | Meshopt-compressed `.glb` rendering, procedural `RoomEnvironment`, custom floor-standing `Box3` framing, and full 360° orbit. |
| **Headless Commerce** | **Wix Headless** (`@wix/stores`, `@wix/ecom`, `@wix/redirects`, `@wix/categories`) | Catalog V3, variants, `Design code` free-text modifier, Cart V2, promo codes, Hosted Checkout, and Orders. |
| **CMS & Media** | **Wix Data** (`@wix/data`) + **Wix Media CDN** | `ProductModels` (mesh-to-zone mapping & color presets) and member-scoped `SavedDesigns` (`_owner`), plus photo/GLB hosting. |
| **Authentication** | **Wix Members** (`@wix/members` + `@wix/astro`) | `HttpOnly` session cookies, Google OAuth, email verification, recovery flow, and revoked-session recovery middleware. |
| **Backend Events** | **Wix CLI `EVENT`** (`@wix/astro/builders`) | Server-side webhook on `orders.onOrderPaymentStatusUpdated` forwarding paid-order revenue to PostHog. |
| **Analytics & QA** | **PostHog** + `astro check` + **E2E/Visual Audit (1440px & 390px)** | Zero-PII product analytics, WebGL error tracking, and desktop/mobile visual verification on every milestone. |

---

## 🧠 Architecture Decision Records (ADRs)

### 1. Design System First (`/design-system`) Before Business Pages
All design tokens (warm off-white surfaces, near-black actions, primary red accent, pastel sneaker tiles, `Barlow Condensed` + `Inter` typography scale, radii, shadows, and interactive states) were built and visually verified at `/design-system` before building the storefront. Pages compose typed primitives and pass layout classes only — zero hardcoded colors in components.

### 2. Backend-Matched DTO Mocks
Early storefront screens used typed mocks mirroring the exact Wix Storefront DTO contract. Connecting live Wix Stores data required swapping only the data-fetching layer with zero UI rewrites.

### 3. Performance-First 3D with Zero External CDN Dependencies
- All **12 `.glb` models** were optimized under **5 MB** (`1.77 MB – 4.53 MB`) while preserving discrete colorable meshes (`upper`, `sole`, `accent`, `laces`).
- The 3D viewer loads **lazily on demand in the browser** behind an SSR guard (**0 KB of Three.js in the server bundle**).
- Avoids external decoder/HDRI CDNs and heavy wrappers by using local `MeshoptDecoder`, procedural `RoomEnvironment`, custom `Box3` studio framing, and under-sole fill lighting for full 360° outsole inspection.
- Pre-bundled `three/examples/jsm/*` subpaths in `vite.optimizeDeps.include` to prevent `504 Outdated Optimize Dep` errors during lazy imports.
- Automatically falls back to studio photos and logs `viewer_3d_load_failed` / `captureException` to PostHog if WebGL is unavailable or fails.

### 4. End-to-End 3D Customizer → `Design code` Flow
- All 12 Wix Stores V3 products carry an optional `FREE_TEXT` modifier (`Design code`, max 20 chars), verified via an idempotent REST V3 management script.
- Recoloring any part in 3D (guest or signed-in member) immediately generates and syncs a `KIX-XXXXXX` code into the product modifier.
- Signed-in members persist designs to `SavedDesigns` with strict author-level permissions (`insert: SITE_MEMBER`, `read/update/remove: SITE_MEMBER_AUTHOR`).
- `/cart` parses `Design code` from Wix Cart V2 line items and renders it alongside the matching **proportional circular swatch**, carrying the code cleanly into Checkout and Orders.

### 5. Server-Side Security & Privacy by Design (Zero PII)
- **`auth.elevate()` strictly on the server after session verification:** `/api/orders` authenticates the caller first via `members.getCurrentMember()`, returns `401` for anonymous visitors, queries only orders owned by the caller's `memberId`/`contactId`, re-verifies ownership per record, and responds with `Cache-Control: private, no-store`.
- **Revoked Session Resilience:** Astro middleware detects revoked `wixSession` cookies (`403` / `SESSION_REVOKED`) after password resets and transparently resets the cookie so the site never gets stuck.
- **PostHog SSR Reverse Proxy (`/kx/*`):** Routes telemetry first-party, masks `$referrer`, and never transmits PII (email, name, address) or user-typed text (search queries or coupon inputs).

### 6. Hosted Checkout + Idempotent Paid-Order Backend Event (`order_paid`)
- Checkout runs on **Wix Hosted Checkout** (PCI-compliant) with callbacks returning to `/thank-you` (auto-refreshing/clearing the client cart) and `/cart` on cancellation.
- Revenue tracking (`order_paid`) runs **server-to-server** via a Wix CLI `EVENT` extension (`orders.onOrderPaymentStatusUpdated`), firing only on true transitions into `PAID`, deduplicated via PostHog `$insert_id`, using an opaque `distinct_id` (zero PII) and server-only `POSTHOG_API_KEY`.

### 7. Honest Product Copy
Even where design references included placeholder elements, no fake data was fabricated: fake review stars, unconfigured `"Free Shipping"` / `"30-day returns"` promises, and third-party gateways (Shop Pay) were intentionally omitted in favor of truthful messaging (`"Shipping: Calculated at checkout"`).

---

## 📋 Engineering Methodology (Spec-Driven · 13 Milestones)

Built without *vibe coding* using self-contained feature specs (plan → approval gate → step-by-step atomic commits → automated checks → **1440px Desktop & 390px Mobile** screenshot audits → close-out):

1. **Design System (`/design-system`)** — Centralized CSS tokens, Astro + React primitives, and live state showcase.
2. **Home Page (DTO-Matched Mocks)** — Hero carousel, category strip, new arrivals, and highlights.
3. **Auth UI (`/signin` & `/signup`)** — Split editorial layouts with client validation and error states.
4. **Wix Members & `/account`** — Live auth, Google OAuth, password recovery, and revoked-session middleware.
5. **PostHog Reverse Proxy (`/kx/*`)** — First-party SSR proxy with path validation and referrer masking.
6. **Catalog Architecture & Seed** — 12 sneakers, 11 categories, and 24 studio photos seeded into Wix Stores V3.
7. **Live Home + Product Analytics** — Swapped mocks for live Wix Stores data + typed `track()` catalog.
8. **Explore (`/shop` & `/category/[slug]`)** — Combined price, color, search, and sort filters.
9. **Product Detail Page (`/products/[slug]`)** — Gallery, color/size variants, cart actions, and recommendations.
10. **3D Media Pipeline & `ProductModels` CMS** — 12 optimized `.glb` uploads to Wix Media + CMS metadata schema.
11. **Interactive 3D Sneaker Viewer** — Lazy React Three Fiber viewer, live color sync, 360° outsole orbit, and photo fallback.
12. **3D Customizer & `SavedDesigns`** — Per-zone recoloring, proportional swatches, and member-scoped CMS persistence.
13. **Cart, Hosted Checkout, Orders & Paid Event** — `/cart`, Wix Checkout → `/thank-you`, `/api/orders`, Account Order History, and `order-paid-posthog` backend event.

---

## 📬 Contact

Built by **Daniel** — **[@DanteNero007](https://github.com/DanteNero007)**

> Interested in discussing Headless Commerce, WebGL/3D on the web, or Spec-Driven AI Engineering? Feel free to reach out!
