---
name: pixel-character-asset
description: "Build code-drawn 2D pixel-art character assets and fighting-game fighters with a software capsule rasterizer, skeleton FK animation, 3-tone palettes, and an outline/rim-light post-pass. Use whenever the user wants a pixel-art character, fighter, sprite asset, animated pose sheet, portrait, or a complete 2D fighting game built procedurally (no image files). Covers the full pipeline: reference study, rasterizer primitives, humanoid and quadruped skeletons, pose/MOVES keyframe data, accessories and weapons, sprite blitting, portraits, ultimates/cutscenes, painted stages, chiptune audio, mobile fullscreen touch controls, a headless-browser QA protocol, two worked case studies (humanoid swordsman and quadruped Shiba), frame-data/balancing/AI design tables, a sprite export specification, performance budgets, and troubleshooting."
---

# Pixel Character Asset — Code-Drawn Sprites & Fighters

A complete, battle-tested pipeline for creating 2D pixel-art characters **entirely in code** —
no sprite sheets, no image files. Every frame is rasterized pixel by pixel from a skeleton,
so characters can idle, walk, attack, and pose in any combination, be recolored by palette
swap, and be exported as transparent PNGs from any pose.

## 1. When to use this skill

Trigger on requests like: "draw a pixel-art character with code", "make a fighting-game
character/asset", "animate this character", "export poses as transparent PNGs", "add a new
fighter to this game", or "build a 2D pixel fighter for mobile".

## 2. Core idea (the whole technique in one paragraph)

Characters are **drawn, not imaged**. A tiny software rasterizer renders tapered capsules
(`limb`), filled polygons (`poly`), and rectangles (`dot`) into an offscreen pixel buffer at
2x supersampling. Body parts are capsules between joints computed by forward kinematics (FK)
from a handful of angles. Each capsule shades itself in **3 tones** (shadow/base/light)
based on the light direction relative to the surface — this single trick is what makes flat
code shapes look like shaded pixel art. A final **outline pass** walks the silhouette and
adds a dark 1px outline, a warm rim-light on the top-left, and a violet shade on the
bottom-right. Poses are just data: angle dictionaries interpolated by a smoothstep
`track()` through keyframes. The finished frame buffer is blitted to the game canvas with
image smoothing off, flipped by negative scale when facing left.

## 3. Workflow at a glance

1. **Study references first.** Search real photos of the subject (species, outfit, weapon).
   Extract: silhouette, proportions, signature traits (ears, tail, muzzle, hair, garment),
   and color blocking (which parts are light vs dark). Write these down before coding.
2. **Lock the palette** as 3-tone triples `[shadow, base, light]` per material.
3. **Copy the rasterizer** (Section 5) into the project verbatim; it is engine-agnostic.
4. **Define the skeleton** (Section 7): humanoid, quadruped, or custom; list pose params.
5. **Write the painter**: draw order far limbs -> tail/hair behind -> body -> near limbs ->
   head details -> weapon/accessories -> `outline()`.
6. **Author poses** as keyframe tracks (`POSE`, `MOVES`) and idle/walk procedural motion.
7. **Integrate** (Section 12 checklist) if adding to an existing fighting game.
8. **Verify visually**: render PNGs / headless screenshots of idle, attack, hurt, ult
   close-up; fix anatomy from the screenshots, not from imagination.
9. **Export assets**: any pose can be dumped to a transparent PNG at 1x/2x/3x/6x.

## 4. Reference study: what to extract from photos

For animals (example: Shiba Inu) the recognizable traits are never fur texture — they are:

- **Silhouette**: compact sturdy body, level back, deep chest, moderate neck.
- **Head shape**: broad forehead, a visible "stop" (dip) between forehead and muzzle,
  wedge-shaped muzzle tapering to the nose, full round cheeks.
- **Ears**: size, set width, tilt. Shiba ears are medium triangles, upright, wide-set.
- **Tail**: carried high and curled over the back in a tight sickle/full curl with a
  fluffy plume; underside lighter.
- **Color blocking (urajiro-type patterns)**: cream/white on muzzle sides, lower cheeks,
  jaw, throat, chest bib, belly, inner legs, tail underside. Map these regions explicitly
  as polygons — they are what makes the species read instantly.
- **Eyes**: almond shape, dark iris, thick black rim, slight slant.
- **Legs**: bone thickness; hindquarters have fluffy "pantaloons" (feathering) behind
  the thigh.

Rule: if you squint at the sprite and the species/character is not identifiable, the
signature traits are missing — enlarge them (cheeks, ears, tail curl, hair) before
touching details.

## 5. The rasterizer (copy verbatim)

Frame: logical 150x128 sprite space, supersampled 2x -> 300x256 buffer. Origin `OX,OY`
is the ground point between the feet. `HK` ("head kernel") temporarily scales drawing
around a pivot point so heads can be drawn ~1.18x larger than the body (chibi proportion
trick) — **always reset `HK = null** after the head.

```js
const SW = 150, SH = 128, OX = 75, OY = 110, SS = 2, BW = SW * SS, BH = SH * SS;
const hex = h => { const n = parseInt(h.slice(1), 16);
  return (255 << 24 | (n & 255) << 16 | (n & 0xff00) | (n >> 16)) >>> 0; };
const PAL = {}; const col = h => PAL[h] || (PAL[h] = hex(h));
let buf;                 // Uint32Array view over an ImageData buffer
let HK = null;
function px(x, y, c) { x |= 0; y |= 0;
  if (x >= 0 && x < BW && y >= 0 && y < BH) buf[y * BW + x] = c; }
const TX = x => (HK ? HK[0] + (x - HK[0]) * HK[2] : x) * SS;
const TY = y => (HK ? HK[1] + (y - HK[1]) * HK[2] : y) * SS;
const TL = v => v * (HK ? HK[2] : 1) * SS;

/* Tapered capsule with 3-tone shading. m = [shadow, base, light].
   Light comes from top-left: s is the normalized dot of the surface
   offset with the light direction. */
function limb(ax, ay, bx, by, r1, r2, m) {
  ax = TX(ax); ay = TY(ay); bx = TX(bx); by = TY(by); r1 = TL(r1); r2 = TL(r2);
  const c0 = col(m[0]), c1 = col(m[1]), c2 = col(m[2]);
  const rm = Math.max(r1, r2) + 1, dx = bx - ax, dy = by - ay, L = dx * dx + dy * dy || 1;
  for (let y = Math.floor(Math.min(ay, by) - rm); y <= Math.max(ay, by) + rm; y++)
    for (let x = Math.floor(Math.min(ax, bx) - rm); x <= Math.max(ax, bx) + rm; x++) {
      const t = clamp(((x + .5 - ax) * dx + (y + .5 - ay) * dy) / L, 0, 1);
      const ex = x + .5 - ax - dx * t, ey = y + .5 - ay - dy * t;
      const r = r1 + (r2 - r1) * t, d2 = ex * ex + ey * ey;
      if (d2 > r * r) continue;
      const s = (-ex * .6 - ey * .8) / r;
      px(x, y, s > .42 ? c2 : s < -.3 ? c0 : c1);
    }
}
function poly(p, c) { /* scanline fill of a point list, HK-aware */ ... }
function dot(x, y, c, w = 1, h = 1) { /* solid rect, HK-aware */ ... }
```

Key parameters:

- Shade thresholds: `s > .42` -> light, `s < -.3` -> shadow, else base. Tune once; do not
  per-part tune (consistency is what sells the look).
- Radii are in logical sprite units; `TL()` applies SS and HK scaling.
- Far-side limbs use `dark(m) = [m[0], m[0], m[1]]` to sit one tone deeper.

Browser buffer setup:

```js
const [sp, sg] = mkc(BW, BH);              // offscreen canvas + context
const sImg = sg.createImageData(BW, BH);
buf = new Uint32Array(sImg.data.buffer);
// per frame: drawDog(...) fills buf; then sg.putImageData(sImg, 0, 0);
g.drawImage(sp, x - OX * sc, y - (OY - 2) * sc, SW * sc, SH * sc);
```

Node/PNG export uses the same `buf` with `MS.setBuffer(new Uint32Array(BW * BH))` and a
hand-rolled PNG encoder (zlib `deflateSync`, filter-0 rows). This enables deterministic
asset exports and automated visual tests without a browser.

## 6. Palette system

Every material is a triple `[shadow, base, light]`, authored dark-to-light with enough
value separation to read at 150px wide. Guidelines:

- Base colors should be mid-saturation for cloth, high-value for hair/metal.
- Light tone is for the **top-left rim of each capsule** only — never paint large areas
  with it directly; let `limb()` place it.
- Accent colors (trim, scarf, collar) are single hex strings, used for belts, emblems,
  glows, and FX so the character's FX palette (`fx[4]`) always matches the costume.
- Derive helper shades programmatically when needed:
  `shadeOf('#b56536', -26)` darkens/lightens by an amount (cache results).
- Character entry template:

```js
{
  name: 'MOONSHIRE', tag: '...',
  fx: ['#f4faff', '#b8e4ff', '#6aa8ff', '#16204a'],   // [bright, main, deep, darkest]
  speed: 2.05, power: 1.08, weapon: 'moonshire', fem: 1,
  skin: ['#9a6a52', '#cf9a78', '#f2c8a8'],
  top:  ['#16204a', '#3a4f8a', '#8298cc'],
  pant: ['#101426', '#20263e', '#343c58'],
  hair: ['#b8c8e0', '#dde8f6', '#ffffff'],
  trim: '#ffe9a8', scarf: '#8fd8e0',
  boot: ['#161a2c', '#2c3450', '#485270']
}
```

Stat balance reference (typical fighter): speed 1.7-2.35, power 0.88-1.22. Speed/power
trade-offs define the character archetype; everything else (moves, hitboxes) is shared.

## 7. Outline / rim-light post-pass

Run once after all parts, before `putImageData`. It reads a copy of the buffer:

```js
function outline() {
  const o = col('#140a1c'), src = buf.slice();
  const mixc = (v, r, gg, b, k) => { /* blend pixel v toward (r,gg,b) by k */ };
  for (let y = 3; y < BH - 3; y++) for (let x = 3; x < BW - 3; x++) {
    const i = y * BW + x, v = src[i];
    if (v) {
      if (!src[i - BW*2] || !src[i - 2 - BW]) buf[i] = mixc(v, 255, 240, 205, .5);  // top-left warm rim
      else if (!src[i + 2] || !src[i + BW*3]) buf[i] = mixc(v, 30, 8, 60, .38);     // bottom-right violet shade
      else if (!src[i + 4 + BW*2]) buf[i] = mixc(v, 40, 10, 70, .18);
      else if (y & 1 && x & 1 && !src[i - BW*5]) buf[i] = mixc(v, 255, 240, 210, .16); // dither sparkle
    } else if (src[i-1] || src[i+1] || src[i-BW] || src[i+BW] || src[i-BW-1] || src[i+BW+1])
      buf[i] = o;  // 1px dark outline
  }
}
```

Notes: only run the pass inside bounds 3..BW-3/BH-3 (offsets reach -5 rows). The warm rim
must be applied **before** the violet shade test in the same if-chain, exactly as above.
Outline color `#140a1c` (near-black violet) reads softer than pure black at small sizes.

