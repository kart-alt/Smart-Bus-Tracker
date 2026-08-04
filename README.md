# 🚌 Smart Bus Tracker

An end-to-end, real-time public transit tracking system designed to monitor bus locations, provide accurate arrival estimates, calculate polyline routes, match intermediate stops with typo-tolerance, and count passengers using IoT hardware and computer vision.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Repository Structure](#-repository-structure)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Backend Setup (FastAPI + Firebase)](#1-backend-setup-fastapi--firebase)
  - [2. Mobile Application Setup (React Native / Expo)](#2-mobile-application-setup-react-native--expo)
  - [3. Hardware Setup (ESP32 GPS Unit)](#3-hardware-setup-esp32-gps-unit)
- [API Endpoints](#-api-endpoints)
- [Database & Firebase Setup](#-database--firebase-setup)
- [AI & Occupancy Tracking](#-ai--occupancy-tracking)
- [License](#-license)

---

## 🌐 Overview

**Smart Bus Tracker** bridges physical transit hardware with modern mobile and cloud applications. Buses equipped with ESP32 microcontrollers continuously stream real-time GPS telemetry to a high-performance Python FastAPI backend. The server processes raw coordinates, aligns them to road polylines, matches intermediate bus stops (even with user typos), and pushes updates instantly via Firebase to passengers and transit managers using the cross-platform React Native app.

---

## ✨ Key Features

- 🛰️ **Real-Time GPS Tracking**: ESP32 microcontrollers transmit live latitude, longitude, speed, altitude, and satellite data every few seconds.
- 🗺️ **Polyline Route Matching**: Dynamically generates precise route paths along roads and calculates real-time ETA for intermediate stops.
- 🔀 **Typo-Tolerant & Intermediate Stop Matching**: Robust algorithms match passenger origin/destination queries even with spelling errors.
- 📱 **Cross-Platform Mobile App**: Built with React Native & Expo, featuring interactive Google Maps navigation, live bus position updates, and route search.
- 🤖 **Passenger Occupancy Analytics**: Integrates a pre-trained **YOLOv8** object detection model (`yolov8n.pt`) to count onboard passengers automatically.
- ⚡ **Firebase Realtime Database & Firestore Integration**: Provides low-latency data synchronization between buses, server, and end-user devices.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Hardware ["🚌 Transit Bus Hardware"]
        ESP32["ESP32 Microcontroller + GPS (Neo-6M)"]
        YOLO["YOLOv8 Occupancy Camera (yolov8n.pt)"]
    end

    subgraph Cloud ["⚡ Backend Services (FastAPI + Firebase)"]
        API["FastAPI REST & WebSocket Server"]
        Firestore[("Firebase Firestore / Realtime DB")]
        PolyEngine["Polyline & Stop Matching Engine"]
    end

    subgraph App ["📱 Passenger & Admin Apps"]
        MobileApp["Expo React Native Mobile App"]
        WebDashboard["Web Dashboard (Firebase Hosting)"]
    end

    ESP32 -->|HTTP POST /api/location| API
    YOLO -->|Passenger Count| API
    API -->|Process & Store| Firestore
    API <-->|Route & Polyline Computation| PolyEngine
    Firestore -->|Live Sync| MobileApp
    Firestore -->|Live Sync| WebDashboard
```

---

## 📁 Repository Structure

```
Smart-Bus-Tracker/
├── README.md                          # Main project documentation
├── yolov8n.pt                         # YOLOv8 nano model for passenger counting
└── smartbus-tracker-main/
    ├── SmartBusTracker_ESP32.ino      # ESP32 firmware (C++/Arduino) for GPS telemetry
    ├── firestore.rules                # Firebase Firestore security rules
    ├── firestore.indexes.json         # Firestore index configurations
    ├── PERFORMANCE_TEST_GUIDE.md      # Performance & stress testing procedures
    ├── POLYLINE_GUIDE.md              # Documentation on route polyline generation
    ├── public/                        # Public static web assets
    ├── SmartBusTracker/               # Mobile Application (React Native / Expo)
    │   ├── App.tsx                    # App entry point & navigation
    │   ├── package.json               # Node dependencies & Expo config
    │   ├── src/                       # UI components, screens, & map views
    │   └── assets/                    # Icons, splash screens, and images
    └── smartbus-backend/              # Python FastAPI Backend
        ├── main.py                    # Server initialization & route router mounting
        ├── requirements.txt           # Python package dependencies
        ├── Dockerfile                 # Container deployment configuration
        ├── Procfile                   # Cloud host deployment command (Render/Heroku)
        ├── app/                       # Application logic (routers, models, services)
        └── seed_firebase.py           # Script to populate database with routes/stops
```

---

## 🛠️ Tech Stack

### **Backend & Cloud**
- **Python 3.10+ / FastAPI** — High-performance RESTful API framework
- **Firebase Admin SDK** — Realtime Database & Firestore sync
- **Uvicorn** — ASGI web server implementation
- **NumPy & Pytest** — Geospatial calculation utilities & unit testing

### **Mobile App**
- **React Native & Expo (v55)** — Cross-platform iOS & Android mobile application
- **React Native Maps** — Google Maps integration & live bus markers
- **TypeScript** — Strongly typed codebase

### **Hardware & Computer Vision**
- **ESP32 Microcontroller** + **Neo-6M GPS Module** (Arduino C++)
- **YOLOv8 (Ultralytics)** — Real-time passenger detection & occupancy estimation

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
- [Node.js](https://nodejs.org/) (v18 or higher) & `npm`
- [Python](https://www.python.org/) (v3.10 or higher) & `pip`
- [Arduino IDE](https://www.arduino.cc/en/software) (for flashing ESP32 firmware)
- [Expo CLI](https://docs.expo.dev/get-started/installation/) (`npx expo`)

---

### 1. Backend Setup (FastAPI + Firebase)

1. Navigate to the backend directory:
   ```bash
   cd smartbus-tracker-main/smartbus-backend
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up environment variables (`.env`):
   ```env
   FIREBASE_CREDENTIALS_PATH=serviceAccountKey.json
   FIREBASE_DATABASE_URL=https://your-firebase-db.firebaseio.com
   CORS_ORIGINS=["*"]
   ```

5. (Optional) Seed the database with initial bus routes and stop coordinates:
   ```bash
   python seed_firebase.py
   ```

6. Start the development server:
   ```bash
   uvicorn main.py --reload --port 8000
   ```
   The API interactive documentation will be available at [http://localhost:8000/docs](http://localhost:8000/docs).

---

### 2. Mobile Application Setup (React Native / Expo)

1. Navigate to the mobile app directory:
   ```bash
   cd smartbus-tracker-main/SmartBusTracker
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure Google Maps API Key in `app.json` or your environment config.

4. Start the Expo development server:
   ```bash
   npx expo start
   ```

5. Run on your preferred device:
   - Press `a` for Android Emulator / connected device.
   - Press `i` for iOS Simulator.
   - Scan the QR code with **Expo Go** on your physical mobile device.

---

### 3. Hardware Setup (ESP32 GPS Unit)

1. Open `smartbus-tracker-main/SmartBusTracker_ESP32.ino` in the Arduino IDE.
2. Install required Arduino libraries:
   - `TinyGPSPlus`
   - `ArduinoJson`
3. Connect Neo-6M GPS pins to ESP32:
   - `TX` ➔ `GPIO 16`
   - `RX` ➔ `GPIO 17`
   - `VCC` ➔ `3.3V / 5V`
   - `GND` ➔ `GND`
4. Update the Wi-Fi credentials and server URL in the sketch:
   ```cpp
   const char* WIFI_SSID     = "YOUR_WIFI_SSID";
   const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
   const char* SERVER_URL    = "http://<YOUR_BACKEND_IP>:8000/api/location";
   const char* BUS_ID        = "BUS_001";
   ```
5. Select **ESP32 Dev Module** as board target and upload the sketch.

---

## 📡 API Endpoints

Below are key API endpoints exposed by the FastAPI server:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | API health check status |
| `POST` | `/api/location` | Receives telemetry stream from ESP32 GPS unit |
| `GET` | `/api/buses` | Returns list of all active buses and their live locations |
| `GET` | `/api/buses/{bus_id}` | Retrieves detailed real-time state for a specific bus |
| `GET` | `/api/routes` | Returns bus routes, polyline vectors, and assigned stops |
| `GET` | `/api/admin/status` | System telemetry & administrative metrics |

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.