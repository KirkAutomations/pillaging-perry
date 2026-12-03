# QA Evidence

**Run:** December 3, 2026  
**Browser:** Microsoft Edge via Playwright Core 1.65.2  
**Command:** `npm run qa`

## Automated checks

- HTML parsed successfully with Python `html.parser`.
- Inline JavaScript passed `node --check`.
- 9 local anchor references checked; 0 missing targets.
- Desktop viewport: 1440 × 1000.
  - `scrollWidth`: 1440
  - `clientWidth`: 1440
  - Horizontal overflow: false
  - Console errors: 0
  - Page errors: 0
- Mobile viewport: 390 × 844.
  - `scrollWidth`: 390
  - `clientWidth`: 390
  - Horizontal overflow: false
  - Console errors: 0
  - Page errors: 0
- Semantic landmarks confirmed: `nav`, `main`, and `footer`.
- Navigation menu button has an accessible label and synchronized `aria-expanded` state.
- Reduced-motion preference disables animated reveals and smooth scrolling.
- All decorative/source icons are inline SVG; no emoji or external image assets are used.

## Visual evidence

- `qa/desktop.png` — full-page desktop capture.
- `qa/mobile.png` — full-page mobile capture.
- `qa/results.json` — machine-readable browser results.

The initial run detected pseudo-element overflow from the hero artwork at both viewport widths. The root overflow behavior was corrected with `overflow-x: clip`; the second run verified exact viewport-width layout on desktop and mobile.
