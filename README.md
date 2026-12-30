# RescueWave — AI Green Corridor System

An AI green-corridor system that detects ambulances and simulates traffic signals turning green along the route to the nearest hospital. Built solo by **Pavan Kalyan R**.

> RescueWave has two separate systems under one name. This repository contains the **AI green-corridor system**. The React/FastAPI/MySQL ambulance booking-and-tracking app is a separate system; a booking does not trigger the green corridor.

## How it works

Camera feed or uploaded image/video → YOLO (Ultralytics) + OpenCV ambulance detection → Flask backend → OSRM routing to the nearest hospital → traffic signals along the route turn green (simulation) → live dashboard and map.

## Features

- Live camera detection, plus image/video upload for testing detection
- OSRM routing to the nearest hospital (Bangalore hospitals pre-configured)
- Traffic-signal green-corridor simulation along the computed route
- Dashboard with detections, signal state and emergency status
- Interactive map view

## Tech stack

Python, Flask, Ultralytics YOLO, OpenCV, NumPy, OSRM, HTML/CSS/JavaScript templates.

## Run locally

```bash
pip install -r requirements.txt
```

The trained model weights (`best.pt`, ~52 MB) are not stored in this repository. Place your `best.pt` file in the project root, then run:

```bash
python app.py
```

Open http://127.0.0.1:5000

Set a real secret key in production:

```bash
SECRET_KEY=your-secret python app.py
```

## Debugging notes

- **Distant ambulances were missed.** Failures happened when the ambulance was far away or small in frame, while closer ones were detected. I added more training images, retrained, and verified by retesting the same images/videos that had failed.
- **The route would not appear on the map** with the Google Maps API. I tested different coordinates to isolate the problem, never found the exact cause, and switched the routing layer to OSRM, after which the route rendered.

## Screenshot

![Detection result](screenshots/detection-result.jpg)
