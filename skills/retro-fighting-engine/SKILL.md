---
name: retro-fighting-engine
description: "Build the complete game logic for a retro 2D pixel fighting game: mode/state machine (title, select, VS, intro, fight, ultimate cutscene, KO, match over, pause), fighter object model, frame-based movement physics, edge-triggered inputs, shared MOVES frame data, melee/projectile hit detection, blocking and chip damage, hit-stop/screen shake/slow-motion juice, rounds/timer/KO flow, an intent-based AI opponent with difficulty tiers, training dummies, local 2-player keyboard, camera zoom, and HUD (HP, rage gauge, timer, round pips). Use together with the pixel-character-asset skill which provides the rasterizer, skeletons, painters, and pose data this engine consumes."
---

# Retro Fighting Engine — Complete 2D Fighter Logic

The runtime brain for a 2D pixel fighting game, written against the character painter
from the `pixel-character-asset` skill. Character art is data + a `drawFighter`-style
function; this skill is everything that makes those drawings *fight*.

## 1. Architecture at a glance

```
┌─────────────┐   ┌──────────────┐   ┌───────────────┐
│  Game modes │──▶│ Fighter FSM  │──▶│  Hit system   │
│ title/select│   │ idle/walk/   │   │ melee boxes,  │
│ vs/intro/   │   │ guard/air/   │   │ projectiles,  │
│ fight/ult/  │   │ attack/stun/ │   │ blocking/chip │
│ ko/over/    │   │ down/win     │   └───────────────┘
│ pause/help  │   └──────────────┘   ┌───────────────┐
└─────────────┘                      │  Round flow   │
        ▲                            │ timer, KO,    │
        │                            │ slow-mo, wins │
   ┌────┴─────┐   ┌──────────────┐   └───────────────┘
   │  Input   │   │ Camera & FX  │
   │ keys +   │   │ zoom/shake/  │
   │ touch+AI │   │ trails/sparks│
   └──────────┘   └──────────────┘
```

Time unit: run the simulation in **frame units** (`dtF = dtMs / 16.666`, clamped).
All durations (move startup, stuns, cutscenes) are then authored directly in frames at
60fps, independent of display refresh. Apply slow-motion by scaling `dtF` (e.g. x0.28
for 26 frames on KO) and hit-stop by skipping the simulation while still rendering.

## 2. Fighter object model

```js
{
  ci, c, side,          // character index, palette/data entry, 0|1
  isAI, dummy,          // control source flags
  x, y, vx, vy, face,   // world position (y = feet), velocity px/s, facing ±1
  hp, rage, wins,       // 100 scale; rage 0..100; round wins
  state,                // 'idle'|'walk'|'guard'|'air'|'attack'|'stun'|'down'|'win'
  air, move, mt,        // airborne flag, current MOVES entry, move timer (frames)
  hitDone, spawned, whooshed,
  stunT, flash, anim,   // stun timer, hurt-flash timer, animation clock
  pose, sk, trail,      // current pose object, last skeleton, weapon trail points
  prev, lastD,          // previous input frame, last guard input (for cutscenes)
  think, intent, holdT, aiK, aiPulse   // AI fields
}
```

World constants: `W=384, H=216, GY=184` (ground line). Fighters clamp to
`x ∈ [18, W-18]` and push each other apart when closer than 30px on the ground.

## 3. Input abstraction (one struct, four sources)

Every fighter consumes the same per-frame struct, from keyboard, touch, local P2, or AI:

```js
inp = { l, r, d, jump, light, heavy, skill, ult }
```

`readInp(f, idx)` builds it, then computes **edge-triggered** presses by comparing to the
previous frame (`pr[k] = cur[k] && !prev[k]`). Held attacks must never auto-repeat.
Sources:

- P1: WASD + J/K/L/U, plus HTML touch buttons mirrored into the same struct.
- P2 (same keyboard): arrows + Numpad1/2/3/0.
- AI: `f.aiK` (held movement intents) plus one-frame `f.aiPulse` consumptions.
- Training dummy: always zeros — check `dummy` **before** any human branch, or the
  dummy will mirror the player's inputs.

## 4. Fighter state machine

```text
            jump                land
 idle/walk ──────▶ air ─────────────────▶ idle
    │  ▲            │  air-attack         ▲
    │  └────────────┴─────────────────────┘ (attack ends in air -> stay air)
    │ hold guard
    ▼
  guard ──(release)──▶ idle
    │
    ├─ light/heavy/skill ─▶ attack ──(dur elapsed)──▶ idle/air
    │                          │
    └─ rage>=100 & ult ────────┴──▶ (global ult mode, Section 8)

 any state ──hit──▶ stun ──(stunT expires)──▶ idle/air
 any state ──hp<=0──▶ down (KO flow, Section 7)
```

