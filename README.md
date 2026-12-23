# 🕷️ Spider on Face AR

A single-file Augmented Reality web application for **mobile, desktop, and laptop** browsers, built with **HTML5**, **CSS3**, **vanilla JavaScript**, and **Google MediaPipe Face Landmarker** (`@mediapipe/tasks-vision`).

**Live Demo:** [https://kenlester.github.io/spider-ar/](https://kenlester.github.io/spider-ar/)

---

## Features

- **Cross-Device Camera & Viewport:** Works on desktop/laptop webcams as well as mobile phones (iOS Safari and Android Chrome) using `100dvh`/`100vw`, `playsinline`, and mirrored selfie mode (`facingMode: "user"`).
- **Zero External Assets Required:** Procedural HTML5 `<canvas>` renderer draws an 8-legged, 3-segment articulated spider with chitin shading, sensory hairs, contact shadows, and a stride-synced gait. Supports swapping in a custom transparent `.png` via `CONFIG.CUSTOM_SPIDER_SPRITE_URL` in `index.html`.
- **Real-Time Face Mesh Tracking:** Crawls smoothly along facial landmarks (forehead, nose bridge, cheeks, lips, and chin) with directional momentum, natural pauses, and automatic face-width scaling.
- **Expression Triggers (`outputFaceBlendshapes: true`):**
  - **Open mouth (`jawOpen`)**: Spiders speed up and scurry toward the mouth.
  - **Blink (`eyeBlinkLeft` / `eyeBlinkRight`)**: Triggers a brief startle dart.
- **Clean AR Mode & Touch/Click Controls:** Starts in full-screen AR mode with controls hidden by default; tap or click anywhere (or the top-right `👁️` button) to toggle **Flip**, **Spawn**, **Clear**, and **Record** (`MediaRecorder` `.mp4` / `.webm` video export).

## Running Locally

Because mobile browsers require HTTPS for `navigator.mediaDevices.getUserMedia`, serve `index.html` over `localhost` or HTTPS:

```bash
npx serve .
```

Or open `https://kenlester.github.io/spider-ar/` directly on your phone.
