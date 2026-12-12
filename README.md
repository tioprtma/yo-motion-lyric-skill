# YO Motion Lyric Skill (`yo-motion-lyric-skill`)

An open **Agent Skill** for creating fluid, original, **60fps** motion-lyric videos in **Remotion** from a single audio file — compatible with **Google Antigravity, Claude Code, OpenAI Codex, Cursor, Gemini CLI, GitHub Copilot, and Windsurf**.

Just provide any song clip (`8s` to `90s+`) and ask your AI agent:

> **"Buatkan video motion lirik dari lagu ini: `contohlagu.mp3`"**
> *(or in English: **"Create a motion lyric video from this song: `example.mp3`"**)*

---

## Features

- **Automatic Song, Lyric & Timing Analysis** (`mutagen` → `shazamio` → `lrclib.net` → `faster-whisper` + `librosa` HPSS, with built-in 4-second slice fallback):
  - Detects exact duration, BPM, beats, harmonic vocal onsets, and word-level lyric timestamps.
  - Recognizes official title, artist, cover art, and official lyric spelling when available (free, no API key required).
  - **Clean Remix / Mashup / Unreleased Handling:** If a track is unrecognized or offline, the skill transcribes and syncs the lyrics while cleanly **omitting song title & artist chrome** (never renders raw filenames or `"Unknown Artist"`).
- **Song-Specific Visual Direction (Never a Fixed Template):**
  - Reads the literal meaning, verbs, imagery, and emotional arc of each song's lyrics to craft **bespoke visual worlds and color palettes** tailored exclusively to that song.
  - Adapts scene count automatically (`8s` teasers to `60s+` edits) via `buildSceneTimeline()` with zero trailing blank screen.
- **Continuous 7-DOF Steadicam Camera (`SmoothCameraRig.tsx`) & Varied Choreography:**
  - Non-uniform **C¹ Cubic Hermite Spline** camera across `x, y, z, log(scale), rotateX, rotateY, rotateZ` — flows continuously without stop-start pauses and **zero beat-pumping ("jedag-jedug")**.
  - Varies spatial layout, camera movement style (horizontal tracking, 3D Z-corridor fly-through, diagonal ascent, constant-speed 3D orbital revolve, curved pull-back crane), and physical transitions per scene boundary so no two consecutive scenes feel repetitive.
- **Dual Fluid Lyric Engines & Offline-Safe Bundled Fonts:**
  - Includes **`KaraokeLine.tsx`** (liquid per-letter color sweep, soft optical focus entrance, harmonic fading vowel tails, optical DOF on previous lines) and **`KineticText.tsx`** (tactile per-letter pop-up & live typing caret).
  - Bundles local open-source `.woff2` fonts (`Inter`, `Plus Jakarta Sans`, `Instrument Serif Italic`) inside `public/fonts/` for instant, offline-safe rendering with zero font timeouts.
- **Social-Media-Ready 60fps MP4 Master:**
  - Exports `1080×1350` (4:5) or `1080×1920` (9:16) @ `60fps` CFR, `H.264 High@L4.2`, `yuv420p`, full `BT.709` color tags, `GOP 120`, `CRF 17`, `AAC 320 kbps` stereo, and `+faststart` for crisp uploads to Instagram Reels, TikTok, and YouTube Shorts.

---

## Prerequisites

- **Node.js 18+** (for Remotion)
- **FFmpeg** on `PATH` (for video mastering & preview contact sheets)
- **Python 3.10+** *(optional — recommended for automatic song recognition & transcription)*:
  ```bash
  pip install -r skills/yo-motion-lyric/scripts/requirements.txt
  ```

---

## Installation

### Option 1: Ask Your AI Agent to Install It *(Easiest — Works Across All AI Tools)*
Paste this into **Antigravity, Claude Code, Cursor, Codex, Gemini CLI, Copilot, or Windsurf**:

**English:**
```text
Install the Agent Skill from https://github.com/tioprtma/yo-motion-lyric-skill (install it for all my projects if supported, otherwise into this workspace).
```
*(Or install and create a video in one prompt:)*
```text
Install the Agent Skill from https://github.com/tioprtma/yo-motion-lyric-skill and create a motion lyric video from this song: example.mp3
```

