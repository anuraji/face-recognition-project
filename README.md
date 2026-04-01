# 🤖 FaceAI — Real-Time Face Recognition

A browser-based face recognition system with a cyberpunk UI. No backend, no installation — just open `index.html`.

## ✨ Features

- 🎯 Real-time face detection (multiple faces)
- 👤 Age & gender estimation
- 😊 7 expression detection (happy, sad, angry, surprised, fearful, disgusted, neutral)
- 💡 68-point facial landmark mapping
- 📊 Live FPS counter + activity log
- 🎨 Cyberpunk aesthetic with animated grid & scanlines

## 🚀 How to Run

1. Open `index.html` in Chrome, Firefox, or Edge
2. Wait for AI models to load (~10 seconds)
3. Click **▶ START CAMERA**
4. Allow camera permissions when prompted

> **Note:** Requires internet connection to load the AI models on first run.

## 🛠️ Tech Stack

| Library | Purpose |
|---------|---------|
| face-api.js | Face detection & analysis |
| Vanilla JS | App logic |
| HTML5 Canvas | Drawing overlays |
| WebRTC (getUserMedia) | Camera access |

## 📁 Project Structure

```
face-recognition/
└── index.html       # Full application (single file)
└── README.md        # This file
```

## 🧠 AI Models Used

- TinyFaceDetector — Fast face detection
- FaceLandmark68Net — 68-point landmarks
- FaceExpressionNet — Emotion recognition
- AgeGenderNet — Age & gender prediction

## 📸 What It Detects

| Data Point | Description |
|-----------|-------------|
| Bounding Box | Location of each face |
| Age | Estimated age in years |
| Gender | Male / Female + confidence % |
| Expressions | 7 emotion categories |
| Landmarks | 68 facial key-points |

## ⚠️ Privacy

All processing is done **100% in your browser**. No video or images are sent to any server.

---
Made with face-api.js