## 8. Skeletons (FK)

All angles in degrees. `dir(a)` returns a down-based direction for legs:
`[sin(a), cos(a)]` (0 = straight down, positive swings forward). Body/heading directions
use standard `[cos(a), sin(a)]`.

### 8.1 Humanoid (reference implementation)

Pose params `P0`: `{y, x, t, h, a1, a2, b1, b2, f1, f2, k1, k2, w, wlen, rot}` —
torso lean `t`, head `h`, front arm (a1 upper, a2 fore), back arm (b1/b2), front leg
(f1/f2), back leg (k1/k2), weapon angle `w`, weapon length `wlen`.

```js
function skeleton(p, ground) {
  const hip = [OX + p.x, OY - 27 + p.y];
  const leg = (a, b, ox) => { const h = [hip[0] + ox, hip[1]];
    const kn = add(h, dirD(a), 14); return [h, kn, add(kn, dirD(b), 14)]; };
  let f = leg(p.f1, p.f2, 2), k = leg(p.k1, p.k2, -2);
  if (ground) { /* shift hip+legs so the lowest foot sits at OY-2 */ }
  const up = [Math.sin(rad(p.t)), -Math.cos(rad(p.t))];
  const neck = add(hip, up, 19), sh = add(hip, up, 16);
  const arm = (a, b, ox) => { const s = [sh[0] + ox, sh[1]];
    const e = add(s, dirD(a), 11); return [s, e, add(e, dirD(b), 11)]; };
  const head = add(neck, dirFromAngle(p.t + p.h * .6), 8);
  const fa = arm(p.a1, p.a2, 3), ba = arm(p.b1, p.b2, -4);
  return { hip, neck, sh, head, f, k, fa, ba, wd: dirD(p.w), tip: ..., up };
}
```

Ground clamp is essential: without it, feet float or sink whenever leg angles change.

### 8.2 Quadruped (Shiba-style)

Pose params: `{y, t, h, j, x, ear, f1, f2, g1, g2, k1, k2, m1, m2}` — body tilt `t`,
head pitch `h`, jaw open `j` (0..1), ear droop `ear` (0..1), near-front (f), far-front
(g), near-back (k), far-back (m) leg angle pairs.

Construction:

- Body axis `bd = [cos(t), sin(t)]`, body-up `bu = [bd[1], -bd[0]]`.
  `hip = mid - bd*14`, `chest = mid + bd*14`, `mid = [OX+x, OY-31+y]`.
- Neck = `chest + bd*4`, raised; head dir `hd` at angle `t+h`; head center =
  `neck + hd*7`. Snout base/tip along `hd` (short wedge: ~5.5 / ~11.5 units).
- Legs are 11+11 two-bone chains from shoulder/hip offsets; far legs offset (-3..-1, +5)
  and drawn with `dark()` palette first. Ground-clamp all four feet together.
- **Tail**: chain of 5 shrinking capsules starting at `hip - bd*3 + bu*5`, stepping
  back-up, then curling forward over the back (the Shiba sickle curl). Last segments use
  the belly color (plume underside). Add sinusoidal wag per segment.
- **Head painting order** (inside HK scale): skull capsule -> jaw/tongue (if open) ->
  big cream cheek/jaw polygons (urajiro) -> tapered cream muzzle -> forehead stop shadow
  dot -> ears (far then near, inner-ear polygon) -> teeth -> nose + smile line -> almond
  eye with thick black rim, brow spots -> whisker dots -> accessory (bandana/crown).
  Reset `HK = null`, then collar band across the neck + bell.

Anatomy upgrades that matter most (validated by screenshot comparison):

1. **Oversized round cream cheeks** merging into the throat/chest bib — the single
   biggest species cue. Draw as a large polygon covering the lower half of the skull.
2. **Big triangular ears**, wide-set, ~8-9 units tall, thick bases, pale inner ear.
3. **Short wedge muzzle** with a visible stop; black nose ~3 units wide; curved
   "smile" mouth line under the nose.
4. **Thick plume tail** (radii 4.3 -> 2.2) in a tight curl over the back.
5. **Hindquarter feathering**: cream polygon behind the thigh ("pantaloons").
6. **Deep chest** with a long cream bib polygon reaching between the front legs.

### 8.3 Wave chains (hair, scarves, tails)

Secondary motion uses chained capsules with `wave(i) = sin(time*.18 - i*.9) * (1 + i*.45)`:

```js
let q = start;
for (let i = 0; i < 6; i++) {
  const n = [q[0] - 4 - lean, q[1] + 1.6 + wave(i) * .55 - lift];
  limb(q[0], q[1], n[0], n[1], r1 - i * dr, r2 - i * dr, palette);
  q = n;
}
```

`lean/lift` come from horizontal velocity so hair/scarves trail behind movement.

## 9. Animation: poses, tracks, MOVES

Pose interpolation with smoothstep easing:

```js
const mix = (a, b, t) => { const r = {}; for (const k in P0) r[k] = a[k] + (b[k] - a[k]) * t; return r; };
function track(keys, t) {           // keys: [[frame, pose], ...]
  if (t <= keys[0][0]) return keys[0][1];
  for (let i = 1; i < keys.length; i++) if (t <= keys[i][0]) {
    let u = (t - keys[i - 1][0]) / (keys[i][0] - keys[i - 1][0]);
    u = u * u * (3 - 2 * u);
    return mix(keys[i - 1][1], keys[i][1], u);
  }
  return keys[keys.length - 1][1];
}
```

- `POSE` library: `crouch, block, jumpUp, jumpDn, hurt, air, down, win, dash` (humanoid)
  or quadruped equivalents. Build each from `P({...})` overrides of the default pose.
- `MOVES` data per attack: `{dur, hit:[start,end], dmg, stun, kb, box|reach, lunge,
  trail, k: keyframes}`. All fighters share MOVES; per-character feel comes from
  `speed`/`power` stats and the painted weapon.
- Procedural idle: breathing `y = sin(t*.055)*1.3`, blink `(time % 170) < 6`, ear twitch
  when a slow sine crosses a threshold, tail wag frequency scaled by speed.
- Quadruped gait: trot = diagonal pairs in phase. Near-front + far-back use
  `sin(ph)`, far-front + near-back use `sin(ph+PI)`; bend the lower leg with
  `max(0, -cos(ph))` so paws fold during swing-through. Body bob =
  `-abs(sin(ph)) * 2.2`; pitch wobble small.

## 10. The painter (draw order & accessory dispatch)

Canonical draw order for a fighter:

