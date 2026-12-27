---
name: chiptune-audio-synth
description: "Create all game audio with the Web Audio API and zero audio files: a lookahead-scheduled chiptune music loop (pentatonic pluck melody, bass roots, taiko-style drum), synthesized SFX recipes for jumps, bites, hits, blocks, barks, howls, gongs and booms, per-character sound dispatch with safe defaults, music ducking during cutscenes, and mute handling. Use when a browser game needs music/SFX without assets, when recorded sounds are unavailable, or when bark/gong-style retro effects must be generated procedurally."
---

# Chiptune Audio Synth — Zero-Asset Web Audio

Every sound is oscillators + filtered noise scheduled on the Web Audio clock. No audio
files, no decoding, instant load, tiny footprint — ideal for single-file HTML games.

## 1. Unlock and graph

Audio contexts must start inside a user gesture. Initialize lazily and resume when
suspended (mobile browsers):

```js
let AC = null, MB = null, musicOn = true;
function initAudio() {
  if (AC) { if (AC.state === 'suspended') AC.resume(); return; }
  try {
    AC = new (window.AudioContext || window.webkitAudioContext)();
    MB = AC.createGain(); MB.gain.value = .42; MB.connect(AC.destination);
    musNext = AC.currentTime + .1;
  } catch (e) { AC = null; }
}
document.addEventListener('pointerdown', initAudio);
document.addEventListener('keydown', initAudio);
```

Two buses: music through `MB` (so a mute toggle and cutscene ducking affect only music),
SFX straight to `AC.destination`.

## 2. Primitive voices

```js
function tone(f0, f1, dur, type, vol, when = 0, dest) {
  if (!AC) return;
  const t = AC.currentTime + when, o = AC.createOscillator(), gn = AC.createGain();
  o.type = type;
  o.frequency.setValueAtTime(Math.max(20, f0), t);
  o.frequency.exponentialRampToValueAtTime(Math.max(20, f1), t + dur);
  gn.gain.setValueAtTime(vol, t);
  gn.gain.exponentialRampToValueAtTime(.001, t + dur);
  o.connect(gn); gn.connect(dest || AC.destination);
  o.start(t); o.stop(t + dur + .02);
}
function noiseHit(dur, freq, type, vol, when = 0) {
  if (!AC) return;
  const t = AC.currentTime + when, len = Math.max(1, AC.sampleRate * dur | 0);
  const b = AC.createBuffer(1, len, AC.sampleRate), d = b.getChannelData(0);
  for (let i = 0; i < len; i++) d[i] = Math.random() * 2 - 1;
  const src = AC.createBufferSource(); src.buffer = b;
  const f = AC.createBiquadFilter(); f.type = type; f.frequency.value = freq;
  const gn = AC.createGain();
  gn.gain.setValueAtTime(vol, t);
  gn.gain.exponentialRampToValueAtTime(.001, t + dur);
  src.connect(f); f.connect(gn); gn.connect(AC.destination);
  src.start(t);
}
```

Exponential ramps may never target 0 — clamp frequencies ≥ 20 and gains to .001.

## 3. Music: lookahead scheduler

Never schedule from the render loop directly; schedule ahead on the audio clock:

```js
const mf = m => 440 * Math.pow(2, (m - 69) / 12);   // midi -> Hz
function pluck(midi, t, vol, dur = .22) {
  if (!AC) return;
  const o = AC.createOscillator(), gn = AC.createGain();
  o.type = 'triangle'; o.frequency.value = mf(midi);
  gn.gain.setValueAtTime(vol, t);
  gn.gain.exponentialRampToValueAtTime(.001, t + dur);
  o.connect(gn); gn.connect(MB); o.start(t); o.stop(t + dur + .02);
}
let musStep = 0, musNext = 0;
function musicTick() {
  if (!AC || !musicOn || !MB) return;
  if (musNext < AC.currentTime - .5) musNext = AC.currentTime + .06;  // tab was hidden
  while (musNext < AC.currentTime + .16) {
    const s = musStep % 32, t = musNext;
    if (s % 2 === 0) pluck(MEL[s], t, .14);                            // melody
    if (s % 8 === 0) pluck(BASSROOT[(musStep / 8 | 0) % 4], t, .2, .7); // bass roots
    if (s === 0 || s === 12 || s === 22) taikoAt(t);                    // drum hits
    musStep++; musNext += .205;                                        // ~146 BPM 8ths… use .21
  }
}
```

