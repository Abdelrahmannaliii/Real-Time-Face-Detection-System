# 👁️ Real-Time Face Detection System (OpenCV + Haar Cascade)

A computer vision project that detects human faces in both **images** and **live video streams** using **OpenCV** and a **Haar Cascade Classifier**.  
This project illustrates how classical computer vision techniques can perform robust **real-time face detection** efficiently on standard hardware.

---

## 🔧 Features

- Real-time face detection using webcam or camera input  
- Face detection from static image files  
- Bounding box visualization for detected faces  
- Lightweight — runs without GPU or deep learning models  
- Adjustable detection parameters for accuracy and performance  
- Built entirely with **OpenCV** in Python  

---

## 🧱 System Architecture

### **Core Components**
- **OpenCV Library:** Provides image processing and cascade classification tools.  
- **Haar Cascade Classifier:** Pre-trained XML model (`haarcascade_frontalface_default.xml`) used to recognize frontal human faces.  
- **Face Detection Logic:** Uses `cv2.CascadeClassifier.detectMultiScale()` to locate faces in frames.  

---

## 🧠 How It Works

1. Load the pre-trained Haar cascade classifier.  
2. Capture an image or video stream using OpenCV.  
3. Convert frames to **grayscale** for faster computation.  
4. Apply the **Haar cascade** to detect face-like features.  
5. Draw bounding boxes around detected faces.  
6. Display the processed output on screen.  

---

## 🧰 Technologies Used

- **Language:** Python  
- **Library:** OpenCV (cv2)  
- **Algorithm:** Haar Cascade Classifier  
- **Model:** `haarcascade_frontalface_default.xml` (pre-trained on thousands of facial samples)  

---


