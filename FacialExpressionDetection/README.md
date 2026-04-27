# 😊😠😢 Facial Expression Detection using OpenCV & Deep Learning

A real-time facial expression recognition system that detects faces and classifies their emotional state into one of 7 categories using a trained CNN model. Built with OpenCV and dlib for face detection and a deep learning classifier for emotion prediction.

---

## 📌 What It Does

- Detects faces in real-time from webcam or video input
- Classifies each detected face into one of **7 emotion categories**:
  - 😠 Angry | 🤢 Disgust | 😨 Fear | 😊 Happy | 😐 Neutral | 😢 Sad | 😲 Surprise
- Displays the predicted emotion label with confidence score above each detected face
- Processes video in real time with low latency

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| OpenCV (`cv2`) | Video capture, face detection, frame rendering |
| dlib | Facial landmark detection |
| NumPy | Array operations and image preprocessing |
| Keras / TensorFlow | CNN model for emotion classification |
| Haar Cascade / HOG | Face detection in frames |

---

## 📁 Project Structure

```
FacialExpressionDetection/
├── facial_expression_detection.py   # Main detection and classification script
├── emotion_model.h5                 # Pre-trained CNN weights for emotion classification
├── haarcascade_frontalface_default.xml  # Face detector
└── README.md
```

---

## ⚙️ Setup & Installation

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/Computer-Vision-Projects.git
cd Computer-Vision-Projects/FacialExpressionDetection
```

**2. Install dependencies**
```bash
pip install opencv-python numpy dlib keras tensorflow
```

**3. Install dlib (may require CMake)**
```bash
# On Ubuntu/macOS
pip install dlib

# If you face build issues, install cmake first:
pip install cmake
pip install dlib
```

---

## ▶️ How to Run

```bash
python facial_expression_detection.py
```

- The webcam will open and begin detecting faces and predicting emotions in real time.
- Press `q` to quit the detection window.

---

## 🧠 How It Works

1. **Frame Capture** — Live frames are read from the webcam using `cv2.VideoCapture`
2. **Grayscale Conversion** — Frames are converted to grayscale for efficient face detection
3. **Face Detection** — Haar Cascade classifier locates all faces in the current frame
4. **ROI Extraction** — The face region (Region of Interest) is cropped and resized to `48x48` pixels
5. **Preprocessing** — The ROI is normalized and reshaped into the format expected by the CNN `(1, 48, 48, 1)`
6. **Emotion Prediction** — The preprocessed face is passed through the loaded CNN model; the class with the highest softmax probability is selected
7. **Annotation** — The predicted emotion label and confidence are drawn above the bounding box
8. **Display** — The annotated frame is shown using `cv2.imshow`

---

## 🔧 Configurable Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `scaleFactor` | `1.3` | Scale reduction per image pyramid level |
| `minNeighbors` | `5` | Detection threshold to reduce false positives |
| `ROI size` | `48x48` | Input size for the CNN model |
| Confidence display | Enabled | Shows % confidence alongside emotion label |

---

## 📊 Emotion Classes

| Index | Emotion |
|-------|---------|
| 0 | Angry |
| 1 | Disgust |
| 2 | Fear |
| 3 | Happy |
| 4 | Neutral |
| 5 | Sad |
| 6 | Surprise |

---

## 📚 Key Concepts Demonstrated

- Face detection using Haar Cascade classifiers
- Convolutional Neural Network (CNN) for image classification
- Region of Interest (ROI) extraction and preprocessing
- Real-time inference pipeline combining detection + classification
- Softmax-based multi-class emotion prediction
- Integration of OpenCV with deep learning frameworks (Keras/TensorFlow)

---

## 🌐 Real-World Applications

- Driver drowsiness and stress monitoring
- Customer sentiment analysis in retail
- Mental health monitoring tools
- Interactive human-computer interfaces
- Engagement analysis in e-learning platforms

---

## 🚀 Potential Extensions

- [ ] Train on FER-2013 dataset for improved accuracy
- [ ] Add multi-face emotion tracking across frames
- [ ] Integrate with MediaPipe for faster face landmark detection
- [ ] Build a Flask dashboard to log emotion trends over time
- [ ] Add attention heatmaps (Grad-CAM) to visualize model focus areas