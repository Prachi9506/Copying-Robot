# 🤖 Copying Robot – Human Motion Imitation System

A **real-time computer vision project** that captures human hand and body movements
using a webcam and reproduces them after a configurable delay, simulating the behavior
of a **motion-copying robot**.

Built using **MediaPipe Holistic** and **OpenCV**, this project demonstrates key concepts
used in robotics, imitation learning, and human–computer interaction.

---

## ✨ Features

- 🎥 Live webcam-based motion tracking
- 🖐️ Hand landmark detection
- 🧍 Pose estimation (upper body)
- ⏳ Time-delayed motion imitation
- 🪞 Mirror transformation for robot-like copying
- 🤖 Side-by-side human vs robot visualization
- ⚡ Real-time performance

---

## 🧠 How It Works

1. Captures live video from the webcam.
2. Extracts pose and hand landmarks using **MediaPipe Holistic**.
3. Stores landmark data in a temporal buffer (`deque`).
4. Replays buffered movements after a delay.
5. Applies spatial mirroring to simulate robot imitation.
6. Renders the output using OpenCV.


---

## 🛠️ Tech Stack

- **Python 3.11**
- **MediaPipe**
- **OpenCV**
- **NumPy**

---


---

## 🚀 Installation & Run

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Prachi9506/Copying-Robot.git
cd Copying-Robot
```
### 2️⃣ Install dependencies
```bash
python -m pip install -r requirements.txt
```
3️⃣ Run the project
```bash
python robot.py
```
