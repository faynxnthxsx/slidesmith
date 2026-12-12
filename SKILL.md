---
name: editorial-paper-slides
description: >-
  Create human-crafted, anti-AI-slop interactive 16:9 single-file HTML technical
  presentations styled like tactile drafting paper, architectural blueprints, and
  print editorial handouts—complete with pencil-to-ink click-to-reveal animations,
  custom animated SVG diagrams, live/copyable Mermaid.js diagrams, index-card
  speaker cues, and a matching Thai/English Markdown narration script. Use whenever
  the user asks for technical slides, architecture briefings, engineering decks,
  paper-style presentations, or non-AI-looking HTML slides.
---

# Editorial Paper Technical Slides (`editorial-paper-slides`)

Create interactive single-file HTML presentations (`presentation.html`) paired with a step-synced presenter script (`presentation_script.md`) that look like a real senior engineer and editorial designer crafted them on tactile drafting paper—**never** like generic AI-generated dark-mode SaaS slides.

## Strict Anti-AI Aesthetic Rules (Non-Negotiable)

Never use any of these AI-generated design clichés:
- **NO** dark-mode neon backgrounds (`#060913`, blurred glowing orbs, `ambient-orb`, radial neon meshes).
- **NO** glassmorphism (`backdrop-filter: blur(...)` translucent neon cards) or SVG glow filters (`feGaussianBlur` neon halos).
- **NO** rainbow gradient text (`bg-gradient-to-r ... bg-clip-text text-transparent`).
- **NO** emojis inside slide headings, diagram nodes, or badges (`🚀`, `🤖`, `🛡️`, `⚡`, `💥`, `🚩`). Use clean technical typography, numbered stamps (`01`, `02`), and crisp line icons/sketches instead.
- **NO** repeating the exact same 3-box or 4-box Bento grid on every slide.

Instead, follow the **Drafting Paper & Print Ink Design System** in [design-system.md](./references/design-system.md):
- Warm cotton drafting paper (`#F7F3EA`) with subtle SVG fractal paper grain + faint drafting dot grid on a warm stone desk backdrop (`#D9D2C5`).
- Crisp charcoal ink (`#1C1917`), solid ink borders, flat ivory card stock (`#FFFDF8`), offset print shadows, highlighter-marker underlines, pinned sticky notes, and rubber stamps.
- Muted print-ink role/category accents (e.g., Blueprint Cobalt `#1D4ED8`, Editorial Plum `#6D28D9`, Forest Pine `#047857`, Red Pen `#B91C1C`, Warm Ochre `#B45309`).
- Reference working implementation: [reference-slide.html](./examples/reference-slide.html).

## Workflow Steps

### 1. Structure the Narrative (8–10 Slides, ~10 Minutes)
- Follow **1 slide = 1 clear key point** with clean visual breathing room.
- Assign a **distinct editorial layout** to each slide so no two adjacent slides look templated:
  - **Cover:** Editorial Tech Briefing sheet + architectural blueprint sketch + agenda strip.
  - **Core Process / Pipeline:** Full-width schematic diagram on top + unboxed vertical-ruled columns below (`border-r`, no repetitive boxes).
  - **Before vs After / Comparison:** Two-page open notebook spread (tinted aged paper + red pen marks on left vs crisp ivory blueprint on right) + ruled typographic KPI strip.
  - **Problem / Use Case Analysis:** Whiteboard topology sketch on left + taped yellow sticky notes (`sticky-note`) on right.
  - **Options Comparison:** Technical railroad/O'Reilly-style mini diagrams + horizontal-rule academic print table.
  - **Decision / Recommendation:** Decision memo header with angled rubber stamp (`rubber-stamp`) + promotion flow + 3 unboxed numbered pillars.
  - **Multi-Role Workflow:** Full-width engineering swimlane blueprint with color-coded role tabs.
  - **Deep Dive / Contract / Infra:** Asymmetric split with folded-corner spec sheet, drawn database cylinders, and red-pen dashed rollback loops.
  - **Roadmap / Closing:** Lined notebook timeline (`notebook-lines`) + large typographic KPI bar + minimal dark-ink Q&A colophon.

