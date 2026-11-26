# Client-Side Face Detection Web App

A real-time, privacy-first face detection web application that runs **100% client-side** in the browser using **TensorFlow.js**, **WebAssembly (WASM)**, and the **BlazeFace** model.

**Live Demo:** https://fredredbeard.github.io/face-webapp/

---

## Key Features

- **Real-Time Face Detection:** Continuous browser-side inference using the lightweight BlazeFace model over a live webcam stream (`getUserMedia`, 640×480).
- **Privacy Blur Mode:** Optional real-time face anonymization implemented via downscaled offscreen `<canvas>` pixelation, toggled on the fly without restarting the stream.
- **Live Telemetry Overlay:** Displays real-time **FPS**, **detected face count**, and **detection confidence (%)**.
- **Self-Contained Static Deployment:** TensorFlow.js, WASM binaries (standard, SIMD, and threaded SIMD), and BlazeFace model weights are self-hosted in `assets/` — zero backend services and zero runtime ML CDN dependencies.
- **Privacy by Design:** All video capture, inference, and rendering happen locally on the user's device; no frames are recorded, stored, or transmitted over the network.

---

## Architecture & Design Choices

```mermaid
flowchart LR
    Cam["Webcam Stream (getUserMedia)"] --> Video["HTML5 Video Element"]
    Video --> TF["TensorFlow.js + WASM Backend (SIMD / Threaded)"]
    Model["Self-Hosted BlazeFace Weights (assets/models)"] --> TF
    TF --> Loop["requestAnimationFrame Loop"]
    Loop --> Overlay["2D Canvas Overlay (Bounding Boxes / Offscreen Pixelation)"]
    Loop --> Stats["Live Telemetry (FPS, Faces, Confidence)"]
```

- **Why Client-Side Edge Inference?** Offloading inference to the client eliminates server compute costs, removes network round-trip latency for video frames, scales horizontally with zero backend infrastructure, and guarantees strict privacy compliance.
- **Why TensorFlow.js WASM Backend?** Provides predictable, near-native CPU performance across desktop and mobile browsers (leveraging WASM SIMD / multithreading when supported) without depending on inconsistent WebGL driver behavior.
- **Mirrored Canvas Rendering:** The video preview is horizontally mirrored (`scaleX(-1)`) for natural selfie interaction, and bounding boxes / pixelated regions are transformed accordingly in the 2D canvas overlay.

---

## Project Structure

```text
face-webapp/
├── index.html          # App layout, controls, and telemetry overlay
├── style.css           # Responsive dark UI styling
├── script.js           # Camera setup, TF.js WASM init, BlazeFace loop, Privacy Blur
└── assets/
    ├── js/             # Self-hosted tf.min.js, tf-backend-wasm.js, blazeface.js
    ├── wasm/           # TensorFlow.js WASM binaries (standard, SIMD, threaded-SIMD)
    └── models/         # Self-hosted BlazeFace model.json and weights shard
```

---

## Running Locally

Since browsers restrict webcam access (`getUserMedia`) and WASM loading over `file://`, serve the project through a local HTTP server:

```bash
git clone https://github.com/fredredbeard/face-webapp.git
cd face-webapp
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser and grant camera permissions.

---

## Tested Environments

Validated across desktop and mobile browsers:

| Platform | OS | Tested Browsers |
| :--- | :--- | :--- |
| **Mac (Apple M1)** | macOS Sequoia 15.6 | Chrome 143, Firefox 146, Safari 18.6 |
| **PC** | Windows 11 | Chrome 143 |
| **Samsung Galaxy S25 Ultra** | Android 16 | Chrome Mobile 143 |
| **iPhone 13** | iOS 26.1 | Safari Mobile 26.1 |

---

## Privacy

This application performs all processing locally inside your browser. No video frames, images, or personal data are collected, stored, or transmitted to any server.