1. Scarf/hair/tail **behind** the body (wave chains).
2. Back arm / far legs (darkened palette `[m0, m0, m1]`).
3. Torso capsules, chest emblem, coat tails/skirt polys, belt.
4. Front leg / near limbs.
5. Head: neck, skull (HK on), hair/ears, face, accessory; HK off.
6. Shoulder guard, chest badge (HK off, normal scale).
7. Weapon in the front hand; front arm over the grip.
8. `outline()`; `putImageData`; return skeleton points (`{head, snoutT|tip, ...}`)
   for hitboxes, trails, and close-ups.

Accessory/weapon variants are dispatched by string keys (`c.weapon`, `c.acc`):

```js
if (c.weapon === 'sword') { blade(fa[2], wd, 30, c); /* tassel */ }
if (c.weapon === 'moonshire') { /* curved crescent saber, see below */ }
if (c.acc === 'band') { /* headband polygon + tails */ }
if (c.acc === 'crown') { /* gold zigzag crown + gems */ }
```

Curved-blade recipe (crescent saber): 10 segments; each step rotates the direction by
`th = -0.011 * (u-8)^1.35` and advances `u` by 3 units from the guard; radii taper
2.2 -> 0.8; silver triple palette; edge highlight dots on the outer normal, shadow dots
on the inner normal, gold speckles every 3rd segment; gold crossguard, wrapped grip
(gold rings), round pommel. Reuse `rot2(d, th)` for the rotation. The same recipe makes
claw arcs, scythes, and boomerangs.

Eyes are data-driven too: iris color by key (`moonshire` -> ice blue, `trident` -> gold,
default brown). Mouth/lips: pink for `fem` characters, skin-shadow otherwise.

## 11. Blitting, portraits, auras, flashes

- World blit: `g.drawImage(sp, -OX, -(OY-2), SW, SH)` inside
  `translate(x, y); scale(face*sc, sc)`. Shadow: ellipse at (x, groundY+5) whose radius
  and alpha shrink with height above ground.
- **Portrait**: render the fighter once at a neutral pose, crop a ~36x36 logical region
  around the returned head point, scale to 52x52 canvas, cache per character.
- **Tint/flash**: copy the sprite canvas, `globalCompositeOperation='source-in'`, fill
  with the flash color, draw that instead while `flash > 0`.
- **Aura/hero silhouette**: same tint canvas drawn 4x offset by 2px at alpha .6 behind
  the sprite (cheap glow outline) — used in ultimate close-ups.
- **Ultimate close-up**: `translate(px, py); scale(5..6)` then
  `drawImage(sp, -(headX+3), -(headY+2), SW, SH)` shows the whole frame scaled so the
  head fills the screen. Add 3 ghost copies trailing behind during the zoom-in.

## 12. FX & game feel (the juice checklist)

- **Weapon trails**: during active frames, record `[prevTipWorld, tipWorld]` per frame
  (max ~7), draw as fading thick strokes in `fx[1]` with a white core.
- **Hit sparks**: 10-26 particles, character `fx` palette + white, gravity .12, sizes
  2-3px; plus an expanding ring (`r += vr`, alpha fades).
- **Damage numbers**: rise 0.5px/frame, fade after ~22 frames, big/heavy hits gold.
- **Hit-stop**: freeze both fighters 2 frames on normal hits, 4 on heavy hits.
- **Screen shake**: `shake = max(shake, kb/60)` capped ~7 (13 on KO); offset by
  random each frame, decay `*= pow(.0018, dt)`.
- **KO slow-mo**: time-scale 0.28 for ~26 frames with a big "K.O!" slam
  (`easeOutBack` scale pop), gong + boom.
- **Landing dust**: 6 particles at touchdown; **guard sparks** blue/white, chip damage
  18% and reduced knockback when blocking.
- **Gauge UI**: rage bar under HP; at 100% pulse gold and show the ULT button.
  Gain: ~1.5x damage dealt, 0.8x damage taken (practice mode: x3 on dealt).

## 13. Ultimate (finisher) cutscene recipe

Structure (total ~470 frames at 60fps in the reference game; timings):

1. **Gather (0-62f)**: fade to dark over the stage, radial rays, converging speed
   lines, drum-ring pulses, attacker silhouette glow.
2. **Title (30-58f)**: brush strokes + big slamming name text (an 'ULTIMATE'
   style banner), `easeOutBack` pop.
3. **Close-up (62-130f)**: giant head crop from the sprite (Section 11), slanted
   "eye band" strip zoom, seal stamp graphic, name + subtitle slide-in.
4. **Scene (130-HITAT=350f)**: camera zoom 1.75 -> 1.06 with punch-in beats at fixed
   frames; per-character scene function (`SCENES[ci]`) paints sky/stage/props and
   animates the hero with `heroAura(ci, pose, x, y, scale, flip, t, color)`.
   `finExtra(k,t)` adds character-specific set pieces; `finFront(k,t)` adds foreground
   particles (petals / rain / snow / sparks keyed by `k`).
5. **Impact (HITAT)**: freeze frame — invert flash, slash polygon sweep, crack lines
   (random-walk polylines), glint; then shockwave rings + shard break of a snapshot.
6. **Aftermath**: hero win pose, loser `down` pose, damage number counts up, seal stamp,
   fade to black. Damage resolved by `finDmg` (base per character x power x guard 0.35
   x AI difficulty) via a `FINBASE` table indexed by character index.

Adding a character's ultimate = append `FIN[k]`, `SCENES[k]`, extend `FINBASE`, and
(optionally) add `finExtra`/`finFront` branches. Never renumber existing entries —
network play and saves index by position.

## 14. Stages painted in code

- Pre-render each stage **once** to an offscreen 384x216 canvas at load:
  gradient sky bands, pixel stars, moon/sun discs, layered ridges (sine-sum silhouettes),
  landmark props (torii gate, Fuji silhouette with snowcap, palms, sakura trees),
  ground strip starting exactly at the fight ground line `GY` with a 3px highlight.
- Deterministic decoration via a hash `hsh(i) = fract(sin(i*127.1+31.7)*43758.5453)` so
  stages look identical every load.
- Animated ambience drawn per frame on top: sakura petals (small pink rects, sine sway),
  sea sparkles + gull strokes, falling snow. Keep counts low (20-40) for mobile perf.
- The ground line must match `GY` or feet will float/sink — draw the ground highlight
  at `GY` and clamp fighters to it.

## 15. Audio (WebAudio, no assets)

- Init on first user gesture (`pointerdown`/`keydown`), resume if suspended.
- Music: lookahead scheduler — pentatonic melody (triangle plucks), bass root pattern
  per 8 steps (Am-F-C-G style), taiko-style sine-drop drum on beats. Step = ~0.205s.
- SFX recipes: jump = sine pitch sweep up; bite = highpass noise snap + square drop;
  hit = sine thump + lowpass noise; block = metallic triangle partials; bark = 2 saw
  bursts sweeping 520->170 Hz through bandpass noise; howl = sine glissando up/down;
  gong = inharmonic partials [196, 294, 415, 587] with staggered decays; boom = deep
  sine drop + lowpass noise. Per-character variations branch on `k`/`ci` with a default
  `else` so new characters always have sound.

## 16. Mobile fullscreen landscape shell

- Canvas internal 384x216 displayed with
  `width: min(100vw, 177.78dvh); aspect-ratio: 16/9; image-rendering: pixelated`.
- `position:fixed` body, `touch-action:none`, `overscroll-behavior:none`,
  `user-select:none`, viewport `user-scalable=no, viewport-fit=cover`.
- Fullscreen: on first gesture call
  `document.documentElement.requestFullscreen({navigationUI:'hide'})` then
  `screen.orientation.lock('landscape')`, both wrapped in `.catch()` (must be in a user
  gesture handler; desktop ignored via `(pointer:coarse)` check).
- Portrait overlay via CSS `@media (orientation:portrait) and (pointer:coarse)` showing
  a "rotate your phone" message with an animated tilting phone glyph.
- Touch controls: HTML buttons absolutely positioned over the canvas corners (left:
  move/guard; right: jump/attack/heavy/skill). Use **Pointer Events** with
  `setPointerCapture` for true multi-touch (one finger per action, simultaneous holds).
  Visual `.act` state while held. Edge-triggered actions are computed from
  previous-frame comparison, so holding a button never auto-repeats attacks.
- A separate pulsing gold ULT button appears only when the local player's gauge is full
  (`body.ultready` class toggled from the game loop).
- Keyboard mirrors the same input struct (P1: A/D/S/W + J/K/L/U; P2: arrows + numpad),
  so the identical build tests well on desktop.

## 17. Integrating a new fighter into an existing game (checklist)

1. Append the character entry to `CH` (never reorder — saves/netplay index by position).
2. Add painter branches keyed by the new `weapon`/`acc` string: back hair length, torso
   extras, head accessory, eye color, mouth, weapon drawing.
