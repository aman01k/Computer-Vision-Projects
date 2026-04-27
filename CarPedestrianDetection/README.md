# 🚗🚶 Car & Pedestrian Detection using OpenCV

A real-time vehicle and pedestrian detection system using OpenCV's Haar Cascade classifiers. Designed for traffic monitoring and autonomous driving perception use cases, this project detects cars and pedestrians simultaneously in video streams.

---

## 📌 What It Does

- Detects **cars** and **pedestrians** simultaneously in real-time video
- Draws labeled bounding boxes around each detected entity
- Works on live webcam feeds as well as pre-recorded video files
- Uses Haar Cascade classifiers optimized for frontal car and full-body human detection

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| OpenCV (`cv2`) | Video capture, Haar Cascade detection, rendering |
| NumPy | Frame array manipulation |
| Haar Cascade XML files | Pre-trained classifiers for car and pedestrian detection |

---

## 📁 Project Structure

```
CarPedestrianDetection/
├── car_pedestrian_detection.py   # Main detection script
├── cars.xml                      # Haar Cascade for car detection
├── pedestrian.xml                # Haar Cascade for pedestrian detection (fullbody)
└── README.md
```

---

## ⚙️ Setup & Installation

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/Computer-Vision-Projects.git
cd Computer-Vision-Projects/CarPedestrianDetection
```

**2. Install dependencies**
```bash
pip install opencv-python numpy
```

> The Haar Cascade XML files (`cars.xml`, `pedestrian.xml`) are bundled with OpenCV. If not present, they can be found in your OpenCV installation under `data/haarcascades/`.

---

## ▶️ How to Run

**On a video file:**
```bash
python car_pedestrian_detection.py
```

Make sure to set the correct video file path inside the script:
```python
cap = cv2.VideoCapture('your_video.mp4')
```

**On live webcam:**
```python
cap = cv2.VideoCapture(0)
```

- Press `q` to exit the detection window.

---

## 🧠 How It Works

1. **Video Input** — Captures frames from a video file or webcam using `cv2.VideoCapture`
2. **Grayscale Conversion** — Each frame is converted to grayscale for faster cascade processing
3. **Car Detection** — `car_cascade.detectMultiScale()` scans the frame at multiple scales to locate vehicles
4. **Pedestrian Detection** — `pedestrian_cascade.detectMultiScale()` simultaneously detects full-body human silhouettes
5. **Annotation** — Bounding rectangles are drawn in different colors for cars vs. pedestrians
6. **Display** — The annotated frame is displayed in real time using `cv2.imshow`

---

## 🔧 Configurable Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `scaleFactor` | `1.1` | How much the image size is reduced at each scale |
| `minNeighbors` | `2` | Minimum detections needed before flagging an object |
| `minSize` | `(30, 30)` | Minimum object size to detect |

Increasing `minNeighbors` reduces false positives at the cost of missing some detections.

---

## 📚 Key Concepts Demonstrated

- Haar Cascade classifiers for object detection
- Multi-scale sliding window detection
- Simultaneous multi-class detection in a single pipeline
- Grayscale preprocessing for performance optimization
- Real-time video frame processing with OpenCV

---

## 🌐 Real-World Applications

- Traffic surveillance and vehicle counting
- Pedestrian safety systems in autonomous vehicles
- Smart city infrastructure monitoring
- Parking lot occupancy detection

---

## 🚀 Potential Extensions

- [ ] Replace Haar Cascades with YOLOv8 for higher accuracy
- [ ] Add vehicle and pedestrian counters per frame
- [ ] Integrate object tracking (e.g., SORT or DeepSORT) for trajectory analysis
- [ ] Export bounding box data to CSV for downstream analytics