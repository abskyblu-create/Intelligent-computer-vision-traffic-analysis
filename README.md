#  Traffic Analytics using YOLOv8  Computer Vision Pipeline

This project demonstrates an end-to-end **computer vision pipeline** that transforms raw traffic video into structured, analytics-ready insights using modern AI techniques.

The system detects, tracks, and analyzes vehicles in real time, producing an annotated output video containing speed estimates, object labels, tracking IDs, and vehicle counts.

This project serves as a practical implementation of real-world **video analytics**, applicable to smart mobility, insurance analytics, fraud monitoring, and intelligent data systems.

---

##  Project Overview

The pipeline processes video footage frame-by-frame and applies deep learning and computer vision techniques to extract meaningful traffic analytics.

The system performs:

- Real-time vehicle detection
- Multi-object tracking with persistent IDs
- Motion-based vehicle speed estimation
- Unique vehicle counting
- License plate text extraction using OCR
- Annotated analytics-ready video generation

---

##  Core Technologies Used

| Technology | Role |
|------------|------|
| YOLOv8 (Ultralytics) | Object detection |
| ByteTrack | Multi-object tracking |
| OpenCV | Video processing & visualization |
| EasyOCR | License plate text extraction |
| Python | Pipeline orchestration |

---

##  System Pipeline

Video Input

Frame Extraction

YOLOv8 Object Detection

Object Tracking (ByteTrack)

Speed Estimation

Vehicle Counting

OCR Processing

Annotated Video Output



---

##  Features Implemented

### 1. Vehicle Detection
YOLOv8 detects vehicles and road users in each video frame.

### 2. Multi-Object Tracking
Each detected object is assigned a persistent tracking ID across frames.

### 3. Speed Estimation
Vehicle speed is approximated using frame-to-frame displacement and FPS calibration.

### 4. Vehicle Counting
Vehicles are counted once using unique tracking IDs.

### 5. OCR License Plate Extraction
EasyOCR extracts text from vehicle regions when visible.

### 6. Analytics Video Output
Final output video contains:
- Bounding boxes
- Object labels
- Tracking IDs
- Speed information
- Vehicle count statistics

---

  GNU nano 8.7                       README.md                        Modified
### 3. Speed Estimation
Vehicle speed is approximated using frame-to-frame displacement and FPS calibra>

### 4. Vehicle Counting
Vehicles are counted once using unique tracking IDs.

### 5. OCR License Plate Extraction
EasyOCR extracts text from vehicle regions when visible.

### 6. Analytics Video Output
Final output video contains:
- Bounding boxes
- Object labels
- Tracking IDs
- Speed information
- Vehicle count statistics

---



# Limitations

Speed estimation depends on camera calibration

OCR accuracy varies with image quality

Heavy traffic may cause tracking swaps

CPU inference slower than GPU execution


# Future Improvements

Lane-wise vehicle counting

Traffic density heatmaps

Overspeed violation detection

Real-time streaming analytics

Dashboard integration

Custom-trained models


# Learning Outcome

This project demonstrates how unstructured video data can be converted into structured insights using AI, bridging computer vision with practical analytics applications.