3. Weapon trail tip length: extend the ternary chain that picks reach by weapon type.
4. Extending `FINBASE` with the new ultimate base damage; append `FIN` entry and
   `SCENES` function; optional `finExtra`/`finFront`/rise-FX branches guarded by index.
5. Verify auto-layouts: select screen uses `per = ceil(CH.length/2)` rows — with 9
   characters expect 5+4; check panels, tagline, and skill/ult line still fit.
6. Arcade ladders, random picks, and network version checks that use `CH.length`
   adjust automatically; anything hard-coded to 8 characters must be found by grep.
7. Sound dispatch (`sfx.swing/hit/skill/rise/ultHit`): ensure the `else` default branch
   covers the new key, or add a dedicated branch.

## 18. QA protocol (do not skip)

1. `node --check` every JS file and every `<script>` extracted from the built HTML.
2. Headless Chromium (Playwright) at a **mobile landscape viewport** (e.g. 844x390,
   `is_mobile`, `has_touch`): load, screenshot title; tap through menu -> select ->
   choose the new character -> VS -> fight. Assert `S.mode` transitions and capture all
   console/page errors (must be zero).
3. Deterministic combat test: teleport fighters adjacent via page evaluate, freeze the
   CPU (`dummy`), then drive keyboard **and** touch-button events; assert HP drops by
   the expected amounts (light 5 x power, heavy 9 x power, ult waves 5 x ~9).
4. Screenshot idle, walk, bite, charge, bark projectile, air attack, hurt, KO, and the
   ultimate close-up; inspect anatomy/composition from the images and iterate.
5. Portrait viewport screenshot: rotate-overlay must appear.
6. Check fullscreen actually engages after the first tap.

## 19. Common pitfalls

- **Coordinate spaces**: sprite space (150x128, origin OX/OY) vs buffer pixels (xSS) vs
  game world (384x216). Radii and points passed to `limb` are sprite-space; `HK` and SS
  are applied inside the primitives. World conversions must multiply by `face * scale`
  and subtract `OY-2` for the ground anchor.
- **Forgetting `HK = null`** after head drawing corrupts every later primitive.
- **Ground clamp**: compute both feet first, shift the whole skeleton — never clamp per-leg.
- **Outline bounds**: loop 3..BW-3 / 3..BH-3; offsets touch -5 rows.
- **`buf` binding**: painter sets `buf = ibuf` (the ImageData-backed array) each call;
  Node export swaps it via `setBuffer`.
- **Text overflow**: canvas `txt()` at size 6-7 still overflows narrow buttons — shorten
  labels ("Beach" not "Sunset Beach") and check screenshots.
- **Emoji in canvas text** may render as tofu on some systems; prefer ASCII labels and
  drawn icons (paw prints, diamonds) inside the canvas. Emoji are fine in HTML overlays.
- **Ultimate indexing**: `FIN`/`SCENES`/`FINBASE` must all grow together or the game
  crashes only when that character's ultimate fires — test it explicitly.
- **Edge-triggered inputs**: compare against previous frame; a press during hit-stun or
  another attack is buffered only if you re-read inputs each frame — decide deliberately.

## 20. Premium polish checklist

- [ ] Silhouette test: filled-black sprite is identifiable without color.
- [ ] Signature traits oversized (ears, cheeks, tail, hair, weapon curve).
- [ ] Palette harmony: character `fx` colors match costume accents and stage lighting.
- [ ] Idle life: breathing, blinking, ear twitch, tail/hair wave, occasional glance.
- [ ] Attack readability: wind-up pose, active pose, recovery — each visually distinct.
- [ ] Juice: hit-stop, shake, slow-mo KO, landing dust, guard sparks, damage numbers.
- [ ] Cutscene: close-up, name slam with overshoot easing, seal stamp, aftermath pose.
- [ ] UI: portraits cropped from the actual sprite, round-win paw/diamond pips, pulsing
      full-gauge affordance.
- [ ] Mobile: fullscreen on first tap, landscape lock, multi-touch buttons, rotate hint.
- [ ] Performance: pre-rendered stages, cached portraits/palettes, particle caps.
- [ ] Zero console errors in a full autoplay/tap-through run.

## 21. Case study A — Humanoid crescent-blade swordsman

What was built: a silver-haired night swordsman ("Moonshire" pattern) added as a new
fighter to an existing 8-character game without touching its engine.

- **Signature silhouette**: waist-length silver hair swept back, aurora scarf trailing
  horizontal, and an oversized curved saber whose blade arcs like a crescent moon.
- **Palette**: indigo armor (deep blue triple), silver hair (near-white triple), gold trim
  used for guard, belt, chest emblem, and hairpin so every gold pixel tells one story.
- **Custom painter branches** (keyed `weapon === 'moonshire'`): 6-segment back-hair chain;
  crescent-moon hairpin polygon on the hair; chest crescent emblem built from 5 dots on a
  small circle in torso space; ice-blue iris override; curved saber from the Section 10
  recipe (10 segments, rotation `-0.011*(u-8)^1.35`, tinted edge dots, gold speckles).
- **Integration points exercised**: CH entry, eye-color ternary, trail tip length (38),
  `FINBASE[8]`, `FIN[8]` + `SCENES[8]` with a bespoke night/snow scene, snow branch in
  the foreground-particle system, and a crescent-shaped rising-attack trail. The shared
  MOVES animation played unchanged — only stats, paint, and FX differed.
- **Lesson**: a new fighter needs roughly 80% paint/FX/cutscene work and 20% data. Never
  fork the moveset unless the design brief explicitly demands new mechanics.

## 22. Case study B — Quadruped Shiba (reference-driven anatomy)

Trait worksheet filled in from real Shiba Inu photographs. Copy this format for any
species before coding:

| Trait | Reference observation | Sprite implementation (150x128 space) |
|---|---|---|
| Ears | Medium triangles, upright, wide-set, thick base, pale inner | Two polygons, height ~8.6u, bases 8u apart, inner-ear cream/pink inset polygon + grey dot; `ear` param droops tips for hurt/guard |
| Cheeks / urajiro | Huge round cream cheeks merging into throat | Large cream polygon over lower skull (spans ~13u wide), plus a second shadowed cream wedge behind the jaw |
| Muzzle & stop | Short wedge, visible forehead dip, straight bridge | Muzzle length ~11.5u from head center; cream muzzle polygon; dark stop dot at forehead/muzzle junction; light bridge strip on top |
| Eyes | Small almond, dark brown, thick black rim, slight slant | Black rim rect behind white, brown iris, black pupil, white highlight, dark brow line, cream brow spot above inner eye |
| Nose & mouth | Large black nose; lips curve up in a "smile" | Nose ~3.1x2.3u black + highlight; two dark dots forming the rising mouth line; whisker dots on muzzle |
| Neck & chest | Thick neck with ruff; cream bib down the chest | Neck capsule r4.4; cream bib polygon reaching between the front legs |
| Body | Compact, level back, deep chest, tucked waist | Body capsule r10.2->9.4 over a 28u axis; cream belly capsule offset downward |
| Tail | Tight sickle/full curl over the back, fluffy plume, cream underside | 5-segment chain radii 4.3->2.2 curling forward over the hip; last segments cream; wag adds per-segment sine offset |
| Hind legs | Strong angulation, fluffy "pantaloons" behind thigh | Upper segment r5.4; cream feathering polygon behind the thigh |
| Front legs | Straight sturdy columns | Upper r4.2, cream paw/sock segment, compact paw capsule |
| Coat pattern | Red top, cream underside (urajiro), darker guard hairs on back | Fur triple for top, cream belly/cheek/muzzle/inner-leg/tail-underside regions in `c.belly` |

Validation method: screenshot idle/bite/ult-close-up and compare against the reference
photo side by side. The two fixes that mattered most were enlarging the cream cheek
polygon and thickening/tightening the tail curl — silhouette traits, not texture.

## 23. Frame-data & moveset design

Define every attack as: **startup** (frames before hitbox), **active** (hitbox frames),
**recovery** (vulnerable tail). `dur = startup + active + recovery`.

Worked example (quadruped duel game, 60fps frames):

| Move | Dur | Active | Dmg | Stun | Knockback | Reach | Notes |
|---|---|---|---|---|---|---|---|
| Bite (light) | 18 | 6-10 | 5 | 17 | 150 | 54 | low startup, chains into itself |
| Headbutt charge (heavy) | 28 | 10-17 | 9 | 25 | 300 | 60 | backward step-in startup, long lunge 330px/s, launches |
| Bark wave (special) | 32 | spawn@12 | 7 | 19 | 210 | projectile | full-screen zoning, blocked chip |
| Air bite | 20 | 6-12 | 7 | 20 | 230 | 56 | jump-in attack, cancels on landing |
| Ultimate waves | cinematic | 5 hits | 9/wave | - | - | screen | blocked = 2/hit |

Rules of thumb:

- Measure **reach from the weapon/head tip's world position**, not the body center.
  A 54u reach from center with a 12u snout reads as a ~42u gap — tune by screenshot.
