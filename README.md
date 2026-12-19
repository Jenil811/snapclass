# SnapClass – AI Attendance System (v2)

SnapClass is the upgraded version of my capstone project, the
[Smart Attendance Robot System](https://github.com/Jenil811/smart-attendance-robot-system).
It uses face recognition to identify students and mark class attendance
automatically, saving teachers the time of manual roll calls.

## Features
- Automatic face detection using MTCNN
- Face recognition using FaceNet embeddings and an SVM classifier
- Marks attendance automatically with date and time
- Attendance saved to an Excel sheet
- Simple desktop interface to create datasets, train the model and run attendance

## Tech Stack
- **Language:** Python
- **Deep Learning:** TensorFlow, FaceNet
- **Face Detection:** MTCNN
- **Machine Learning:** scikit-learn (SVM)
- **Computer Vision:** OpenCV
- **Other:** NumPy, SciPy, xlsxwriter

## How It Works
1. The camera captures the classroom.
2. MTCNN detects every face in the frame.
3. FaceNet converts each face into a 128-dimension embedding.
4. The SVM classifier matches each embedding to a registered student.
5. Attendance is marked and saved to an Excel sheet with the current date and time.

## Project Structure
snapclass/
├── 20180402-114759/ # Pretrained FaceNet model (download separately)
├── attendance/ # Generated attendance sheets
├── output/ # Student face datasets (not uploaded)
├── user_interface.py # Main app
├── facenet.py # FaceNet model functions
├── detect_face.py # MTCNN face detection
├── face_aligner.py # Face alignment
├── align_dataset_mtcnn.py
├── sheet.py # Excel attendance sheet
└── requirements.txt

## Setup
1. Clone the repository

git clone https://github.com/Jenil811/snapclass.git
cd snapclass

2. Install the required libraries

pip install -r requirements.txt

3. Download the pretrained FaceNet model (20180402-114759) from
   [this link](https://drive.google.com/open?id=1EXPBSXwTaqrSC0OhUdXNmKSh9qJUQ55-)
   and place the `20180402-114759` folder in the project root.
4. Create two empty folders named `attendance` and `output` in the project root.

## Usage
**1. Create a student dataset**
- Run `python user_interface.py`
- Click **Create**, select **Webcam** and click **Continue**
- Press `s` to save face images (80–100 per student recommended) and `q` to exit

**2. Train the model**
- Click **Train**. A `classifier.pkl` file is generated when training finishes.

**3. Mark attendance**
- Click **Run**, select **Webcam** and click **Mark Attendance**
- The attendance sheet is saved automatically in the `attendance` folder

## Privacy
Student face images and the trained classifier are not included in this repository.
Each user creates their own dataset locally.

## Credits
The face recognition pipeline is based on the open-source implementation of
*"An End-to-End Real-Time Face Identification and Attendance System using
Convolutional Neural Networks"* by Rai, Karnani, Chudasama and Upla
(IEEE INDICON 2019), released under the MIT License.
Paper: https://ieeexplore.ieee.org/document/9029001

## Author
**Jenil Kathiriya**
B.Tech Computer Science Engineering, Indus University
GitHub: [Jenil811](https://github.com/Jenil811)
