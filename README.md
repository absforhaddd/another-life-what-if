# Another Life — What If Animation Studio (`jackson-ai-what-if`)

An open-source, code-driven **2D SVG + Remotion animation studio** and **AI agent skill** (originally created by [Jackson AI](https://github.com/absforhaddd/another-life-what-if/blob/main/jackson-ai-what-if/.claude/skills/what-if-animation/LICENSE), MIT License) for producing viral-style **"What If"** animated explainer videos from a single premise line — complete with procedural SVG character rigging, perspective rooms, dynamic lamp/window lighting, ElevenLabs narration & SFX, and `-14 LUFS` YouTube mastering.

> **One topic line in → a finished 1920×1080 @ 30 fps animated MP4 out.** Every frame is pure TypeScript/React SVG rendered by Remotion — no image generation models, no video diffusion models, and zero character drift between shots.

---

## Repository Structure (Cleaned Single Master Studio)

All redundant archive copies have been removed and consolidated into one master Remotion studio:

| Path | What's Inside |
| :--- | :--- |
| `jackson-ai-what-if/claude-code-studio/` | **The Single Master Remotion Studio** — includes all **9 perspective room sets** (`apartments`, `bedroom`, `classroom`, `kitchen`, `lounge`, `rooftop`, `schematic`, `stairwell`, `study`), all **56 cached SFX** in `library/sfx/`, and all **4 finished episodes** (`Rewind`, `CopyPaste`, `LightsOut`, `NoSleep`) plus the `sleepless-long` prototype. |
| `jackson-ai-what-if/.claude/skills/what-if-animation/` | Canonical **Claude Code** skill (`SKILL.md`, 5 deep reference guides in `references/`, 9 automation scripts in `scripts/` including the patched `wi.py` for restricted ElevenLabs keys, and starter `studio/`). |
| `jackson-ai-what-if/.opencode/commands/what-if.md` | Ready-to-use `/what-if` slash command for **OpenCode** (free open-source coding agent). |
| `jackson-ai-what-if/.env.example` | Environment template for `ELEVENLABS_API_KEY`. |
| `jackson-ai-what-if/no-sleep-long-script.txt` & `.json` | Extended long-form script and aligned word-timing assets (`voiceover-no-sleep-long.words.json`). |

---

## Tech Stack & Architecture

* **Renderer**: [Remotion](https://www.remotion.dev/) `4.0.530` + React `19` + TypeScript `5.8` (`1920×1080`, `30 fps`, Bricolage Grotesque via `@remotion/google-fonts` or custom local `titleFont` in `src/studio.config.ts`).
* **Procedural SVG Engine (`src/engine/`)**:
  * `rig.tsx` — Unified parametric character rig (original cast: **Pip**, **Mo**, sister, mum, suit) so character proportions never drift across shots.
  * `room.tsx` & `furnish.tsx` — Real perspective room builder + furniture primitives.
  * `sets/` — 9 reusable 2D perspective rooms (`apartments`, `bedroom`, `classroom`, `kitchen`, `lounge`, `rooftop`, `schematic`, `stairwell`, `study`).
  * `light.tsx`, `props.tsx`, `ui.tsx`, `kit.tsx`, `anim.ts`, `episode.tsx` — Lamp/window lighting, props library, HUD/title cards, and shot-clock choreography.
* **8-Step Production Pipeline (`scripts/`)**:
  1. `voice.py` — ElevenLabs narration with character-level timestamps + tightened pauses (`public/<slug>/voice.wav` + `words.json`).
  2. `plan.py` — Word-cued cuts (`timeline.json` + `shotlist.md`) targeting ~27+ cuts/min in the opening hook.
  3. `stills.mjs` & `board.py` — Keyframe stills + `out/<slug>/storyboard.jpg` for the 11-point visual self-check.
  4. `sfx.py`, `mixcheck.py`, `motiongrid.py`, `master.py` — Generates/reuses cached SFX in `library/sfx/`, balances voice + ambience + music, and masters the final MP4 to **-14 LUFS** (YouTube loudness target) while tracking credit usage in `costs.json` / `report.json`.

---

## Included Episodes (All Ready in `claude-code-studio/`)

| Episode | Composition ID | Premise |
| :--- | :--- | :--- |
| **`rewind`** | `Rewind` | *"What if you could rewind 10 seconds?"* — proof-of-concept demo with reversed shot clocks. |
| **`copy-paste`** | `CopyPaste` | *"What if you could copy and paste anything?"* — kitchen set, science schematic, blackout twist. |
| **`lights-out`** | `LightsOut` | *"What if you never needed to sleep?"* — uses `apartments` and `lounge` sets. |
| **`no-sleep`** | `NoSleep` | *"What if you never needed to sleep?"* — alternate 14-shot episode with full audio stems. |
| **`sleepless-long`** | `SleeplessLong` | Extended script + word-timing prototype (`episode.json` + `words.json`). |

---

## Prerequisites

* **Node.js 18+**
* **Python 3.9+** with `numpy` and `Pillow` (`pip install numpy Pillow`)
* **FFmpeg** (with `ffprobe`) available on your `PATH`
* **ElevenLabs API key** (free tier works for testing; ~150–250 credits per episode, dropping as `library/sfx/` grows)
* **Claude Code** or **OpenCode** (`npm install -g opencode-ai`)

---

## Quick Start

### 1. Preview All 4 Episodes in Remotion Studio
```bash
git clone https://github.com/absforhaddd/another-life-what-if.git
cd another-life-what-if/jackson-ai-what-if/claude-code-studio
npm install
npm run studio
```
Open `http://localhost:3430` to preview **Rewind**, **CopyPaste**, **LightsOut**, **NoSleep**, or the **Cast** sheet.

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

---

## License

MIT License — Copyright (c) 2026 Jackson AI / FreshStack. See [`LICENSE`](jackson-ai-what-if/.claude/skills/what-if-animation/LICENSE) for details.
