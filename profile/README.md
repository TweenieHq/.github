<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/tweenie-logo-white.png">
    <source media="(prefers-color-scheme: light)" srcset="../assets/tweenie-logo.png">
    <img alt="Tweenie" src="./assets/tweenie-logo.png" width="360">
  </picture>
</p>

<h3 align="center">The next generation of After Effects animation, on every platform.</h3>

<p align="center">
  Design in After Effects. Export a tiny <code>.twn</code> file. Play it on the web, iOS, Android and desktop,<br>
  rendered by our own engine, exactly as it looked in After Effects.
</p>

---

[![Watch the video](https://img.youtube.com/vi/8PzQBYLFqr4/maxresdefault.jpg)](https://www.youtube.com/watch?v=8PzQBYLFqr4)

---

## Why Tweenie

Lottie showed that designers' animations belong in products. Tweenie is the next generation: more of
After Effects, in smaller files, played by an engine we built for it from the ground up.

- **More of After Effects.** Blurs, drop shadows, Levels, Tint, Tritone, feathered masks, merge paths and
  luma mattes render as they do in After Effects. Effects we don't draw yet are rendered by After Effects
  and kept as images instead of being dropped.
- **Tiny files.** `.twn` is a compact binary format, not JSON. A full 4-second logo intro is 8 KB.
- **Our own engine.** One renderer everywhere, so an animation looks the same on every platform.
- **Checked against After Effects.** Every feature is compared pixel by pixel with After Effects' own
  renders before it ships.
- **A round trip.** Import a `.twn` back into After Effects as editable compositions: layers, keyframes,
  easing and all.

## Tweenie and Lottie

| | Tweenie | Lottie |
|---|:---:|:---:|
| File format | Compact binary | JSON |
| Blur, shadow and color effects | ✅ Everywhere | Partial, varies by platform |
| Feathered masks | ✅ | ❌ on web |
| Merge paths | ✅ | ❌ on web |
| Unsupported effects kept as images | ✅ | ❌ |
| Import back into After Effects | ✅ | ❌ |
| Rendering | One engine for every platform | A separate player per platform |

## How it works

1. **Export.** The Tweenie panel in After Effects turns a composition into a `.twn` file and tells you
   about anything it can't carry over. Nothing is dropped silently.
2. **Play.** Add the player to your app or site:
   ```html
   <tweenie-player src="intro.twn" autoplay loop></tweenie-player>
   ```
3. **Edit later.** Import the `.twn` back into After Effects whenever the animation needs a change.

## Platforms

| Platform | Status |
|---|---|
| Web | ✅ Available |
| iOS | 🚧 In progress |
| Android | 🚧 In progress |
| Desktop (macOS, Windows, Linux) | 🚧 In progress |