- Light attacks: startup 4-7f. Heavy: 9-14f with visible anticipation (crouch, lean back).
- Advantage ≈ (stun inflicted) - (recovery remaining when the hit lands). Keep lights
  slightly plus on hit, minus on whiff; heavies minus unless they connect clean.
- Hit-stop 2f (light) / 4f (heavy) sells impact more than extra damage numbers.
- Every whiffed heavy should be punishable: recovery long enough for a light attack.

## 24. Balancing numbers

With HP = 100: light 4-6, heavy 8-10, projectile 6-8, ultimate total 35-50 (guarded
~15% total). Round timer 99s, rounds-to-win 2.

Archetype grid (speed x power): rushdown (2.2+ speed, 0.85-0.95 power), balanced
(1.9-2.05, 1.05-1.12), powerhouse (1.7, 1.2), boss (1.9, 1.15, scale 1.12). Scale
(size) multiplies reach and sprite size but not damage directly.

Rage (ultimate gauge) economy: gain ≈ 1.5x damage dealt, 0.8x damage taken; first
ultimate typically available after ~60% of a round's fighting. Practice/training modes
may multiply gains (x2-x3) so players can lab the ultimate.

Difficulty multipliers for AI: damage x0.7 / x1.0 / x1.15, reaction interval
27f / 17f / 11f, guard probability 6% / 18% / 34% (easy/normal/hard).

## 25. AI opponent design (intent state machine)

Minimal viable AI that feels alive:

```
think timer expires -> pick intent by distance & context:
  opponent attacking & roll < guardChance(difficulty) -> GUARD (hold 12-30f)
  rage full & dist < 240                              -> ULTIMATE pulse
  dist > 155: APPROACH (84%) / JUMP-IN (16%)
  dist 72-155: APPROACH 55% / SPECIAL 23% / HEAVY 22%
  dist < 72:  LIGHT 52% / HEAVY 20% / RETREAT 12% / GUARD 16%
while intent active: emit movement keys; attack intents are 1-frame pulses
airborne: drift toward opponent, air-attack when close (probability by difficulty)
```

