# Pixel Character Asset — Agent Skill

A complete, battle-tested pipeline for creating **2D pixel-art characters entirely in
code** — no sprite sheets, no image assets. Characters are rasterized pixel-by-pixel
from skeletons at runtime: tapered capsules with 3-tone self-shading, a rim-light
outline post-pass, FK poses interpolated through keyframe tracks, painted stages,
synthesized chiptune audio, and a mobile fullscreen landscape touch shell.

This repository contains one installable [Agent Skill](https://agentskills.io):
**`pixel-character-asset`**, plus a complete playable example game built with it.

## Install

Copy the `SKILL.md` file into your agent's skills directory (the folder name should
match the skill `name`):

```
~/.agents/skills/pixel-character-asset/SKILL.md
# or, per-project:
<your-project>/.agents/skills/pixel-character-asset/SKILL.md
```

Restart your agent session; the skill activates automatically when you ask to build a
pixel-art character, fighter, sprite asset, pose sheet, or a procedural 2D fighting
game.

## What the skill teaches

- Reference-first character design (extract silhouette + signature traits from photos)
- Software capsule rasterizer (`limb` / `poly` / `dot`) at 2x supersampling
- 3-tone palettes and the top-left lighting model
- Outline + warm rim-light + violet shade post-pass
- Humanoid and quadruped skeletons (FK), ground clamping, wave chains for hair/scarves/tails
- Pose libraries, smoothstep `track()` keyframes, shared `MOVES` frame data
- Accessory/weapon painters, blitting, portraits, tint flashes and auras
- Ultimate cutscene recipe (gather -> close-up -> scene -> impact freeze -> aftermath)
- Code-painted stages with animated ambience particles
- WebAudio chiptune music + synthesized SFX (barks, gongs, hits) with zero audio files
- Mobile fullscreen landscape shell: multi-touch Pointer Events, orientation lock,
  rotate-device overlay
- Two worked case studies: a humanoid crescent-blade swordsman and a quadruped Shiba
  (full anatomy trait worksheet), plus frame-data/balancing/AI tables, a sprite export
  specification with anchor manifests, performance budgets, troubleshooting, and a
  headless-browser QA protocol

## Example

[`examples/shiba-dai-chien.html`](examples/shiba-dai-chien.html) is a complete playable
"Shiba battle" fighting game built with this exact pipeline: 6 Shiba fighters, 3 painted
stages, arcade/quick/versus/training modes, touch + keyboard controls, juiced hits,
and a cinematic ultimate per character. Open it in any browser (rotate your phone
landscape on mobile).

## Example prompts

- "Use the pixel-character-asset skill to design a red panda fighter with a bamboo staff."
- "Export this character's idle, slash, and hurt poses as transparent PNGs at 3x."
- "Add a new fighter to my game following the skill's integration checklist, then test
  its ultimate in a headless browser."

## License

MIT — see [LICENSE](LICENSE).
