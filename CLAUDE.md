# CLAUDE.md — Bangladesh 2035

## Project Overview

A single-page static website presenting Bangladesh's national strategy for economic transformation by 2035. Based on an accompanying PDF document (`Bangladesh 2035: A National Strategy for Rapid Transformation.pdf`), the site visualizes the strategy with 3D effects, animated data, and interactive sections.

**No build tools. No framework. No package manager.** Everything is in one `index.html` file.

---

## Repository Structure

```
bangladesh-2035/
├── index.html                        # Entire site: HTML + CSS + JS (847 lines)
├── Bangladesh 2035_...pdf            # Source strategy document
├── .gitignore                        # Ignores .vercel, node_modules, *.pyc
└── CLAUDE.md                         # This file
```

---

## Architecture

All code lives in `index.html`, organized in three blocks:

| Block | Lines (approx) | Contents |
|---|---|---|
| `<head>` + `<style>` | 1–435 | CSS custom properties, all component styles |
| `<body>` HTML | 436–655 | Semantic structure: nav, sections, footer |
| `<script>` | 656–845 | All JavaScript, wrapped in an IIFE |

### Sections (IDs used for navigation and search)
1. `#hero` — Headline, animated stat counters, CTA button
2. `#map` — Bangladesh SVG map, key geographic stats
3. `#economy` — Current economic snapshot cards
4. `#charts` — Animated bar/indicator charts
5. `#bottlenecks` — Eight structural challenges
6. `#comparators` — Six comparable nations (Vietnam, Korea, Singapore, etc.)
7. `#pillars` — Eight strategic pillars with tabbed content
8. `#technology` — Digital/fintech leapfrogging
9. `#financing` — $40–60B annual funding channels
10. `#timeline` — Three-phase roadmap (2026–2027, 2028–2030, 2031–2035)
11. `#risks` — Six risk cards with mitigations
12. `#conclusion` — Final targets and call to action

---

## Design System

### CSS Custom Properties (Themes)

Two themes via `[data-theme]` on `<html>`: `dark` (default) and `light`. Stored in `localStorage` under key `bd2035-theme`.

**Brand colors** (same in both themes):
- `--green: #006a4e` — Bangladesh national green
- `--red: #f42a41` — Bangladesh national red
- `--gold: #f2a900` — Accent/highlight

**Key gradients:**
- `--gradient-green: linear-gradient(135deg, #006a4e, #00a67e)`
- `--gradient-gold: linear-gradient(135deg, #f2a900, #ffd166)`
- `--gradient-red: linear-gradient(135deg, #f42a41, #ff6b6b)`

**Background tokens (dark):** `--bg: #0a0f1a`, `--bg-alt: #0d1520`, `--bg-card: #111827`

### Typography
- Body: `Inter` (Google Fonts), weights 300–900
- Headings/hero: `Playfair Display` (Google Fonts), weights 700–900
- Base size: 16px; responsive via `clamp()`

### Scroll Animation Classes
Apply to any element to animate on scroll (via `IntersectionObserver`):
- `.scroll-zoom` — scale + blur entrance
- `.scroll-fade-up` — translateY entrance
- `.scroll-slide-left` / `.scroll-slide-right` — horizontal entrance
- `.scroll-rotate-in` — 3D Y-axis rotation entrance
- `.word-reveal` (parent) + `.word` (each word span) — staggered word entrance

Add `.stagger-children` to a parent to auto-delay `.scroll-fade-up` children (up to 8, in 50ms increments).

### Component Classes
- `.tilt-card` — 3D mouse-tracking tilt (10deg max, `perspective(600px)`)
- `.glass` — glassmorphism card style
- `.section-label` — small uppercase label with green left-bar
- `.section-title` — Playfair Display heading
- `.section-desc` — muted subheading text

---

## JavaScript Conventions

The entire script is one IIFE (`(function(){ 'use strict'; ... })()`). No modules, no external JS libraries except Three.js.

**Key systems:**

| System | Description |
|---|---|
| Custom cursor | `#cursor` ring + `#cursorDot`, lag-smoothed via rAF. Hidden on touch (≤768px). |
| 3D Globe | Three.js wireframe sphere with Bangladesh gold marker, auto-rotates + mouse parallax. Only renders on desktop (>900px). |
| Progress bar | `#progressBar` width tracks scroll depth. |
| Theme toggle | `setTheme(t)` sets `data-theme` attribute + `localStorage`. |
| Counters | `.stat-number[data-target]` elements animate from 0 to target value on hero intersection. |
| IntersectionObserver | `scrollObs` — triggers `.visible` class on animated elements. `heroObs` — triggers counters. `conObs` — staggers conclusion word reveal. |
| Search | Client-side over `searchData` array (hardcoded section summaries). `Ctrl+K` / `Cmd+K` to open, `Escape` to close. |
| Pillar tabs | `#pillarTabs` click delegation; toggles `.active` on `.pillar-tab` and `.pillar-content` by `data-pillar` index. |
| Mobile nav | `#navToggleBtn` toggles `.open` on `#navLinks`. |
| Parallax floats | `.float-obj` elements offset on scroll at speeds `i * 0.02`. |

---

## Development Workflow

### Running Locally
No build step required. Open `index.html` directly in a browser, or use any static server:
```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

### Making Changes
- **CSS changes**: Edit the `<style>` block in `<head>` (lines ~11–435).
- **Content changes**: Edit the `<body>` HTML (lines ~436–655).
- **Behavior changes**: Edit the `<script>` block at the bottom (lines ~656–845).

### Style Conventions
- CSS is minified-style (minimal whitespace, declarations on one line per rule). Match this pattern when adding new styles.
- JS is written in ES5-compatible style (no arrow functions, no `const`/`let`, no template literals) to avoid any transpilation need. Match this pattern.
- Prefer `document.querySelectorAll` + `forEach` over jQuery-style helpers.

### Adding a New Section
1. Add a `<section id="new-section">` in the body with `.container` inside.
2. Open with `.section-label` and `.section-title` divs.
3. Add scroll animation classes (`scroll-fade-up`, etc.) to elements.
4. Add a nav link in `<ul class="nav-links">`.
5. Add an entry to `searchData` array in the JS block.

---

## External Dependencies

All loaded from CDN — no local copies, no lock files:

| Library | Version | Purpose |
|---|---|---|
| Three.js | r128 | 3D globe in hero section |
| Inter | via Google Fonts | Body typeface |
| Playfair Display | via Google Fonts | Heading typeface |

**No npm, no bundler.** If a CDN dependency needs updating, change the URL in `<head>` directly.

---

## Deployment

The `.gitignore` includes `.vercel`, suggesting Vercel deployment. Since the site is a single static HTML file, any static host works (Vercel, Netlify, GitHub Pages, etc.).

---

## Branch Strategy

- `master` — stable main branch
- Feature branches use the pattern `claude/<description>-<id>` for AI-assisted changes

---

## Key Constraints for AI Assistants

1. **Do not introduce a build system** — the zero-dependency, single-file nature is intentional.
2. **Do not add npm/package.json** unless explicitly requested.
3. **Match the existing CSS style** — compact, single-line rules.
4. **Match the existing JS style** — ES5, IIFE, `var` declarations.
5. **Preserve the color system** — use CSS variables, not hardcoded hex values.
6. **The PDF is the source of truth** for factual content. Do not alter statistics or claims without consulting it.
7. **Do not split into multiple files** unless explicitly requested.
