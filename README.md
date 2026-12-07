# Awesome Portal

A head-tracked display that makes any large screen look like a window.

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Illustration of a large screen on a wall showing a purple dusk world with a ringed planet. A viewer stands in front of it, a webcam on the screen tracks their eyes, and the world shifts as their head moves.">
</p>

A webcam follows the viewer's eyes, and the 3D scene is redrawn from that exact position every frame. As the viewer moves, the picture shifts the way it would through real glass, so the screen looks like a window into another world. It works with any large screen, such as a TV or a big monitor.

**Status:** planning stage, no code yet. The spec, design decisions and tests come first. The image above is a concept illustration.

**Website:** [stevelakers.github.io/awesome-portal](https://stevelakers.github.io/awesome-portal/)

## How it works

```mermaid
flowchart LR
    A["Webcam on the screen"] --> B["Face tracking finds<br/>the point between the pupils"]
    B --> C["3D eye position<br/>(meters from the screen)"]
    C --> D["Scene rendered<br/>from that position"]
    D --> E["The screen acts<br/>like a window"]
```

1. A webcam on the screen captures the viewer's face. Frames are processed in memory and never saved.
2. Face tracking ([MediaPipe](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker)) finds the point between the pupils.
3. That point becomes a 3D eye position in meters, measured from the center of the screen.
4. [three.js](https://threejs.org/) renders the scene from that eye position through the four corners of the screen (an off-axis projection).

Both eyes see the same image, so no glasses or headset are needed. Depth comes from motion parallax: as the viewer moves, near and far objects shift against each other, just as they do through a real window.

Latency is the main risk. If the image trails behind head movement, the effect breaks down, so much of the planning is about keeping that delay low.

## Modes

| Mode | Description | Version |
|---|---|---|
| Window | Another place behind the screen, framed by its edges: a forest, a space station, a city at night, an aquarium | v1 |
| Portal | A glowing round or arched opening into another world that can open as the viewer walks up | v1, main focus |
| Mirror | The room reflected with real depth, shifting like a real mirror as the viewer walks past | v2 |
| Virtual mirror | The reflected room with an avatar in place of the viewer (a robot, a cartoon, an older or younger self) copying their movements | v3 |

All modes share the same tracking and camera math. Only the content behind the glass changes.

## Roadmap

There is no fixed deadline. Each stage starts once the one before it works.

1. Now: planning. The spec, design decisions and tests come before any code.
2. v1: Window and Portal, running in a browser on a MacBook connected to a large screen.
3. v2: Mirror.
4. v3: Virtual mirror.
5. Later: a projector that extends the scene onto the wall around the screen.

## Design rules

- Camera frames stay on the computer. They are processed in memory and discarded; nothing is recorded or uploaded.
- The scene must stay locked in place. Visible lag or shake counts as a bug.
- One viewer at a time, moving at a normal walking pace.
- No special hardware. A webcam, a computer and any large screen.

## Background

Head-tracked 3D became widely known through Johnny Lee's 2007 Wii Remote demo. Awesome Portal applies the same idea with an ordinary webcam and face tracking in the browser.
