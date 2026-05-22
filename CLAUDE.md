# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static portfolio website for Codou Thiendella, an Art Director based in Senegal. No build tools, frameworks, or package manager — serve directly from the filesystem.

**To preview locally:**
```bash
python3 -m http.server 8000
# or
npx serve .
```

## Architecture

Three files form the entire site:

- [index.html](index.html) — All markup, inline WebGL shaders (lines 112–289), and JavaScript logic
- [style.css](style.css) — All styling, animations, and responsive breakpoints
- [codou-portrait.png](codou-portrait.png) — Portrait used as background in the about section

## Key Technical Details

### WebGL Octopus (index.html:112–289)
The centerpiece is a full-page fixed canvas running a ray-marching GLSL shader that renders a 3D octopus (pieuvre). It runs at 60 FPS via `requestAnimationFrame`. The octopus camera depth is driven by scroll position:

```js
targetScroll = (window.scrollY / window.innerHeight) * 4.5
currentScroll += (targetScroll - currentScroll) * 0.1  // smooth lerp
```

The vertex shader is minimal; all rendering logic lives in the fragment shader using signed distance functions.

### Page Layout
- The fixed UI overlay (logo, nav, CTA) sits above the canvas on `z-index`
- A `180vh` spacer element creates scroll room before the about section appears
- The about section uses an Intersection Observer for a fade-in entry animation
- Responsive breakpoint at `900px` switches the about section from 2-column to stacked

### Color & Font Tokens (defined in style.css)
- Ivoire background: `#FFFFF0`
- Valient Red accent: `#FF2A00`
- Fonts: `Space Mono` (mono/UI), `Syne` (display headings) — loaded from Google Fonts

## Design System
Brutalist aesthetic: large viewport-unit typography (`14vw`), high contrast, monospace structure, scattered layout. When adding new sections, follow existing patterns — raw CSS, no utility classes, no CSS variables (colors are written inline or repeated).
