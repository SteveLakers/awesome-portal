# Awesome Portal

**Turn a TV into a window to another world.**

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="A TV on a wall showing a dusk world with a ringed planet. A person stands in front of it; a webcam tracks their eyes, and the world shifts with their head like a view through real glass.">
</p>

A webcam follows your eyes. Every frame, the 3D world behind the screen is redrawn from exactly where you stand, so an ordinary TV stops looking like a flat picture and starts acting like a window, a portal or a mirror in the room.

> **Status: planning.** No code yet. The spec, design decisions and tests come first.

**Website:** [stevelakers.github.io/awesome-portal](https://stevelakers.github.io/awesome-portal/)

## How it works

```mermaid
flowchart LR
    A["Webcam on the TV"] --> B["Face tracking finds<br/>the point between your pupils"]
    B --> C["Your eye position in 3D<br/>(meters, from the screen)"]
    C --> D["3D world redrawn from your eye<br/>(off-axis camera)"]
    D --> E["The TV acts like<br/>a window in the room"]
```

Depth comes from motion parallax: as you move, near and far things slide past each other the way they do behind real glass. Both eyes see the same image, so there is nothing to wear.

## Modes

| Mode | What you see | Version |
|---|---|---|
| **Window** | Another world behind the TV, framed by its edges: a forest, a space station, a city at night, an aquarium | v1 |
| **Portal** | A glowing round or arched opening into another world that can open as you walk up | v1, the star |
| **Mirror** | Your room reflected with real depth, shifting like a real mirror as you walk | v2 |
| **Virtual mirror** | A different version of you copying your moves: a robot, a cartoon, an older or younger self | v3 |

All four share the same eye tracking and the same camera math. Only what sits behind the glass changes.

## Roadmap

1. **Now: planning.** Spec, design decisions and tests first, so the build has fewer surprises.
2. **v1: Window + Portal.** In the browser on a MacBook, driving an ordinary 4K TV.
3. **v2: Mirror.** A 3D scan of the room, reflected with the right depth.
4. **v3: Virtual mirror.** Body tracking drives an avatar that copies you.
5. **Later: beyond the frame.** A projector extends the world onto the wall around the TV.

## Principles

- **Private by design.** Camera frames are processed in memory and never saved or uploaded. Only numbers, like where your eyes are, get logged.
- **Locked in place.** The world should stay fixed behind the glass as you walk, with no visible lag or shake.
- **Made for one.** One viewer at a time, walking around the room at a normal pace.
- **Everyday gear.** A webcam, a laptop and an ordinary 4K TV. No headset, no special screen.

## Planned tech

[three.js](https://threejs.org/) for the 3D rendering and [MediaPipe](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker) for face tracking, running in the browser.

## Inspiration

Head-tracked 3D was made famous by Johnny Lee's 2007 Wii Remote demo. Awesome Portal brings the idea to a plain webcam and a big TV.
