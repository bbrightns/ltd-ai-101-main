# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

**LTD AI 101** is an interactive Claude Code course for absolute beginners, written in Thai. The student opens the `ltd-ai-101-main/` folder in Claude Code and types "Start Lesson N" — Claude reads the lesson script and guides them step-by-step through building a stock research tool called `/brief TICKER`.

The course has 5 lessons, all layering onto the same artifact:
- L1: `/brief` as a slash command (saves markdown to `briefs/`)
- L2: promote to a reusable skill + add investing voice to `CLAUDE.md`
- L3: connect a real earnings call transcript as source + cost discipline
- L4: split into 3 parallel sub-agents (fundamentals, earnings, news+sentiment)
- L5: deploy a showcase to Vercel + ClaudyOS recap

## Build command

To regenerate `Welcome.pdf` from `welcome-source/welcome.html`:

```bash
cd ltd-ai-101-main/welcome-source && bash build.sh
```

Requires either `playwright` installed globally (`npm install -g playwright`) or Google Chrome on macOS. Output goes to `ltd-ai-101-main/Welcome.pdf`.

## Architecture

### Two-CLAUDE.md pattern

There are two distinct CLAUDE.md files with different purposes:

- `ltd-ai-101-main/CLAUDE.md` — the **instructor frame**: defines Claude's persona (Paint, a peer instructor), tone rules, language rules (Thai narration / English for tech terms), STOP block handling, PAUSE/resume state, and the two-window teaching pattern. Students never read this directly.
- `lesson-modules/N-*/CLAUDE.md` — individual **lesson scripts**: step-by-step instructions Claude reads on demand when the student types "Start Lesson N". Each is a mix of prose the instructor speaks and `ACTION:`, `STOP:`, `USER:` control blocks.

### Two-window teaching pattern

The course runs across two Claude Code windows simultaneously:
- **Window 1** (`ltd-ai-101-main/`): the instructor window. Claude guides the student.
- **Window 2** (`my-first-project/`): the student's workshop. The student pastes prompts here and reports results back to Window 1.

Window 1 cannot read files in Window 2 (different working directories) — this isolation is intentional and is itself a teaching moment about how Claude Code works.

### Lesson file format

Each `lesson-modules/N-*/CLAUDE.md` uses three control block types:
- `STOP:` — Claude must pause and wait for student input before continuing
- `ACTION:` — instruction for Claude on how to respond to the student's previous message
- `USER: [Waits for...]` — describes the expected student response shape

### PAUSE / resume state

When the student types `PAUSE`, Claude writes `Output/Ada/ltd-ai-101/handoff.md` with the current lesson, step, artifacts created, and next action. On resume, Claude reads that file, then asks the student to list files in Window 2 to verify actual progress (since `handoff.md` may be stale).

### welcome-source/

Static HTML/CSS/JS that renders into `Welcome.pdf` via Playwright or headless Chrome. `render.js` drives the Playwright render. No npm package.json — Playwright is expected as a globally installed dependency.
