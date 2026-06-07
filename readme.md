# Traffic Flow Detection and Adaptive Traffic Light Scheduling Using YOLOv11

## Overview
This project implements an intelligent traffic management system using **YOLOv11s**, **ByteTrack**, and an **adaptive traffic light scheduler**. The system detects vehicles in real-time from CCTV/video streams, tracks them across frames, estimates queue density inside waiting zones, and dynamically adjusts green-light timing based on traffic demand.

The goal is to reduce congestion, improve vehicle throughput, and optimize traffic signal timing using computer vision and deep learning.

---

## Features

- Real-time vehicle detection using YOLOv11s
- Multi-object tracking with ByteTrack
- Waiting-zone vehicle analysis
- Dynamic traffic signal scheduling
- Priority-based green time allocation
- Finite State Machine (FSM) traffic control logic
- Annotated output video generation
- HUD dashboard visualization

---

## System Pipeline

```text
Raw Video Frame / Image
        ↓
Preprocessing (Letterbox Resize + Normalization)
        ↓
640 × 640 × 3 Tensor
        ↓
YOLOv11s Model (Single Forward Pass)
        ↓
Backbone (C3k2 + SPPF + C2PSA)
        ↓
Neck (PANet Feature Fusion)
        ↓
Detection Head (Anchor-Free + DFL)
        ↓
Bounding Boxes + Class IDs + Confidence
        ↓
Post-processing (NMS + Area Filter)
        ↓
ByteTrack Multi-Object Tracking
        ↓
Waiting Zone Analysis
        ↓
Smoothed Vehicle Count
        ↓
Adaptive Scheduler (Priority Score + Dynamic Green Time)
        ↓
Finite State Machine (Traffic Light Control)
        ↓
Annotated Output + HUD Dashboard
```

---

## Tech Stack

### Deep Learning
- YOLOv11s (Ultralytics)
- PyTorch

### Computer Vision
- OpenCV
- NumPy

### Tracking
- ByteTrack

### Visualization
- Matplotlib

---

## Dataset

Custom traffic dataset containing:

- Cars
- Motorcycles/Bicycles
- Autorickshaws
- Buses
- Trucks
- Trains

Dataset structure:

```text
traffic_dataset/
├── train/
├── val/
├── test/
└── data.yaml
```

---

## Installation

Clone repository:

```bash
git clone https://github.com/yourusername/traffic-flow-detection.git
cd traffic-flow-detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Training

Train YOLOv11s model:

```python
from ultralytics import YOLO

model = YOLO('yolo11s.pt')

model.train(
    data='data.yaml',
    epochs=100,
    imgsz=640,
    batch=24
)
```

---

## Inference

Run image inference:

```python
results = model.predict(
    source='test.jpg',
    conf=0.25,
    imgsz=640
)
```

Run video tracking:

```python
results = model.track(
    source='video.mp4',
    tracker='bytetrack.yaml',
    persist=True
)
```

---

## Adaptive Traffic Scheduling Logic

Priority Score:

```math
Priority = VehicleCount + (WaitingTime × 0.5)
```

Dynamic Green Time:

```math
GreenTime = clip(15 + Count × 2.8, 20, 60)
```

State transitions:

```text
GREEN → YELLOW → ALL_RED → GREEN
```

---

## Results

Performance metrics:

| Metric | Value |
|---|---|
| mAP@50 | 0.828 |
| mAP@50-95 | 0.558 |
| Precision | ~0.78 |
| Recall | ~0.77 |
| Tracking Stability | >85% |

---

## Project Structure

```text
project/
├── dataset/
├── models/
├── outputs/
├── notebooks/
├── README.md
└── requirements.txt
```

---

## Future Improvements

- Multi-intersection support
- Emergency vehicle prioritization
- Reinforcement learning scheduler
- Multi-camera integration
- Web dashboard deployment

---

## Contributors

- Surafel Arega
- Eyob Mulugeta
- Rekik Yosef
- Rediet Goshu
- Alemtsehay Drebe
- Abebech Asnake

---

## Supervisor

Dr. Baye Y.

Department of Data Science  
Debre Birhan University

---

## License

This project is for academic and research purposes.

---

## Acknowledgments

- Ultralytics YOLOv11
- ByteTrack Research Team
- OpenCV Community
- Kaggle Platform

