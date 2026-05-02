# Serein — Growth Engineer Assignment

## Project Context

Job interview assignment for Serein (serein.in / serein.inc). The task is to recreate a specific landing page design as a single self-contained HTML file with inline CSS and optional vanilla JS. The goal is to demonstrate front-end precision, visual judgment, and code quality.

The reference design is described in `docs/Assignment _ Serein.pdf`. The visual reference screenshot (`Screenshot_Adssignment_Serein.png`) is the source of truth — if it ever appears in the project root, treat it as the authority over all other guidance.

---

## Hard Constraints (from the assignment — never violate these)

- **One `.html` file only.** Everything lives in a single file.
- **All CSS must be inline** inside `<style>` tags in the file. No external stylesheets.
- **No build step, bundler, framework, or UI library.** No React, Vue, Tailwind CLI, Bootstrap, etc.
- **No local server required.** The file must open via `file://` directly in Chrome/Firefox.
- **Font**: Poppins via Google Fonts — weights 300, 400, 500, 600, 700, 800.
  ```
  https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap
  ```

## Design Direction: Awwwards-level + Violet Primary

Inspired by bigthought.org's editorial boldness, but warmer and more refined to match Serein's brand identity.

### Color Palette
| Token | Value | Usage |
|-------|-------|-------|
| `--violet` | `#6B4EFF` | Primary brand, CTAs, active states |
| `--violet-dark` | `#4B2EE0` | Hover states, depth |
| `--violet-light` | `#EDE9FF` | Tints, card backgrounds |
| `--cream` | `#FAF8F4` | Page background (warm off-white) |
| `--warm-grey` | `#F0EBE3` | Section alternates |
| `--near-black` | `#0A0908` | Dark sections, Pathways bg |
| `--charcoal` | `#1A1714` | Body text |
| `--amber` | `#F5A742` | CTA button accent, complementary warmth |
| `--muted` | `#9490A0` | Meta text, labels |

### Card Gradients (4 learning design cards)
1. `linear-gradient(135deg, #6B4EFF, #9B6BFF)` — violet
2. `linear-gradient(135deg, #3ECFCF, #6B4EFF)` — teal-to-violet
3. `linear-gradient(135deg, #F5A742, #FF6B6B)` — amber-to-coral
4. `linear-gradient(135deg, #2D9B6B, #3ECFCF)` — green-to-teal

### Awwwards-level Details
- **Typography**: Poppins 800 for display; `font-size: clamp(3rem, 7vw, 7rem)` on hero headline
- **Grain overlay**: subtle SVG grain texture on hero section via CSS `::before`
- **Custom cursor**: small violet filled circle replacing default cursor (CSS only, no JS needed)
- **Logo marquee**: auto-scrolling ticker of client logos (CSS animation, no JS)
- **Number counters**: GSAP CountTo on stats when scrolled into view
- **Staggered reveals**: GSAP `stagger` on card entries, section fade-ups
- **Smooth scroll**: `scroll-behavior: smooth` + GSAP ScrollTrigger for precise control

### Dev Workflow for JS
Author JS in `js/main.js` for clean code during development. Before final submission, the contents of `js/main.js` get pasted inline into a `<script>` block at the bottom of the HTML. The submitted file is always one `.html`.

---

## Deliberate Enhancement: GSAP via CDN

The user has chosen to use **GSAP (GreenSock)** loaded via CDN `<script>` tag for animations. This is a calculated risk — GSAP is an animation library, not a UI/component library, and the assignment prohibits "UI libraries." GSAP does not affect layout or structure, only motion.

**CDN to use:**
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
```

**GSAP rules:**
- Animations must be **progressive enhancement** — the page must look correct even if GSAP fails to load.
- Use ScrollTrigger for scroll-driven reveals only.
- Never use GSAP to control layout — CSS handles all layout/spacing.
- Keep JS minimal and readable. Annotate the GSAP usage in the submission comment block.

---

## Assignment: 5 Sections to Build

### 1. Fixed Navigation Bar
- Logo (left), nav links (center), language selector + CTA button (right)
- **Frosted-glass effect**: `backdrop-filter: blur(...)` with semi-transparent background
- Stays fixed at top while scrolling (`position: fixed`)

### 2. Hero Section (Two-Column)
- **Left**: Headline copy + supporting stats (e.g. 500+ orgs, 90,000+ hours)
- **Right**: Layered UI composition:
  - Dark "studio" widget at the top
  - 2×2 grid of gradient cards below it
  - Each card has its own distinct gradient background

### 3. Learning Design Section
- Row of **four individually coloured cards**
- Each card has its own distinct colour treatment

### 4. Pathways Section (Dark Background)
- Dark background with **faint grid-line texture** (CSS background-image grid)
- Layered gradient background
- **Sidebar tab list** on the left (first tab selected, others static)
- **Semi-transparent frosted detail panel** on the right:
  - Circular SVG progress indicator at **20% completion**
  - Step list with three states:
    - ✅ **Completed**: green filled marker + checkmark
    - ▶ **Next/Active**: lighter filled marker + number
    - 🔒 **Locked**: dimmed, greyed out, non-interactive

### 5. Contact + Footer
- **Contact**: pill-shaped container with email input + submit button (single row)
- **Footer**: simple row with logo, links, copyright

---

## Visual Design Spec

| Token | Value |
|-------|-------|
| Font | Poppins (300–800) |
| Palette | Warm paper-toned: off-whites, warm greys, dark near-black |
| Primary dark | ~`#1a1a1a` or `#111` |
| Background | `#faf9f6` or `#f5f3ef` (warm off-white) |
| Accent | Warm amber or muted gold for CTA button |
| Card gradients | Each card uses a distinct gradient (blues, purples, greens, oranges) |

