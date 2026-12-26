---
name: easeweb-interactive-courses
description: >-
  Use when building interactive courses, branching presentations, bilingual
  decks, and runnable SQL, Python, Bash, MongoDB, Redis, or ClickHouse code labs
  on EaseWeb (easeweb.host).
---

# EaseWeb Interactive Courses & Runnable Code Playbook

Build hands-on technical lessons where learners click, branch, and execute real
code directly inside slides.

## 1. Multi-Lesson Structure & Navigation

- Group multi-deck courses into a project (`create_project`, pass `project` to
  `create_presentation` or `create_html_deck`).
- Add interactive agendas, quizzes, and "Next lesson" flows using `button`
  blocks with:
  - In-deck jump: `link: {"kind": "slide", "slide_number": N}`
  - Cross-deck jump (same project): `link: {"kind": "movie", "movie": <id>, "slide": null}`
- Reference slides dynamically in text with `{{slide:N}}` — EaseWeb updates the
  number automatically when slides are reordered.

## 2. Live Runnable Code Blocks (`runnable: true`)

Supported engines: `sql` (PostgreSQL), `python` (`numpy`, `pandas`, `matplotlib`),
`bash`, `mongodb`, `redis`, `clickhouse`.

- Layer `code` blocks cleanly over custom HTML/CSS slides inside
  `create_html_deck` (`objects: [{"type": "code", ...}]`) or standard decks.
- Define reproducible seed data in presentation `database` setup scripts so
  every viewer starts from a clean sandbox.
- Add `expect` assertions to exercise blocks (visible only to editors, hidden
  from learners) and **always call `check_code`** before finishing to prove
  every runnable block executes cleanly on a fresh database.

## 3. Bilingual Presentations (`ru` / `en`)

- Set presentation `lang` to the primary language (`"ru"` or `"en"`).
- When the user wants bilingual slides, populate `title_tr`, `name_tr`, block
  `props.tr`, and slide `html_tr` in the same call.
- Use `set_glossary` for domain terms (so product names or technical jargon
  translate consistently) and check `missing_translations` in tool responses.
