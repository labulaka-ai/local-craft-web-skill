---
name: local-craft-web
description: Build fast, high-trust, zero-bloat static landing pages for local trades and service businesses (plumbing, HVAC, roofing, exterior, mobile mechanic, auto detailing, dental/clinic) using an architectural editorial design system with zero external CDNs, interactive SVG diagnostics, mobile tap-to-call, and verified-facts-only copy.
---

# Local Craft Web — Architectural Editorial Skill for Local Trades

Build fast, high-trust, static HTML/CSS/JS websites for local trades and service businesses. Every generated site must look like an engineered trade specification sheet — never generic purple-gradient SaaS AI slop.

## 1. Non-Negotiable Guarantees

1. **Zero External CDNs**: No Google Fonts, FontAwesome, Tailwind/Bootstrap CDNs, analytics beacons, map iframes, or hotlinked stock photography. Every page must render cleanly offline with **0 external network requests**.
2. **Strictly Relative Local Assets**: Reference only local relative files inside the project directory (`./styles.css`, `./app.js`, `./favicon.svg`). Never use root-relative `/styles.css` or absolute `https://` asset URLs so sites work identically on `file://`, GitHub Pages subdirectories, or Cloudflare Pages.
3. **Zero Fabricated Claims (Fact-Integrity Rule)**:
   - Never invent star ratings, review counts, testimonials, license numbers, bonding/insurance badges, years in business, or warranty guarantees.
   - Populate trust metrics, addresses, credentials, and service lists **strictly from verified facts supplied by the user**.
   - If a field is missing, omit that cell or fall back to neutral verified facts (Service Area, Trade Category, Direct Phone/Email).
4. **Mobile Tap-to-Call First**: Local trade customers are often standing next to a leak, broken AC, or stalled car on a phone. Keep a direct `tel:` CTA visible in the sticky header and hero at all viewport sizes.
5. **Zero-Backend Lead Capture**: Quote/booking forms must never submit to broken endpoints or fake "Message Sent!" modals. Compose a structured, copy-ready inquiry summary client-side and wire dynamic `mailto:`, `sms:`, or `https://wa.me/` handoff links.

## 2. Anti-Slop Design Rules

Reject these AI-generation cliches:
- Purple, violet, or neon cyan gradients; glassmorphic floating cards; glowing SaaS hero mockups.
- Oversized hero stock photos that shift layout or fail to load.
- Generic 3-column feature cards with emoji icons (`🔧`, `⚡`, `⭐`).
- Fake 5-star review carousels and fabricated "100% Satisfaction Guaranteed" ribbons.
- Wall-of-text paragraphs instead of scannable technical specifications.

