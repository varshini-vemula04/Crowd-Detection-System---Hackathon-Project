# 🏫 Campus Crowd Monitoring & Decision System

A real-time, AI-powered campus crowd monitoring system that uses computer vision to detect people, estimate crowd levels, and provide actionable insights through a student-friendly web dashboard.

The system aims to help university students make smarter decisions about when and where to go by providing visibility into crowd conditions at campus locations such as mess halls, cafeterias, and libraries.

---

## 📌 Problem Statement

Students often have limited breaks between classes and face uncertainty about crowd congestion in common campus spaces.

Although campuses have access to CCTV cameras and other video sources, this information is rarely converted into useful insights for students.

This project addresses that problem by combining computer vision, real-time data processing, and a web-based dashboard to make crowd information more accessible and understandable.

## ✨ Key Features

- **Real-Time Person Detection:** Uses YOLOv8 to identify people from live video feeds.
- **Automated People Counting:** Detects and counts people in each processed frame.
- **Crowd Classification:** Categorizes crowd conditions into different levels using rule-based logic.
- **Student Dashboard:** Displays current crowd information to help students make informed decisions.
- **Admin Dashboard:** Provides access to historical crowd monitoring data.
- **Database Integration:** Stores crowd counts, crowd levels, locations, and timestamps in MongoDB.
- **Live Video Processing:** Uses OpenCV for camera access and video frame processing.

## 🏗️ System Architecture

The system consists of four major layers:

1. **Input Layer:** Captures video frames through a webcam or compatible camera source.
2. **Computer Vision Layer:** Uses YOLOv8 and OpenCV to detect and count people.
3. **Backend & Database Layer:** Processes crowd information and stores monitoring records in MongoDB through Flask and PyMongo.
4. **Presentation Layer:** Provides student and admin interfaces using HTML, CSS, and JavaScript.

### Architecture Diagram

![Campus Crowd Monitoring System Architecture](ArchitecturalDiagram-CampusMonitoring.png)

## 🛠️ Tech Stack

| Component | Technologies |
|---|---|
| Programming Language | Python |
| Object Detection | YOLOv8 |
| Video Processing | OpenCV |
| Backend Framework | Flask |
| Database | MongoDB |
| Database Integration | PyMongo |
| Frontend | HTML, CSS, JavaScript |
| Model Weights | YOLOv8n |
| Development Tools | VS Code, Git, GitHub |

## 📂 Project Structure

```text
Crowd-Detection-System/
│
├── backend/
│   ├── app.py
│   ├── db.py
│   ├── crowd_logic.py
│   ├── templates/
│   │   ├── student.html
│   │   └── admin.html
│   └── static/
│
├── vision/
│   └── peoplecounter.py
│
├── ArchitecturalDiagram-CampusMonitoring.png
├── CompleteDetails
├── README.md
├── requirements.txt
└── yolov8n.pt
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/varshini-vemula04/Crowd-Detection-System---Hackathon-Project.git
```

Navigate into the project directory:

```bash
cd Crowd-Detection-System---Hackathon-Project
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

Ensure that `pymongo` is included in `requirements.txt`. If it is not, install it using:

```bash
python -m pip install pymongo
```

### 4. Configure MongoDB

The application uses MongoDB for storing crowd monitoring information.

Make sure MongoDB is installed and the MongoDB service is running locally.

The current database connection is configured as:

```text
mongodb://localhost:27017
```

The application uses the following database and collection:

- Database: `campus_crowd`
- Collection: `crowd_stats`

### 5. Start the Computer Vision Module

Open the first terminal in the project root directory and execute:

```bash
python -m vision.peoplecounter
```

This starts the webcam-based people detection and counting process.

The YOLOv8 model detects people, calculates the crowd count, classifies the crowd level, and stores monitoring records in MongoDB.

Keep this terminal running.

### 6. Start the Flask Backend

Open a second terminal in the project root directory and execute:

```bash
python -m backend.app
```

This starts the Flask web server.

### 7. Access the Application

Open your browser and visit:

**Student Dashboard:**  
http://127.0.0.1:5000/

**Admin Dashboard:**  
http://127.0.0.1:5000/admin

The application runs locally on port `5000`.

### 8. Stop the Application

- Press `Ctrl + C` in the computer vision terminal.
- Press `Ctrl + C` in the Flask terminal.

Press `q` in the OpenCV camera window to stop the video processing loop.

## 🔄 How It Works

1. The camera captures live video frames.
2. YOLOv8 processes the frames and detects people.
3. OpenCV handles video processing and displays the detection results.
4. The system calculates the number of detected people.
5. Rule-based logic classifies the crowd level.
6. Crowd information is stored in MongoDB at regular intervals.
7. The Flask backend retrieves the latest crowd information through API endpoints.
8. The student dashboard displays the available crowd information, while the admin dashboard provides access to historical records.

## 🔌 API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Displays the student dashboard |
| `/student` | GET | Student dashboard |
| `/admin` | GET | Admin dashboard |
| `/api/student/live` | GET | Retrieves the latest crowd information |
| `/api/admin/history` | GET | Retrieves recent crowd monitoring records |

The student live-data endpoint accepts an optional `location` query parameter. Its default location is `Main Mess`.

Example:

```text
http://127.0.0.1:5000/api/student/live
```

## 🚀 Future Enhancements

- Integration with multiple campus CCTV and IP camera feeds.
- Support for monitoring multiple campus locations simultaneously.
- More advanced crowd prediction using historical data.
- Automated alerts for high-density crowd conditions.
- Improved analytics and visualization for administrators.
- Deployment on a cloud-based infrastructure for remote access.

## 🎯 Project Objective

The primary objective of this project is to transform video-based monitoring into meaningful crowd intelligence.

By combining AI-based person detection, backend data processing, and an accessible web interface, the system aims to improve campus awareness, reduce unnecessary waiting time, and support better everyday decision-making.

---

**Developed as a Hackathon Project**

**Author:** [Varshini Vemula](https://github.com/varshini-vemula04)

**GitHub Repository:** [Campus Crowd Monitoring & Decision System](https://github.com/varshini-vemula04/Crowd-Detection-System---Hackathon-Project)
