---
name: easeweb
description: >-
  Use this skill whenever the user wants to create, edit, translate, review,
  preview, export, or organize interactive web presentations or courses on
  EaseWeb (easeweb.host), including decks with interactive slide-link buttons,
  tables, images, or runnable SQL, Python, Bash, MongoDB, Redis, and ClickHouse
  code blocks.
---

# EaseWeb Presentations Workflow

EaseWeb (`https://easeweb.host`) is a web presentation and interactive course
platform connected via the `easeweb` MCP server (`https://easeweb.host/mcp/`).

## Before Making Changes

1. **Inspect existing context first**:
   - Call `list_presentations` and `list_projects` when working on an existing
     deck or course so you know the exact slugs, themes, and project structure.
   - Call `get_format` if you need the exact list of block types, themes, fonts,
     or prop limits before building a complex deck.
   - Call `read_presentation` for a fast text-only overview of a deck; use
     `get_slides` when you need exact coordinates and block IDs to edit.

2. **Respect authentication and permissions**:
   - Every change is recorded in the presentation's revision history
     (`list_history` / `restore_version`).
   - If a presentation is private or read-only, use `request_access` instead of
     retrying failed writes.

## Building High-Quality Decks

1. **Build the full deck in one call when possible**:
   - Use `create_html_deck` (for custom HTML/CSS visual decks) or `create_presentation` (for block-based decks).
   - Default canvas is `1280x720` (`16:9`). For **mobile vertical decks** (Telegram, Reels, TikTok, Shorts), use `format: "9:16"` (`720x1280`, or `w: 1080, h: 1920`) or call `set_presentation_size` — stack content vertically top-to-bottom, use large typography (`44-56px` headings, `22-28px` body at `720x1280`), and keep key visuals & synchronized subtitles inside the social safe zone (`x: 32..590, y: 173..973` on `720x1280`; subtitles around `x: 44, y: 69, w: 74` via `set_slide_subtitles`).
   - Pick a cohesive theme (`light`, `dark`, `paper`, `midnight`, `forest`,
     `sunset`, `stone`, `swiss`, `sage`, `slate`, `plum`, `obsidian`) so defaults match automatically.
   - Use `table` blocks for structured comparisons, `code` blocks with
     `runnable: true` for interactive SQL / Python / Bash / MongoDB / Redis /
     ClickHouse examples, and `button` blocks with `link: {"kind": "slide", "slide_number": N}`
     for interactive agendas and branching flows.

2. **Keep layout clean, animated, and legible**:
   - Leave generous margins (`x >= 60`, `y >= 48`, width `<= 1160` on `1280x720`; or `>= 36px` horizontal padding and ~14% bottom space for subtitles on `720x1280` vertical slides) and avoid overlapping text blocks.
   - Use `list_html_templates` for designer HTML/CSS layouts (including `isometric-flow` 3D architecture diagram with camera zoom-out & flowing packets) and add zero-JS motion/camera/accents with `data-anim` (`fade-up`, `spotlight`, `spring-pop`, `spot-in`, `metric-flash`, `draw-path`, `pop`, `paper-drop`, `toss-in`, `unfold`, `stamp`), `data-cam` (`focus-to-wide`, `wide-to-focus`, `pan-left`, `pan-right`, `zoom-in`, `zoom-out`), `data-ambient` (`float`, `pulse`, `wiggle`, `flow-dash`, `ring-pulse`), and `data-accent` (`highlight`, `brush`, `circle`, `underline`, `wavy`, `box`, `cross`) with `data-delay` up to `60000` ms to sync with voiceover.
   - Keep each slide focused on one clear idea; put spoken scripts (Markdown supported) in speaker `notes` (`set_speaker_notes`).

3. **Narration, synchronized subtitles, and export**:
   - Synthesize speech with `generate_voiceover` (default neural voices `ru-RU-SvetlanaNeural` / `en-US-AriaNeural`, or the user's TTS API / voice clone) or attach external base64 audio directly via `upload_voiceover`.
   - Tune synchronized word-highlighted subtitles (position `x`/`y`, width `w`, `size`, `align`, `offset_ms`, `enabled`) with `set_slide_subtitles` (supports `apply_all: true`).
   - Export `.pptx`, `.zip`, or `.pdf` with `export_presentation`; animated video export (MP4 16:9, Mobile 9:16, WebM with voiceover & burned-in subtitles) is available in the web Export menu.

4. **Include translations when appropriate**:
   - Set `lang` (`"ru"` or `"en"`) to match the primary text language.
   - Populate `title_tr`, `name_tr`, and block `props.tr` for the other site
     language whenever the user wants a bilingual presentation; check
     `missing_translations` in tool responses.

## Verification

1. **Check runnable code**:
   - Whenever a presentation contains runnable code blocks and `database` setup
     scripts, call `check_code` to verify that every runnable block executes
     cleanly and matches its expected output.
2. **Visual inspection**:
   - Call `preview_contact_sheet` to inspect up to 12 slides stitched into a single labelled PNG grid in one turn, or `preview_slides` on newly created or heavily edited slides to fix any text overflow, overlap, or contrast issues.
   - For `9:16` mobile decks (Instagram Reels, TikTok, YouTube Shorts), call `preview_safe_zones` (`preset: "all" | "reels" | "tiktok" | "shorts"`) to visually see the semi-transparent platform UI overlay (top tabs, right like/comment/share rail, bottom author/caption bar) and resolve any reported `safe_zone_warnings`.
3. **Share the result**:
   - Always return the clickable presentation URL (`https://easeweb.host/movie/<slug>/`)
     and summarize what was created or changed.
