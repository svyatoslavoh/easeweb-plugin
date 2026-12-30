# EaseWeb Universal Agent Plugin (Antigravity · Claude Code · Cursor)

Connect your AI agent directly to **[EaseWeb](https://easeweb.host)** — an interactive web presentation, short-form motion video (9:16 Reels / TikTok / Shorts), and live-code course platform.

This single repository ships a **cross-platform 3-in-1 plugin** at the repository root sharing **8 modular craft skills** across **Google Antigravity**, **Claude Code**, and **Cursor** — while **Claude.ai** and **ChatGPT** receive the exact same playbooks automatically through the remote EaseWeb Code Mode MCP server (`skills` tool and `easeweb://skills/*` resources).

## Included Modular Skills

Instead of forcing one-size-fits-all templates, this plugin ships **8 modular craft playbooks** that teach your own agent to design original visuals, editable motion, voiceover, and videos tailored to your brand and topic:

1. **`easeweb`** — Core router, authentication, revision safety, visual QA workflow, and user-brand adaptation.
2. **`easeweb-art-direction`** — Distinct visual identity, 60/30/10 palettes, typography scales, bespoke covers, and layout rhythm per deck.
3. **`easeweb-storytelling`** — Hook-to-CTA narrative arc, show-then-highlight pacing, word-bound `data-sync-word` / `anim.sync` anchoring, and per-slide `advance_mode`.
4. **`easeweb-motion-design`** — Editable native canvas keyframes & linked curves, bespoke HTML/CSS + SVG design systems in `shared_css`, zero-JS motion grammar (`data-anim`, `data-cam`, `data-ambient`, `data-accent`, `data-count-to`, `data-ring-to`), and deck-wide `sync_element_layout`.
5. **`easeweb-video-reels`** — Directing vertical `9:16` Reels / TikTok / Shorts and narrated videos: hook-to-CTA pacing, mobile safe zones (`preview_safe_zones`), `xfade` & block-choreography transitions, `cursor-click` micro-demos, live counters/rings, and 60fps video export.
6. **`easeweb-voice-subtitles`** — Spoken narration scripting (~2.2 words/sec), syncing cues to word timings, `generate_voiceover` / `upload_voiceover`, and 5 synchronized karaoke subtitle styles (`classic`, `tech-pill`, `kinetic-bold`, `minimal-clean`, `neon-glow`).
7. **`easeweb-interactive-courses`** — Multi-deck courses in projects, branching buttons (`slide` / `movie`), bilingual decks, and live runnable PostgreSQL, MongoDB, Redis, ClickHouse, Python, and Bash labs verified via `check_code`.
8. **`easeweb-quality-assurance`** — Pre-publish QA checklist: `update_deck`, `check_layout`, `preview_timeline` (including `range_ms` & narrated MP4 `video=true`), `preview_transition`, `get_voiceover_timing` (`timing_source` / `exact`), `check_code`, and mobile safe zones.

---

## Installation

### Google Antigravity

```bash
agy plugin install https://github.com/svyatoslavoh/easeweb-plugin
```

Or clone this repository directly into `~/.gemini/config/plugins/easeweb/` (Windows: `%USERPROFILE%\.gemini\config\plugins\easeweb\`).

### Claude Code

Run inside Claude Code:

```bash
/plugin marketplace add svyatoslavoh/easeweb-plugin
/plugin install easeweb@easeweb-plugin
```

Or from your terminal:

```bash
claude plugin marketplace add svyatoslavoh/easeweb-plugin
claude plugin install easeweb@easeweb-plugin
```

Skills become available automatically (and as `/easeweb:easeweb`, `/easeweb:easeweb-video-reels`, `/easeweb:easeweb-motion-design`, etc.) alongside the bundled `https://easeweb.host/mcp/code/` Code Mode MCP server (4 compact tools: `skills`, `search`, `execute`, `preview_visual`).

### Cursor

Clone this repository directly into Cursor's local plugins directory, then run **Developer: Reload Window**:

- **macOS / Linux:** `git clone https://github.com/svyatoslavoh/easeweb-plugin ~/.cursor/plugins/local/easeweb`
- **Windows:** `git clone https://github.com/svyatoslavoh/easeweb-plugin %USERPROFILE%\.cursor\plugins\local\easeweb`

### Claude.ai, ChatGPT & Any Remote MCP Client

No local plugin install is needed — connect the remote MCP server URL:

- **Code Mode MCP URL (recommended, 4 compact tools — ~1.8k tokens):** `https://easeweb.host/mcp/code/` (OAuth 2.1 sign-in or `Authorization: Bearer <key>` from https://easeweb.host/agents/)
- **Classic MCP URL (compatibility, 68 direct tools):** `https://easeweb.host/mcp/`
- All craft playbooks are served live via the `skills` tool (`action="recommend"` / `"read"`), MCP resources (`easeweb://skills/*`), and downloadable Markdown files at https://easeweb.host/skills/.

## Authentication

On first tool call, your client authenticates to `https://easeweb.host/mcp/code/` via **OAuth 2.1** (PKCE + Dynamic Client Registration / Client ID Metadata Document). Sign in with Google, Apple, or Yandex and choose **Read only** or **Read and write** access. Revoke any time at https://easeweb.host/agents/.

## Links

- Website: https://easeweb.host
- Agent Skills Directory: https://easeweb.host/skills/
- MCP Documentation: https://easeweb.host/docs/mcp/
- Privacy Policy: https://easeweb.host/privacy/
- Terms of Service: https://easeweb.host/terms/
