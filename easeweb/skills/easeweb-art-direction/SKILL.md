---
name: easeweb-art-direction
description: >-
  Use before writing HTML/CSS for any presentation on EaseWeb (easeweb.host) to
  establish a distinct visual identity, color palette, typography, cover art,
  and layout rhythm so each deck looks bespoke instead of repetitive boilerplate.
---

# EaseWeb Art Direction Playbook

Every presentation should have an unmistakable visual signature at thumbnail
size in a catalog or project grid. Never recycle the exact same dark-teal +
3-card bento grid across unrelated decks.

## 1. Define a Bespoke Visual System First (`shared_css`)

Before creating slides, decide 4 concrete visual variables tailored to the topic:
- **Mood & Surface**: editorial warm paper (`#f8f6f0` + ink `#141817`), crisp
  blueprint (`#071426` + cyan grid `#38bdf8`), warm studio dark (`#121110` +
  amber `#f59e0b`), high-contrast Swiss poster (`#ffffff` + vermilion `#e11d48`),
  or deep space telemetry (`#060b16` + emerald/gold).
- **One Dominant + One Accent**: 80% calm ground, 15% surface cards, 5% high-contrast
  accent reserved for focal numbers, active highlights, and CTAs.
- **Typographic Pairing**: heavy display headline (tight tracking `-0.03em`) +
  clean body + crisp monospace for metrics, badges, and code.
- **Signature Visual Motif**: bespoke inline SVG diagrams, orbital trajectories,
  isometric pipelines, terminal frames, or hand-drawn underlines — never bare
  bullet-list walls.

## 2. Cover Slide Test (Catalog Thumbnail Check)

- The first slide (or chosen `cover_slide`) must communicate **what this deck is
  and what the viewer will do** even at 320px card width without explanation.
- Compare covers of sibling decks in the same project (`preview_contact_sheet`):
  an overview, a deep-dive lesson, and a hands-on lab must be visually distinct
  at a glance (different focal illustration, silhouette, and accent palette).

## 3. Vary Layout Rhythm & Keep Persistent Anchors

Never repeat the same 3-column card row three slides in a row. Keep recurring
chrome (brand mark, step badge, or footer) locked in place across slides with
`sync_element_layout`, while alternating the focal stage:
1. Full-bleed focal diagram / SVG hero
2. Split 45/55 (narrative left, interactive artifact right)
3. Bold KPI / comparison bar chart on a shared axis
4. Annotated code / terminal lab with live `Run` button
5. Branching choice hub (`advance_mode="choice"`) or clear single-action CTA.

## 4. Real-Product UI Mockup Fidelity

When depicting app interfaces, modals, pickers, or dashboards on a slide:
- Use authentic elevation steps instead of flat grey boxes (e.g. `#0D1012`
  ground → `#171719` sheet → `#28282B` elevated pill on dark; `#F8F6F0` →
  `#FFFFFF` with hairline borders on light) and verify >= 4.5:1 text contrast.
- Prefer real interactive patterns — segmented selection pills, bottom sheets
  with grab handles, progress rings/strokes around preview cards, status badges
  — over generic wireframe rectangles.
