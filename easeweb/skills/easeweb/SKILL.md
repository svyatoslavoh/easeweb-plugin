---
name: easeweb
description: >-
  Use this skill whenever the user wants to create, direct, edit, translate,
  review, preview, narrate, export, or organize interactive web presentations,
  9:16 Reels/TikTok/Shorts videos, or runnable-code courses on EaseWeb
  (easeweb.host).
---

# EaseWeb Studio & Presentations Workflow

EaseWeb (`https://easeweb.host`) is a web presentation, motion-video, and
interactive course platform connected via the `easeweb` Code Mode MCP server
(`https://easeweb.host/mcp/code/`, 4 tools: `skills`, `search`, `execute`,
`preview_visual`; classic 66-tool MCP remains at `https://easeweb.host/mcp/`).

## Choose the Right Specialized Skill First

This plugin ships **task-specific craft skills**. Before building, read the
matching specialized skill (or read its live MCP resource if using MCP only):

| Task | Local Plugin Skill | Live MCP Resource |
| --- | --- | --- |
| Vertical `9:16` Reels / TikTok / Shorts or narrated video export | `easeweb-video-reels` | `easeweb://skills/video-reels` |
| Bespoke HTML/CSS + SVG slides, animations, counters, rings, visual QA | `easeweb-motion-design` | `easeweb://skills/motion-design` |
| Narrator scripting, voiceover synthesis/upload, 5 karaoke subtitle styles | `easeweb-voice-subtitles` | `easeweb://skills/voice-subtitles` |
| Multi-lesson courses, branching links, runnable SQL/Python/Bash/DB labs | `easeweb-interactive-courses` | `easeweb://skills/interactive-courses` |

## Core Principle: Original Craft Tailored to Each User

Never stamp generic stock templates verbatim. Instead:
1. **Adapt to the user's own identity**: if the user (or their local workspace
   / brand rules / personal video or design skills) specifies a visual style,
   color palette, logo, social handle, CTA, voice, or tone — honor and apply it
   across the deck via `shared_css` and `sync_element_layout`.
2. **Compose with the agent's own capabilities**: if your environment has local
   image/video generation, SVG design, or TTS skills, generate bespoke assets
   locally and upload them cleanly (`upload_image`, `upload_voiceover`) instead
   of falling back to plain defaults.
3. **Use `list_html_templates` for structural inspiration**, not copy-paste.

## Standard Workflow

1. **Inspect context**:
   - Call `list_presentations` / `list_projects` to find existing slugs and
     project structure.
   - Call `get_format` once when you need exact prop limits, subtitle presets,
     safe-zone dimensions, or animation enums.
   - Use `read_presentation` for a fast text overview; `get_slides` for exact
     block IDs and coordinates.
2. **Build in one atomic call when possible**:
   - Prefer `create_html_deck` (`format: "16:9"`, `"9:16"`, `"9:16-hd"`, or
     `"1:1"`) with `shared_css`, inline SVG diagrams, zero-JS motion attributes
     (`data-anim`, `data-accent`, `data-count-to`, `data-ring-to`,
     `cursor-click`), slide transitions (`fade`, `slide-left`, `slide-right`,
     `zoom`), speaker `notes`, and optional interactive canvas `objects`
     (`code`, `button`, `table`, `image`).
   - Use `create_presentation` for classic canvas-block decks, `set_slide_html`
     for single-slide updates, and `sync_element_layout` to keep recurring brand
     badges, headers, or subtitles identically positioned across all slides.
3. **Respect access & history**:
   - Every write creates a restorable revision (`list_history`,
     `restore_version`). Pass `base_version` to avoid overwriting concurrent
     edits. If a deck is read-only or private, call `request_access`.
4. **Verify visually & functionally before sharing**:
   - **Code decks**: run `check_code` on every deck with runnable blocks.
   - **16:9 / 1:1 decks**: call `preview_contact_sheet` (up to 12 slides in one
     vision turn) and fix any overflow, clipping, or contrast issues.
   - **9:16 mobile / Reels decks**: call `preview_safe_zones` (`preset="reels"`
     or `"all"`, `device="iphone17"`) and resolve all `safe_zone_warnings`.
   - Always return the clickable presentation URL
     (`https://easeweb.host/movie/<slug>/`) and summarize what was built.
