✋ Hand Detection & Tracking System

A real-time hand detection web app built with MediaPipe, Flask, and vanilla JavaScript.
Built as part of the Dheera AI Internship Assessment Task.


🎯 Features

| Feature | Status |
|---|---|
| Real-time hand detection via webcam | ✅ |
| 21-point landmark skeleton overlay | ✅ |
| Bounding box around detected hands | ✅ |
| Left / Right hand identification | ✅ |
| Multi-hand support (up to 2 hands) | ✅ |
| Gesture recognition (6 gestures) | ✅ |
| Toggle skeleton, bbox, labels | ✅ |
| Live FPS counter | ✅ |
| Start / Stop camera controls | ✅ |

🤌 Supported Gestures
👍 Thumbs Up &nbsp;|&nbsp; ✌️ Peace Sign &nbsp;|&nbsp; ✊ Fist &nbsp;|&nbsp; 🖐️ Open Hand &nbsp;|&nbsp; ☝️ Pointing Up &nbsp;|&nbsp; 🤙 Call Me


🛠️ Tech Stack

- Frontend — HTML, CSS, JavaScript (vanilla)
- Backend — Python, Flask
- Computer Vision — MediaPipe Hands (browser-side via CDN)


⚙️ Setup & Installation

### Prerequisites
- Python 3.8 or higher
- pip
- A webcam

### Steps

1. Clone the repository
git clone https://github.com/YOUR_USERNAME/hand-detection.git
cd hand-detection

2. Install dependencies
pip install flask mediapipe opencv-python numpy


3. Run the app
python app.py


4. Open in your browser

Click ▶ Start Camera and allow webcam access. That's it!


📁 Project Structure

hand-detection/
├── app.py                 # Flask server (serves the web page)
├── hand_detector.py       # Backend MediaPipe class (extendable)
├── requirements.txt       # Python dependencies
├── README.md              # This file
└── templates/
    └── index.html         # Frontend — webcam, detection, UI


---

🧠 How It Works

```
Webcam Feed
    ↓
Browser captures frames (getUserMedia API)
    ↓
MediaPipe Hands JS (runs in-browser — no server round-trips)
    ↓
Returns 21 landmarks per detected hand
    ↓
Canvas draws skeleton + bounding box + gesture label
```

Detection runs **entirely in the browser** for smooth 30+ FPS performance.
Flask only serves the HTML page — no frame processing on the backend.


📦 Dependencies

flask
mediapipe
opencv-python
numpy


Install all with:
pip install flask mediapipe opencv-python numpy


🤖 AI Tools Used

| Tool | How I used it |
|---|---|
| Claude (Anthropic)| Architecture planning, code generation, debugging |

All AI-generated code was manually reviewed, tested, and validated before submission.


⚠️ Challenges & Trade-offs

Webcam mirroring — The video feed is mirrored using CSS `scaleX(-1)` so it feels natural to the user. The canvas is mirrored the same way so overlays stay aligned.

Thumb detection — The thumb moves horizontally (X-axis), unlike other fingers which move vertically (Y-axis). This required separate logic in gesture detection.

Performance — Running MediaPipe in the browser (instead of sending frames to a Python backend) eliminated network latency and kept detection smooth.


👤 Author

Yash Yogesh Patil