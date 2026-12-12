# AGENTS.md

This repository provides the **`yo-motion-lyric`** Agent Skill for creating original, song-specific 60fps motion-lyric videos in Remotion from any audio file.

## Instructions for AI Agents

When the user asks to install this skill:
- Copy `skills/yo-motion-lyric/` into your user-level skills directory if supported and writable; otherwise copy it into the current workspace's skills directory (see the installation table in [`README.md`](./README.md)).

When the user asks to create a motion lyric video, kinetic typography lyric video, or Remotion music animation from an audio file:
1. Read and follow the full runbook in [`skills/yo-motion-lyric/SKILL.md`](./skills/yo-motion-lyric/SKILL.md).
2. Read [`skills/yo-motion-lyric/references/creative-direction.md`](./skills/yo-motion-lyric/references/creative-direction.md) FIRST to direct bespoke visual worlds, custom color palettes, varied camera choreography, and unique physical transitions matched to the song's actual lyrics.
3. Read [`skills/yo-motion-lyric/references/motion-and-sync-rules.md`](./skills/yo-motion-lyric/references/motion-and-sync-rules.md) for the continuous 7-DOF Steadicam engine (`SmoothCameraRig.tsx`), zero-early vocal sync, full-bleed lighting, 60fps preview performance, and social-media MP4 mastering.
4. Optionally consult [`skills/yo-motion-lyric/references/scene-archetypes.md`](./skills/yo-motion-lyric/references/scene-archetypes.md) for flexible duration pacing and reference UI craft patterns.
5. Always verify frames visually (including mid-transitions and late-scene framing) and get user approval on the preview before rendering the final MP4.
