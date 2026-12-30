---
name: easeweb-quality-assurance
description: >-
  Use before publishing or handing off any EaseWeb presentation: verify playback
  across time with preview_timeline and preview_transition, check timing and
  sync-word warnings with check_layout, verify runnable code with check_code,
  and audit mobile safe zones and translations.
---

# EaseWeb Pre-Publish QA Playbook

Static final-frame previews hide timing bugs, blank early columns, broken
subtitles, and jarring slide handoffs. Run this fast verification pass before
declaring any presentation ready:

## 1. Atomic Batch Updates (`update_deck`)

Prefer `update_deck` when updating multiple slides at once so viewers never see
half-updated intermediate states and history stays one clean revision.

## 2. Check Layout, Timing & Sync-Word Bindings (`check_layout`)

Run `check_layout` across the deck and inspect every warning:
- Geometric: `overflow`, `cut`, `outside`, `overlap`.
- Timing: `late_reveal` (element hidden for >50% of slide duration / >=5.5s — show
  core content early and highlight it instead unless it's an intentional reveal).
- Speech sync: `broken_sync_word` (`data-sync-word` target missing from narration).

## 3. Inspect Real Playback Over Time (`preview_timeline` & `preview_transition`)

- Call `preview_timeline` on key animated/narrated slides (e.g.
  `timestamps_ms=[0, 500, 1500, 3000, 6000, 10000, 13000]`, `subtitles=true`)
  or `preview_timelines` (`mode="timelines"` in Code Mode) to inspect up to 6
  slides in one combined PNG contact sheet and catch empty early frames or
  subtitle collisions over time.
- Call `preview_transition` on consecutive slides to verify visual continuity,
  incoming readability at `0.0s–0.6s`, and clean subtitle handoff.

## 4. Verify Voiceover & Word Timings

- Call `get_tts_status` / `list_voiceover_jobs` if synthesis fails or stalls.
- Call `get_voiceover_timing` on narrated slides to confirm `has_audio=true`,
  `stale=false`, consistent voice across the deck, and empty `unresolved_sync_words`.
- Check `timing_source` separately. `provider` means supplied word boundaries,
  `recognized` means speech recognition on an uploaded file, and `estimated`
  means approximate timing based on the text and duration. Both recognized and
  estimated timing report `exact=false`. Review the audio before claiming precision.

## 5. Verify Code, Links, Localizations & Mobile

- Run `check_code` on any presentation with runnable SQL/Python/Bash/MongoDB/Redis/ClickHouse blocks.
- For 9:16 decks, run `preview_safe_zones` (`preset="reels"` or `"all"`, `device="iphone17"`).
- Check `missing_translations_count == 0` when delivering bilingual RU/EN decks.