Apply this **Architectural Editorial System** instead:
- **Typography**: System editorial serif for display headlines (`"Iowan Old Style", "Palatino Linotype", Georgia, "Times New Roman", serif`), system geometric sans for UI and body (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`), and system monospace for technical indices, eyebrows, and spec labels (`ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`).
- **Rhythm**: Alternate crisp dark blueprint frames (`--dark`) with warm stone/paper editorial surfaces (`--ground`, `--surface`, `--paper`) separated by `1px` architectural hairlines (`--line`).
- **Visual Craft**: Replace raster hero photos with crisp inline geometric SVGs (`hero-backdrop-svg` and an interactive 4-zone CAD/schematic `blueprint-svg`).

## 3. Trade-Specific Color Tokens

Pick the palette that matches the trade and define all colors as CSS custom properties in `:root`:

| Trade | `--ground` | `--surface` | `--paper` | `--dark` | `--dark-raised` | `--ink` | `--muted` | `--accent` | `--accent-hover` |
|---|---|---|---|---|---|---|---|---|---|
| **Plumbing & Drain** | `#F5F2EB` | `#EAE6DC` | `#FAF8F4` | `#111820` | `#1A2430` | `#141A21` | `#4F5A66` | `#C4632B` | `#A54F1F` |
| **HVAC / Mechanical** | `#F3F4F6` | `#E6E9EE` | `#FAFAFC` | `#12161B` | `#1B2129` | `#151920` | `#505865` | `#D45B24` | `#B24819` |
| **Roofing & Exterior** | `#F5F2EB` | `#EBE6DC` | `#FAF8F3` | `#14171A` | `#1D2227` | `#16181B` | `#525760` | `#B8472A` | `#98371E` |
| **Auto & Detailing** | `#F4F2EB` | `#EAE6DA` | `#FAF8F2` | `#101214` | `#181C22` | `#141619` | `#4B5058` | `#E25822` | `#C34414` |
| **Dental / Clinic** | `#F6F4EF` | `#EAE6DD` | `#FCFBF8` | `#12201E` | `#1B2E2B` | `#15211F` | `#4F5F5C` | `#B57B45` | `#966334` |

Shared neutral tokens:
- `--line: rgba(20, 24, 28, 0.14);` and `--line-strong: rgba(20, 24, 28, 0.28);`
- `--dark-ink: #F5F2EB;` and `--dark-muted: rgba(245, 242, 235, 0.74);`
- `--dark-line: rgba(245, 242, 235, 0.18);`
- `--accent-soft`: `rgba(<accent-rgb>, 0.14)`
- `--container: 1240px; --gutter: clamp(1.15rem, 3vw, 2.25rem); --header-h: 70px; --radius: 4px;`

## 4. Five-Band Layout Architecture

Build pages in this exact five-section sequence for clarity and conversion:

### Band 0: Sticky Utility Header (`.site-header`)
- `position: sticky; top: 0; z-index: 100; min-height: 70px;` with translucent `--dark` surface and `backdrop-filter: blur(10px)`.
- **Left**: Inline `38x38` SVG monogram mark (2-letter brand initials in Georgia serif inside an accented frame) + truncated `.brand-name` + uppercase mono `.brand-sub` (e.g., `CITY, STATE · LICENSED & INSURED` only if verified).
- **Center** (desktop `> 900px`): 3 concise anchor links (`Scope`, `Services`, `Contact`).
- **Right**: Single high-contrast `.btn-primary` CTA (`Call <phone>`, falling back to `Email Directly` or `#quote` if no phone exists).

### Band 1: Dark Architectural Hero & Verified Ledger (`.hero`)
- Background: Inline `.hero-backdrop-svg` (`viewBox="0 0 1440 620"`) with a subtle `36px` CAD grid, soft radial accent glow, and lightweight geometric trade motif (pipe junctions for plumbing, airflow wave & condenser ring for HVAC, roof gable for exterior, vehicle silhouette for auto, precision crosshairs for clinic).
- Foreground `.hero-lockup` (`max-width: 740px`):
  - Mono kicker with `8px` accent `.status-dot` + `<TRADE CATEGORY> · <LOCATION>`.
  - `<h1>` serif display headline (`clamp(2.3rem, 5.2vw, 4.1rem)`, `line-height: 1.04`, `letter-spacing: -0.02em`), calm and direct (e.g., `"Dependable plumbing care in Brookhollow, OR."`).
  - Short plain-spoken subhead (`max-width: 62ch`).
  - Action row: Primary `tel:` button + outline secondary button (`Request a Free Estimate` / `Request a Free Quotation` / `Request an Appointment`).
- Bottom **Hero Ledger** (`.hero-ledger`): 4-column responsive grid separated by subtle dark hairlines, showing up to 4 verified facts: `SERVICE AREA`, `TRADE`, and any supplied `REPUTATION`, `EXPERIENCE`, `CREDENTIALS`, `HOURS`, or `DIRECT LINE`.

### Band 2: `01 / INTERACTIVE DIAGNOSTIC` (`.blueprint-grid`)
- Asymmetric 2-column grid (`1.35fr` schematic frame / `0.95fr` inspection detail card).
- **Left (`.blueprint-frame`)**:
  - Mono title bar (`DWG 01 · <TRADE SCHEMATIC>` + `<LOCATION>`).
  - Interactive inline SVG (`viewBox="0 0 720 365"`) on a `24px` blueprint grid with **4 selectable zones** (`.bp-zone`, `data-zone="..."`, `tabindex="0"`, `role="button"`, `aria-label="..."`).
  - Synced 2x2 `.zone-tabs` button strip below the SVG so mobile and keyboard users can switch zones effortlessly (`aria-pressed="true|false"`).
- **Right (`.diagnostic-card`, `aria-live="polite"`)**:
  - Displays `ZONE 0X / 04`, accent pill badge, zone heading, plain-language summary, 3 concrete diagnostic checks, and a button (`Discuss This Scope`) that links to `#quote` and prefills the active topic.

### Band 3: `02 / SERVICE SCOPE & VERIFIED PROFILE` (`.section-surface`)
- **Indexed Service Ledger** (`<ol class="service-list">`): 4–6 clean rows (`48px` mono index `01`..`06`, `<h3>` service name, right-aligned `Request scope` anchor with `data-prefill-service="..."`).
- **Service Hygiene Filter**: Never put slogans, phone numbers, email addresses, `"Welcome"`, `"About Us"`, `"Call Now!"`, or `"Testimonials"` into the service list. Keep every row an actionable work scope.
- **Verified Facts Strip** (`.facts-grid`): `repeat(auto-fit, minmax(240px, 1fr))` cards showing verified operational notes, service base/address, credentials, or direct contact channels.

### Band 4: `03 / DIRECT DISPATCH & QUOTE COMPOSER` (`.dispatch-grid`)
- **Left**: Eyebrow, heading, brief guidance, and dark `.direct-card` displaying the large serif `tel:` number plus regional direct links (WhatsApp where standard, `mailto:`, verified social profile).
- **Right (`.quote-panel`)**:
  - **Triage Pills** (`.pill-group`): 4–5 one-tap service topic buttons (`aria-pressed`) that immediately populate `#quote-issue`.
  - **Minimal Form**: Selected Service (`#quote-issue`), Your Name (`#quote-name`), Callback Number (`#quote-phone`), Brief Notes (`#quote-notes`).
  - **Client-Side Composer**: Submitting generates a clean plain-text dispatch brief inside `<pre id="draft-output" class="draft-box" aria-live="polite">`, updates `mailto:` / `wa.me` / `sms:` `href` query params dynamically, and provides a `Copy Message` button via `navigator.clipboard.writeText`.

### Band 5: Grounded Footer (`.site-footer`)
- Compact dark footer with business name, service area, and direct service note. No bloated 4-column sitemap links on a single-page local trade site.

## 5. Localization & Contact Formatting

Adapt phrasing, phone formatting, and messaging channels to the business country:

| Region | Currency | Quote CTA Phrasing | Dial Prefix | Preferred Direct Msg |
|---|---|---|---|---|
| **US / CA** | `$` / `C$` | Request a Free Estimate | `+1` | Phone / SMS |
| **UK / IE** | `£` / `€` | Request a Free Quotation | `+44` / `+353` | Phone / WhatsApp |
| **AU / NZ** | `A$` / `NZ$` | Request a Free Quote | `+61` / `+64` | Phone / WhatsApp |

- Normalize `tel:` links to E.164 format (e.g., `(555) 014-8820` → `tel:+15550148820`).
- Only generate `https://wa.me/<digits>` links when the user supplies a WhatsApp number or a verified mobile number in WhatsApp-first regions (`UK`, `AU`, `NZ`, `IE`).
- Embed valid `<script type="application/ld+json">` using the matching Schema.org type (`Plumber`, `HVACBusiness`, `HomeAndConstructionBusiness`, `AutoRepair`, `MedicalClinic`) populated **only** with verified fields.

## 6. Responsive & Accessibility Contract

Enforce these CSS rules on every build:
- `body { overflow-x: clip; }` (never `overflow-x: hidden` on `html/body` if it breaks sticky headers).
- `.section { scroll-margin-top: calc(var(--header-h) + 0.5rem); }` so anchor jumps clear the sticky header.
- Include `.skip-link` to `#main`, semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<footer>`), `:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }`, and keyboard (`Enter` / `Space`) activation on every `.bp-zone` SVG element.
- **Tablet / Small Desktop (`@media (max-width: 900px)`)**:
  - Hide `.site-nav` (keep brand + primary header `tel:` CTA visible).
  - Collapse `.section-head`, `.blueprint-grid`, and `.dispatch-grid` to `1fr`.
  - Switch `.ledger-cell` borders from vertical right dividers to horizontal bottom dividers.
- **Mobile (`@media (max-width: 560px)`)**:
  - Collapse `.form-grid` and `.zone-tabs` to `1fr`.
  - Stack `.service-row` action links cleanly under the service title (`grid-template-columns: 36px minmax(0, 1fr)`).
  - Cap `.brand-name { max-width: 155px; }` and compact `.header-cta` padding so the sticky header never overflows `390px` viewports.

## 7. File Deliverables & Verification Checklist

Generate a self-contained static directory:
```text
<site-dir>/
├── index.html      # Semantic HTML5 + inline SVGs + JSON-LD
├── styles.css      # Full editorial design tokens + responsive layout
├── app.js          # Zone switcher, triage pills, scope prefill, draft composer
└── favicon.svg     # Matching monogram SVG icon
```

Before delivering, verify every site against this checklist (ideally via headless Playwright against a local static HTTP server):
1. **Zero Console & Page Errors**: `0` console errors, `0` uncaught exceptions.
2. **Zero External / Failed Requests**: Every resource returns HTTP `200` from localhost; `0` external CDN calls.
3. **Zero Horizontal Overflow**: `document.documentElement.scrollWidth <= window.innerWidth` at both **Desktop (`1440x900`)** and **Mobile (`390x844`)**.
4. **Interactive Checks**:
   - Clicking a blueprint SVG zone or `.zone-tab` updates `#diag-code`, `#diag-badge`, `#diag-title`, `#diag-summary`, and `#diag-checks`.
   - Clicking a service row's `Request scope` link or a triage pill updates `#quote-issue`.
   - Submitting `#quote-form` renders a formatted inquiry brief inside `#draft-output` and updates `mailto:` / messaging links without page reload.
5. **Fact & Privacy Audit**: Confirm no placeholder `"Lorem ipsum"`, no fabricated reviews/licenses, and no unintended personal data remain in the output.
