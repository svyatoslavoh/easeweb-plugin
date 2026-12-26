# EaseWeb Plugin for AI Agents (Antigravity / Claude / Cursor)

Connect your AI agent directly to **[EaseWeb](https://easeweb.host)** — an interactive web presentation, short-form motion video, and live-code course platform.

## Included Modular Skills

Instead of forcing one-size-fits-all templates, this plugin ships **5 craft playbooks** that teach your own agent to design original visuals, motion, voiceover, and videos tailored to your brand and topic:

1. **`easeweb`** — Core router, authentication, revision safety, visual QA workflow, and user-brand adaptation.
2. **`easeweb-video-reels`** — Directing vertical `9:16` Reels / TikTok / Shorts and narrated videos: hook-to-CTA pacing, mobile safe zones (`preview_safe_zones`), `xfade` slide transitions, `cursor-click` micro-demos, live counters/rings, and video export.
3. **`easeweb-motion-design`** — Bespoke HTML/CSS + SVG design systems in `shared_css`, zero-JS motion grammar (`data-anim`, `data-accent`, `data-count-to`, `data-ring-to`), deck-wide `sync_element_layout`, and `preview_contact_sheet` QA.
4. **`easeweb-voice-subtitles`** — Spoken narration scripting (~2.2 words/sec), syncing `data-delay` cues to speech, `generate_voiceover` / `upload_voiceover`, and 5 synchronized karaoke subtitle styles (`classic`, `tech-pill`, `kinetic-bold`, `minimal-clean`, `neon-glow`).
5. **`easeweb-interactive-courses`** — Multi-deck courses in projects, branching buttons (`slide` / `movie`), bilingual decks, and live runnable PostgreSQL, MongoDB, Redis, ClickHouse, Python, and Bash labs verified via `check_code`.

> **Using Claude.ai, ChatGPT, or another subscription agent via MCP URL only (without local plugin install)?**
> Every skill is also served live from the EaseWeb MCP server as `easeweb://skills/*` MCP resources and downloadable Markdown files at `https://easeweb.host/skills/`.

## Installation

### From GitHub (via Antigravity CLI)

```bash
agy plugin install https://github.com/svyatoslavoh/easeweb-plugin
```

### Local Validation & Testing

```bash
agy plugin validate --strict ./easeweb
agy plugin install ./easeweb
```

### Manual Installation (Antigravity / Claude Code / Cursor)

Copy the `easeweb/` directory into your plugins folder, or copy any subfolder from `easeweb/skills/` into your agent's skills folder:

- **Antigravity (macOS / Linux):** `~/.gemini/config/plugins/easeweb/`
- **Antigravity (Windows):** `%USERPROFILE%\.gemini\config\plugins\easeweb\`
- **Claude Code:** `~/.claude/skills/<skill-name>/SKILL.md`
- **Direct download from server:** `https://easeweb.host/skills/`

## Authentication

When you first use an EaseWeb tool, your client connects to `https://easeweb.host/mcp/` using **OAuth 2.1** (PKCE + Dynamic Client Registration / Client ID Metadata Document). Sign in with Google, Apple, or Yandex (free) and choose either **Read only** or **Read and write** access. You can revoke access at any time at `https://easeweb.host/agents/`.

## Links

- Website: https://easeweb.host
- Agent Skills Directory: https://easeweb.host/skills/
- MCP Documentation: https://easeweb.host/docs/mcp/
- Privacy Policy: https://easeweb.host/privacy/
- Terms of Service: https://easeweb.host/terms/
