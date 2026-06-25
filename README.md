```markdown
# 🌟 Neon Air Drawing App

An interactive, browser-based **Air Drawing Application** that leverages real-time computer vision to turn your hand into a glowing digital paintbrush. Powered by **Google MediaPipe Hands** and native HTML5 Canvas, this application tracks your hand gestures via a standard webcam to sketch vibrant, glowing neon trails on a dark canvas in real-time—no installations, external hardware, or complex setups required.

---

## 🚀 Live Demo
Ready to try it out? Click the link below to open the application instantly in your browser:
👉 **[Insert Your Live Deployment Link Here - e.g., GitHub Pages]**

---

## 🎛️ Gesture Controls

The app intelligently evaluates your hand geometry to transition between active states instantly. Ensure your hand is well-lit and fully visible to the webcam to command the canvas using these natural gestures:

| Gesture | Mode | Description |
| :---: | :---: | :--- |
| **☝️ Index Finger Only** | **Draw** | Tracks your index finger tip to sketch a vivid, glowing neon trail. |
| **🖐️ Open Palm (All Fingers)** | **Erase** | Converts your index finger position into a dynamic, wide-radius canvas eraser. |
| **✊ Closed Fist (No Fingers)** | **Pause** | Freezes tracking, allowing you to reposition your hand safely without painting. |

---

## ✨ Key Features

* **High-Fidelity Hand Tracking:** Built with Google MediaPipe's state-of-the-art machine learning pipeline for ultra-low latency and smooth coordinate tracking.
* **Vivid Neon Aesthetics:** Leverages advanced HTML5 Canvas attributes (`shadowBlur`, `shadowColor`, and blending modes) to produce a realistic, immersive neon glow effect.
* **Mirrored User Interface:** Both the video stream and drawing plane are horizontally flipped to provide an intuitive, natural mirror-like drawing experience.
* **On-the-Fly Customization:**
  * 🎨 **Color Picker:** Select any vibrant color from your native system palette to instantly alter your brush glow hue.
  * 🎚️ **Brush Slider:** Seamlessly scale line thickness or expansion sizes for detailed illustrations or rapid erasing.
* **Serverless & Lightweight:** Encapsulated in a single-file architecture with zero dependencies to build, compile, or install. 100% vanilla web technology.
