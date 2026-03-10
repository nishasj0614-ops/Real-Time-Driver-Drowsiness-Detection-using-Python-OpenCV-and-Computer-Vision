# Driver Drowsiness Detection using OpenCV 🚗😴

## Project Overview

Driver Drowsiness Detection is a computer vision project that monitors a driver's eye movements in real time using a webcam. The system detects faces and eyes using OpenCV Haar Cascade classifiers and displays a warning when the driver's eyes are closed or not detected.

This project demonstrates the application of **Python, OpenCV, and Computer Vision techniques** for improving road safety.

---

## Features

* Real-time face detection
* Eye detection using Haar Cascade
* Drowsiness alert when eyes are closed
* Live webcam monitoring
* Simple and lightweight implementation

---

## Technologies Used

* Python
* OpenCV
* NumPy
* Computer Vision

---

## Installation

Install required libraries:

```bash
pip install opencv-python numpy
```

---

## Run the Project

```bash
python driver_drowsiness.py
```

Press **Q** to exit the webcam window.

---

## Project Workflow

1. Capture live video from webcam
2. Detect face using Haar Cascade classifier
3. Detect eyes within the face region
4. If eyes are not detected → show **Drowsy Alert**
5. Display results in real-time

---

## Applications

* Driver safety systems
* Smart vehicle monitoring
* Computer vision learning projects
* AI-based road safety systems

---

## Future Improvements

* Add alarm sound when driver sleeps
* Use Deep Learning (CNN) for better accuracy
* Detect yawning and head movement
* Deploy as a real-time safety application

---

## Author

Nisha S
