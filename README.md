# Awesome Portal

Head-tracked 3D for any large screen.

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Illustration of a large screen on a wall showing a landscape with a ringed planet. A viewer stands in front of it, a webcam on the screen tracks their eyes, and the landscape shifts as their head moves.">
</p>

A webcam tracks the position of the viewer's eyes, and the 3D scene is rendered from that position every frame. When the viewer moves, the image on the screen changes the same way the view through a window would. Any large screen can be used, such as a TV or a monitor.

**First demo in testing.** The image above is a concept illustration of the large-screen display.

**Website:** [stevelakers.github.io/awesome-portal](https://stevelakers.github.io/awesome-portal/)

## First demo

The demo runs locally in Chrome on a MacBook. The built-in camera tracks the viewer's eyes, and the view of a 3D room with four cubes updates in real time. With the camera off, a mouse controls the view.

All 435 automated tests pass. Live testing checks whether the room appears to stay in place as the viewer moves side to side or leans closer to the screen and back.

## How it works

```mermaid
flowchart LR
    A["Webcam on the screen"] --> B["Face tracking finds<br/>the point between the pupils"]
    B --> C["3D eye position<br/>(meters from the screen)"]
    C --> D["Scene rendered<br/>from that position"]
    D --> E["Image shown<br/>on the screen"]
```

Each frame goes through four steps:

1. The webcam captures the viewer's face. Frames are processed in memory and are not saved.
2. Face tracking ([MediaPipe](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker)) finds the point between the pupils.
3. That point is converted to a 3D eye position, in meters, relative to the center of the screen.
4. [three.js](https://threejs.org/) renders the scene from the eye position through the four corners of the screen (an off-axis projection).

Both eyes see the same image, so no glasses or headset are needed. The depth effect comes from motion parallax: near and far objects shift relative to each other as the viewer moves.

The main technical problem is latency. If the image lags behind the viewer's head, the effect fails, so the plan focuses on keeping the delay low.

## Modes

| Mode | Description | Version |
|---|---|---|
| Window | A 3D scene behind the screen, such as a forest, a space station, a city at night or an aquarium | v1 |
| Portal | A round or arched opening with a lit edge, showing a 3D scene; it can open when the viewer walks closer | v1, main focus |
| Mirror | A 3D scan of the room, shown as a reflection | v2 |
| Virtual mirror | The mirror mode with an avatar in place of the viewer, copying the viewer's movements | v3 |

All modes use the same tracking and rendering. They differ only in what is shown behind the screen.

## Roadmap

No fixed deadline. Each stage starts after the previous one works.

1. **Now** – Testing head tracking and depth on the MacBook screen.
2. v1: Window and Portal, running in a browser on a MacBook connected to a large screen.
3. v2: Mirror.
4. v3: Virtual mirror.
5. Later: a projector that extends the scene onto the wall around the screen.

## Design rules

- Camera frames stay on the computer. They are processed in memory and discarded. Nothing is recorded or uploaded.
- The scene must stay fixed in place. Visible lag or shake is treated as a bug.
- One viewer at a time, moving at walking pace.
- Standard hardware: a webcam, a computer and a large screen such as a TV or a monitor.

## Background

Head-tracked 3D was popularized by Johnny Lee's 2007 Wii Remote demo. Awesome Portal uses the same idea with a standard webcam and face tracking in the browser.
