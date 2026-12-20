# Stencil & Thorn

Concept site by Amity Luna Studio — a fictional business, created as a studio concept piece.

A two-chair fine line studio. The signature: press and drag on the skin to pull the line along the purple stencil. Ink appears under your finger, and at 80% the full flash heals in.

## How it is built

- `index.html`: one HTML file with all CSS and JS inline. The motion libraries are inlined into the file, not loaded from a CDN: Lenis (MIT) for scrolling. The drawing runs on a plain canvas, with no other library.
- `assets/`: the photos, as optimised WebP. The hero image is preloaded and the rest are lazy-loaded.
- Fonts come from Google Fonts.
- The site respects `prefers-reduced-motion`: smooth scrolling is turned off and idle motion slows down, but it never stops.
- Published with GitHub Pages from `main`, root.

## Imagery

Imagery is stock photography from Pexels (free licence, https://www.pexels.com/license/), cropped and recompressed. Pexels photo ids: 3657570, 7005667, 8093227, 6593496, 15130381, 9676078, 7005656. The footer says "Imagery: stock/AI-assisted".
