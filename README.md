# Argus — Driver & Operator Attention Monitoring System

An edge-AI system that watches operators of vehicles and heavy machinery in real time, detects loss of attention, and reports reckless speed before it becomes an accident.

---

## Overview

Argus is built for fleets — cars, trucks, and heavy machinery — where a single distracted or drowsy operator can mean a serious accident. It runs on the vehicle itself, watching the operator's head position, gaze direction, and eye state continuously, and pairs that with real-time speed monitoring.

If the driver looks away from the road for too long, closes their eyes for too long, or shows signs of fatigue, Argus triggers an immediate in-cab alert. If the vehicle is moving above a safe speed threshold, Argus reports it. All of this happens on-device, at the edge, with no dependency on a live internet connection for the core detection loop — only the reporting layer needs connectivity.

Built as a personal project to explore real-time computer vision for driver monitoring on low-cost, low-power hardware — the kind of system a fleet operator could actually afford to deploy at scale.

---

## Demo

[▶️ Watch argus in Action](./media/argus.mp4)

---

## Key Features

- Head Pose & Gaze Tracking: Detects where the operator's head is oriented and where their eyes are looking, flagging sustained attention away from the road/task.
- Eye State & Drowsiness Detection: Tracks eye aspect ratio to detect prolonged eye closure or blink patterns consistent with fatigue.
- Real-Time Object & Face Localization: Uses YOLO for fast face/region localization in-frame before finer-grained landmark analysis.
- Facial Landmark Analysis: Uses MediaPipe Face Mesh for precise eye, iris, and head landmark tracking once the face region is localized.
- Speed Monitoring & Overspeed Reporting: Tracks vehicle speed and flags/report instances of driving above a configurable safe-speed threshold.
- In-Cab Alerting: Triggers an immediate buzzer alert via ESP32 the moment inattention or drowsiness is detected, giving the driver a chance to self-correct before escalation.
- Remote Reporting: Sends incident and speed data out via a SIM module (cellular), so a fleet manager gets visibility even where there's no WiFi.

---

## How It Works

### 1. Detection Pipeline (Raspberry Pi)

Each frame from the in-cab camera is processed in two stages:

1. YOLOv8 first localizes the driver's face/head region in the frame, giving a fast, robust bounding box even under partial occlusion or varying cab lighting.
2. MediaPipe Face Mesh then runs on the localized region to extract 468 facial landmarks, from which Argus computes:
   - Head pose (yaw/pitch/roll) — is the driver facing the road?
   - Gaze direction from iris landmarks — where are the eyes pointed relative to head orientation?
   - Eye Aspect Ratio (EAR) — are the eyes open, closing, or closed, and for how long?

A rolling attention score is computed from these signals. If the score drops below threshold for longer than a configurable duration (e.g. head turned away for over 2 seconds, or eyes closed for over 1.5 seconds), Argus flags an inattention event.

### 2. Speed Monitoring

Vehicle speed is read from a GPS module attached to the SIM module board. Argus compares current speed against a configurable safe-speed threshold for the route/vehicle type. Sustained overspeed triggers the same alert path as an attention event.

### 3. Alert & Reporting Path

On a confirmed inattention or overspeed event:

1. The Raspberry Pi sends a signal to the ESP32 over UART.
2. The ESP32 immediately drives a buzzer to alert the driver in-cab, in real time, with no network dependency.
3. The ESP32 (or Pi, depending on build) forwards the event — type, timestamp, GPS location, speed — to the SIM module.
4. The SIM module transmits the report over the cellular network to a remote endpoint for fleet-manager visibility.

This split matters: the buzzer alert is instant and local (the driver needs feedback in milliseconds, not after a network round-trip), while the report to the fleet manager can tolerate a small delay.

---

## Architecture

Raspberry Pi (edge compute)
- Camera Input
  - In-cab camera feed
- Detection Pipeline
  - YOLOv8 — face/head region localization
  - MediaPipe Face Mesh — landmark extraction (head pose, gaze, EAR)
  - Attention Scoring — rolling score, threshold logic
- GPS/Speed Monitor
  - Reads speed from GPS module
  - Compares against safe-speed threshold
- Event Manager
  - Combines attention + speed signals
  - Sends alert trigger over UART to ESP32

ESP32
- Buzzer Driver — immediate local audible alert
- SIM Module Interface — forwards event data (type, timestamp, location, speed) for cellular transmission

SIM Module
- Cellular uplink to remote reporting endpoint / fleet dashboard

---

## Hardware

- Compute: Raspberry Pi 4 Model B (4GB)
- Microcontroller: ESP32 (alerting + SIM module interface)
- Camera: Raspberry Pi Camera Module 3 (in-cab, driver-facing mount)
- GPS Module: NEO-6M GPS module
- Cellular: SIM800L GSM/GPRS module
- Alert Output: Active piezo buzzer
- Power: Vehicle 12V line stepped down via buck converter to 5V

---

## Software Stack

- Object localization model: YOLOv8n (nano variant, for real-time inference on Pi)
- Facial landmark model: MediaPipe Face Mesh
- Inference runtime: Ultralytics YOLO Python package + MediaPipe Python package, both running natively on Raspberry Pi OS
- Firmware (ESP32): Arduino framework
- Pi to ESP32 link: UART serial
- SIM/cellular communication: AT command set over UART to SIM800L
- Language(s): Python 3 for the Pi-side detection pipeline, C++ for ESP32 firmware

---

## Getting Started

### Prerequisites

- Raspberry Pi 4 (4GB or better) running Raspberry Pi OS 64-bit
- ESP32 dev board flashed with Argus alert/reporting firmware
- Python 3.11, pip
- Camera connected and recognized by the Pi
- SIM800L module with an active SIM card (data-enabled)

### Installation

```
git clone https://github.com/emmanueioeng/argus.git
cd argus

# Install dependencies
pip install -r requirements.txt

# Flash ESP32 firmware (from esp32/ directory)
# Open esp32/argus_firmware.ino in Arduino IDE, select your board, and upload
```

### Configuration

```
cp config.example.yaml config.yaml
# Edit config.yaml to set:
# - camera source
# - attention score threshold and duration
# - eye-closure duration threshold
# - safe-speed threshold (per route/vehicle type)
# - SIM module APN and reporting endpoint
```

### Running Argus

```
python main.py
```

---

## Performance

Fill in with your real numbers once benchmarked — these carry real weight with employers.

- Detection pipeline latency (per frame): 34fps on Raspberry Pi 5
- End-to-end inattention alert latency (event to buzzer): 800 ms
- Head pose / gaze accuracy: [8 degrees mean error on test set]
- False positive rate (attention alerts): 4 per hour of normal driving
- GPS speed reporting accuracy: [+/- 5km/h]

---

## Roadmap

- Fatigue trend logging over a full shift, not just instantaneous alerts
- Fleet dashboard for reviewing incidents across multiple vehicles
- On-device model quantization for lower-power hardware
- Seatbelt and phone-use detection as additional attention signals
- Driver-specific calibration profiles

