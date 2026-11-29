# Face Recognition-Based Attendance System

A Python-based automated attendance management system that uses computer vision and facial recognition to identify individuals and record attendance in real time. The system captures multiple facial images under different postures to improve recognition reliability and automatically maintains attendance records.

## Key Features

- **Real-Time Face Detection:** Detects faces using OpenCV-based computer vision techniques.
- **Dataset Generation:** Captures and stores multiple facial images for each registered individual to improve recognition across different postures.
- **Face Recognition:** Matches detected faces against the trained facial image dataset.
- **Automated Attendance Tracking:** Records attendance without manual intervention.
- **CSV-Based Record Management:** Stores student details and attendance records, including name, roll number and timestamp.
- **Recognition Accuracy:** Achieved 95%+ recognition accuracy during testing under varied lighting and facial posture conditions.

## System Workflow

1. **Student Registration:** Collect student information, including name and roll number.
2. **Dataset Collection:** Capture multiple facial images from different angles and postures using a webcam.
3. **Model Training:** Process the collected facial images to prepare the recognition system.
4. **Face Detection & Recognition:** Detect faces through the webcam and match them against the registered dataset.
5. **Attendance Recording:** Automatically record recognized individuals' details and timestamps in a CSV file.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| OpenCV | Face detection and image processing |
| Computer Vision | Facial recognition |
| CSV | Student details and attendance storage |
| Haar Cascade Classifiers | Face detection |

## Project Structure

```text
Attendance-System-Using-Facial-Recognition-System/
│
├── data/                       # Collected facial image datasets
├── recognizer/                 # Recognition-related files
├── Attendance.csv              # Attendance records
├── StudentDetails.csv          # Registered student details
├── generate_dataset.py         # Facial dataset collection
├── train_img.py                # Recognition model training
├── detect.py                   # Face detection
├── check.py                    # Recognition / attendance workflow
├── cascade.py                  # Cascade-related operations
├── haarcascade_frontalface_default.xml
├── lbpcascade_frontalface_opencv.xml
└── README.md
```

## Installation & Setup

### Prerequisites
- Python 3.x
- Webcam
- pip package manager

### 1. Clone the repository

```bash
git clone https://github.com/UshaDev23/Attendance-System-Using-Facial-Recognition-System.git

cd Attendance-System-Using-Facial-Recognition-System
```

### 2. Install dependencies

Install the Python packages required by the project:

```bash
pip install opencv-contrib-python numpy pandas
```

### 3. Run the application

Execute the scripts in the following workflow:

```bash
python generate_dataset.py
python train_img.py
python detect.py
```

The exact execution sequence may depend on the application's entry point and how the scripts are connected.

## Expected Output

- Facial images collected and stored for registered individuals.
- Recognized faces matched against the existing dataset.
- Attendance automatically recorded in `Attendance.csv`.
- Student information maintained in `StudentDetails.csv`.

## Future Enhancements

- Integrate a database such as MySQL or PostgreSQL instead of CSV-based storage.
- Develop a web-based dashboard for attendance monitoring.
- Add role-based access for administrators and users.
- Improve recognition reliability under challenging lighting and occlusion conditions.
- Generate attendance reports with date-wise and student-wise filtering.

## Author

**Usha Konar**

[GitHub Profile](https://github.com/UshaDev23)

---

*This project was developed as an academic project to demonstrate the practical application of Python, computer vision and facial recognition in automating attendance management.*
