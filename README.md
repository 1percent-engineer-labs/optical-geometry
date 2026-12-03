# The 1% Engineer #04: Optical Geometry vs. Mathematical Geometry

> **Interactive Engineering Lab & Visual Reference** — Companion playground for Issue #04 of *The 1% Engineer* technical writing series by **Manuth Lakdiw**.

[![Live Playground](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2563eb?style=for-the-badge)](https://the-1-percent-engineer.github.io/optical-geometry))
[![Series](https://img.shields.io/badge/Series-The_1%25_Engineer_%2304-0f172a?style=for-the-badge)](https://www.linkedin.com/in/manuthlakdiw/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero_(Vanilla_HTML%2FCSS%2FJS)-16a34a?style=for-the-badge)](#architecture--tech-stack)

---

## Overview

Browsers are built on **Mathematical Geometry**. Every HTML element, SVG `viewBox`, circle, triangle, and character glyph is measured and aligned as a rectangular bounding box. Human eyes, however, judge interfaces through **Optical Geometry**—evaluating filled pixel density (**visual weight**), centers of mass, curvature continuity, and visible edges rather than invisible boxes.

This interactive playground turns the core principles and production edge cases from **Issue #04** into hands-on, DevTools-inspired simulations so frontend engineers and product designers can inspect why mathematically "centered" UI elements often look broken—and test the exact CSS and SVG fixes in real time.

* **Live Interactive Playground:** [https://the-1-percent-engineer.github.io/optical-geometry/](https://1percent-engineer-labs.github.io/optical-geometry/)
* **Read the Full Article on LinkedIn:** [https://www.linkedin.com/in/manuthlakdiw/](https://www.linkedin.com/pulse/1-engineer-04-optical-geometry-vs-mathematical-manuth-lakdiw-hdrsc)

---

## What's Inside the Playground

### Global DevTools Inspector Bar
* **Bounding Box & Laser Guide Overlay:** Toggle dashed CSS bounding boxes, triangle centroids, font sidebearing pockets, cap-height/baseline guides, and curvature graphs across all 8 labs simultaneously.
* **One-Click Reset & Code Snippets:** Reset any simulation to its default state or copy production-ready CSS and SVG snippets directly from each lab.

### The 8 Interactive Labs

| Lab | Concept | What You Can Test Live |
| :--- | :--- | :--- |
| **Lab 01** | **Optical Centering (Play Button Illusion)** | Compare `0em` box centering (`1/2` width) against a triangle's true geometric centroid (`1/3` width), proportional `translateX(0.08em)` nudges, and baked SVG `viewBox` coordinates (`M9 6 L19 12 L9 18 Z`). |
| **Lab 02** | **Visual Weight & Shape Compensation** | Measure why a `40px` circle (`7,854 px²` at `100px` scale) has `21.5%` less filled ink area than a `40px` square (`10,000 px²`) and balance circles and diamonds visually against squares. |
| **Lab 03** | **Concentric Border Radius** | Inspect a **3x magnified corner loupe** comparing equal radii (`1.41×` diagonal corner gap) vs. `Outer = Inner + Padding`, plus the negative radius clamping edge case (`max(0px, calc(...))`). |
| **Lab 04** | **Typography Overshoot (`H O S A`)** | Zoom into vector letterforms against `Cap Height (700u)` and `Baseline (0u)` laser guides to see why round and pointed letters require a `2%–3%` overshoot. |
| **Lab 05** | **Optical Margin Alignment** | Visualize how font `sidebearing` scales `4×` on a `64px` heading vs. a `16px` paragraph, test negative `em` pulls, and compare `hanging-punctuation: first` with `-0.45em` Chromium fallbacks. |
| **Lab 06** | **Vertical Text Centering (`Line-Height` vs. `Cap Height`)** | Inspect `Hgyp` font metrics alongside a live `GET STARTED` button to see how empty descender pockets push all-caps labels upward, and fix it with `translateY(0.06em)` or `text-box: trim-both cap alphabetic`. |
| **Lab 07** | **Squircles vs. Standard CSS `border-radius`** | Compare circular arcs (`G1` continuity tangent jump) against superellipse curves (`|x|ⁿ + |y|ⁿ = 1`, `G2` continuous acceleration) with a live curvature profile graph and `clip-path` shadow guidance. |
| **Lab 08** | **Horizontal vs. Vertical Stroke Thickness** | Test the Horizontal-Vertical Illusion on `4×` zoomed `+` and `H` glyphs with live calipers comparing equal `10px` bars against `8%–10%` thinner (`9px`) horizontal crossbars. |

### Pre-Ship Optical Audit Checklist
Includes an interactive 5-point verification checklist at the bottom of the lab to audit primary buttons, hero headings, nested cards, media controls, and responsive `em` tokens before shipping UI components to production.

---

## Core Formulas & Production Snippets Covered

```css
/* 1. Proportional Optical Play Icon Shift */
.play-button svg {
  transform: translateX(0.08em);
}

/* 2. Concentric Border Radius with Negative-Value Clamping */
.card {
  --outer-radius: 24px;
  --padding: 8px;
  border-radius: var(--outer-radius);
  padding: var(--padding);
}

.card-inner {
  border-radius: max(0px, calc(var(--outer-radius) - var(--padding)));
}

/* 3. Cross-Browser Hanging Punctuation */
blockquote {
  hanging-punctuation: first;
}

@supports not (hanging-punctuation: first) {
  blockquote {
    text-indent: -0.45em;
  }
}
```

---

## Architecture & Tech Stack

* **Zero External Dependencies:** Built purely with semantic HTML5, modern CSS custom properties, and vanilla JavaScript (`HTML5 Canvas 2D API` + inline `SVG`).
* **Single-File Portability:** Self-contained architecture with no build step, bundler, or framework overhead—loads instantaneously on both desktop and mobile viewports.
* **Responsive Engineering:** Fluid grid layouts and touch-friendly range controls engineered to work seamlessly from mobile screens up to wide desktop monitors.

---

## Running Locally

No package installation or build tools are required:

```bash
git clone [https://github.com/the-1-percent-engineer/optical-geometry.git](https://github.com/the-1-percent-engineer/optical-geometry.git)
cd optical-geometry
open index.html
```

---

## Author

**Manuth Lakdiw** — Full-Stack Software Engineer  
Writing *The 1% Engineer*, a deep-dive technical series exploring the engineering internals behind software architecture, frontend precision, machine learning, and production systems.

* **GitHub:** [@ManuthLakdiw](https://github.com/ManuthLakdiw)
* **LinkedIn:** [Manuth Lakdiw](https://www.linkedin.com/in/manuthlakdiw/)
