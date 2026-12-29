# 🚦 High-Priority Vehicle Detection & Traffic Signal Control

**Detecting high-priority vehicles in traffic video and signalling the controller to give them way.**

> 🚧 **Status:** Work in progress

## 📖 Overview

Fixed-timer traffic signals cannot react when a high-priority vehicle is waiting. This project uses computer vision to detect such vehicles and sends a message to a traffic signal controller so that it can prioritise their lane.

## 🎯 Goals

- Detect vehicles in traffic video with YOLOv8 and OpenCV
- Identify high-priority vehicles
- Communicate detections to the signal controller over MQTT / sockets
- Expose the model through a FastAPI service

## 🏗️ Architecture

```mermaid
flowchart LR
    V[Traffic video] --> P[OpenCV frames]
    P --> M[YOLOv8 detection]
    M --> D{High-priority vehicle?}
    D -- Yes --> Q[MQTT message]
    Q --> C[Signal controller]
    D -- No --> N[Normal signal cycle]
    M --- F[FastAPI service]
```

## 🛠️ Tech Stack

| Purpose | Technology |
|---|---|
| Detection | YOLOv8 |
| Deep learning | PyTorch / TensorFlow |
| Video processing | OpenCV |
| Messaging | MQTT, sockets |
| API | FastAPI |
| Dataset | UA-DETRAC |

## 🚀 Getting Started

### Prerequisites

- Python 3
- An MQTT broker such as Mosquitto

### Installation

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
pip install -r requirements.txt
```

### Run

```bash
# 1. Start the MQTT broker
mosquitto

# 2. Start the API (adjust main:app to your file)
uvicorn main:app --reload
```

## 📌 Known Issues

- _List the current problems here_

## 🔮 Future Improvements

- Dedicated emergency vehicle classes (ambulance, fire engine) with labelled data
- Measuring detection accuracy and signal response time
- Safe fallback to normal timing if the connection drops
- Support for multiple intersections

## 👤 Author

**Tushar** · [GitHub](https://github.com/your-username)
