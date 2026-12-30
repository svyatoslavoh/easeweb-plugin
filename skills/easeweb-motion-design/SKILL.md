---
name: easeweb-motion-design
description: >-
  Use when designing custom HTML/CSS + SVG slides, visual identity, and zero-JS
  motion choreography on EaseWeb (easeweb.host): bespoke shared_css token systems,
  composition rules, data-anim / data-accent / cursor-click / count-up / ring
  meters, cross-slide sync_element_layout, and visual QA.
---

# EaseWeb HTML/CSS & Motion Design Playbook

Treat every presentation as bespoke visual communication, not a generic slide
template dump. Build a cohesive, original art direction matched to the user's
subject matter, industry, and personal taste.

## Editable motion on the canvas

When the author wants to drag individual objects, prefer native blocks. Estimate the number of blocks
and repeated assets before writing. Prototype one group and inspect a short interval first.
Give the cart parts the same group and anim.keyframes [{"ms":28200},{"ms":31800,"dx":480}].
A separate strike can use {"accent":"strike","delay":34100}. The first and last poses persist.
Set from_ms and until_ms for temporary inserts. Add fade_in_ms / fade_out_ms and optional exit
(fade, fade-up, fade-down, fade-left, fade-right, zoom-out) instead of 4-frame opacity keyframes.
Use slide-level group_anims (e.g. {"cart": {"from_ms":1000,"until_ms":9000,"keyframes":[...],"pivot":"group"}})
to animate all blocks in a group around one shared center without duplicating keyframes.
Set poster_ms on animated slides so catalog covers, PDF and static contact sheets render a clean peak frame.
Use native type="svg" blocks for crisp inline vector diagrams (sanitized, 0 extra image uploads) and
line style="spring" | "wave" (with amp, cycles) alongside bind_start/bind_end for physics springs and waves.
Slide bg and block fill accept safe CSS gradients (linear-gradient / radial-gradient / conic-gradient),
and blocks accept blend (e.g. screen, lighten, multiply) for glowing sprites on dark backgrounds.
For narration, add sync to anim or an individual
frame, for example {"word":"mass","occurrence":2,"offset":-100}. Check exact and stale separately.
Keep fallback times ordered and resolve missing words before publishing. Report estimated timing as such.
Set the same anim.stagger_ms on group members for a cascade in layer order. For a moving connector,
assign a unique anchor_id to each target and use bind_start and bind_end on the line.
After a full get_slide pass its version as since_version on the next unfiltered read. Merge returned
objects by ID, apply deleted_ids, removed_fields and optional order, then retain the new version.
On version_unavailable fetch the full slide. For a narrated MP4 set video=true on preview_timeline
with range_ms spanning up to 10 seconds. Fetch video_url within 30 minutes as the same user.
Read get_slide with group, start_ms and end_ms to inspect motion. A partial response omits other blocks.
Patch only the changed IDs with edit_blocks and the full slide version. Review preview_timeline with
range_ms [28000,34500]. Avoid rendering a series of image blocks for each frame of one movement.

## 1. Establish a Custom Visual System in `shared_css`

Before writing slide HTML, define a tight token set in `shared_css`:
- **60 / 30 / 10 color ratio**: 60% canvas background (`--bg`), 30% elevated
  surfaces & borders (`--surface`, `--border`), 10% vivid accent (`--accent`)
  plus a semantic secondary (`--accent-2`) for contrast.
- **Typography scale**:
  - `16:9` (`1280x720`): display `46–64px`, section title `34–44px`, body
    `20–24px`, micro-label `13–15px` uppercase tracked.
  - `9:16` (`720x1280`): display `46–58px`, card title `28–34px`, body
    `22–26px`, caption/badge `15–18px`.
- **Breathing room**: target 35–45% open whitespace. Every slide fits its exact
  canvas (`100% x 100%`, `overflow: hidden`) with zero scrollbars and zero text
  clipping.
- **Visual variety**: never repeat the exact same card grid on 3+ consecutive
  slides. Mix full-bleed typographic statements, bespoke inline SVG diagrams,
  annotated UI/terminal mockups, split comparisons, and big metric callouts.

## 2. EaseWeb Zero-JS Motion Grammar

