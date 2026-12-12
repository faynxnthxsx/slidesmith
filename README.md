# SlideSmith (`editorial-paper-slides`)

An Antigravity (AGY) Skill for generating **human-crafted, anti-AI-slop interactive 16:9 single-file HTML technical presentations** styled like tactile drafting paper, architectural blueprints, and print editorial handouts—paired with a step-synced Markdown narration script.

## Repository Structure

```text
.
├── SKILL.md                        # Core Antigravity skill instructions & workflow
├── references/
│   └── design-system.md            # Drafting paper textures, print-ink palette & CSS tokens
└── examples/
    └── reference-slide.html        # Complete 10-slide interactive reference presentation
```

## Key Features
- **Anti-AI Aesthetic:** Warm drafting paper (`#F7F3EA`) with subtle paper grain and drafting dot grid, muted print-ink accents, zero neon dark mode, zero glassmorphism, zero rainbow gradient text, zero diagram emojis.
- **Editorial Layout Variety:** Mixes blueprint covers, two-page notebook spreads, whiteboard + taped sticky notes, academic horizontal-rule tables, rubber-stamped decision memos, swimlanes, and lined-notebook timelines.
- **Interactive 16:9 Single-File HTML:** Click-to-Reveal (`Space`/`→`) with pencil-to-ink SVG transitions, animated dashed ink flows, Index-Card Speaker Cues (`S`/`N`) with 10-minute timer, and live/copyable Mermaid.js modal (`M`).
- **Auto Narration Script:** Generates a matching `presentation_script.md` with pacing table, click markers, and Q&A cheat sheet.

## Installation (Antigravity / AGY CLI)

Clone into your global skills folder:

```powershell
git clone https://github.com/faynxnthxsx/slidesmith.git "$HOME\.agents\skills\editorial-paper-slides"
```

Or keep on another drive (e.g. `D:\AGY-Skills\editorial-paper-slides`) and link with a Windows Directory Junction:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\editorial-paper-slides" -Target "D:\AGY-Skills\editorial-paper-slides"
```