Per-frame update order:

1. Advance `anim`, decay `flash`.
2. If attacking: advance `mt`; apply lunge velocity rules (below); spawn projectiles at
   their frame; run melee hit test during the active window; when `mt >= dur`, exit to
   `idle`/`air`. Pose = `track(move.k, mt)`.
3. Else if stunned: decay velocity, pose = hurt; exit when timer ends.
4. Else neutral: read input; facing = toward opponent; priority order matters:
   **ult (if gauge full) > jump > light > heavy > skill > guard(hold) > walk/idle**.
   Blocking is a *hold* (down), attacks are *presses*.
5. Physics: gravity 980px/s² when airborne; land at `GY` (cancel air moves, spawn dust).
6. Integrate x, clamp walls, separate bodies.

Lunge rules that feel right: heavy charge = backward drift during startup, then strong
forward velocity through active frames; light = short forward step only in active window;
otherwise ground friction `vx *= pow(0.001, dt)` kills residual slide quickly.

## 5. MOVES execution & hit detection

Shared `MOVES` table (see character skill for authoring). Melee test, once per active
frame until `hitDone`:

```js
function tryHit(att, def) {
  if (def.dead) return;
  const mv = att.move;
  const dx = (def.x - att.x) * att.face;              // facing-relative distance
  const reach = mv.reach * att.c.scale;
  if (dx > 2 && dx < reach && Math.abs(def.y - att.y) < 54) {
    att.hitDone = true;
    const blocking = def.state === 'guard' && !def.air;
    const dmg = mv.dmg * att.c.power * (att.isAI ? LV[diff].dmg : 1);
    applyHit(def, att, dmg * (blocking ? .18 : 1), mv.stun, mv.kb * def.c.scale, blocking, mv.type === 'charge');
  }
}
```

Measure reach from the body center but **tune it against the painted tip** (Section 23
of the character skill): render a hit screenshot and confirm the weapon visually reaches
the opponent on the active frame.

Projectiles (specials): spawn at a move frame into `shots[]` with pre-scaled damage
(`dmgVal` computed at spawn from power + AI difficulty), travel in a straight line,
collide when facing-relative dx crosses the defender with vertical overlap < ~34px.
Emit a fading particle every other frame. Remove on hit, range, or lifetime (2.4s).

## 6. Damage, blocking, rage

`applyHit(def, att, dmg, stunF, kb, blocking, big)`:

- `def.hp -= dmg` (already chip-scaled by caller when blocking), `def.flash = 6`.
- Rage: attacker `+= dmg*1.5` (x2.2 in practice mode for P1), defender `+= dmg*0.8`.
- FX: hit sparks in defender `fx` palette (+white), expanding ring, damage number.
- Blocking: block sfx, knockback x0.22, tiny shake, no state change (guard holds).
- Clean hit: enter `stun`, `vx = att.face * kb`, heavy hits also launch (`vy=-150`,
  become airborne), hit-stop 2f/4f, shake by impact size.
- HP reaching 0 in fight mode triggers the KO flow immediately.

## 7. Round & match flow