**Bahasa Indonesia:**
```text
Pasangkan Agent Skill dari https://github.com/tioprtma/yo-motion-lyric-skill (pasang agar bisa dipakai di semua proyek jika didukung, atau di workspace ini).
```
*(Atau langsung pasang dan buat video dalam 1 prompt:)*
```text
Pasang Agent Skill dari https://github.com/tioprtma/yo-motion-lyric-skill lalu buatkan video motion lirik dari lagu ini: contohlagu.mp3
```

### Option 2: One-Line CLI Install
```bash
npx skills add tioprtma/yo-motion-lyric-skill
```

### Option 3: Manual Install per AI Tool
Clone or download this repository, then copy `skills/yo-motion-lyric/` into your agent's skills directory:

| AI Agent | All Projects (User / Global Path) | Current Workspace Path |
| :--- | :--- | :--- |
| **Google Antigravity** | `~/.gemini/config/skills/yo-motion-lyric` | `.agents/skills/yo-motion-lyric` |
| **Claude Code** | `~/.claude/skills/yo-motion-lyric` | `.claude/skills/yo-motion-lyric` |
| **OpenAI Codex CLI** | `~/.codex/skills/yo-motion-lyric` | `.agents/skills/yo-motion-lyric` |
| **Cursor** | `~/.cursor/skills/yo-motion-lyric` | `.cursor/skills/yo-motion-lyric` |
| **Gemini CLI** | `~/.gemini/skills/yo-motion-lyric` | `.gemini/skills/yo-motion-lyric` |
| **GitHub Copilot / Windsurf** | — | Copy into workspace (or clone repo directly; `AGENTS.md` routes to `SKILL.md`) |

---

## Usage

1. Provide your audio file (`contohlagu.mp3`, `.wav`, `.m4a`, or `.flac`):
   - **Attach / drag-and-drop** directly into chat (Antigravity, Cursor, VS Code), **or**
   - **Place it in your project folder** (or paste its local file path) for CLI agents.
2. Ask your AI agent:
   - **English:**
     ```text
     Create a motion lyric video from this song: example.mp3
     ```
     *(If already attached in chat: `"Create a motion lyric video from this song"`.)*
   - **Bahasa Indonesia:**
     ```text
     Buatkan video motion lirik dari lagu ini: contohlagu.mp3
     ```
     *(Jika sudah dilampirkan di chat: `"Buatkan video motion lirik dari lagu ini"`.)*

   *(Optional: specify 9:16 Reels aspect ratio, custom lyrics, visual mood, or cover image.)*
3. The agent will scaffold Remotion, analyze the audio, direct bespoke visual worlds & varied smooth 3D camera moves, verify framing visually (including mid-transitions and late-scene frames), and open live preview at `http://localhost:3000`.
4. Once you approve the preview, ask the agent to render the final 60fps social-media MP4.

---

## Repository Structure

```text
yo-motion-lyric-skill/
├── README.md
├── AGENTS.md
├── LICENSE
└── skills/
    └── yo-motion-lyric/
        ├── SKILL.md
        ├── scripts/
        │   ├── analyze_audio.py
        │   ├── requirements.txt
        │   └── render_preview_sheet.mjs
        ├── resources/
        │   ├── package.json
        │   ├── remotion.config.ts
        │   ├── tsconfig.json
        │   ├── public/
        │   │   └── fonts/
        │   │       ├── Inter.woff2
        │   │       ├── PlusJakartaSans.woff2
        │   │       └── InstrumentSerif-Italic.woff2
        │   └── src/
        │       ├── components/
        │       │   ├── SmoothCameraRig.tsx
        │       │   ├── KaraokeLine.tsx
        │       │   ├── KineticText.tsx
        │       │   ├── CameraRig.tsx
        │       │   └── CoverArtwork.tsx
        │       ├── config/
        │       └── styles/
        ├── examples/
        │   └── scenes/
        └── references/
            ├── creative-direction.md
            ├── motion-and-sync-rules.md
            └── scene-archetypes.md
```

---

## License

**PolyForm Noncommercial License 1.0.0** — see [LICENSE](./LICENSE).

- **Non-commercial use only:** Free for personal use, learning, hobby projects, research, and noncommercial organizations. **Commercial use is not permitted** without prior written permission from the author.
- `Required Notice: Copyright (c) 2026 YO (tioprtma) (https://github.com/tioprtma/yo-motion-lyric-skill)`
- *Third-party fonts:* The bundled `.woff2` fonts in `skills/yo-motion-lyric/resources/public/fonts/` (`Inter`, `Plus Jakarta Sans`, `Instrument Serif`) remain licensed under their original **SIL Open Font License 1.1 (OFL-1.1)**.
