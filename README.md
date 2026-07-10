# 🏋️‍♂️ AI Real-time Gym Coach

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-blue.svg">
  <img src="https://img.shields.io/badge/Streamlit-Live-red">
  <img src="https://img.shields.io/badge/MediaPipe-Pose-green">
  <img src="https://img.shields.io/badge/Groq-LLM-orange">
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-blueviolet">
  <img src="https://img.shields.io/badge/License-MIT-success">
</p>

An AI-powered real-time fitness coach that uses **MediaPipe Pose Estimation**, **Computer Vision**, **Large Language Models (Groq Llama 3.3)**, and **Text-to-Speech** to provide intelligent workout tracking, form correction, rep counting, and motivational voice coaching.

---

## 🎥 Live Demo

🌐 **Demo Website:** https://zingy-bublanina-e30ac4.netlify.app/

🚀 **Live App:** https://realtime-voice-video-ai-gym-trainer-mediapipe-llamaa.streamlit.app/

---

# ✨ Features

✅ Real-time Pose Detection using MediaPipe

✅ AI-based Rep Counting

✅ Automatic Set Tracking

✅ Workout History Database

✅ Live Skeleton Visualization

✅ Form Analysis

✅ Smart Exercise Metrics

✅ AI Voice Coach powered by Groq LLM

✅ Natural Voice Feedback using Google Text-to-Speech

✅ User Authentication

✅ Responsive Streamlit Interface

---

# 🧠 Supported Exercises

* 🏋️ Squats
* 💪 Push-ups
* 🦾 Dumbbell Biceps Curls
* 🏋️ Shoulder Press
* 🦵 Lunges

---

# 📊 Exercise Metrics

## 🏋️ Squats

* Knee Angle
* Back Angle
* Squat Depth Detection

## 💪 Push-ups

* Elbow Angle
* Body Alignment
* Hip Position

## 🦾 Dumbbell Biceps Curl

* Elbow Angle
* Shoulder Stability
* Swing Detection

## 🏋️ Shoulder Press

* Elbow Angle
* Arm Extension
* Back Arch Detection

## 🦵 Lunges

* Front Knee Angle
* Torso Angle
* Balance Detection

---

# 🎤 AI Voice Coaching

The AI coach provides real-time spoken feedback such as:

* 🎯 Correct your posture
* 🔥 Keep your back straight
* 👏 Great set! Take a short rest.
* 🚶 Please step into the camera frame.
* 🎉 Workout complete! Excellent job!

Powered by:

* Groq Llama 3.3 70B
* Google Text-to-Speech (gTTS)

---

# 🏗️ Tech Stack

### Frontend

* Streamlit

### Computer Vision

* OpenCV
* MediaPipe Pose Landmarker

### AI

* Groq API
* Llama 3.3 70B Versatile

### Voice

* gTTS

### Database

* SQLite

### Backend

* Python

---

# 📂 Project Structure

```text
AI-GYM-COACH/
│
├── detectors/
├── ml_models/
├── services/
│   ├── auth/
│   ├── coaching/
│   ├── config/
│   ├── persistence/
│   ├── state/
│   ├── tracking/
│   ├── ui/
│   └── vision/
│
├── static/
├── main.py
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/PrakharBarsainya/Realtime-Voice-Video-AI-GYM-Trainer-Mediapipe-Llamaa.git
```

Move into the project

```bash
cd AI-GYM-COACH
```

Install dependencies

```bash
pip install -r requirements.txt
```

Create a **.env**

```env
GROQ_API_KEY=YOUR_API_KEY
```

Run the project

```bash
streamlit run main.py
```

---

# 🧩 Workflow

```text
Camera
   │
   ▼
MediaPipe Pose Detection
   │
   ▼
Exercise Detector
   │
   ▼
Rep Counter
   │
   ▼
Exercise Metrics
   │
   ▼
Voice Pipeline
   │
   ├── Form Analysis
   ├── Groq LLM
   └── Text-to-Speech
   │
   ▼
Live AI Coaching
```

---

# 📈 Future Improvements

* 📱 Mobile Support
* 🧠 Personalized Workout Plans
* ❤️ Heart Rate Integration
* 📊 Analytics Dashboard
* ☁️ Cloud Database
* 🎯 More Exercises
* 📹 Workout Recording
* 📤 Progress Sharing

---

# 🤝 Contributing

Contributions are always welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

# ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.

It helps others discover the project and motivates further development!

---

# 👨‍💻 Author

**Prakhar Barsainya**

Built with ❤️ using Python, MediaPipe, Streamlit, Groq LLM, and Computer Vision.

