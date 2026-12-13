# Local Craft Web — Agent Skill for Zero-Bloat Local Business Websites

**Stop shipping purple-gradient AI slop and CDN bloat for real-world local trades.**

`local-craft-web` is a drop-in Agent Skill (`SKILL.md`) for **Claude Code**, **OpenAI Codex**, **Cursor**, and **Antigravity**. It teaches coding agents to build fast, high-trust, architectural editorial landing pages for local service businesses — plumbers, HVAC technicians, roofers, mobile mechanics, auto detailers, and local clinics — using strictly local static files and **zero external CDNs**.

---

## Why Most AI-Generated Local Business Sites Fail

Ask an unguided coding agent to build a plumber or HVAC website and you usually get:
- Generic purple/indigo SaaS gradients, floating blur blobs, and emoji feature cards.
- 2–4 MB of external bloat: Google Fonts, Tailwind/Bootstrap CDNs, icon kits, and broken stock photos.
- Fabricated 5-star reviews, invented license numbers, and fake "100% Satisfaction Guaranteed" badges.
- Buried phone numbers on mobile and contact forms wired to nowhere.

**Local Craft Web replaces all of that with engineered restraint:**
- **Zero External CDNs**: System editorial serif + geometric sans + monospace typography and inline CAD-style SVG schematics. **0 external network requests**, instant first paint, works offline or on any static host.
- **Strictly Relative Assets**: `./styles.css`, `./app.js`, and `./favicon.svg` — deployable to any subdirectory on GitHub Pages, Cloudflare Pages, or Netlify without path rewrites.
- **Interactive Trade Diagnostic Blueprint**: A clickable, keyboard-accessible 4-zone inline SVG cutaway synced with an inspection checklist that prefills the customer's quote scope.
- **Verified-Facts-Only Guardrails**: Never fabricates star ratings, review counts, licenses, or testimonials; outputs clean Schema.org JSON-LD backed only by supplied business facts.
- **Mobile Tap-to-Call & Zero-Backend Quote Composer**: Persistent sticky `tel:` CTA, localized E.164 dialing (`US / UK / AU / CA / NZ / IE`), one-tap triage pills, and client-side inquiry drafting wired to `sms:`, `mailto:`, or `wa.me`.

---

## Reference Preview (`templates/reference-blueprint.html`)

Rendered from the included 100% fictitious demo (`Oakridge Plumbing & Heating · Demo Trade Co.`) and verified in headless Playwright with **0 console errors**, **0 failed/external requests**, and **0 horizontal overflow**.

<table>
  <tr>
    <th width="68%">Desktop · 1440×900</th>
    <th width="32%">Mobile · 390×844</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="./assets/preview-desktop.png" alt="Desktop 1440x900 preview of Local Craft Web reference blueprint" />
    </td>
    <td valign="top">
      <img src="./assets/preview-mobile.png" alt="Mobile 390x844 preview of Local Craft Web reference blueprint" />
    </td>
  </tr>
</table>

Try the live reference blueprint locally (no build step required):

```bash
cd templates
python3 -m http.server 8080
# Open http://127.0.0.1:8080/reference-blueprint.html
```

---

## Quick Install

Drop `SKILL.md` into your coding agent's skills directory:

### Claude Code
```bash
mkdir -p .claude/skills/local-craft-web
cp SKILL.md .claude/skills/local-craft-web/SKILL.md
```

### OpenAI Codex / Universal `.agents` Skills
```bash
mkdir -p .agents/skills/local-craft-web
cp SKILL.md .agents/skills/local-craft-web/SKILL.md
```

### Antigravity
```bash
mkdir -p ~/.gemini/skills/local-craft-web
cp SKILL.md ~/.gemini/skills/local-craft-web/SKILL.md
```

### Cursor
Copy `SKILL.md` into `.cursor/rules/local-craft-web.md` (or reference it directly in your workspace context).

---

## Example Prompt

Once installed, give your agent **only verified business facts**:

```text
Use the local-craft-web skill to build a static landing page in ./site/ for:
- Business: Northside Mechanical Heating & Cooling
- Trade: HVAC / Mechanical
- Location: Portland, OR (US)
- Phone: (555) 018-4410
- Email: dispatch@example.com
- Hours: Mon–Sat 7:00 AM – 6:00 PM
- Verified Services: AC Repair & Diagnostics, Furnace Troubleshooting, Heat Pump Service, Ductwork & Airflow Balancing
- Credentials: None supplied (do not invent any license numbers or ratings)
```

---

## Included Trades & Design Tokens

`SKILL.md` includes calibrated color tokens, layout specs, and localization defaults for five local service verticals:
1. **Plumbing & Drain** — Warm stone ground + slate dark frame + copper terracotta accent
2. **HVAC / Mechanical** — Cool architectural paper + charcoal frame + thermal orange accent
3. **Roofing, Tree & Exterior** — Natural linen ground + iron slate frame + brick-oxide accent
4. **Mobile Mechanic & Auto Detailing** — Shop-manual neutral + carbon black + signal orange accent
5. **Dental, MedSpa & Physio Clinic** — Calm warm ivory + deep spruce frame + muted brass accent

---

## Package Structure

```text
local-craft-web-skill/
├── SKILL.md                            # Self-contained Agent Skill specification (<200 lines)
├── README.md                           # Documentation, install guide, and preview benchmarks
├── LICENSE                             # MIT License
├── templates/
│   ├── reference-blueprint.html        # Fictitious zero-CDN reference showcase
│   ├── styles.css                      # Architectural editorial CSS design system
│   ├── app.js                          # Interactive SVG zones, triage pills & draft composer
│   └── favicon.svg                     # Matching monogram SVG icon
└── assets/
    ├── preview-desktop.png             # Verified 1440×900 desktop capture
    └── preview-mobile.png              # Verified 390×844 mobile capture
```

---

## Verification Benchmark

| Check | Desktop (1440×900) | Mobile (390×844) |
|---|---|---|
| HTTP Status | `200 OK` | `200 OK` |
| External CDN Requests | `0` | `0` |
| Console / Page Errors | `0` | `0` |
| Horizontal Overflow | `0 px` (`1440 / 1440`) | `0 px` (`390 / 390`) |
| Interactive Blueprint & Quote Draft | Verified | Verified |

---

## Need Ready-Made Multi-Trade Templates or a Custom Build?

Explore live demos and local-craft web work at **[huitu.duckdns.org](https://huitu.duckdns.org/)**.

- **$29 Multi-Trade Pack** — All 5 production-tuned industry blueprints (Plumbing, HVAC, Roofing/Exterior, Auto Care & Detailing, Dental/Clinic) with localized `US / UK / AU / CA / NZ / IE` variants and automated static Playwright audit scripts.
- **$299 Custom Build & Deployment** — A tailored, verified, zero-bloat site built, audited, and deployed for your local business or client.

For pack access or custom build inquiries, email **[labulaka.ai@gmail.com](mailto:labulaka.ai@gmail.com)**.

---

Released under the [MIT License](./LICENSE).
