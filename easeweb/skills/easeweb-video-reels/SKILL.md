---
name: easeweb-video-reels
description: >-
  Use when directing or building vertical 9:16 Reels, TikTok, YouTube Shorts, or
  narrated explainer videos on EaseWeb (easeweb.host): pacing, hook structure,
  safe zones, subtitle presets, xfade transitions, live counters/rings,
  cursor-click micro-demos, and visual verification.
---

# EaseWeb Video & Reels Direction Playbook

Design original, high-retention videos tailored to the user's brand, audience,
and story. Never stamp a generic template verbatim — derive a fresh visual
identity in `shared_css` for each user or reuse their own palette, logo, and CTA.

## 1. Choose Canvas Format First

- **Vertical short-form (Reels / TikTok / Shorts / Telegram)**: `format="9:16"`
  (`720x1280` default, or `1080x1920` via `format="9:16-hd"`). Native 9:16 decks
  export full-frame vertical MP4/WebM without blur sidebars.
- **Widescreen explainer / YouTube**: `1280x720` (`16:9`).
- **Square feed**: `1080x1080` (`1:1`).
- Use `create_html_deck` with `format` and `shared_css`, or resize an existing
  deck in one call with `set_presentation_size`.

## 2. Story Structure & Scene Pacing

Short-form viewers decide in the first 1.5 seconds. Keep every slide focused on
one visual beat (~2.5–6 seconds, 6–16 spoken words per slide):

1. **Hook (Slide 1, 1.5–3s)**: bold visual contrast, surprising stat, or a live
   UI/problem frame right away — never start with a slow "Welcome / Agenda" card.
2. **Escalation / Mechanism (Slides 2..N-2)**: show, don't dump paragraphs.
   Alternate visual rhythms: UI mockup / terminal -> bold comparison -> live
   metric counter or SVG diagram -> animated micro-interaction.
3. **Payoff / Proof (Slide N-1)**: concrete before/after, ring progress meter,
   or result number with `data-count-to` / `data-ring-to`.
4. **CTA Outro (Last Slide, 2–3s)**: clear single action (handle, link, follow
   button) with `data-anim="cursor-click"` so the cursor moves in and clicks the
   CTA with a ripple.

## 3. Mobile Safe Zones (Critical for 9:16)

Social apps cover the top bar, right action column (like/comment/share), and
bottom author/caption area, plus narrow phones (iPhone 16/17, Android 20:9)
crop ~36–48px on left and right edges.

- Keep essential content inside the 720x1280 safe window: `x: 36..585`,
  `y: 175..960`.
- Keep brand badges / handles inside safe bounds and copy their exact placement
  across every slide with `sync_element_layout` (`kind="html"` + CSS selector).
- **Mandatory check**: after building or editing a 9:16 deck, call
  `preview_safe_zones` (`preset="reels"` or `"all"`, `device="iphone17"`) and
  resolve every reported `safe_zone_warnings` overlap.

## 4. Subtitle Style & Placement

Choose a subtitle preset that matches the video genre instead of leaving defaults
blindly (`set_slide_subtitles`, `apply_all=true`):

- **`tech-pill`** (best for UI demos, SaaS, AI, tutorials): place in the upper
  third (`x: 50, y: 18, w: 84`) with a crisp accent pill (`accent: "#2563eb"` or
  the user's brand color) behind the active word. Keeps the entire middle/lower
  stage free for UI cards and diagrams.
- **`kinetic-bold`** (best for high-energy hooks & storytelling): uppercase
  bold pop, strong contrast (`x: 46, y: 69, w: 76`).
- **`minimal-clean`** (best for light / editorial / Apple-like visuals): frosted
  light pill with crisp dark typography.
- **`neon-glow`** (best for dark cyber / crypto / gaming / night-mode decks):
  glowing active word against deep dark backgrounds.
- **`classic`** (best for educational courses and calm explainers).

## 5. Motion, Transitions & Live Data

- **Slide transitions (`transition`, `transition_duration`)**: choose from 12
  seamless & movie transitions — `morph` (Magic Move: tag matching elements across
  adjacent slides with `data-morph="key"` so they fly & resize smoothly between
  slides), `push-left`, `push-up` (Reels vertical swipe), `blur-dissolve`,
  `zoom-through` (camera fly-through), `iris` (circular cinema reveal),
  `wipe-left`, `flip-3d`, plus classic `fade`, `slide-left`, `slide-right`,
  `zoom` (350–650ms). All render smoothly in both the 2-layer browser viewer and
  `ffmpeg xfade` + `acrossfade` MP4/WebM export. Vary transitions purposefully to
  match scene beats instead of repeating one cut everywhere.
- **Cursor + Click**: put `data-anim="cursor-click"` on a pointer SVG/element
  positioned over a button (`data-delay`, `data-dur`) to animate arrival, press,
  and automatic click ripple.
- **Live scrubbable numbers & rings** (work in live playback, timeline scrub,
  and 60fps video export):
  - Counter: `<span data-count-to="12500" data-count-from="0" data-count-prefix="$" data-count-suffix="+" data-delay="400" data-dur="1400">0</span>`
  - Circular SVG ring: `<circle pathLength="100" data-ring-to="86" data-delay="300" data-dur="1200" ... />`
- **Audio & background music**: write natural spoken `notes` on every slide,
  generate or upload voiceover (`generate_voiceover` / `upload_voiceover`), and
  note to the user they can attach a looping background track with automatic
  voiceover ducking in the editor's slide panel.

## 6. Reference Templates vs Original Craft

Call `list_html_templates` (including `reels-ui-modal`, `reels-terminal-mcp`,
`reels-credit-ring`, `reels-follow-cta`) for structural inspiration and motion
attribute syntax, then author bespoke HTML/CSS + SVG tailored to the user's
topic, language, and brand identity.
