# Smart Surveillance System

## Overview

Smart Surveillance System is an AI-powered real-time surveillance platform that combines Computer Vision, Machine Learning, and Data Analytics to monitor environments, detect suspicious activities, and generate intelligent alerts. The system processes live video streams to detect and track people, analyze posture, monitor crowd density, identify abandoned objects, and provide actionable insights through interactive dashboards.

---

## Key Features

### Person Detection & Tracking
- Multi-camera surveillance support
- Real-time person detection and tracking
- Entry/Exit counting using virtual line crossing
- Unique ID assignment for tracked individuals

### Pose Estimation & Fall Detection
- Human posture classification:
  - Standing
  - Sitting
  - Lying
- Fall detection using MediaPipe pose estimation
- Automatic alert generation for potential emergencies

### Abandoned Object Detection
- Detects unattended objects in monitored areas
- Tracks stationary objects over time
- Generates alerts when abandonment thresholds are exceeded

### Crowd Analytics
- Real-time crowd density estimation
- Overcrowding detection
- Zone-based occupancy monitoring
- Heatmap generation for movement analysis

### Privacy Protection
- Automatic face blurring
- Demographic estimation (Age and Gender)
- Privacy-aware video processing

### Monitoring & Visualization
- Flask dashboard for event monitoring
- Streamlit dashboard for analytics and reporting
- Heatmaps and occupancy matrices
- Entry/Exit trend analysis
- Alert frequency visualization

### Alert System
- Email notifications
- WhatsApp alert integration
- Real-time incident reporting

---

## System Architecture

```text
Video Stream
      │
      ▼
Person Detection & Tracking
      │
      ▼
Activity Analysis
(Fall Detection | Crowd Detection | Inactivity Detection | Abandoned Object Detection)
      │
      ▼
Alert Generation
      │
      ▼
Database Logging
      │
      ▼
Analytics Dashboard
```

---

## Technology Stack

### Programming & Data Processing
- Python
- NumPy
- Pandas

### Computer Vision
- OpenCV
- MediaPipe

### Machine Learning
- Deep Learning-based Detection Models
- Pose Estimation
- Demographic Analysis

### Backend & Dashboards
- Flask
- Streamlit

### Database
- SQLite

### Notifications
- SMTP Email Service
- WhatsApp API Integration

---

## Project Structure

```text
├── main.py                 # Main surveillance pipeline
├── tracker.py              # Person tracking
├── pose_utils.py           # Pose estimation utilities
├── line_counter.py         # Entry/Exit counting
├── object_detector.py      # Abandoned object detection
├── alerts.py               # Email and WhatsApp alerts
├── db.py                   # SQLite database operations
├── flask_dashboard.py      # Monitoring dashboard
├── streamlit_dashboard.py  # Analytics dashboard
├── logs/                   # Event logs and heatmaps
└── requirements.txt
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/smart-surveillance-system.git
cd smart-surveillance-system
```

### Create and Activate Virtual Environment

```bash
python -m venv env

# Windows
env\Scripts\activate

# Linux / MacOS
source env/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Initialize Database

```bash
python db.py
```

### Run the Surveillance System

```bash
python main.py
```

---

## Launch Dashboards

### Flask Dashboard

```bash
python flask_dashboard.py
```

Open your browser and navigate to:

```
http://localhost:5000
```

### Streamlit Dashboard

```bash
streamlit run streamlit_dashboard.py
```

---

## Real-Time Alerts

The system generates alerts for:

- Fall Detection
- Crowd Formation
- Inactivity Detection
- Abandoned Objects
- Suspicious Stationary Activity

Notifications can be delivered through:
- Email Alerts
- WhatsApp Integration
- Dashboard Event Logs

---

## Data Logging

The system maintains historical records using:

- SQLite Database
- CSV Log Files
- Zone Occupancy Records
- Event History Logs
- Heatmap Data

---

## Applications

### Smart Retail Surveillance
- Customer movement analysis
- Crowd monitoring
- Incident detection

### Campus Security
- Student safety monitoring
- Emergency detection
- Occupancy analytics

### Workplace Safety
- Fall detection
- Restricted area monitoring
- Safety compliance tracking

### Public Space Monitoring
- Crowd management
- Suspicious activity detection
- Traffic flow analysis

---

## Future Enhancements

- Cloud deployment using AWS
- Edge computing with NVIDIA Jetson
- Advanced anomaly detection models
- REST API integration
- Multi-site monitoring support
- Real-time facial recognition with privacy safeguards
- Mobile application for remote monitoring

---

