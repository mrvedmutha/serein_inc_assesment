# Validate submission against assignment requirements

Check `serein-landing.html` against every hard requirement in the assignment brief. Report PASS/FAIL for each item.

Run these checks in order:

## 1. File structure
- Confirm only one `.html` file exists in the project root (not counting this check itself)
- Confirm no linked external `.css` files (only `<style>` tags allowed)
- Confirm no linked external `.js` files except the allowed GSAP CDN and Google Fonts

```bash
ls /Users/wingsdino/Documents/Course/serein/*.html
grep -n '<link.*\.css' /Users/wingsdino/Documents/Course/serein/serein-landing.html
grep -n '<script src' /Users/wingsdino/Documents/Course/serein/serein-landing.html
```

## 2. Font check
- Confirm Poppins is imported from Google Fonts
- Confirm weights 300, 400, 500, 600, 700, 800 are all included

```bash
grep -n 'Poppins' /Users/wingsdino/Documents/Course/serein/serein-landing.html | head -5
grep -n 'fonts.googleapis' /Users/wingsdino/Documents/Course/serein/serein-landing.html
```

## 3. Section presence
Grep for the presence of key elements:
- Fixed nav with `position: fixed` or `position:fixed`
- `backdrop-filter` (frosted glass)
- SVG with a circle element (progress indicator)
- A step list with completed/active/locked states
- Pill-shaped contact form
- Footer

```bash
grep -c 'position.*fixed\|position:fixed' /Users/wingsdino/Documents/Course/serein/serein-landing.html
grep -c 'backdrop-filter' /Users/wingsdino/Documents/Course/serein/serein-landing.html
grep -c '<circle' /Users/wingsdino/Documents/Course/serein/serein-landing.html
grep -c 'checkmark\|completed\|locked' /Users/wingsdino/Documents/Course/serein/serein-landing.html
```

## 4. Submission note
- Confirm the `IMPLEMENTATION NOTES` comment block is at the top of the file
- Confirm it includes both required sections

```bash
head -20 /Users/wingsdino/Documents/Course/serein/serein-landing.html
```

## 5. Responsive design check
- Confirm at least one `@media` block exists
- Confirm the hero grid collapses (check for `grid-template-columns: 1fr` in a media query)
- Confirm `clamp(` is used for font sizes (fluid typography)
- Confirm `prefers-reduced-motion` guard on GSAP

```bash
grep -c '@media' /Users/wingsdino/Documents/Course/serein/serein-landing.html
grep -c 'clamp(' /Users/wingsdino/Documents/Course/serein/serein-landing.html
grep -c 'prefers-reduced-motion' /Users/wingsdino/Documents/Course/serein/serein-landing.html
```

## 6. File size sanity
- Report file size (should be under 500KB for a single HTML file)

```bash
wc -c /Users/wingsdino/Documents/Course/serein/serein-landing.html
wc -l /Users/wingsdino/Documents/Course/serein/serein-landing.html
```

After all checks, produce a summary table: ✅ PASS / ❌ FAIL / ⚠️ WARN for each requirement.
