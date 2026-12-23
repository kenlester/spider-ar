# 🕷️ Spider on Face AR

A mobile-first, single-file Augmented Reality web application built with **HTML5**, **CSS3**, **vanilla JavaScript**, and **Google MediaPipe Face Landmarker** (`@mediapipe/tasks-vision`).

**Live Demo:** [https://kenlester.github.io/spider-ar/](https://kenlester.github.io/spider-ar/)

---

## Features

- **Mobile-First Viewport & Camera:** Uses `100dvh`/`100vw`, `playsinline`, and `facingMode: "user"` (with selfie mirroring) so it runs inline on iOS Safari and Android Chrome.
- **Zero External Assets Required:** Procedural HTML5 `<canvas>` renderer draws an 8-legged, 3-segment articulated spider with chitin shading, sensory hairs, contact shadows, and a stride-synced gait. Supports swapping in a custom transparent `.png` via `CONFIG.CUSTOM_SPIDER_SPRITE_URL` in `index.html`.
- **Real-Time Face Mesh Tracking:** Crawls smoothly along facial landmarks (forehead, nose bridge, cheeks, lips, and chin) with directional momentum, natural pauses, and automatic face-width scaling.
- **Expression Triggers (`outputFaceBlendshapes: true`):**
  - **Open mouth (`jawOpen`)**: Spiders speed up and scurry toward the mouth.
  - **Blink (`eyeBlinkLeft` / `eyeBlinkRight`)**: Triggers a brief startle dart.
- **Touch Controls & Video Recording:**
  - **Flip**: Toggle between front and rear cameras.
  - **Spawn / Clear**: Add up to 12 spiders or clear the screen.
  - **Record**: Captures the AR canvas via the `MediaRecorder` API (`.mp4` / `.webm`) and downloads the video directly to your device.

## Running Locally

Because mobile browsers require HTTPS for `navigator.mediaDevices.getUserMedia`, serve `index.html` over `localhost` or HTTPS:

```bash
npx serve .
```

Or open `https://kenlester.github.io/spider-ar/` directly on your phone.
