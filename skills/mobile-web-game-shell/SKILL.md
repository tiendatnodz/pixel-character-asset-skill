---
name: mobile-web-game-shell
description: "Wrap a browser game in a mobile-first fullscreen landscape shell: CSS dvh canvas fitting at fixed 16:9, pixelated rendering, multi-touch button clusters via Pointer Events with setPointerCapture, edge-triggered touch-to-engine wiring, requestFullscreen plus screen.orientation.lock on first gesture, a portrait rotate-device overlay, scroll/zoom/callout suppression, and desktop fallbacks (keyboard + hidden touch UI). Use when shipping any canvas game to phones, adding touch controls to a keyboard game, or fixing single-touch/fullscreen/orientation bugs."
---

# Mobile Web Game Shell — Fullscreen Landscape + Touch

The shell makes a 384x216 canvas game feel native on phones: fullscreen, landscape-locked,
with clustered thumb buttons that support true simultaneous multi-touch.

## 1. Viewport and page lock

```html
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
```

```css
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%}
body{
  background:#07050d;overflow:hidden;position:fixed;inset:0;
  overscroll-behavior:none;touch-action:none;
  user-select:none;-webkit-user-select:none;
}
```

`position:fixed` on body + `touch-action:none` kills scroll bounce, pull-to-refresh, and
double-tap zoom chains that plague canvas games.

## 2. Canvas fitting (CSS-only, no JS resize)

```css
#wrap{position:absolute;inset:0;display:flex;align-items:center;justify-content:center}
#stage{position:relative;width:min(100vw,177.78dvh)}
canvas{display:block;width:100%;height:auto;aspect-ratio:16/9;image-rendering:pixelated}
```

The canvas always letterboxes to 16:9 inside the stage; the stage is the positioning
context for touch clusters, so buttons track the game picture on any screen.
`177.78dvh` uses the *dynamic* viewport height (correct under mobile browser chrome).

## 3. Fullscreen + orientation lock (gesture-gated)

Browsers require a user gesture. Hook the first interaction anywhere:

```js
function goFS() {
  if (!matchMedia('(pointer:coarse)').matches) return;     // desktop: never force FS
  const el = document.documentElement;
  if (!document.fullscreenElement && el.requestFullscreen) {
    el.requestFullscreen({ navigationUI: 'hide' })
      .catch(() => el.requestFullscreen().catch(() => {}));
    setTimeout(() => { try { screen.orientation.lock('landscape').catch(() => {}); } catch (e) {} }, 350);
  }
}
document.addEventListener('pointerdown', () => { initAudio(); goFS(); }, { passive: true });
```

Fallbacks are mandatory: some Android WebViews reject the options dictionary (retry
bare), iOS Safari ignores element fullscreen (the CSS fit still works), orientation lock
throws on unsupported devices (swallow it). Never let fullscreen code throw.

## 4. Portrait rotate overlay

```css
#rot{display:none;position:fixed;inset:0;z-index:50;background:#0a0618;
  flex-direction:column;align-items:center;justify-content:center;gap:14px;text-align:center}
#rot .phone{font-size:64px;animation:wiggle 1.2s infinite ease-in-out}
@keyframes wiggle{0%,100%{transform:rotate(-78deg)}50%{transform:rotate(-102deg)}}
@media (orientation:portrait) and (pointer:coarse){ #rot{display:flex} }
```

Pure CSS — the game keeps running underneath; no JS orientation listeners needed.

## 5. Touch clusters with true multi-touch

Layout: movement cluster bottom-left (left / down-guard / right), action cluster
bottom-right in two rows (special/heavy above, jump/attack below), plus a context
ULT button floating above the right cluster. Buttons are 58-74px circles (glove-safe),
each with a distinct translucent tint by action family.

Wiring — Pointer Events with capture, so two thumbs work simultaneously and a finger
sliding off a button doesn't stick:

```js
document.querySelectorAll('.tbtn').forEach(el => {
  const k = el.dataset.k;
  const on = e => { e.preventDefault(); initAudio(); goFS();
    TK[k] = 1; el.classList.add('act');
    try { el.setPointerCapture(e.pointerId); } catch (err) {} };
  const off = e => { e.preventDefault(); TK[k] = 0; el.classList.remove('act'); };
  el.addEventListener('pointerdown', on);
  el.addEventListener('pointerup', off);
  el.addEventListener('pointercancel', off);
  el.addEventListener('contextmenu', e => e.preventDefault());
});
```

Rules:

- `e.preventDefault()` on every touch handler; also `contextmenu` to kill long-press menus.
- The engine edge-detects (`cur && !prev`), so hold-to-move works and attacks never
  auto-repeat. Momentary buttons (ULT) set a pulse flag consumed and cleared that frame.
- Show clusters only while fighting: toggle a `body.fight` class from the game loop,
  and gate display behind `@media (pointer:coarse)` so desktops see a clean canvas
  (keyboard still works; the wider canvas stays clickable for menus).
- The ULT button additionally requires `body.ultready` (gauge full), toggled per frame.

## 6. Canvas input mapping (menus on touch)

Map pointer coordinates through the canvas bounding rect — never assume CSS pixels equal
game units:

```js
function canvasPos(e) {
  const r = cv.getBoundingClientRect();
  return [(e.clientX - r.left) * W / r.width, (e.clientY - r.top) * H / r.height];
}
cv.addEventListener('pointerdown', e => {
  const [x, y] = canvasPos(e);
  for (let i = btns.length - 1; i >= 0; i--) {           // newest button wins
    const b = btns[i];
    if (x >= b.x && x <= b.x + b.w && y >= b.y && y <= b.y + b.h) { b.fn(); break; }
  }
});
```

HTML touch buttons sit above the canvas and stop propagation naturally (they are not
children of the canvas), so canvas menu taps and fight buttons never double-fire.

## 7. Desktop fallback

- `matchMedia('(pointer:coarse)')` gates fullscreen forcing and touch-cluster display.
- Keyboard mirrors the touch struct 1:1 (WASD + J/K/L/U for P1), so one input code path
  serves every platform and automated tests can drive the game with key events.
- `visibilitychange`: auto-pause the fight when the tab hides.

## 8. Sizing & accessibility minimums

- Action buttons ≥ 58px (74px for the primary attack), hit areas are the full circles.
- Labels short verbs (ATK/BITE/CHARGE on desktop locales, localized as needed), ≥11px,
  white on dark translucent fills, colored rim per action family.
- Keep clusters out of the central play area; on small landscape phones they may cover
  bottom corners — fighters spawn center-screen, so overlap stays cosmetic.

## 9. Checklist

- [ ] First tap: audio unlocked, fullscreen attempted, orientation locked (all catch-guarded)
- [ ] dvh-based stage sizing; no JS resize handler needed
- [ ] Two simultaneous holds work (move + attack) via Pointer Events + capture
- [ ] `pointercancel` handled so interrupted touches never stick
- [ ] Portrait phones see the rotate overlay; landscape hides it (CSS media query)
- [ ] Desktop: no forced fullscreen, no touch clusters, keyboard fully playable
- [ ] Emulated test (mobile viewport + touch) passes tap-through: title -> select -> fight
