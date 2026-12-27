# Pixel GameDev Skills — Agent Skill Collection

A suite of six installable [Agent Skills](https://agentskills.io) for building complete
2D pixel-art fighting games **entirely in code** — software-rasterized character
sprites, a full fighter engine, code-painted stages, synthesized chiptune audio, a
mobile fullscreen touch shell, and headless QA. No image files, no audio files: every
pixel and every sound is generated procedurally at runtime.

## The skills

| Folder | Skill | Covers |
|---|---|---|
| [`skills/pixel-character-asset`](skills/pixel-character-asset/SKILL.md) | **Pixel Character Asset** (flagship, v3) | Capsule rasterizer, 3-tone palettes, outline/rim-light pass, humanoid + quadruped skeletons, pose tracks & MOVES, accessories/weapons, portraits, ultimates, complete tested starter engine |
| [`skills/retro-fighting-engine`](skills/retro-fighting-engine/SKILL.md) | **Retro Fighting Engine** | Mode/state machine, fighter FSM, frame-based physics, hit detection, blocking/chip, rounds/KO flow, intent AI, camera, HUD |
| [`skills/pixel-stage-painter`](skills/pixel-stage-painter/SKILL.md) | **Pixel Stage Painter** | Pre-rendered 384x216 stages, torii/Fuji/palm/sakura recipes, ground-line contract, ambience particles, readability rules |
| [`skills/chiptune-audio-synth`](skills/chiptune-audio-synth/SKILL.md) | **Chiptune Audio Synth** | Lookahead music scheduler, pentatonic pluck loop, taiko recipe, synthesized SFX (barks, gongs, hits), ducking & toggles |
| [`skills/mobile-web-game-shell`](skills/mobile-web-game-shell/SKILL.md) | **Mobile Web Game Shell** | Fullscreen landscape on first tap, dvh canvas fitting, multi-touch Pointer Events clusters, portrait rotate overlay, desktop fallbacks |
| [`skills/headless-game-qa`](skills/headless-game-qa/SKILL.md) | **Headless Game QA** | `node --check`, Playwright mobile emulation, deterministic combat tests with exact damage assertions, screenshot review protocol |

## Install

Copy any (or all) skill folders into your agent's skills directory — folder name must
match the skill `name` in its frontmatter:

```
~/.agents/skills/pixel-character-asset/SKILL.md
~/.agents/skills/retro-fighting-engine/SKILL.md
# ... and so on
```

Per-project alternative: `<your-project>/.agents/skills/<skill-name>/SKILL.md`.
Restart your agent session; skills activate automatically from their descriptions when
your request matches (e.g. "make a pixel fighter" triggers the character + engine
skills together).

## Example prompts

- "Use the collection to build a complete 2D pixel fighting game for mobile: two
  animal fighters, one sunset stage, touch controls, synthesized sounds."
- "Add a new fighter with the pixel-character-asset skill, then verify it with
  headless-game-qa (deterministic bite/ultimate damage numbers + screenshots)."
- "My character looks wrong — follow the reference-study and silhouette sections of
  pixel-character-asset to fix the anatomy."

## Design notes

- Skills cross-reference each other instead of duplicating code (the rasterizer lives
  in `pixel-character-asset`; the engine skill consumes it).
- Everything is written to be copied: complete code snippets, data templates,
  checklists, and a tested starter engine appendix.
- Character/stage/audio *content* developed with these skills belongs to its author;
  this repository publishes only the framework and methods.

## License

MIT — see [LICENSE](LICENSE).
