---
name: headless-game-qa
description: "Verify browser games automatically with a headless browser: syntax-check extracted scripts, drive the real UI with emulated mobile touch and keyboard, run deterministic combat tests by manipulating game state, assert exact damage/mode transitions, capture console errors (must be zero), and review screenshots for anatomy, layout, and text-overflow bugs. Use after building or changing any canvas game, before delivering assets or publishing, and whenever a feature 'works on my machine' but needs proof."
---

# Headless Game QA — Prove It With Screenshots and Numbers

Never claim a canvas game works without running it. This protocol turns "it should work"
into screenshots + asserted numbers, using Node and a headless Chromium (Playwright).

## 1. Static checks (30 seconds, catches 80% of breakage)

```bash
node --check game.js
python3 - <<'PY'
import re
html = open('index.html', encoding='utf-8').read()
for i, s in enumerate(re.findall(r'<script>(.*?)</script>', html, re.S)):
    open(f'/tmp/s{i}.js', 'w', encoding='utf-8').write(s)
PY
node --check /tmp/s0.js   # every inline script must parse
```

Also grep the bundle for accidental leftovers: `undefined`, `TODO`, `console.log` spam,
or a second copy of a function.

## 2. Headless setup

```bash
pip install playwright
python3 -m playwright install chromium
```

Mobile emulation context (portrait overlay, touch clusters, fullscreen eligibility):

```python
from playwright.sync_api import sync_playwright
DEV = dict(viewport={'width': 844, 'height': 390}, is_mobile=True, has_touch=True)
with sync_playwright() as p:
    b = p.chromium.launch()
    pg = b.new_context(**DEV).new_page()
    errors = []
    pg.on('console', lambda m: errors.append(m.text) if m.type == 'error' else None)
    pg.on('pageerror', lambda e: errors.append(str(e)))
    pg.goto('file:///abs/path/index.html')
```

Desktop contexts are fine for logic tests; use mobile emulation for anything touch-,
fullscreen-, or orientation-related.

## 3. Driving the UI by tap coordinates

Canvas buttons live in game units (e.g. 384x216), the page in CSS pixels. Map through
the canvas bounding box — the only robust way:

```python
box = pg.evaluate("""() => { const r = document.querySelector('canvas').getBoundingClientRect();
                              return {x:r.x, y:r.y, w:r.width, h:r.height} }""")
sx, sy = box['w'] / 384, box['h'] / 216
def tap(gx, gy, wait=500):
    pg.touchscreen.tap(box['x'] + gx * sx, box['y'] + gy * sy)
    pg.wait_for_timeout(wait)
```

Tap menu buttons by their known rect centers, then **screenshot every screen**:
title, select (before/after choosing), VS, fight start. Read game state directly —
top-level `let`/`const` game globals are reachable from `page.evaluate`
(`S.mode`, `F[0].hp`, `CH.length`, `sel`), which makes assertions trivial.

## 4. Deterministic combat test pattern

Random AI fights make flaky tests. Freeze the opponent and teleport fighters together:

```python
for _ in range(30):                       # poll until round timer unlocks inputs
    if pg.evaluate("() => S.mode") == 'fight': break
    pg.wait_for_timeout(300)

pg.evaluate("""() => {
  F[0].x = 168; F[1].x = 214;
  for (const f of F) { f.y = GY; f.vx = 0; f.vy = 0; f.air = false;
    f.state = 'idle'; f.move = null; f.stunT = 0; f.hp = 100; }
  F[1].isAI = false; F[1].dummy = true;   // freeze CPU as a punching bag
}""")

def hp(): return pg.evaluate("() => ({p1: Math.round(F[0].hp), p2: Math.round(F[1].hp), rage: Math.round(F[0].rage)})")

pg.keyboard.down('j'); pg.wait_for_timeout(150)   # bite: frame ~9, mid-active
pg.screenshot(path='bite.png')
pg.keyboard.up('j'); pg.wait_for_timeout(600)
print(hp())   # expect p2 = 100 - round(5 * power)
```

Determinism rules:

- Poll for the expected `S.mode` instead of sleeping fixed durations (intro/VS lengths vary).
- Hold keys ~150ms so a press lands inside the active window; instant taps race frames.
- Assert **exact** HP math (`5 * power` rounds to a known integer) — fuzzy "hp < 100"
  hides multiplier bugs.
- Ultimate test: set `F[0].rage = 100`, hold the ult key, assert `S.mode == 'ult'`
  mid-cast and total damage after (waves x per-wave damage, guard chip 18%).
- Touch-button test: dispatch real `PointerEvent('pointerdown')` on the button element
  via evaluate, wait, then `pointerup`; assert the same HP delta as the keyboard path.

Known trap: pressing keys during `intro`/`vs` does nothing and the press is lost when
the key is released — always wait for `fight` before combat inputs.

## 5. Screenshot review checklist

Open every capture and check, in this order:

1. **Silhouette/anatomy** — species/character identifiable? Signature traits present?
   Feet on the ground line? Any detached or mirrored parts?
2. **Layout** — text inside buttons (no overflow), HUD bars/names/timer aligned,
   portraits cropped on the face, no element covering fighters.
3. **Action readability** — mid-attack frames show the weapon/head reaching the target;
   damage numbers visible; flash tint reads as a flash, not a white ghost.
4. **Cutscene composition** — close-up fills frame intentionally; name text fully
   visible and not under HTML buttons; dark overlay not washing out the hero.
5. **Mobile shell** — touch clusters visible in fight, hidden in menus/cutscenes;
   portrait viewport shows the rotate overlay; fullscreen engaged after first tap.

Screenshot at the exact moment that matters: attack screenshots at active-frame timing
(~120-180ms after the press), ult close-up at ~450-750ms after trigger (before the
white-flash transition at ~700ms+).

## 6. Full-run & error budget

- A complete tap-through (title -> select -> VS -> fight -> KO -> over -> rematch) must
  produce **zero** console errors and zero pageerrors. Any error fails the build.
- Assert state machine endpoints: `CH.length` expected, `sel` updated, `S.mode`
  transitions in order, wins increment, rage resets after ultimate.
- Re-run after every fix; keep screenshots versioned (`v1-`, `v2-` prefixes) so visual
  regressions are diffable by eye.

## 7. One-shot QA script template

```python
#!/usr/bin/env python3
from playwright.sync_api import sync_playwright
URL = 'file:///abs/path/index.html'
errors = []
with sync_playwright() as p:
    b = p.chromium.launch()
    ctx = b.new_context(viewport={'width':844,'height':390}, is_mobile=True, has_touch=True)
    pg = ctx.new_page()
    pg.on('console', lambda m: errors.append(m.text) if m.type=='error' else None)
    pg.on('pageerror', lambda e: errors.append(str(e)))
    pg.goto(URL); pg.wait_for_timeout(2500)
    pg.screenshot(path='qa-title.png')
    # ... tap-through + combat + ult assertions as above ...
    assert pg.evaluate("() => document.fullscreenElement") is not None
    print('errors:', errors or 'none')
    b.close()
```

Exit non-zero on assertion failure so the script can gate builds/CI.

## 8. Reporting template

Report results as: syntax OK / flow OK (list mode transitions covered) / combat numbers
(light = X dmg, heavy = Y, special = Z, ultimate total = W) / errors = 0 / screenshots
reviewed (list). Never say "tested" without the numbers and captures to back it.
