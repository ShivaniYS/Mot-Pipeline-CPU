# 🚗 Multi-Class Object Detection and Tracking (CPU Version)

A complete Multi-Object Tracking (MOT) pipeline for highway driving scenes using:

- 🔍 YOLOv8 (Ultralytics) for object detection
- 🎯 ByteTrack-style Kalman Filter tracking
- 📏 Real-world velocity estimation
- 🧠 ROI filtering
- 📊 CSV export
- 📈 Performance monitoring

This version is optimized to run entirely on **CPU**.

---

## 📌 Project Overview

This project implements a modular detection and tracking system capable of:

- Detecting multiple object classes (Car, Truck, Bus, Motorcycle, Pedestrian)
- Tracking objects consistently across frames
- Handling occlusions using Kalman filtering
- Estimating real-world vehicle speed using pixel-to-meter calibration
- Exporting structured tracking data to CSV
- Measuring runtime performance

Pipeline Flow:

YOLOv8 Detection
↓
ROI Filtering
↓
ByteTrack (Kalman-based tracking)
↓
Velocity Estimation
↓
Visualization + CSV Export

---

## 🏗 Project Structure


---

## ⚙️ Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/ShivaniYS/Mot-Pipeline-CPU.git
cd Mot-Pipeline-CPU

2️⃣ Create a virtual environment (recommended)
python -m venv mot_env
mot_env\Scripts\activate   # Windows

3️⃣ Install dependencies
pip install -r requirements.txt

▶️ Run the Pipeline

Place your input video in the project directory (e.g., challenge.mp4).

Run:

python main.py --input challenge.mp4 --device cpu --model yolov8n.pt
📊 Output

The pipeline generates:

🎥 Annotated output video

📄 tracking_output.csv

📈 Performance statistics in terminal

CSV Format:

frame_id, object_id, class, x1, y1, x2, y2
🧠 Technical Details
Detection

YOLOv8 nano model (yolov8n.pt)

Configurable confidence and IoU thresholds

Class filtering for highway-relevant objects

Tracking

Kalman Filter state: [x, y, s, r, vx, vy, vs]

IoU-based association using Hungarian algorithm

Track states: NEW, TRACKED, LOST, REMOVED

Occlusion recovery logic

Velocity Estimation

Pixel displacement → real-world speed

Lane width used as calibration reference

Exponential Moving Average smoothing

Performance Monitoring

Frame processing time

Detection time

Tracking time

Average FPS

🚀 CPU Performance

Tested on CPU using YOLOv8n:

~4–5 FPS on 960x540 video

Detection is the primary computational bottleneck

Tracking and velocity estimation are lightweight
