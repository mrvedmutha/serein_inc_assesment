# Visual diff: compare current build against reference

Take a live screenshot of `serein-landing.html` and display it side-by-side context for visual review.

## Steps

1. Open the file in Chrome if not already open:
```bash
open -a "Google Chrome" "/Users/wingsdino/Documents/Course/serein/serein-landing.html"
```

2. Wait 2 seconds for GSAP and fonts to load, then take a full-page screenshot:
   - Use `mcp__chrome-devtools__take_screenshot` with `fullPage: true`
   - Save to `assets/preview-latest.png`

3. Display both images for comparison:
   - Read `assets/preview-latest.png` (current build)
   - Read `assets/serein-full.png` (scraped reference from serein.in)

4. Provide a section-by-section visual critique:
   - Nav: frosted glass, logo position, CTA button
   - Hero: two-column layout, layered right panel
   - Cards: colour treatment, spacing
   - Pathways: dark bg texture, sidebar, frosted panel, SVG progress
   - Contact: pill shape, footer row
   - Typography: Poppins weights, hierarchy, spacing
   - Overall: warm palette adherence

List specific things that need fixing with CSS selectors or section names so they can be addressed quickly.