The palette should feel warm and editorial — **not** the purple/indigo of the live serein.in site.

---

## Submission Note Format (top of HTML file)

```html
<!--
IMPLEMENTATION NOTES

Decision that wasn't obvious:
[One inference/judgment call not visible from the screenshot]

What I'd do differently with more time:
[One thing — responsiveness, a11y, animation, code structure, or visual polish]
-->
```

Keep this under 150 words.

---

## What We Are NOT Building
- Tab switching in Pathways (first tab static and selected)
- Form submission handling
- Complex scroll animations (GSAP reveals are fine; parallax/complex sequences are not)
- Backend functionality
- Pixel-perfect mobile — basic responsiveness is required and evaluated, but not a full mobile-first redesign

---

## Responsive Design Strategy

**Approach: Desktop-first.** Design is desktop (≥1280px). Scale down gracefully to tablet (768px) and phone (375px). The assignment evaluates "basic responsiveness and browser reliability" — we need solid behaviour, not a fully designed mobile experience.

### Breakpoints
```css
/* Tablet */
@media (max-width: 1024px) { ... }

/* Mobile */
@media (max-width: 768px) { ... }

/* Small mobile */
@media (max-width: 480px) { ... }
```

### Section-by-section responsive behaviour

| Section | Desktop | Tablet (≤1024px) | Mobile (≤768px) |
|---------|---------|-------------------|------------------|
| **Nav** | Horizontal, all links visible | Collapse links, keep logo + CTA | Hamburger or hide links, keep logo + CTA |
| **Hero** | Two columns (50/50 grid) | Two columns, smaller type | Single column, image below headline |
| **Hero right panel** | Layered composition, full size | Scale down in-place | Stack or hide the studio widget |
| **Learning cards** | 4-up row | 2×2 grid | Single column stack |
| **Pathways** | Sidebar (30%) + detail panel (70%) | Sidebar collapses on top, panel below | Single column, tabs scroll horizontally |
| **Contact** | Centered pill, wide | Same, narrower | Full-width pill, stacked if needed |
| **Footer** | Multi-column flex row | 2-column wrap | Single column stack |

### Key CSS patterns to use

```css
/* Hero grid: two col → one col */
.hero { display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; }
@media (max-width: 768px) { .hero { grid-template-columns: 1fr; } }

/* Cards: 4 col → 2 col → 1 col */
.cards { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1.5rem; }
@media (max-width: 1024px) { .cards { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 600px)  { .cards { grid-template-columns: 1fr; } }

/* Type scale: fluid with clamp */
.hero-headline { font-size: clamp(2.25rem, 5vw, 6rem); }
.section-title  { font-size: clamp(1.75rem, 3vw, 3rem); }

/* Nav: hide desktop links on mobile */
@media (max-width: 768px) { .nav-links { display: none; } }
```

### GSAP and mobile
- Disable GSAP animations on `prefers-reduced-motion: reduce` (accessibility + performance).
- Keep counter animations only if element is in viewport when JS runs; don't block render.

```js
if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
  // GSAP init here
}
```

---

## Development Workflow

1. Build HTML structure first — all 5 sections with semantic markup.
2. Add base CSS — layout, typography, colour, spacing (desktop).
3. Add responsive `@media` blocks per section as you go, not at the end.
4. Add component-level CSS — cards, nav glass, SVG progress, step list states.
5. Add GSAP animations — include `prefers-reduced-motion` guard.
6. Add submission comment block at the top.
7. Test `file://` in Chrome at 1440px, 1024px, 768px, and 375px viewport widths.

## File Naming

Output file: `serein-landing.html` in the project root.

---

## Reference Assets

### Scraped from serein.in
| File | Description |
|------|-------------|
| `assets/images/serein-logo-purple.webp` | Serein logo (purple on white) |
| `assets/images/hero-main.webp` | Hero image — 3 professionals with laptop/AI context |
| `assets/images/featured-killboring.webp` | Featured article image |
| `assets/images/logo-amazon.webp` | Client logo |
| `assets/images/logo-burns-mcdonnell.webp` | Client logo |
| `assets/images/logo-cartier.webp` | Client logo |
| `assets/images/logo-cocacola.webp` | Client logo |
| `assets/images/logo-coursera.webp` | Client logo |
| `assets/images/logo-dentsu.webp` | Client logo |
| `assets/images/logo-essilor.webp` | Client logo |
| `assets/images/logo-hsbc.webp` | Client logo |
| `assets/images/logo-intel.webp` | Client logo |
| `assets/images/logo-springer.png` | Client logo |

### Original assets
| File | Description |
|------|-------------|
| `assets/serein-logo.webp` | Original logo from project |
| `assets/serein-hero.png` | Hero viewport screenshot (layout reference) |
| `assets/serein-full.png` | Full-page screenshot |
| `assets/serein-section*.png` | Section screenshots |
| `assets/ref-bigthought-*.png` | bigthought.org design reference |
| `docs/Assignment _ Serein.pdf` | Full assignment brief |

### Key real content (scraped)
- **Hero headline**: "Better learning. Stronger teams. Smarter workplaces."
- **Sub-copy**: "We design engaging learning solutions that help organisations stay compliant, strengthen teamwork, and build future-ready workplaces"
- **Stats**: 500+ orgs, 90,000+ hours, 115,000+ managers, 93% completion rate, 18% turnover reduction, 35% engagement increase
- **Nav items**: Learning, Solutions, Knowledge hub, About us | EN | Try us
- **Sections**: Comply · Foster · Ignite (the 3 learning pillars)
- **Delivery methods**: E-learning, Workshops, Blended