Slide HTML runs in a strict no-script sandbox; all motion is declared via HTML
attributes and pure CSS so it works identically in the viewer, timeline scrubber,
and 60fps headless video export:

- **Entrances (`data-anim`)**:
  - Clean: `fade-up`, `fade-in`, `zoom-in`, `slide-left`, `slide-right`, `pop`
  - Expressive: `spotlight` (enters from canvas center into slot), `spot-in`,
    `spring-pop`, `stamp`, `paper-drop`, `toss-in`, `unfold`
  - Technical / SVG: `draw-path` (SVG stroke reveal), `metric-flash`
  - Camera (`data-cam`): `focus-to-wide`, `wide-to-focus`, `pan-left`,
    `pan-right`, `zoom-in`, `zoom-out`
  - Ambient loops (`data-ambient`): `float`, `pulse`, `wiggle`, `flow-dash`,
    `ring-pulse`
  - Interactive demo: `cursor-click` (moves pointer in, clicks with automatic
    blue `.ew-click-ripple`)
- **Timing controls**:
  - `data-delay="650"` (milliseconds from slide start — align with narration!)
  - `data-dur="700"` (duration in ms)
  - `data-step="1"` (click/space-triggered reveal step for live presenting)
- **Editorial accents (`data-accent`)**:
  - `circle` (hand-drawn SVG loop), `underline`, `highlight`, `cross`, `brush`,
    `wavy` — pair with `data-accent-color="#..."` and `data-accent-delay="..."`.
- **Live scrubbable meters**:
  - Numbers: `data-count-to="99.9"` (`data-count-from`, `data-count-prefix`,
    `data-count-suffix`, `data-count-decimals`, `data-delay`, `data-dur`).
  - Circular progress: SVG `<circle pathLength="100" data-ring-to="78" data-delay="300" data-dur="1200" />`.

## 3. Interaction & Motion Choreography (Anchor → Transition → Settle)

Great UI motion feels intentional because the eye always knows what stayed still
and what responded — never scatter simultaneous `fade-up`s across every box:

- **Persistent Anchor**: keep 1–2 structural anchors fixed across consecutive
  slides (eyebrow/brand badge locked via `sync_element_layout`, shared axis
  line, or a matching `data-morph="key"` card) so transitions feel spatial
  rather than flashing a blank reset.
- **One Focal Motion Per Beat**: lead each beat with a single focal change
  (a hero card, SVG path draw, active segmented pill, or `cursor-click` +
  ripple) while supporting chrome stays calm.
- **Physics Match Meaning**:
  - Crisp spring settle (`spring-pop`, 320–480ms) for UI controls, pills,
    badges, and bottom-sheet cards.
  - Measured progression (`draw-path`, `data-ring-to`, `data-count-to`,
    800–1400ms) for diagrams, timelines, and progress meters.
  - Gentle ambient motion (`float`, `flow-dash`) strictly on decorative graphics
    — never on readable body text.
- **Static & Reduced-Motion Legibility**: every slide must preserve its full
  visual hierarchy as a static frame (thumbnails, PDF export,
  `prefers-reduced-motion`). Never leave critical labels hidden behind
  mid-animation opacity or overlapping paths.

## 4. Inline SVG & Diagram Craft

- Always specify explicit `viewBox` and crisp stroke weights (`1.5–2.5px`).
- Animate network hops, pipelines, or architecture arrows with `draw-path` and
  `flow-dash` instead of static grey boxes.
- Keep labels short (2–4 words per node) and ensure >= 4.5:1 text contrast.

## 5. Deck-Wide Consistency & Visual QA

- **Sync recurring chrome**: after placing a brand pill, logo, progress bar, or
  watermark on Slide 1, use `sync_element_layout` (`kind="html"` + CSS selector
  like `.brand-pill`, or `kind="block"` / `kind="subtitles"`) to lock identical
  coordinates across the entire deck in one atomic revision.
- **Inspect with your own eyes**: call `preview_contact_sheet` (up to 12 slides
  in one image) after creating a deck. Look for clipped text, crowded margins,
  weak contrast, or awkward wrapping — fix with `set_slide_html` before handing
  the link to the user.
