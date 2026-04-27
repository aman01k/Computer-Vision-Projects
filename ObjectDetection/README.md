# 🎯 Real-Time Object Detection using OpenCV & Deep Learning

A real-time object detection system built with Python and OpenCV that identifies and classifies multiple objects in live video streams or static images using a pre-trained deep learning model (MobileNet SSD).

---

## 📌 What It Does

- Detects and labels multiple objects in real time from a webcam feed or video file
- Draws bounding boxes around each detected object with confidence scores
- Supports 20+ object classes including person, car, bicycle, dog, chair, and more
- Runs efficiently using OpenCV's `dnn` module with a pre-trained Caffe model

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| OpenCV (`cv2`) | Video capture, image processing, DNN inference |
| NumPy | Array operations and preprocessing |
| MobileNet SSD (Caffe) | Pre-trained object detection backbone |

---

## 📁 Project Structure

```
ObjectDetection/
├── object_detection.py            # Main detection script
├── MobileNetSSD_deploy.prototxt   # Model architecture definition
├── MobileNetSSD_deploy.caffemodel # Pre-trained weights
└── README.md
```

---

## ⚙️ Setup & Installation

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/Computer-Vision-Projects.git
cd Computer-Vision-Projects/ObjectDetection
```

**2. Install dependencies**
```bash
pip install opencv-python numpy
```

---

## ▶️ How to Run

```bash
python object_detection.py
```

- Press `q` to quit the live detection window.
- To run on a video file instead of webcam, modify the `cv2.VideoCapture()` argument with your file path.

---

## 🧠 How It Works

1. **Frame Capture** — Reads frames from webcam or video using `cv2.VideoCapture`
2. **Preprocessing** — Each frame is resized and converted into a blob via `cv2.dnn.blobFromImage`
3. **Inference** — The blob is passed through the MobileNet SSD network using `net.forward()`
4. **Post-processing** — Detections above a confidence threshold (default: 0.5) are filtered; bounding boxes and class labels are drawn on the frame
5. **Display** — Processed frames are rendered in real time using `cv2.imshow`

---

## 🔧 Configurable Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `confidence_threshold` | `0.5` | Minimum score to show a detection |
| `input_size` | `(300, 300)` | Blob size fed into the model |
| Camera source | `0` | `0` = default webcam; replace with a video file path |

---

## 📚 Key Concepts Demonstrated

- Deep neural network inference with OpenCV's `dnn` module
- Real-time video processing pipeline
- Bounding box regression and object localization
- Multi-class classification across 20 PASCAL VOC classes
- Confidence-based detection filtering

---

## 🚀 Potential Extensions

- [ ] Upgrade to YOLOv8 for higher speed and accuracy
- [ ] Add per-class object counting
- [ ] Log detection results to a CSV file
- [ ] Deploy as a Flask web app with live stream support