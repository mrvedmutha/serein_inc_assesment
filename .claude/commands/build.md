# Build the landing page from scratch

Create `serein-landing.html` following the assignment spec and CLAUDE.md guidelines.

## Order of operations

1. **Read CLAUDE.md** to refresh constraints and section specs before writing a single line.

2. **Scaffold HTML structure** — all 5 sections with semantic tags (`<nav>`, `<section>`, `<footer>`), no styling yet. Confirm structure looks right before adding CSS.

3. **Base CSS** inside `<style>` tag (desktop-first, breakpoints added per-section as you go):
   - CSS custom properties for the warm palette (off-whites, warm greys, near-black)
   - Poppins font import
   - Reset/base: `box-sizing: border-box`, `margin: 0`, `line-height`
   - Typography scale

4. **Section CSS** — work top to bottom:
   - Nav: `position: fixed`, `backdrop-filter: blur(12px)`, semi-transparent bg
   - Hero: two-column grid, right panel layered composition (studio widget + 2×2 card grid)
   - Learning design: 4-card row with distinct colour treatments
   - Pathways: dark bg + CSS grid-line texture (`background-image: linear-gradient`), sidebar tabs, frosted detail panel, SVG circle progress at 20%, step list 3 states
   - Contact: pill container (`border-radius: 9999px`), email input + button in one row
   - Footer: simple flex row

5. **Responsive `@media` blocks** — add these as each section is built, not at the end. Key breakpoints: 1024px (tablet), 768px (mobile), 480px (small). Hero goes 2-col → 1-col. Cards go 4-col → 2-col → 1-col. Nav links hide on mobile. Pathways sidebar stacks on mobile.

6. **GSAP animations** (last, after layout is pixel-perfect):
   - Load GSAP + ScrollTrigger via CDN
   - Fade + slide-up on section entry
   - Stagger card reveals in the learning section
   - Counter animation on hero stats (500+, 90,000+, 115,000+)
   - All animations must be progressive enhancement (page correct without JS)

6. **Submission comment block** at the very top of the file (before `<!DOCTYPE html>`).

7. **Validate**: run `/validate` command to check all requirements.

8. **Preview**: run `/preview` command and do a visual review.

## Key implementation details to get right

- SVG circle progress: `stroke-dasharray` + `stroke-dashoffset` for 20% fill. Circle circumference = `2 * π * r`. For r=45: `≈ 282.7`. 20% = dashoffset of `226.2`.
- Grid-line texture in Pathways: `background-image: linear-gradient(rgba(255,255,255,0.05) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.05) 1px, transparent 1px); background-size: 40px 40px;`
- Frosted glass: `background: rgba(255,255,255,0.08); backdrop-filter: blur(16px); border: 1px solid rgba(255,255,255,0.12);`
- Step list locked state: `opacity: 0.35; pointer-events: none; filter: grayscale(1);`
