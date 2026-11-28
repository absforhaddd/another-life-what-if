# Another Life — What If Animation Studio (`jackson-ai-what-if`)

An open-source, code-driven **2D SVG + Remotion animation studio** and **AI agent skill** (originally created by [Jackson AI](https://github.com/absforhaddd/another-life-what-if/blob/main/jackson-ai-what-if/.claude/skills/what-if-animation/LICENSE), MIT License) for producing viral-style **"What If"** animated explainer videos from a single premise line — complete with procedural SVG character rigging, perspective rooms, dynamic lamp/window lighting, ElevenLabs narration & SFX, and `-14 LUFS` YouTube mastering.

> **One topic line in → a finished 1920×1080 @ 30 fps animated MP4 out.** Every frame is pure TypeScript/React SVG rendered by Remotion — no image generation models, no video diffusion models, and zero character drift between shots.

---

## Repository Structure

This repository contains the complete `jackson-ai-what-if/` workspace bundle (527 files, ~39.5 MB):

| Path | What's Inside |
| :--- | :--- |
| `jackson-ai-what-if/.claude/skills/what-if-animation/` | Complete **Claude Code** skill (`SKILL.md`, 5 deep reference guides in `references/`, 9 automation scripts in `scripts/`, and base `studio/`). |
| `jackson-ai-what-if/.opencode/commands/what-if.md` | Ready-to-use `/what-if` slash command for **OpenCode** (free open-source coding agent). |
| `jackson-ai-what-if/claude-code-studio/` | **Most complete working Remotion studio** — includes 9 perspective room sets (`apartments`, `bedroom`, `classroom`, `kitchen`, `lounge`, `rooftop`, `schematic`, `stairwell`, `study`), 54 cached SFX in `library/sfx/`, and 4 episodes (`rewind`, `copy-paste`, `lights-out`, plus work-in-progress `sleepless-long`). |
| `jackson-ai-what-if/what-if-studio/studio/` | Secondary working Remotion studio containing the `no-sleep` episode (`What if you never needed to sleep?`) alongside `rewind` and `copy-paste` (42 cached SFX). |
| `jackson-ai-what-if/what-if-animation-main/` | Clean upstream archive copy of the base skill and starter studio. |
| `jackson-ai-what-if/.env.example` | Environment template for `ELEVENLABS_API_KEY`. |
| `jackson-ai-what-if/no-sleep-long-script.txt` & `.json` | Extended long-form script and aligned word-timing assets (`voiceover-no-sleep-long.words.json`). |

---

## Tech Stack & Architecture

* **Renderer**: [Remotion](https://www.remotion.dev/) `4.0.530` + React `19` + TypeScript `5.8` (`1920×1080`, `30 fps`, Bricolage Grotesque via `@remotion/google-fonts` or custom local `titleFont` in `src/studio.config.ts`).
* **Procedural SVG Engine (`src/engine/`)**:
  * `rig.tsx` — Unified parametric character rig (original cast: **Pip**, **Mo**, sister, mum, suit) so character proportions never drift across shots.
  * `room.tsx` & `furnish.tsx` — Real perspective room builder + furniture primitives.
  * `sets/` — Reusable 2D perspective rooms (`bedroom`, `classroom`, `kitchen`, `rooftop`, `schematic`, `stairwell`, `study`, plus `apartments` & `lounge` in `claude-code-studio/`).
  * `light.tsx`, `props.tsx`, `ui.tsx`, `kit.tsx`, `anim.ts`, `episode.tsx` — Lamp/window lighting, props library, HUD/title cards, and shot-clock choreography.
* **Production Pipeline (`scripts/`)**:
  * `voice.py` — Generates narration via **ElevenLabs** with character-level timestamps, tightens pauses to YouTube Shorts/What-If pacing, and outputs `public/<slug>/voice.wav` + `words.json`.
  * `plan.py` — Maps word-cued cuts (`timeline.json` & `shotlist.md`) targeting ~27+ cuts/min in the opening hook.
  * `stills.mjs` & `board.py` — Renders keyframe stills per shot and compiles `out/<slug>/storyboard.jpg` for an 11-point visual self-check before full animation.
  * `sfx.py`, `mixcheck.py`, `motiongrid.py`, `master.py` — Generates/reuses cached SFX in `library/sfx/`, balances voice + ambience + music, and masters the final MP4 to **-14 LUFS** (YouTube's loudness target) while tracking credit usage in `costs.json` / `report.json`.

---

## Included Episodes

| Episode | Location | Premise |
| :--- | :--- | :--- |
| **`Rewind`** | All studios | *"What if you could rewind 10 seconds?"* — proof-of-concept demo with reversed shot clocks. |
| **`CopyPaste`** | All studios | *"What if you could copy and paste anything?"* — full run with kitchen set, science schematic, and blackout twist. |
| **`LightsOut`** | `claude-code-studio/` | *"What if you never needed to sleep?"* — full episode using `apartments` and `lounge` sets. |
| **`NoSleep`** | `what-if-studio/studio/` | Alternate *"What if you never needed to sleep?"* episode. |
| **`SleeplessLong`** | `claude-code-studio/` | Extended script + word-timing prototype (`episode.json` + `words.json`). |

---

## Prerequisites

* **Node.js 18+**
* **Python 3.9+** with `numpy` and `Pillow` (`pip install numpy Pillow`)
* **FFmpeg** (with `ffprobe`) available on your `PATH`
* **ElevenLabs API key** (free tier works for testing; ~150–250 credits per episode, decreasing as `library/sfx/` grows)
* **Claude Code** or **OpenCode** (`npm install -g opencode-ai`)

---

## Quick Start

### 1. Preview the Included Episodes in Remotion Studio
```bash
git clone https://github.com/absforhaddd/another-life-what-if.git
cd another-life-what-if/jackson-ai-what-if/claude-code-studio
npm install
npm run studio
```
Open `http://localhost:3430` to preview **Rewind**, **CopyPaste**, **LightsOut**, or the **Cast** sheet.

### 2. Configure Your ElevenLabs API Key
Copy `.env.example` to `.env` inside `jackson-ai-what-if/` and add your key:
```env
ELEVENLABS_API_KEY=your_elevenlabs_api_key_here
```
*(Never commit your `.env` file.)*

### 3. Generate a New Episode with Claude Code or OpenCode
* **Claude Code**: Copy `jackson-ai-what-if/.claude/skills/what-if-animation` into `~/.claude/skills/what-if-animation`, open Claude Code inside `claude-code-studio/`, and prompt:
  > `Make a What If episode: what if you could pause everyone but you?`
* **OpenCode**: Open a terminal inside `jackson-ai-what-if/`, run `opencode`, and trigger the included command:
  > `/what-if what if you could pause everyone but you?`

The agent will follow the 8-step pipeline (`Script → Voice → Shot List → Storyboard → 11-Point Self-Check → Animation → Sound → -14 LUFS Master`) and output:
* `out/<slug>/storyboard.jpg` — captioned storyboard sheet
* `out/<slug>/<slug>-final.mp4` — mastered 1080p MP4

---

## License

MIT License — Copyright (c) 2026 Jackson AI / FreshStack. See [`LICENSE`](jackson-ai-what-if/.claude/skills/what-if-animation/LICENSE) for details.
