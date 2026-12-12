# Drafting Paper & Print Ink Design System Reference

Use these exact tokens, textures, and CSS patterns when building slides with `editorial-paper-slides`.

## 1. Color Palette (Print-Friendly, Zero Neon)

| Role / Surface | Hex | Usage |
| :--- | :--- | :--- |
| Studio Desk Backdrop | `#D9D2C5` | Outer viewport background framing the 16:9 sheet |
| Drafting Paper Stage | `#F7F3EA` | Main 16:9 slide background |
| Ivory Card Stock | `#FFFDF8` | Diagram frames, paper cards, toolbar, modals |
| Deep Charcoal Ink | `#1C1917` | Primary headings, main borders, progress bar |
| Warm Graphite | `#44403C` | Body copy and diagram subtitles |
| Pencil Gray | `#78716C` | Metadata, running footers, secondary annotations |
| Drafting Rule | `#D6CEC0` | Thin vertical/horizontal editorial dividers |
| Role / Accent: Blue (BE) | `#1D4ED8` / tint `#EFF6FF` | Backend, core architecture, primary technical ink |
| Role / Accent: Plum (FE) | `#6D28D9` / tint `#F5F3FF` | Frontend, UI, secondary lane |
| Role / Accent: Pine (Infra) | `#047857` / tint `#ECFDF5` | DevOps, Staging/Prod, success & recommended stamp |
| Warning / Red Pen | `#B91C1C` / tint `#FEF2F2` | Pain points, legacy/manual issues, rollback paths |
| Sticky Note / Highlighter | `#FEF9E2` / `#FDE68A` / `#B45309` | Sticky notes, text highlights, approval gates |

## 2. Fonts
- **Thai & Primary UI:** `IBM Plex Sans Thai` (weights 300, 400, 500, 600, 700)
- **Code, Branches, Folios:** `JetBrains Mono` (weights 400, 500, 600, 700)
- **Margin Sketch Notes (English micro-annotations):** `Caveat` (weights 600, 700)

## 3. Core Tactile CSS Primitives

```css
/* Fine Drafting Dot Grid + Subtle SVG Fractal Paper Grain */
.paper-texture {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(28, 25, 23, 0.11) 1px, transparent 1px);
  background-size: 28px 28px;
  opacity: 0.55;
  pointer-events: none;
  z-index: 0;
}

.paper-grain {
  position: absolute;
  inset: 0;
  opacity: 0.045;
  pointer-events: none;
  z-index: 1;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}

/* Solid Ink Paper Sheet with Print Offset Shadow */
.paper-sheet {
  background: #FFFDF8;
  border: 1.5px solid #292524;
  box-shadow: 4px 4px 0px #D6CEC0;
}

/* Taped Yellow Sticky Note */
.sticky-note {
  background: #FEF9E2;
  border: 1px solid #E5D49A;
  box-shadow: 3px 4px 0px rgba(120, 113, 108, 0.18);
  position: relative;
}
.sticky-note::before {
  content: '';
  position: absolute;
  top: -7px;
  left: 24px;
  width: 48px;
  height: 14px;
  background: rgba(214, 206, 192, 0.65);
  border: 1px solid rgba(120, 113, 108, 0.2);
  transform: rotate(-1.5deg);
}

/* Marker Highlighter Underline */
.highlighter {
  background: linear-gradient(180deg, transparent 56%, #FDE68A 56%, #FDE68A 92%, transparent 92%);
  padding: 0 4px;
}

/* Decision Rubber Stamp */
.rubber-stamp {
  border: 2.5px solid #047857;
  color: #047857;
  transform: rotate(-2.5deg);
  letter-spacing: 0.08em;
}

/* Lined Notebook Paper */
.notebook-lines {
  background-image: repeating-linear-gradient(
    to bottom,
    transparent 0px,
    transparent 31px,
    rgba(120, 113, 108, 0.16) 32px
  );
}

/* Pencil-to-Ink SVG Step Reveal */
[data-svg-step] {
  opacity: 0.14;
  filter: grayscale(85%);
  transition: opacity 0.45s cubic-bezier(0.22, 1, 0.36, 1), filter 0.45s ease;
}
[data-svg-step].svg-revealed,
[data-svg-step].svg-current {
  opacity: 1;
  filter: grayscale(0%);
}

/* Flowing Dashed Ink Lines */
.ink-flow {
  stroke-dasharray: 8 7;
  animation: inkDash 1.5s linear infinite;
}
@keyframes inkDash {
  from { stroke-dashoffset: 30; }
  to { stroke-dashoffset: 0; }
}
```

## 4. Mermaid.js Paper-Ink Theme Initialization

```javascript
mermaid.initialize({
  startOnLoad: false,
  theme: 'base',
  themeVariables: {
    background: '#FFFDF8',
    primaryColor: '#EFF6FF',
    primaryTextColor: '#1C1917',
    primaryBorderColor: '#1D4ED8',
    lineColor: '#44403C',
    secondaryColor: '#F5F3FF',
    tertiaryColor: '#ECFDF5',
    noteBkgColor: '#FEF9E2',
    noteBorderColor: '#B45309',
    fontFamily: 'IBM Plex Sans Thai, sans-serif'
  }
});
```
