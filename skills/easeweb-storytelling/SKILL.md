---
name: easeweb-storytelling
description: >-
  Use when planning slide structure, narration scripts, and animation pacing on
  EaseWeb (easeweb.host): hook question, narrative arc, show-then-highlight
  motion, data-sync-word anchoring, and per-slide advance modes.
---

# EaseWeb Storytelling & Pacing Playbook

## 1. Keep One Clear Purpose Per Deck

- **Product / Concept Overview**: spark curiosity and show real outcomes in
  action (live code, video, interactive choices) — do not turn an overview into
  a step-by-step setup manual.
- **Interactive Lesson / Practicum**: open with a concrete problem or question,
  walk through the mechanism visually, let the learner run code or pick a branch,
  and close with a clear takeaway or next action.

## 2. Show Core Content Immediately — Highlight During Speech

The #1 pacing bug in narrated slides is hiding half the slide with long
`data-delay="9000"` entrances so the viewer stares at empty space for 9 seconds.

- **Default rule**: show primary headings, structure, and comparison columns
  within the first `0–1200ms` so the slide never looks half-loaded.
- **Use accents to guide attention**: as the narrator mentions a concept, apply
  `data-accent="highlight|box|underline|circle"` or `data-anim="metric-flash"`
  anchored directly to the spoken word:
  ```html
  <div data-accent="highlight" data-sync-word="видео" data-sync-offset="-150">Видео</div>
  ```
  EaseWeb recalculates anchors from the active narration when the slide loads.
  For regular blocks, set `anim.sync` to `{"word":"видео","occurrence":1}`.
  For a motion keyframe, use `{"ms":500,"sync":{"word":"видео","offset":100}}`.
  A word starting at 2193 ms places this key at 2293 ms. Keep `ms` and
  `anim.delay` as fallback times. Reading the slide returns the authored values.
  Check the rendered result with `preview_timeline` around the word.
- **When to hide an element late**: only for genuine reveals (quiz answers,
  final calculation results, punchlines) where the viewer should think first.

## 3. Match `advance_mode` to Each Slide's Role

- `auto` (default): linear narrated/animated slides — smooth flow into the next slide.
- `choice`: branching menu slides — never auto-advance away before the viewer picks a path.
- `exercise`: slides with runnable SQL/Python/Bash labs — hold so learners can experiment.
- `video_end`: slides whose pacing is governed by an embedded video clip.
- `manual`: presenter-controlled stops or final CTA screens.
