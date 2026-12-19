# ai-attendance-project-app

# SnapClass – AI Attendance System (v2)

Upgraded version of my Smart Attendance Robot System
(github.com/Jenil811/smart-attendance-robot-system).
SnapClass marks class attendance from [a class photo / live camera feed]
using face recognition.

## What's New in v2
- [ADD: main new feature, e.g. whole-class group photo attendance]
- [ADD: e.g. web dashboard for teachers / attendance reports / CSV export]
- [ADD: e.g. faster recognition, better accuracy, email reports]

## Results
- Accuracy: 85% on 80 students
- Time to mark a full class: 5 seconds

## Tech Stack
Python, TensorFlow, FaceNet, MTCNN, OpenCV,

## How It Works
1. [Capture class photo / camera feed]
2. MTCNN detects all faces
3. FaceNet creates embeddings for each face
4. Classifier matches each face to a student
5. Attendance is saved to [Excel / database / dashboard]

## Setup
1. pip install -r requirements.txt
2. Download the pretrained FaceNet model (20180402-114759) from:
   https://drive.google.com/open?id=1EXPBSXwTaqrSC0OhUdXNmKSh9qJUQ55-
3. Place the 20180402-114759 folder in the project root
4. Run: python [main file name].py

## Screenshots
(add 2–3 screenshots of SnapClass working)

## Credits
Face recognition pipeline based on the open-source implementation of
"An End-to-End Real-Time Face Identification and Attendance System using
Convolutional Neural Networks" (Rai, Karnani, Chudasama, Upla - IEEE INDICON 2019),
MIT License. Paper: https://ieeexplore.ieee.org/document/9029001
