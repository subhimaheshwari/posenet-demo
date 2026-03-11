# PoseNet Demo using p5.js and ml5.js

## 📌 Project Overview

This project demonstrates real-time human pose detection using **PoseNet**, a machine learning model that can detect human body keypoints from a webcam video stream. The project is built using **p5.js** for graphics and **ml5.js** for machine learning integration.

The application captures live webcam video, detects body poses, and overlays graphical elements such as **keypoints, skeleton lines, and an image that follows the user's nose**.

This project is useful for understanding **computer vision, human pose estimation, and real-time interactive applications**.

---

## 🎯 Features

* Real-time webcam video capture
* Pose detection using **PoseNet**
* Visualization of **body keypoints**
* Skeleton structure connecting body joints
* Image overlay that follows the user's **nose position**
* Interactive real-time pose tracking

---

## 🛠️ Technologies Used

* **JavaScript**
* **p5.js** – Creative coding library for rendering graphics
* **ml5.js** – High-level machine learning library for the web
* **PoseNet** – Pretrained model for human pose estimation
* **HTML5**

---

## 🧠 How PoseNet Works

PoseNet detects **17 key body points** of a human body using a neural network trained on thousands of images.

Some of the keypoints detected include:

* Nose
* Eyes
* Ears
* Shoulders
* Elbows
* Wrists
* Hips
* Knees
* Ankles

The model predicts the **x and y coordinates of each keypoint** in real time from the webcam feed.

---

## 📂 Project Structure

```
posenet-demo
│
├── index.html
├── sketch.js
│
├── images
│   └── shahrukh.png
│
└── README.md
```

### File Description

**index.html**
Contains the webpage structure and loads the required libraries.

**sketch.js**
Contains the PoseNet implementation and rendering logic.

**images/shahrukh.png**
Image that is overlaid on the detected nose position.

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/posenet-demo.git
```

---

### 2️⃣ Navigate to the Project Folder

```bash
cd posenet-demo
```

---

### 3️⃣ Run Using Live Server

Since webcam access requires a local server, open the project using **Live Server** in VS Code.

Steps:

1. Install **Live Server Extension** in VS Code
2. Right-click `index.html`
3. Click **Open with Live Server**

The application will open in your browser.

---

## 🚀 How the Application Works

1. The browser requests **camera permission**.
2. Webcam video is captured using **p5.js createCapture()**.
3. The video stream is passed to **PoseNet**.
4. PoseNet detects body keypoints.
5. Keypoints are drawn on the canvas.
6. Skeleton lines connect the keypoints.
7. An image is placed dynamically at the **nose position**.

---

## 🧩 Key Code Concepts

### Webcam Capture

```javascript
capture = createCapture(VIDEO);
capture.size(800,500);
capture.hide();
```

---

### Loading PoseNet Model

```javascript
posenet = ml5.poseNet(capture, modelLoaded);
posenet.on('pose', receivedPoses);
```

---

### Drawing Keypoints

```javascript
ellipse(
  singlePose.keypoints[i].position.x,
  singlePose.keypoints[i].position.y,
  10
);
```

---

### Overlay Image on Nose

```javascript
let nose = singlePose.keypoints[0].position;
image(actor_img, nose.x-50, nose.y-50, 100, 100);
```

---

## 🖥️ Output

The application displays:

* Webcam feed
* Pose keypoints as red circles
* Skeleton structure
* Image overlay following the user's nose

---

## 🔍 Applications of Pose Detection

* Fitness tracking
* Gesture-based games
* Virtual filters
* Motion capture
* Augmented reality
* Sports performance analysis

---

## ⚠️ Known Issues

* Webcam permission must be enabled.
* Pose detection accuracy may vary depending on lighting conditions.
* The project must run on a **local server**, not directly from file explorer.

---

## 📈 Future Improvements

* Add sunglasses that track eyes
* Add hat filters
* Add gesture recognition
* Add multiple person detection
* Add animations and effects

---

## 👩‍💻 Author

**Subhi Maheshwari**

College Project – Pose Detection using PoseNet

---

## 📜 License

This project is for educational and learning purposes.
