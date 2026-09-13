<div align="center">

# 👁️ Digital Vision Companion &nbsp; <a href="https://digital-vision-companion.web.app/"><img src="https://img.shields.io/badge/🚀%20TRY%20LIVE%20DEMO-00C853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Try Digital Vision Companion Live"></a>

</div>

**An AI-Powered Assistive Vision System for the Visually Impaired.**

Digital Vision Companion is a web-based application designed to help visually impaired users navigate their environment and read text. It utilizes computer vision models directly in the browser to detect obstacles and perform OCR (Optical Character Recognition) in real-time, providing audio feedback and voice guidance.

## 📋 System Requirements & Dependencies

Since this is a client-side web application, you do **not** need to install Python, Node.js, or run `pip install`. The application runs entirely in the web browser.

**Prerequisites:**
* **Web Browser:** A modern browser with WebGL and Camera support (Chrome, Edge, Firefox, or Safari).
* **Hardware:** A device with a working webcam or back camera (Laptop or Mobile).
* **Internet Connection:** Required for the initial loading of AI models via CDN.

**External Libraries (Loaded automatically via CDN):**
* `@tensorflow/tfjs` (Machine Learning Engine)
* `@tensorflow-models/coco-ssd` (Object Detection)
* `tesseract.js` (Optical Character Recognition)

---

## ✨ Key Features

* **🚶 Navigation Mode:**
    * Real-time object detection.
    * Calculates distance and position (Left, Center, Right).
    * Audio warnings for obstacles (e.g., "Stop! Person detected close").
* **📖 Text Reading Mode (OCR):**
    * Scans documents or signs.
    * Reads detected text aloud using text-to-speech.
    * Filters out low-confidence text.
* **🔊 Voice Feedback:** Full audio guidance for all actions (changing modes, volume, warnings).
* **👆 Gesture Controls:** Designed for blind accessibility (swipes, taps) without needing to see the screen.

---

## 🎮 Controls & Gestures

The interface is designed to be used via touch or mouse clicks without looking at the screen:

| Gesture / Action | Function |
| :--- | :--- |
| **Double Tap (Left Side)** | Switch to **Navigation Mode** |
| **Double Tap (Right Side)** | Switch to **Text Reading Mode** |
| **Triple Tap** | **Stop Camera** (Pause) |
| **Swipe Up** | Increase Voice Volume |
| **Swipe Down** | Decrease Voice Volume |
| **Long Press** | Repeat the last spoken message |
| **3-Finger Tap** | **Emergency Stop** |

---

## 👥 Team Members

This project was collaboratively developed by:

- **Bharath S B** — `bharath2957s`
- **Mayur H R** — `Mayurhr`
- **Harsha U P** — `LoneBeastHarsha`
- **Karthik R**

---

## 💻 How to Run Locally

1.  **Clone or Download** this repository.
2.  Ensure your computer is connected to the internet (to load the AI models).
3.  **Open `index.html`** in your web browser.
    * *Recommendation:* For the best experience with camera permissions, use a local server (like the "Live Server" extension in VS Code) or host it on GitHub Pages.

---

## 📂 Project Structure (For GitHub Upload)

When uploading to GitHub, your repository should look like this:

```text
/ (Root Directory)
├── index.html        # The main application code
├── README.md         # This documentation file