- `startMatch()`: build both fighters from `sel[]`, set `isAI`/dummy flags, clear
  projectiles/particles, mode -> `vs` (75f: sprites slide in, names, "VS" slam,
  then the pressed character's ultimate name as a teaser line).
- `startRound(n)`: reset positions/hp/rage (**preserve wins** in a side table), timer
  99s, mode -> `intro` (78f "ROUND n" slam, fighters locked in neutral pose), then `fight`.
- Timer expiry: compare HP (tie -> replay round, no win awarded), then KO flow with the
  loser flagged `dead` (not launched) and winner's `wins` incremented.
- KO: loser becomes airborne debris (`vy=-170`, gravity in `down` update, dust on
  landing), slow-mo 0.28x for ~26f, "K.O!" slam at ~12f, gong+boom, shake 13.
  At ~135f: if someone has 2 wins -> match over; else next round; practice mode just
  refills both fighters and continues (no wins recorded).
- Match over screen: winner `win` pose hopping, loser `down`, result text, arcade
  progression button when applicable, rematch / re-select / menu buttons.

Arcade ladder: shuffled opponent list excluding the player's pick, boss archetype moved
last, difficulty ramps by floor (easy floors 1-2, normal 3-4, hard 5-6). Store ladder
and `floorN` in game state; the same `startMatch()` serves every mode.

## 8. Ultimate cutscene hookup

The engine only owns the trigger and bookkeeping; the cinematic presentation lives in
the character skill's ultimate recipe. Contract:

```js
function startUlt(f, o) {
  f.rage = 0; f.move = null; f.state = 'attack';
  f.air = false; f.y = GY; f.vx = 0; f.vy = 0;      // snap to ground pose
  S.mode = 'ult'; S.ult = { f, o, t: 0, waves: [], spawned: 0 };
  sfx.howl(); sfx.gong();
}
```

While `S.mode === 'ult'`: skip normal fighter updates; advance `U.t`; attacker pose from
a dedicated track, defender pose guard/hurt flicker; spawn wave projectiles on a timer;
each wave applies `ultHitDef` *without* the normal `applyHit` state changes (so the
cutscene poses are not overridden); when the defender's hp hits 0, resolve KO only
**after** the timeline ends. Damage per wave = `9 * att.c.power` (2 if the defender's
last-read input was guard). Duck music gain to ~0.22 during the cutscene.

## 9. AI opponent (intent machine)

See the character skill balancing section for numbers. Implementation pattern:

```js
function aiThink(f, o, dtF) {
  if (f.dummy) { f.aiK = {}; return; }          // training dummy never acts
  f.think -= dtF; f.aiK = {};
  const dist = Math.abs(o.x - f.x), dir = o.x >= f.x ? 1 : -1;
  if (f.holdT > 0) { f.holdT -= dtF; f.aiK = { d: 1 }; return; }
  if (f.think <= 0) {
    f.think = LV[diff].react * R(.7, 1.35);
    // pick intent: defend if opponent attacking (prob by difficulty),
    // ultimate if gauge full & in range, else distance-band table:
    //   >155 approach/jump-in | 72-155 approach/special/heavy | <72 light/heavy/retreat/guard
    if (['light','heavy','skill','ult'].includes(f.intent)) f.aiPulse = f.intent;
  }
  // translate intent to held keys every frame (approach = toward, retreat = away);
  // jump-in sets a one-frame 'jump' pulse and switches intent to approach;
  // in air: drift toward opponent, pulse light when close.
}
```

The AI must go through the **same** `readInp` edge logic as humans — pulses become
presses through the identical path, so AI balance bugs are visible in traces.

## 10. Camera, juice timing, HUD

- Camera: subtle zoom toward midpoint by distance (`z = 1.3 - (d-70)/450`, clamp
  1.0-1.3), KO focus zooms to the loser; smooth with `+= (target-current)*.12`.
  Apply around a focus point clamped to screen bounds.
- Screen shake on every rendered frame while `shake > .3`, decaying exponentially.
- HUD: portrait box (cached crop), HP bar with low-hp color ramp, thin rage bar beneath
  (pulse + "ULT" tag at 100), round-win pips (paw prints or diamonds), center timer
  ring (red under 10s), pause button (records `S.back = S.mode` so pausing mid-ultimate
  resumes correctly).
- Pause: freeze simulation, keep rendering; resume restores `S.back`. Auto-pause on
  `visibilitychange` hidden during fight.

## 11. Menu & navigation model

Copy the reference flow (also described in the character skill): title buttons ->
select screen (grid, `per = ceil(CH.length/2)` per row, cursor advances P1 then P2/CPU,
stage row, difficulty row, confirm button) -> VS -> fight. Keyboard: arrows move the
selection by +-1/+-3, Enter confirms, Escape goes back. Click/tap hit-testing uses a
per-frame `btns[]` registry rebuilt during render; newest registrations win.

## 12. Pitfalls in engine code

- Reading inputs only in the neutral branch means presses during attacks vanish.
  Either accept it (bufferless) or buffer one press with a 6f expiry — decide, document.
- `applyHit` must not run during the ultimate cutscene's defender (it would overwrite
  cutscene poses); use the dedicated `ultHitDef`.
- Timer expiry and KO on the same frame: guard `if (S.mode === 'fight')` before
  updating the second fighter.
- Resetting fighters for a new round must preserve `wins` (side table) but clear
  `move/stunT/dead/trail/rage`.
- Facing updates only in neutral states; flipping mid-attack breaks hit tests.
- `S.stop` (hit-stop) should still render and still decay shake; never skip `render()`.