- Melody: 32-step pentatonic motif (A minor pentatonic reads cheerful over Am-F-C-G).
  `MEL` as MIDI numbers; vary by transposing per loop if it gets stale.
- Bass roots per 8 steps: `[45, 41, 48, 43]` (Am, F, C, G low octaves), long pluck decay.
- Taiko drum: sine pitch drop 150 -> 48 Hz over .22s + noise thump, through the music bus.

Call `musicTick()` every rAF; the while loop only schedules when the lookahead window
needs filling. Recover gracefully after hidden tabs (reset `musNext`).

## 4. SFX recipe table (all synthesized)

| Sound | Recipe |
|---|---|
| UI move | square blip 620->880Hz, .07s, vol .07 |
| Confirm | two square notes 523 / 784 staggered .07s |
| Jump | sine sweep 280->620Hz, .14s |
| Bite snap | highpass noise .06s + square drop 340->120Hz |
| Hit (light/heavy) | sine thump 210/150->50Hz + lowpass noise; heavy adds volume |
| Block | triangle 1250->900Hz metallic ping + highpass tick |
| Bark | 2x saw bursts 520->170Hz (.09s, offset .13s) + bandpass noise — the double-bark rhythm sells it |
| Howl | sine gliss 580->980 (.7s) then 960->720 (.6s), low volume, vibrato optional |
| Boom | sine 120->34Hz .5s at vol .6 + lowpass noise .4s |
| Gong | inharmonic partials [196, 294, 415, 587] sine, staggered decays .9->.5s |
| Gauge full | rising square arpeggio 880/1108/1318/1760, .06s apart |
| Whoosh (swing) | sine drop 900->300Hz .09s vol .07, or bandpass noise sweep |

## 5. Per-character dispatch

Route character sounds through one `sfx` object keyed by move, with branches on the
character key (`k`/`ci`/`weapon`) and a **default else** so new characters always sound
right before their custom recipe exists:

```js
const sfx = {
  bark: () => { /* default double-bark */ },
  hit: heavy => { /* ... */ },
  // skill(k): if (k===2) special-pluck line; else if (k===4) rock riff; else default wave
};
```

## 6. Mixing & toggles

- Master chain: SFX -> destination; Music -> `MB` -> destination.
- Mute toggle flips `musicOn` (scheduler pauses) — reinitialize audio on re-enable.
- Ducking: during ultimate cutscenes, ramp `MB.gain` to ~0.22x and restore after.
- Persist `musicOn` in `localStorage` if the game has other settings.

## 7. Pitfalls

- Creating `AudioContext` before a gesture leaves it `suspended` forever on mobile —
  always resume inside `initAudio` on every pointerdown/keydown.
- Scheduling hundreds of nodes for long noise buffers: keep noise bursts ≤ 0.5s and let
  nodes garbage-collect after `stop()`.
- `exponentialRampToValueAtTime` with a 0 target throws — minimum .001 / 20Hz guards cover it.
- iOS requires the resume call inside the actual gesture handler, not a setTimeout.

## 8. Checklist

- [ ] Audio unlocks on first tap/keypress; silent failure elsewhere (`if (!AC) return`)
- [ ] Scheduler lookahead view; hidden-tab recovery included
- [ ] Every button and hit has a sound; every new character key hits a default branch
- [ ] Music toggle works and (optionally) persists
- [ ] Cutscene ducking wired to the ultimate system