### 2. Build the Single-File Interactive HTML (`presentation.html`)
Use CDN Tailwind CSS, GSAP 3, Lucide Icons, Mermaid.js (configured with `theme: 'base'` paper-ink variables), and Google Fonts (`IBM Plex Sans Thai`, `JetBrains Mono`, `Caveat`):
- **Fixed 16:9 Stage (`1600x900`)** auto-scaled cleanly via JS `transform: scale(...)` so layout never clips or overflows on any screen or `F11` fullscreen.
- **Global Shared `<svg id="global-svg-defs">`** placed once at the top of `<body>` containing all arrowheads and diagonal hatch patterns so `url(#...)` works across every slide without duplicate IDs.
- **Pencil-to-Ink Step-by-Step Reveal (`Click-to-Reveal`):**
  - Each content slide declares `data-steps="N"`.
  - HTML elements use `data-step="1..N"` animated smoothly via GSAP.
  - SVG diagram groups use `data-svg-step="1..N"`, transitioning from faint gray pencil draft (`opacity: 0.14; filter: grayscale(85%)`) to full bold ink (`opacity: 1; filter: grayscale(0%)`).
  - Animate diagram flows with crisp dashed ink paths (`stroke-dashoffset` keyframes) and solid moving commit/packet dots (`<animateMotion>`).
- **Thai SVG Typography Safety:** Always give Thai SVG text generous vertical padding inside boxes (box height >= 68px for 2 lines) so Thai tone marks (`วรรณยุกต์`) never clip.
- **Presenter Controls:**
  - `Space` / `→` / slide click: Next step or next slide.
  - `←`: Previous step or previous slide.
  - `Shift` + `→` / `←`: Jump slides immediately.
  - `S` or `N`: Toggle the **Index-Card Speaker Cues Drawer** (red top border, 2–3 concise lines + clickable 10-minute timer; positioned cleanly above the hover dock so buttons never overlap).
  - `M`: Open the **Mermaid.js Print Sheet Modal** showing live-rendered Mermaid diagrams + 1-click Copy Mermaid Code. Ensure all Mermaid node labels with special characters (`/`, `<`, `>`, `(`, `)`, `:`, Thai punctuation) are wrapped in double quotes (`["..."]`, `{"..."}`, `(("..."))`) and use `<br/>` for line breaks.
  - `A`: Reveal all steps on current slide.
  - `F` / `F11`: Fullscreen toggle.
  - Auto-hide bottom paper toolbar dock on hover + minimal editorial page folio (`03 / 10`) top-right + ink progress bar at bottom edge.

### 3. Generate the Matching Narration Script (`presentation_script.md`)
Always create a companion Markdown script synced 1:1 with the slides:
- **10-Minute Pacing Table** (Slide #, Title, Step Count, Target Time, Cumulative Time).
- **Slide-by-Slide Spoken Script** written in natural senior-engineer spoken language with explicit click markers (`[กด Space → สเต็ป 1]`, `[กด Space → สเต็ป 2]`, ...) matching `data-steps` in the HTML, plus 1-line Quick Cues.
- **Q&A Cheat Sheet** covering 3–5 likely technical questions from mentors/managers with concise, grounded answers.

### 4. Validate Before Delivering
Run a PowerShell/Node validation check on the generated HTML file to confirm:
1. Slide count matches intended deck length and every `data-slide` has matching `SPEAKER_CUES` and `MERMAID_DIAGRAMS`.
2. Zero duplicate `id` attributes and zero broken `url(#...)` or `href="#..."` references.
3. Zero forbidden AI-slop tokens (`ambient-orb`, `feGaussianBlur`, `bg-clip-text`, `glow-`).
4. Inline `<script>` passes `node --check` with exit code `0`.

```powershell
$html = Get-Content -Path 'presentation.html' -Raw -Encoding UTF8
$ids = @{}; $dups = @()
[regex]::Matches($html, '\bid="([^"]+)"') | ForEach-Object {
  $id = $_.Groups[1].Value; if ($ids.ContainsKey($id)) { $dups += $id } else { $ids[$id] = $true }
}
$missing = @([regex]::Matches($html, '(?:url\(#|href="#)([A-Za-z0-9_-]+)') | ForEach-Object { $_.Groups[1].Value } | Where-Object { -not $ids.ContainsKey($_) })
Write-Output "IDs: $($ids.Count) | Dups: $($dups.Count) | MissingRefs: $($missing.Count)"
```
