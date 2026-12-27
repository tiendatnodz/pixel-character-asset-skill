---
name: pixel-stage-painter
description: "Paint 2D fighting-game stages entirely in code: pre-rendered 384x216 background canvases built from gradients, sine ridges, landmark silhouettes (torii gates, Fuji, palms, sakura trees), and ground strips aligned to the fight line, plus per-frame ambience particle systems (sakura petals, sea sparkles, snowfall) and readability rules so fighters always separate from the backdrop. Use when creating or swapping stage backgrounds for a pixel fighting game, or when a painted background looks busy, misaligned with the ground, or washes out the characters."
---

# Pixel Stage Painter — Code-Painted Arenas

Stages are painted once at load to offscreen canvases and blitted every frame. All art is
procedural canvas shapes (gradients, ellipses, polygons, rects) with a deterministic hash
for decoration placement, so a stage looks identical on every run and costs one
`drawImage` per frame.

## 1. The ground contract (read first)

The fighter engine owns a ground line `GY` (e.g. 184 in a 384x216 frame). The stage
**must** paint its ground top exactly at `GY` and add a 3px highlight strip there.
Get this wrong and every character floats or sinks — it is the most common stage bug.
Reserve the band `GY-70 .. GY` as the "character readability zone": keep it darker and
lower-contrast than the fighters' palettes.

## 2. Layer recipe (back to front)

1. **Sky**: vertical linear gradient, 4-5 stops. Night palettes: indigo -> violet ->
   dusky rose at the horizon. Sunset: purple -> magenta -> orange -> gold.
2. **Stars / celestial body**: 1px hash-scattered dots in the top third; moon = pale
   disc + 2-3 crater dots + soft halo circles at low alpha; sun = warm disc sitting on
   the horizon line (half-clipped by the sea/ridge layer).
3. **Far ridge**: silhouette path from summed sines:
   `y = baseY - |sin(x*.021+seed)|*amp - |sin(x*.053+seed*2)|*amp*.45`, filled to the
   bottom of the screen. One or two ridge layers (far lighter, near darker).
4. **Landmarks**: one hero prop per stage, centered or framing the edges (Section 3).
5. **Near ridge / horizon props**: darker, lower amplitude.
6. **Ground strip**: from `GY` to the bottom; highlight line at `GY`, then texture
   bands (stone slabs, sand patches, snow shadows), tufts/pawprints/footprints via hash.

Deterministic hash for all scatter placement:

```js
const hsh = i => { const v = Math.sin(i * 127.1 + 31.7) * 43758.5453; return v - Math.floor(v); };
```

Never use `Math.random()` while painting — stages must be reproducible for screenshots
and QA comparisons.

## 3. Landmark recipes

### Torii gate (temple stage)

- Two pillars (`w=9`) with a light edge stripe on the left 3px.
- Center pillar between beams. Lower beam = straight rect + top highlight.
- Upper beam (*kasagi*) = curved polygon via quadratic curves, ~15% wider than the
  pillar span, with a 3px light line under its top edge.
- Colors: mid red `#a82438`, shadow `#5a1420`, highlight `#d84a52` (left edges only,
  matching the game-wide top-left light).

### Fuji-style mountain (snow stage)

- Big triangle base at the horizon, peak truncated by a crater notch polygon.
- Snowcap = jagged white polygon near the peak with a zigzag lower edge; one shaded
  slope facet polygon for form.
- Pine trees flanking: trunk rect + 3 stacked triangles (dark green), snow = smaller
  white triangles clipped on the upper-left of each tier.

### Sakura tree (framing corners)

- Tapered trunk polygon + 2-3 branch polygons.
- Canopy = 40-50 hash-placed discs in 4 pinks (`#c95f8a` -> `#ffd7e6`) clustered in an
  ellipse wider than tall. Place trees at screen edges so they frame, not cover, fighters.

### Palms & sea (beach stage)

- Sea band from horizon to `GY`: vertical gradient (dusky top -> deep teal), ~60 hash
  sparkle dashes in the sun's column.
- Distant boat silhouette: hull trapezoid + triangle sail, dark purple.
- Palm: segmented trunk (stacked offset rects along a lean), fronds = quadratic strokes
  with round caps drooping past horizontal, 2 coconut dots.
- Sand: warm base + darker patch rects + footprint dot pairs.

### Stone lanterns (props)

Base block, light box with a warm window dot, cap trapezoid. Two, flanking mid-stage.
They ground the scene scale against the fighters (lantern height ≈ fighter height).

## 4. Ambience particles (per-frame, cheap)

Draw after the static bg, before fighters (plus a few foreground flakes after, optional):

```js
// sakura petals
for (let i = 0; i < 22; i++) {
  const y = ((t * .55 + i * 57) % 245) - 14;
  const x = (i * 83 + Math.sin(t * .02 + i * 2) * 20 + 384) % 388 - 2;
  g.fillRect(x | 0, y | 0, 3, 2);
}
// snowfall: same pattern, drift sine smaller, size 1-2px, alpha .45-.85
// sea sparkles: static hash positions, alpha = .15+.55*|sin(t*.05+i)|, 3x1 dashes
// gulls: two 3px stroke "v" shapes drifting across the sky
```

Rules: 20-40 particles max per system, positions derived from `t` (no per-particle state
to update), wrap with modulo. Deterministic = screenshots match across runs.

## 5. Readability & palette rules

- Darken a horizontal band behind the fighters' body zone (local darkening rect or ridge
  color choice) — characters must silhouette against it in every stage.
- Limit stage hues to 2 families (e.g. indigo+rose); fighter `fx` colors must not match
  the dominant stage hue or hits become invisible.
- Brightest stage element (moon/sun) gets a halo but stays smaller than a fighter's
  sprite bbox height; never place it directly behind spawn points.
- Ground texture contrast < fighter palettes: slabs/patches at most ±10% value from the
  ground base.

## 6. Variants from one painter

Parameterize painters by palette object (sky stops, ridge colors, ground colors) to get
day/dusk/night versions of the same layout for free. Keep geometry identical when only
the mood changes — players learn stages spatially.

## 7. Checklist

- [ ] Ground highlight painted exactly at engine `GY`
- [ ] Hash-based decoration (no `Math.random` in painters)
- [ ] One hero landmark, framed edges, clear center
- [ ] Readability band behind fighters verified in a screenshot with both fighters idle
- [ ] Ambience = pure function of time `t` (deterministic)
- [ ] Stage pre-rendered once; per-frame cost is one `drawImage` + particles
- [ ] Screenshot in all character palettes (white/black/gold characters all separate)
