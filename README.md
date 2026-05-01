# 🖐️ Handy AI

Handy AI is an immersive, browser-based hand tracking experience that turns your webcam into a futuristic gesture-controlled interface. Built with precision and aesthetic excellence, it uses Google's MediaPipe neural networks to track 21 hand landmarks in real-time.

![License](https://img.shields.io/badge/License-MIT-7cffc4?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-VanillaJS-ff6bca?style=flat-square)
![Library](https://img.shields.io/badge/Library-MediaPipe-6bb5ff?style=flat-square)

---

## ✨ Key Features

- **Real-time Neural Tracking**: High-performance hand landmark detection at 60 FPS.
- **Futuristic Design System**: A deep space theme with neon glows, glassmorphism, and a cinematic film grain overlay.
- **Interactive Gestures**: Detects complex hand shapes and movements:
  - ✋ **Open Palm**: System tracking state (Green).
  - ✊ **Fist**: Interaction ready state (Pink).
  - 🤏 **Pinch**: Precision control mode (Blue).
  - ↔️ **Swipe**: Directional navigation (White).
- **Audio Feedback**: Subtle synthesized soundscapes that react to your movements.
- **Motion Trails**: Visual persistence of your hand movements for an "ethereal" feel.

---

## 🚀 Getting Started

### 1. Prerequisites
Handy AI requires a local server to function correctly due to browser security policies regarding webcam access and JavaScript modules.

### 2. Installation
No installation is required! The project runs entirely on vanilla technologies with CDN dependencies.

### 3. Running Locally
Simply serve the directory using your favorite local server:

**Using VS Code:**
Right-click `index.html` and select **"Open with Live Server"**.

**Using Terminal:**
```bash
# Using npx
npx serve .

# Using Python
python -m http.server 8080
```

### 4. Experience Tips
- **Light Matters**: Ensure your hand is well-lit for the most accurate tracking.
- **Enable Audio**: Click anywhere on the screen once the loading finishes to activate the neural soundscapes.
- **Mirroring**: The camera is mirrored to feel like a natural reflection.

---

## 🎨 Visual Design

The project uses a custom-crafted design system:
- **Background**: Deep Space (#03020a)
- **Typography**: 
  - **Syne**: Bold, futuristic headings.
  - **DM Mono**: High-tech, monospace UI elements.
- **Effects**: SVG fractal noise for film grain and Canvas shadow filters for neon glow.

---

## 🛠️ Built With

- **MediaPipe Tasks Vision**: Real-time ML processing.
- **Vanilla HTML5/CSS3**: Zero frameworks, zero bloat.
- **Canvas API**: High-performance rendering of the neural mesh.
- **Web Audio API**: Real-time sound synthesis.

---

## 📜 License
This project is licensed under the MIT License - feel free to build upon it and create your own gesture-controlled futures!

---