- Re-decide on a timer (reaction frames), not every frame — instant reactions feel unfair.
- Randomness is a feature: identical deterministic AI gets solved in minutes.
- Training dummy: `dummy = true` zeroes all inputs forever (never read the human's keys).
- Arcade ladders ramp difficulty per floor (easy -> normal -> hard) and end on the boss
  archetype; exclude the player's current character from early floors.

## 26. Export pipeline & sprite-sheet spec

Asset naming: `{character}_{pose}@{$scale}x.png` (e.g. `moonshire_slash@3x.png`),
pose sheets: `{character}_poses.png` with uniform gaps (24-28px) and a shared baseline.

- Always export with **transparent background** (alpha 0 outside the silhouette +
  outline pass applied). Verify against both black and white backgrounds.
- Offer 1x (native 300x256), 3x (900x768), 6x (1800x1536) nearest-neighbor scales.
- Ship an anchor manifest alongside sheets:

```json
{ "frame": "moonshire_idle@3x.png", "w": 900, "h": 768,
  "anchorX": 225, "anchorY": 328, "groundY": 324 }
```

`anchorX/anchorY` = sprite-space origin (OX, OY-2) multiplied by SS and scale, so game
engines can place feet exactly. Deterministic painter = reproducible exports; regenerate
all assets after any palette or pose change and bump the asset version.

## 27. Performance budgets (mobile 60fps)

- Sprite buffer 300x256 = 76,800 px. `limb()` cost is its bounding box; keep radii
  honest (body ≤ 10.5u) and far limbs simplified.
- Pre-render stages and portraits **once**; cache palettes (`PAL`) and shade derivations.
- Particle caps: sparks ≤ 260 alive, rings/numbers small constant sets; recycle by
  splicing dead entries.
- `outline()` copies the buffer (`buf.slice()`) — acceptable once per fighter per frame;
  do not call it per limb.
- Avoid allocations in hot loops (reuse pose objects via `mix` into a scratch object
  only if profiling demands it; clarity first, then optimize).
- Target: full frame (2 fighters + FX + stage) under ~8ms on a mid-range phone GPU/CPU;
  measure with a simple long-task/`performance.now()` HUD during development.

## 28. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Feet float or sink when legs move | Ground clamp missing or per-leg | Clamp whole skeleton by lowest foot to OY-2, once |
| Head huge/tiny or detached | HK left enabled; head pivot wrong | Reset `HK = null` after head; pivot at head center +3y |
| Thick crusty outline | Outline run at wrong scale or twice | Run once, after all drawing, inside 3px bounds |
| Sprite looks blurry | Smoothing enabled on blit canvas | `imageSmoothingEnabled = false` on every context; CSS `image-rendering: pixelated` |
| Attacks pass through opponent | Reach measured from center, or facing stale | Measure from tip world point; update facing only in neutral states |
| Crash only when new character uses ultimate | FIN/SCENES/FINBASE lengths differ | Grow all three tables together; test the ultimate explicitly |
| Holding attack button auto-repeats | Edge detection missing | Compare input vs previous frame (`pr[k] = cur && !prev`) |
| Multi-touch: second finger drops first | Mouse events instead of Pointer Events | Pointer Events + `setPointerCapture` per button |
| Fullscreen request rejected | Not in a user gesture, or desktop | Call from `pointerdown`; guard with `(pointer:coarse)`; catch promise |
| Text spills out of buttons | Label too long for 6-7px font | Shorten labels ("Beach" vs "Sunset Beach"); verify by screenshot |
| Character unidentifiable at small size | Signature traits too subtle | Enlarge ears/cheeks/tail/hair/weapon curve; silhouette test |

## 29. Glossary

- **FK (forward kinematics)** — joint positions computed from preset angles down the chain.
- **Supersampling (SS)** — drawing at 2x and downscaling the blit for crisper pixel edges.
- **HK (head kernel)** — temporary scale-around-pivot transform for oversized heads.
- **3-tone palette** — `[shadow, base, light]` triple per material.
- **Urajiro** — cream/white underside pattern (muzzle, cheeks, chest, belly, inner legs).
- **Hit-stop** — brief freeze of both fighters on contact; sells impact.
- **Frame advantage** — who can act first after a blocked/landed hit, in frames.
- **Whiff** — an attack that misses entirely; recovery is the punishment window.
- **Chip damage** — reduced damage taken while guarding (18% here).
- **Anchor point** — ground origin inside the sprite frame, used for placement/export.

## 30. Changelog

- **v3.0** — Skeleton chooser guide, palette/value theory with grayscale QA,
  animation-timing principles, quadruped gait table, suite map to sibling skills,
  and Appendix D: a complete tested starter engine (code, not pseudocode).
- **v2.0** — Added two worked case studies (humanoid crescent swordsman; quadruped
  Shiba trait worksheet), frame-data design table, balancing numbers and AI intent
  state machine, sprite export spec with anchor manifest, mobile performance budgets,
  troubleshooting table, and glossary.
- **v1.0** — Initial pipeline: software capsule rasterizer, 3-tone palettes, outline
  post-pass, humanoid/quadruped skeletons, pose tracks and MOVES, portraits/auras,
  ultimate cutscene recipe, code-painted stages, WebAudio chiptune SFX, mobile
  fullscreen touch shell, and headless QA protocol.

Versioning: bump minor when adding case studies/tables; bump major when a core
algorithm (shading thresholds, outline pass, skeleton conventions) changes — downstream
assets may need regeneration after a major bump.

## 31. Choosing a skeleton: decision guide

- **Humanoid** (fighter with weapon): two legs, two arms, head on a torso axis. Best when
  the character wields tools, wears clothes/armor, or must read poses at a glance
  (block/hurt/win silhouettes differ strongly). Default choice for fighting-game rosters.
- **Quadruped** (dogs, cats, wolves, horses): horizontal body axis, four two-bone legs,
  head on a pitch axis, tail chain. Best for animal characters; attacks are head/jaw or
  shoulder driven rather than arm driven.
- **Custom** (birds, serpents, robots, blobs): keep the same primitives and FK plumbing;
  replace only the joint layout. Wings = arm chains with feather polys; serpent = long
  wave chain with `add` steps; mech = humanoid params with blockier radii and zero
  secondary cloth motion.

Never mix conventions inside one character: pick the axis model first, then author every
pose in that model's parameter space.

## 32. Palette theory & value checks

- Build a **value hierarchy** first: background (darkest or lightest) < costume mid <
  skin/hair/fur light < FX brightest. If the character pops on the stage in grayscale,
  color mistakes cannot hide it. Recommended QA: export a pose PNG, convert to grayscale,
  and confirm the silhouette still separates from the backdrop.
- Limit each character to roughly 12-18 distinct hues; variants swap triples wholesale
  (same shapes, new palette) — the cheapest roster expansion there is.
- Saturation budget: keep costume saturation ≤ 60% and reserve >80% saturation for FX,
  glows, and telegraphs (projectile color = incoming danger must never match a costume).
- Color-vision safety: never encode "blocked vs hit" or "charged vs not" by hue alone;
  pair color with shape, motion, or text (e.g. pulsing + gold + ULT label).

## 33. Animation timing for sprites (principles applied)

- **Anticipation**: 4-6f opposite-motion wind-up before strikes (crouch before a charge,
  head pull-back before a bite).
- **Follow-through**: hair/scarf/tail chains keep moving 6-12f after the body stops;
  wave-chain lag creates this for free.
- **Arcs**: poses travel on arcs — jump poses blend airUp -> airDn by vertical velocity
  sign; landings squash 3-4f (`y+2`, legs splay) then recover.
- **Frame budgets**: idle loop seamless (breathing period divides blink cycle 170f);
  walk cycles must loop at the trot frequency with diagonal pairs; attacks use the
  frame-data table (Section 23 style) rather than raw aesthetics.
- **Smear frames**: at 2x supersampling a 1-frame pose between keyframes reads as motion
  blur; the trail system (head/tip points) provides intentional smears — use those
  instead of extra poses.

## 34. Quadruped gaits (phase offsets)

Legs labelled near-front (NF), far-front (FF), near-back (NB), far-back (FB).
`ph` advances with distance travelled (stride frequency ~ speed).

| Gait | NF | FF | NB | FB | Body |
|---|---|---|---|---|---|
| Walk (4-beat) | 0 | PI/2 | PI | 3PI/2 | minimal bob |
| Trot (2-beat) | 0 | PI | PI | 0 | bob `-abs(sin(ph))*2.2` |
| Bound | 0 | 0 | PI | PI | pitch rock `sin(ph)*4` |
| Gallop | 0.3 | 0 | PI+0.3 | PI | pitch rock `sin(ph)*6`, airtime |

Lower-leg fold during swing: `fold = max(0, -cos(phase)) * amount`. Diagonal-pair orders
(NF+FB, FF+NB) are the trot default; use walk for slow/heavy characters, gallop poses for
charge attacks regardless of locomotion gait.

## 35. Suite map (which skill for which job)

This flagship skill covers character painting and poses. Its sibling skills in the same
repository cover the surrounding systems — load them together for a complete game:

| Need | Skill |
|---|---|
| Character look, skeletons, poses, accessories, portraits | `pixel-character-asset` (this skill) |
| Fighter states, hit detection, rounds, AI opponents, camera | `retro-fighting-engine` |
| Painted stages and ambience particles | `pixel-stage-painter` |
| Chiptune music and synthesized SFX | `chiptune-audio-synth` |
| Mobile fullscreen landscape + touch controls | `mobile-web-game-shell` |
| Headless verification and screenshot QA | `headless-game-qa` |

## 36. Code appendix placement note

Appendix D (next) contains a complete, tested, copy-paste starter engine: rasterizer,
humanoid skeleton, pose tracks, and a working crescent-saber character painter with PNG
export. Start projects from it and replace the sample character's palette/pose data.


## Appendix D — Complete starter engine (tested code)

Full working module: supersampled rasterizer, humanoid FK skeleton, pose tracks,
crescent-saber character painter, outline pass, and Node/browser dual exports.
Copy it as-is and swap the `MOONSHIRE` palette/pose data for your own character.

```js
(function (root, factory) {
  if (typeof module === 'object' && module.exports) module.exports = factory();
  else root.MS = factory();
})(typeof self !== 'undefined' ? self : this, function () {
  'use strict';

  
  const SW = 150, SH = 128, OX = 75, OY = 110;
  const SS = 2, BW = SW * SS, BH = SH * SS;

  const hex = h => {
    const n = parseInt(h.slice(1), 16);
    return (255 << 24 | (n & 255) << 16 | (n & 0xff00) | (n >> 16)) >>> 0
  };
  const PAL = {};
  const col = h => PAL[h] || (PAL[h] = hex(h));

  let buf = null, HK = null;

  function px(x, y, c) {
    x |= 0; y |= 0;
    if (x >= 0 && y >= 0 && x < BW && y < BH) buf[y * BW + x] = c
  }
  const TX = x => (HK ? HK[0] + (x - HK[0]) * HK[2] : x) * SS,
    TY = y => (HK ? HK[1] + (y - HK[1]) * HK[2] : y) * SS,
    TL = v => v * (HK ? HK[2] : 1) * SS;

  
  function limb(ax, ay, bx, by, r1, r2, m) {
    ax = TX(ax); ay = TY(ay); bx = TX(bx); by = TY(by);
    r1 = TL(r1); r2 = TL(r2);
    const c0 = col(m[0]), c1 = col(m[1]), c2 = col(m[2]);
    const rm = Math.max(r1, r2) + 1,
      dx = bx - ax, dy = by - ay, L = dx * dx + dy * dy || 1;
    for (let y = Math.floor(Math.min(ay, by) - rm); y <= Math.max(ay, by) + rm; y++)
      for (let x = Math.floor(Math.min(ax, bx) - rm); x <= Math.max(ax, bx) + rm; x++) {
        let t = clamp(((x + .5 - ax) * dx + (y + .5 - ay) * dy) / L, 0, 1),
          ex = x + .5 - ax - dx * t,
          ey = y + .5 - ay - dy * t,
          r = r1 + (r2 - r1) * t,
          d = ex * ex + ey * ey;
        if (d > r * r) continue;
        const s = (-ex * .6 - ey * .8) / r;
        px(x, y, s > .42 ? c2 : s < -.3 ? c0 : c1)
      }
  }

  function poly(p, c) {
    c = col(c);
    p = p.map(q => [TX(q[0]), TY(q[1])]);
    let y0 = 999, y1 = -999;
    for (const q of p) { y0 = Math.min(y0, q[1]); y1 = Math.max(y1, q[1]) }
    for (let y = Math.floor(y0); y <= y1; y++) {
      const xs = [], yc = y + .5;
      for (let i = 0; i < p.length; i++) {
        const a = p[i], b = p[(i + 1) % p.length];
        if ((a[1] <= yc && b[1] > yc) || (b[1] <= yc && a[1] > yc))
          xs.push(a[0] + (yc - a[1]) / (b[1] - a[1]) * (b[0] - a[0]))
      }
      xs.sort((a, b) => a - b);
      for (let i = 0; i + 1 < xs.length; i += 2)
        for (let x = Math.round(xs[i]); x < Math.round(xs[i + 1]); x++) px(x, y, c)
    }
  }

  function dot(x, y, c, w = 1, h = 1) {
    c = col(c);
    x = TX(x); y = TY(y);
    w = Math.max(1, Math.round(TL(w)));
    h = Math.max(1, Math.round(TL(h)));
    for (let j = 0; j < h; j++)
      for (let i = 0; i < w; i++) px(x + i, y + j, c)
  }

  
  function outline() {
    const o = col('#140a1c'), src = buf.slice();
    const mixc = (v, r, gg, b, k) => {
      const R0 = v & 255, G0 = v >> 8 & 255, B0 = v >> 16 & 255;
      return (255 << 24 | (B0 + (b - B0) * k) << 16 | (G0 + (gg - G0) * k) << 8 | (R0 + (r - R0) * k)) >>> 0
    };
    for (let y = 3; y < BH - 3; y++)
      for (let x = 3; x < BW - 3; x++) {
        const i = y * BW + x, v = src[i];
        if (v) {
          if (!src[i - BW * 2] || !src[i - 2 - BW]) buf[i] = mixc(v, 255, 240, 205, .5);
          else if (!src[i + 2] || !src[i + BW * 3]) buf[i] = mixc(v, 30, 8, 60, .38);
          else if (!src[i + 4 + BW * 2]) buf[i] = mixc(v, 40, 10, 70, .18);
          else if (y & 1 && x & 1 && !src[i - BW * 5]) buf[i] = mixc(v, 255, 240, 210, .16)
        } else if (src[i - 1] || src[i + 1] || src[i - BW] || src[i + BW] || src[i - BW - 1] || src[i + BW + 1]) buf[i] = o
      }
  }

  
  const clamp = (v, a, b) => v < a ? a : v > b ? b : v;
  const lerp = (a, b, t) => a + (b - a) * t;
  const dir = a => [Math.sin(a * Math.PI / 180), Math.cos(a * Math.PI / 180)];
  const add = (p, d, l) => [p[0] + d[0] * l, p[1] + d[1] * l];
  const rot2 = (d, th) => [d[0] * Math.cos(th) - d[1] * Math.sin(th), d[0] * Math.sin(th) + d[1] * Math.cos(th)];

  
  const P0 = { y: 0, x: 0, t: 8, h: 0, a1: 35, a2: 95, b1: -5, b2: 75, f1: 32, f2: 8, k1: -28, k2: -38, w: 125, wlen: 27, rot: 0 };
  const P = o => Object.assign({}, P0, o);
  const mix = (a, b, t) => { const r = {}; for (const k in P0) r[k] = a[k] + (b[k] - a[k]) * t; return r };

  function track(keys, t) {
    if (t <= keys[0][0]) return keys[0][1];
    for (let i = 1; i < keys.length; i++)
      if (t <= keys[i][0]) {
        let u = (t - keys[i - 1][0]) / (keys[i][0] - keys[i - 1][0]);
        u = u * u * (3 - 2 * u);
        return mix(keys[i - 1][1], keys[i][1], u)
      }
    return keys[keys.length - 1][1]
  }

  const POSE = {
    crouch: P({ y: 12, t: 30, f1: 70, f2: -5, k1: -20, k2: -85, a1: 40, a2: 120 }),
    block:  P({ y: 4, t: -6, a1: 70, a2: 165, b1: 50, b2: 150, w: 185, f1: 28, k1: -32 }),
    hurt:   P({ t: -28, h: -20, x: -3, a1: -30, a2: 10, b1: -70, b2: -40, f1: 35, f2: 20, k1: -10, k2: -30, w: 20 }),
    air:    P({ t: -55, h: -20, a1: 150, a2: 170, b1: -120, b2: -140, f1: 60, f2: 20, k1: 20, k2: -20, w: 190 }),
    down:   P({ rot: -90, t: -6, a1: 40, a2: 60, b1: -30, b2: -20, f1: 25, f2: 5, k1: -5, k2: -20, w: 90 }),
    win:    P({ t: -4, a1: 165, a2: 178, b1: -20, b2: 40, f1: 18, f2: 4, k1: -18, k2: -10, w: 180 }),
    dash:   P({ t: 38, h: -20, a1: -35, a2: 20, b1: -75, b2: -60, f1: 65, f2: -10, k1: -55, k2: -75, w: -70 })
  };

  const SLASH = [
    [0, P({})],
    [4, P({ t: -2, x: -2, y: 2, a1: -35, a2: 105, b1: 35, b2: 115, w: 200, k1: -24 })],
    [8, P({ t: 22, x: 4, a1: 85, a2: 175, b1: -45, b2: -5, w: 305, wlen: 31, f1: 48, f2: -8, k1: -42, k2: -28 })],
    [12, P({ t: 14, x: 3, a1: 70, a2: 165, b1: -20, b2: 10, w: 310, wlen: 31, f1: 40, f2: -4, k1: -36 })],
    [20, P({})]
  ];
  const UPSLASH = [
    [0, P({})],
    [5, P({ t: 4, y: 1, a1: 105, a2: 55, b1: -50, b2: -80, w: 15 })],
    [10, P({ t: -8, y: -1, a1: 155, a2: 145, b1: -90, b2: -110, w: -65, wlen: 31, k1: -40 })],
    [16, P({})]
  ];

  
  const MOONSHIRE = {
    name: 'MOONSHIRE',
    tag: 'Lang Nguyet Kiem Khach · dao trang khuyet, khan aurora',
    skin: ['#9a6a52', '#cf9a78', '#f2c8a8'],
    top:  ['#16204a', '#3a4f8a', '#8298cc'],
    pant: ['#101426', '#20263e', '#343c58'],
    hair: ['#b8c8e0', '#dde8f6', '#ffffff'],
    trim: '#ffe9a8',
    scarf: '#8fd8e0',
    boot: ['#161a2c', '#2c3450', '#485270'],
    fx: ['#f4faff', '#b8e4ff', '#6aa8ff', '#3c5aa8']
  };

  
  function skeleton(p, ground) {
    const hip = [OX + p.x, OY - 27 + p.y];
    const leg = (a, b, ox) => {
      const h = [hip[0] + ox, hip[1]],
        kn = add(h, dir(a), 14),
        ft = add(kn, dir(b), 14);
      return [h, kn, ft]
    };
    let f = leg(p.f1, p.f2, 2), k = leg(p.k1, p.k2, -2);
    if (ground) {
      const dy = OY - 2 - Math.max(f[2][1], k[2][1]);
      hip[1] += dy;
      for (const l of [f, k]) for (const q of l) q[1] += dy
    }
    const up = [Math.sin(p.t * Math.PI / 180), -Math.cos(p.t * Math.PI / 180)],
      neck = add(hip, up, 19),
      sh = add(hip, up, 16);
    const arm = (a, b, ox) => {
      const s = [sh[0] + ox, sh[1]],
        e = add(s, dir(a), 11),
        h = add(e, dir(b), 11);
      return [s, e, h]
    };
    const head = add(neck, [Math.sin((p.t + p.h) * .6 * Math.PI / 180), -Math.cos((p.t + p.h) * .6 * Math.PI / 180)], 8);
    const fa = arm(p.a1, p.a2, 3), ba = arm(p.b1, p.b2, -4);
    const wd = dir(p.w), tip = add(fa[2], wd, p.wlen || 27);
    return { hip, neck, sh, head, f, k, fa, ba, wd, tip, up }
  }

  
  function drawMoonshire(c, p, time, vx) {
    buf.fill(0);
    const s = skeleton(p, true),
      { hip, neck, head, f, k, fa, ba, wd } = s,
      dark = m => [m[0], m[0], m[1]];
    const wave = i => Math.sin(time * .18 - i * .9) * (1 + i * .45);

    
    let q = [neck[0] - 2, neck[1] + 2];
    for (let i = 0; i < 6; i++) {
      const n = [q[0] - 4 - Math.min(2, Math.abs(vx) * .4), q[1] + 1.6 + wave(i) * .55 - Math.min(2, Math.abs(vx) * .5)];
      limb(q[0], q[1], n[0], n[1], 2.8 - i * .3, 2.5 - i * .3, [c.top[0], c.scarf, c.scarf]);
      q = n
    }
    
    let h = [head[0] - 4, head[1] - 3];
    for (let i = 0; i < 6; i++) {
      const n = [h[0] - 3.6, h[1] + 2.4 + wave(i) * .5];
      limb(h[0], h[1], n[0], n[1], 4 - i * .55, 3.5 - i * .55, c.hair);
      h = n
    }

    const drawArm = (a, m, sk) => {
      limb(...a[0], ...a[1], 3.4, 2.8, m);
      limb(...a[1], ...a[2], 2.8, 2.4, sk);
      limb(...add(a[1], dir(0), 0), ...add(a[1], [(a[2][0] - a[1][0]) / 11, (a[2][1] - a[1][1]) / 11], 3), 3.3, 3, m);
      limb(...a[2], ...a[2], 3.1, 3.1, c.boot) 
    };
    const drawLeg = (l, m, b) => {
      limb(...l[0], ...l[1], 5, 4, m);
      limb(...l[1], ...l[2], 4.2, 2.8, m);
      const mid = [lerp(l[1][0], l[2][0], .45), lerp(l[1][1], l[2][1], .45)];
      limb(...mid, ...l[2], 3.4, 3, b);
      limb(...l[2], l[2][0] + 4.5, l[2][1] + .6, 2.8, 2.2, b);
      dot(mid[0] - 2, mid[1] - 1, c.trim, 5, 1)
    };

    drawArm(ba, dark(c.top), dark(c.skin));
    drawLeg(k, dark(c.pant), dark(c.boot));

    
    const up = s.up, sd = [-up[1], up[0]];
    const at = (u, v) => [hip[0] + up[0] * u + sd[0] * v, hip[1] + up[1] * u + sd[1] * v];
    limb(...at(0, 0), ...at(8, 0), 5.6, 5, c.top);
    limb(...at(8, 0), ...at(15, 1), 5.4, 7.2, c.top);
    poly([at(17, 0), at(17, 4.5), at(8, 2)], c.skin[1]);
    
    for (let u = 4; u < 17; u += .6) {
      const v = (u - 4) * .34;
      const a = at(u, v - 1.5);
      dot(a[0], a[1], c.trim)
    }
    
    const em = at(11.5, 1.2);
    for (let e = 0; e <= 4; e++) {
      const th = (-70 + e * 35) * Math.PI / 180,
        ox = Math.cos(th) * 2.2, oy = Math.sin(th) * 2.2;
      dot(em[0] + sd[0] * ox + up[0] * oy, em[1] + sd[1] * ox + up[1] * oy, e === 2 ? '#fff6c0' : c.trim, 1.4, 1.4)
    }

    drawLeg(f, c.pant, c.boot);

    
    const fw = wave(2) - vx * 1.2, bw = wave(4) - vx * 2;
    poly([at(2, 1), at(2, 5), [hip[0] + 9 + fw, hip[1] + 19], [hip[0] + 2 + fw, hip[1] + 20]], c.top[1]);
    poly([at(2, 5), [hip[0] + 9 + fw, hip[1] + 19], [hip[0] + 7 + fw, hip[1] + 19]], c.trim);
    poly([at(2, -5), at(2, -1), [hip[0] - 7 + bw, hip[1] + 19], [hip[0] - 15 + bw, hip[1] + 16]], c.top[0]);
    poly([at(2, -5), [hip[0] - 15 + bw, hip[1] + 16], [hip[0] - 12 + bw, hip[1] + 16]], c.trim);

    
    limb(...at(1, -5.5), ...at(1, 5.5), 2.4, 2.4, [c.pant[0], c.trim, '#fff0a8']);
    const sw = wave(2) * .8;
    poly([at(0, 1), at(0, 5), [at(0, 5)[0] + 2 + sw - vx, hip[1] + 12], [at(0, 1)[0] - 1 + sw - vx, hip[1] + 10]], c.top[1]);
    poly([at(0, -5), at(0, -2), [hip[0] - 7 + sw - vx * 1.5, hip[1] + 11], [hip[0] - 10 + sw - vx * 1.5, hip[1] + 9]], c.top[0]);

    
    const [hx, hy] = head;
    limb(neck[0], neck[1], hx, hy + 3, 2.6, 2.6, c.skin);
    HK = [hx, hy + 5, 1.14];
    limb(hx, hy, hx + .5, hy + 1.5, 6.6, 5.8, c.skin);
    dot(hx - 3, hy + 1, c.skin[0], 2, 3);
    
    poly([
      [hx - 8, hy + 2], [hx - 7.5, hy - 5], [hx - 3, hy - 9], [hx + 4, hy - 9],
      [hx + 8, hy - 4], [hx + 7, hy - 1], [hx + 5, hy - 4], [hx + 3, hy - 1],
      [hx + 1, hy - 4], [hx - 1, hy], [hx - 3, hy - 1], [hx - 5, hy + 5]
    ], c.hair[1]);
    poly([[hx - 5, hy - 6], [hx - 1, hy - 8], [hx + 4, hy - 8], [hx + 1, hy - 6], [hx - 3, hy - 5]], c.hair[2]);
    
    {
      const cxs = hx + 5.8, cys = hy - 7.4, pts = [];
      for (let a = -40; a <= 220; a += 20) {
        const th = a * Math.PI / 180;
        pts.push([cxs + Math.cos(th) * 4.6, cys + Math.sin(th) * 4.6])
      }
      for (let a = 220; a >= -40; a -= 20) {
        const th = a * Math.PI / 180;
        pts.push([cxs + 1.7 + Math.cos(th) * 2.7, cys + .4 + Math.sin(th) * 2.7])
      }
      poly(pts, c.trim);
      dot(cxs + 1.9, cys - 3.1, '#fff6c0', 1.3, 1.3)
    }
    
    const blink = (time % 170) < 6;
    if (blink) dot(hx + 2, hy + 1, '#140a1c', 4, .5);
    else {
      dot(hx + 1.5, hy - .5, '#ffffff', 4, 3);
      dot(hx + 3.5, hy - .5, '#8fc8ff', 2, 3);
      dot(hx + 4, hy, '#140a1c', 1, 2);
      dot(hx + 4.5, hy - .5, '#ffffff', .5, 1);
      dot(hx + 1, hy - 1, '#140a1c', 5, .5)
    }
    dot(hx + 1, hy - 2.5, c.hair[0], 4, .5);
    dot(hx + 4, hy - 2, c.hair[0], 1.5, .5);
    dot(hx + 1, hy + 3, c.skin[2], 1.5, .5);
    dot(hx + 6, hy + 2, c.skin[0], .5, 1);
    for (const [a, b, n] of [[-6, -4, 5], [-3, -6, 6], [1, -6, 5], [-7, 0, 4]])
      for (let i = 0; i < n; i++) dot(hx + a + i * .5, hy + b + i * .7, c.hair[2], .5, .5);
    dot(hx + 3, hy + 4, '#c86a7a', 3, 1);
    dot(hx + 1, hy + 3, '#e8a0b0', 2, 1);
    HK = null;

    
    {
      const q2 = fa[0];
      limb(q2[0] - 2, q2[1] - .5, q2[0] + 2.5, q2[1] + .5, 4, 3.6, [c.pant[0], c.trim, '#fff6c8']);
      dot(q2[0], q2[1], '#6aa8ff', 1.5, 1.5);
      const m2 = at(11, 3);
      for (const [a, b] of [[0, -1.5], [-1.5, 0], [0, 0], [1.5, 0], [0, 1.5]])
        dot(m2[0] + a, m2[1] + b, c.trim, 1.5, 1.5);
      dot(m2[0] + .3, m2[1] + .3, '#ffffff', .5, .5);
      for (let v = -4.5; v <= 4.5; v += 2) {
        const a2 = at(2.6, v);
        dot(a2[0], a2[1], '#fff0a8', .5, 1)
      }
    }

    
    const gold = ['#8a6a12', '#ffd86b', '#fff6c0'],
      silver = ['#7d8db8', '#c9d8ee', '#ffffff'];
    const hb = fa[2], nb = [-wd[1], wd[0]];
    limb(...add(hb, wd, -5), ...add(hb, wd, 7), 1.7, 1.5, ['#12121f', '#3c3c58', '#7a7a9c']);
    for (const u of [-3, 0, 3, 6]) {
      const qq = add(hb, wd, u);
      limb(...add(qq, nb, 1.4), ...add(qq, nb, -1.4), 1, 1, gold)
    }
    const pom = add(hb, wd, -6.5);
    limb(pom[0], pom[1], pom[0], pom[1], 2.3, 2.3, silver);
    dot(pom[0] - .8, pom[1] - .8, '#ffffff', 1, 1);
    const gd = add(hb, wd, 8);
    limb(...add(gd, nb, 3), ...add(gd, nb, -3), 1.4, 1.4, gold);
    
    let prev = gd, tipPt = gd;
    for (let i = 1; i <= 10; i++) {
      const u = 8 + i * 3,
        th = -.011 * Math.pow(u - 8, 1.35),
        d2 = rot2(wd, th),
        q3 = add(hb, d2, u);
      limb(prev[0], prev[1], q3[0], q3[1], 2.2 - (i - 1) * .14, 2.2 - i * .14, silver);
      const eo = add(q3, nb, 1.6);
      dot(eo[0], eo[1], '#ffffff');
      if (i % 2) { const ei = add(q3, nb, -1.2); dot(ei[0], ei[1], '#8fa0c8') }
      if (i % 3 === 0) dot(q3[0], q3[1], c.trim, 1.3, 1.3);
      prev = q3; tipPt = q3
    }
    dot(tipPt[0], tipPt[1], '#ffffff', 2, 2);

    drawArm(fa, c.top, c.skin);
    limb(fa[0][0], fa[0][1], fa[0][0], fa[0][1], 4.3, 4.3, [c.top[0], c.trim, '#fff0a8']);
    outline();
    return { sk: s, tip: tipPt, hand: hb }
  }

  return {
    SW, SH, OX, OY, SS, BW, BH,
    P0, P, POSE, SLASH, UPSLASH, track,
    MOONSHIRE, setBuffer: b => { buf = b }, drawMoonshire
  }
});
```

## Appendix A — Minimal complete engine (copy-paste starter)

Role of each piece is defined in Sections 5-9. The canonical minimal set is:
`lcg/hash helpers` -> `txt/panel/btn UI` -> `px/TX/TY/TL/limb/poly/dot/outline`
-> `CH palette table` -> `P0/P/POSE/MOVES/track` -> `skeleton(p, ground)` ->
`drawFighter(c, p, ground, time, vx)` (returns skeleton) -> `hero()/portrait()`
blitting helpers -> `FIN/FINBASE/SCENES/drawFin` cutscene -> `stage painters` ->
`WebAudio sfx/music` -> `input (keyboard + touch)` -> `main loop with hit-stop, shake,
slow-mo`. Quadruped variants swap `skeleton`/`drawFighter` for the Section 8.2 design
and MOVES keyframes for bite/charge/bark/air-bite.

## Appendix B — Pose authoring tips

- Author poses in the param space, not pixels: lean the torso (`t`), drop the hips
  (`y+`), rotate the weapon (`w`) — the FK does the rest.
- Attacks read best with exaggerated anticipation: 4-6 frames of wind-up opposite the
  strike direction, 2-3 frames of overshoot, then settle.
- Keep the head readable during attacks: pitch into the motion (`h+` for bites/strikes),
  ears/hair flatten (`ear`/`wave` amplitude up) at impact frames.
- Test poses as static PNGs first (export single frames); animation timing hides
  anatomy errors that stills expose immediately.

## Appendix C — Exporting transparent PNG assets

Render any pose into a fresh `Uint32Array(BW*BH)`, run the normal painter + `outline()`,
then encode RGBA PNG (filter 0 rows, zlib). Offer scale factors 1x/2x/3x/6x via
nearest-neighbor upscale. Pose sheets: compose multiple renders side by side on one
transparent canvas with gaps. Because the painter is deterministic, exports are
reproducible and can be regenerated after any palette/pose tweak.
