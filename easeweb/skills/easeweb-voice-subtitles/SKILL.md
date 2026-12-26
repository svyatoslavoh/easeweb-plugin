---
name: easeweb-voice-subtitles
description: >-
  Use when writing narrator scripts (speaker notes), timing animations to speech,
  generating or uploading slide voiceover, and configuring synchronized karaoke
  subtitle styles on EaseWeb (easeweb.host).
---

# EaseWeb Voiceover & Subtitles Playbook

Great narrated slides feel like a single coordinated performance where visuals
land on the exact beat the narrator mentions them.

## 1. Write for the Ear, Not the Page

- Put spoken narration in each slide's `notes` (or `set_speaker_notes`).
- Keep sentences short, natural, and conversational — never read bullet lists,
  URLs, or punctuation symbols verbatim.
- **Timing math**: natural narration runs at **~130–145 words/minute**
  (**~2.2 words/second**, ~450ms per word, plus ~350ms per sentence pause).
- **Choreograph `data-delay` to speech**:
  - Opening headline / stage: `data-delay="100"`
  - First visual proof (spoken around word 4–6): `data-delay="1800"`–`2400`
  - Second beat / accent / `cursor-click` (spoken around word 10–14): `data-delay="4500"`–`6000`
  - Key metric count-up: start `data-delay` 200ms *before* the narrator says the number so the eye watches it land on cue.

## 2. Generating or Uploading Audio

Two first-class paths exist via MCP:
1. **`generate_voiceover`**: uses the user's configured EaseWeb voice settings
   (`/accounts/voice/`: neural voices like `ru-RU-SvetlanaNeural`, offline voices,
   custom OpenAI-compatible TTS API, or zero-shot cloned voice). Can synthesize
   one slide or the entire presentation.
2. **`upload_voiceover`**: if your own agent environment already synthesized
   high-quality audio locally (or via the user's preferred TTS), upload base64
   MP3/WAV/OGG/FLAC directly to each slide — zero API keys stored on EaseWeb.

## 3. Styling Synchronized Karaoke Subtitles

Narrated slides automatically render word-level highlighted subtitles in both
the interactive viewer and exported MP4/WebM video. Configure them with
`set_slide_subtitles` (pass `apply_all: true` for deck-wide uniformity):

| Style (`style`) | Best For | Recommended Layout |
| --- | --- | --- |
| `tech-pill` | UI demos, SaaS, Reels, tech explainers | `x: 50, y: 18, w: 84, size: 105`, `accent: "#2563eb"` (or brand color) |
| `kinetic-bold` | High-energy vertical hooks & shorts | `x: 46, y: 69, w: 76, size: 112` |
| `minimal-clean` | Light / editorial / clean product decks | `x: 50, y: 88, w: 80, size: 100` |
| `neon-glow` | Dark cyber / AI / developer reels | `x: 46, y: 69, w: 76, size: 108`, `accent: "#38bdf8"` |
| `classic` | Courses, lectures, general presentations | `x: 50, y: 90, w: 84, size: 100` |

- Adjust `offset_ms` (`-15000..15000`) if captions need a slight lead/lag.
- On `9:16` decks, always run `preview_safe_zones` after setting subtitles so
  captions never collide with TikTok/Reels bottom descriptions or right icons.
