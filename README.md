# Awesome Portal

A TV that pretends to be a window.

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Drawing of a TV on a wall showing a purple dusk world with a ringed planet. A person stands in front of it, a webcam on the TV tracks their eyes, and the world shifts as their head moves.">
</p>

I'm trying to make a regular TV look like a window into another world. A webcam keeps track of where your eyes are, and the 3D scene gets redrawn from that exact spot every frame, so when you walk around, the picture shifts like it would through real glass.

The picture above is a drawing, not a screenshot. There's nothing to screenshot yet because I'm still planning and there's no code. I'm writing the spec and the tests first, so there's less bug fixing later.

Website: [stevelakers.github.io/awesome-portal](https://stevelakers.github.io/awesome-portal/)

## How it works

```mermaid
flowchart LR
    A["Webcam on the TV"] --> B["Face tracking finds<br/>the spot between your pupils"]
    B --> C["3D position of your eyes<br/>(meters from the screen)"]
    C --> D["Scene gets redrawn<br/>from that spot"]
    D --> E["TV looks like<br/>a hole in the wall"]
```

1. A webcam on top of the TV sees your face. The video stays on the computer and never gets saved.
2. Face tracking ([MediaPipe](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker)) finds the spot between your pupils.
3. That spot becomes a 3D position in the room, in meters from the middle of the screen.
4. [three.js](https://threejs.org/) draws the scene as if the TV were a hole in the wall and you were looking through it from exactly where you're standing. Graphics people call this an off-axis projection.

There's no stereo 3D here. Both eyes see the same image, so there are no glasses or headset to wear. The depth comes from motion: when you move, near things and far things slide past each other like they do through a window.

What can ruin all of this is lag. If the picture trails behind your head even a little, the effect falls apart, so a lot of the planning is about keeping that delay tiny.

## What it'll do

- **Window** (v1). The TV looks out on some other place, like a forest, a space station, a city at night or an aquarium.
- **Portal** (v1, the big one). A glowing doorway, round or arched, into another world that opens up as you walk toward it.
- **Mirror** (v2). Your own room, reflected, with real depth.
- **Virtual mirror** (v3). Like the mirror, except the person in it is a robot, a cartoon or an older or younger you, copying whatever you do.

They all use the same tracking and camera math. Only what's on the other side changes.

## The plan

No deadline and no rush. The end goal is a portal on the wall in my room.

1. Now: planning.
2. v1: Window and Portal, running in a browser on a MacBook plugged into a normal 4K TV.
3. v2: Mirror.
4. v3: Virtual mirror.
5. Someday: a projector that spills the world out onto the wall around the TV.

## Ground rules

- The camera feed stays on the computer. Frames get processed in memory and thrown away. Nothing is recorded or uploaded.
- The world has to stay put. If it wobbles or lags behind your head, it isn't done.
- It's for one person at a time (mostly me), walking around at a normal pace.
- No fancy hardware. A webcam, a computer and a normal 4K TV. I'm not buying a 100-inch micro-LED for this.

## Where the idea comes from

Johnny Lee's Wii Remote head-tracking demo from 2007 is where a lot of people first saw this trick. Awesome Portal is the same basic idea, with a plain webcam and face tracking instead of a Wii Remote.
