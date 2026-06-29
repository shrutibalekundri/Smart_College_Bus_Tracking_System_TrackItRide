# 🚍 Smart College Bus Tracking System – TrackItRide

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.x-blue?style=for-the-badge&logo=flutter">
  <img src="https://img.shields.io/badge/Firebase-Realtime-orange?style=for-the-badge&logo=firebase">
  <img src="https://img.shields.io/badge/Google_Maps-API-green?style=for-the-badge&logo=googlemaps">
  <img src="https://img.shields.io/badge/Platform-Web%20%7C%20Android-lightgrey?style=for-the-badge">
</p>

<p align="center">
A real-time GPS-enabled college transportation management system built using Flutter and Firebase that enables students to track buses live, drivers to share their location, and administrators to manage routes, schedules, and transportation operations from a centralized dashboard.
</p>

---

# 📖 Project Overview

Managing college transportation manually often results in uncertainty about bus arrival times, route delays, and communication gaps between students and transport administrators.

**TrackItRide** addresses these challenges by providing a centralized transportation platform with:

* 📍 Live GPS Bus Tracking
* 🗺 Interactive Google Maps Integration
* 👨‍🎓 Student Portal
* 🚌 Driver Application
* 👨‍💼 Admin Dashboard
* 🔔 Real-Time Updates
* 🔒 Secure Authentication
* ☁ Firebase Cloud Backend

The system improves transportation efficiency while reducing waiting time for students.

---

# ✨ Core Features

## 👨‍🎓 Student Module

* View nearby buses
* Track buses live on Google Maps
* Search available routes
* View assigned stops
* Receive notifications
* Submit feedback

---

## 🚌 Driver Module

* Secure Login
* Start & End Trip
* Live GPS Location Sharing
* Assigned Route Details
* View Feedback

---

## 👨‍💼 Admin Module

* Manage Buses
* Register Drivers
* Assign Routes
* Manage Students
* Monitor Live Bus Locations
* View Analytics
* Manage Feedback
* Transportation Reports

---

# 🏗 System Architecture

```text
                Student Web App
                      │
                      │
              Google Maps API
                      │
                      ▼
            Firebase Realtime DB
             Authentication
             Cloud Firestore
                      ▲
                      │
          Driver Mobile Application
                      │
              GPS Location Updates
                      │
                      ▼
             Admin Dashboard
```

---

# 🛠 Technology Stack

| Category             | Technologies                                |
| -------------------- | ------------------------------------------- |
| Framework            | Flutter                                     |
| Programming Language | Dart                                        |
| Backend              | Firebase                                    |
| Database             | Firebase Realtime Database, Cloud Firestore |
| Authentication       | Firebase Authentication                     |
| Maps                 | Google Maps API                             |
| Location Services    | Geolocator                                  |
| IDE                  | Visual Studio Code                          |
| Version Control      | Git & GitHub                                |

---

# ⚙ Working Flow

1. Driver logs into the application.
2. GPS coordinates are continuously captured.
3. Location data is uploaded to Firebase Realtime Database.
4. Students access live bus positions through Google Maps.
5. Administrators monitor buses and manage transportation services through the dashboard.

---

# 📂 Project Structure

```text
lib/
 ├── screens/
 │    ├── admin/
 │    ├── driver/
 │    └── student/
 │
 ├── services/
 ├── shared/
 ├── utils/
 ├── widgets/
 │
 ├── main_admin.dart
 ├── main_driver.dart
 └── main_student.dart
```

---

# 🚀 Getting Started

## Clone Repository

```bash
git clone https://github.com/yourusername/Smart_College_Bus_Tracking_System_TrackItRide.git
```

## Install Dependencies

```bash
flutter pub get
```

## Run Student Module

```bash
flutter run -t lib/main_student.dart
```

## Run Driver Module

```bash
flutter run -t lib/main_driver.dart
```

## Run Admin Module

```bash
flutter run -t lib/main_admin.dart
```

---

# 📱 Screenshots

> Replace these placeholders with your project screenshots.

| Student Dashboard | Driver Dashboard |
| ----------------- | ---------------- |
| Screenshot Here   | Screenshot Here  |

| Admin Dashboard | Live Bus Tracking |
| --------------- | ----------------- |
| Screenshot Here | Screenshot Here   |

---

# 🚧 Current Limitations

* Test Google Maps API Key
* Limited mobile deployment
* No traffic prediction
* Route visualization limited without production Maps API
* Internet connection required

---

# 🔮 Future Scope

* AI-based Route Optimization
* Traffic Prediction
* QR-based Bus Boarding
* Push Notifications
* Driver Attendance
* SOS Emergency Button
* Predictive Arrival Time using Machine Learning
* Multi-College Support
* Analytics Dashboard
* Offline Mode

---

# 📚 Research Contribution

This project was developed as part of academic research on intelligent transportation systems.

Related work includes:

* GPS-enabled vehicle tracking
* IoT-based transportation systems
* Firebase real-time synchronization
* Smart campus mobility solutions

---

# 👩‍💻 My Contribution

* Developed Flutter frontend interfaces
* Implemented role-based authentication
* Integrated Google Maps API
* Designed Firebase database structure
* Developed GPS tracking module
* Built Admin Dashboard
* Implemented route management and feedback modules

---

# ⭐ Highlights

* Real-Time GPS Tracking
* Firebase Cloud Backend
* Cross-Platform Flutter Application
* Role-Based Architecture
* Responsive Dashboard
* Secure Authentication
* Modular Project Structure

---

# 🤝 Contributors

* **Shruti Balekundri**
* Team Members

---

# 📄 License

This project is developed for academic and research purposes.

---

<p align="center">

⭐ If you found this project useful, consider giving it a star!

**Building Smarter Campuses Through Intelligent Transportation 🚍**

</p>
