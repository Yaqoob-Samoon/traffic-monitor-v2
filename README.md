# Traffic Intelligence System

Upload a road image or video and the system counts vehicles and people, flags possible accidents, and warns about near misses. It also works on a live webcam.

![Landing page](docs/home.png)

![A detected rear-end collision, marked with a red box](docs/accident-detection.jpg)

## How it works

```mermaid
flowchart LR
  UI[React dashboard] -->|upload, live feed| AI[Flask AI service]
  UI -->|gallery, charts| API[Express API]
  API -->|reads results| R[(Processed images and charts)]
  AI -->|writes results| R
  API --> DB[(MongoDB)]
  AI --> M1[YOLOv8s: vehicles and people]
  AI --> M2[Custom YOLO: accidents]
```

1. **YOLOv8s** finds cars, bikes, buses, trucks, people and animals.
2. A **custom-trained YOLO model** looks for accidents.
3. The two are **cross-checked**: when an accident box overlaps a normally detected object by more than 0.40 IoU, it is kept only at 65% confidence or higher. This cuts false alarms.
4. Pedestrians within 60 pixels of a vehicle raise a **near-miss** warning.
5. A comparison view shows the webcam feed next to a **CLAHE-enhanced** version for low light.

## Tech stack

| Part | Tools |
| --- | --- |
| AI service (`traffic-ai`) | Python, Flask, PyTorch, Ultralytics YOLOv8, OpenCV, Matplotlib |
| API (`traffic-backend`) | Node.js, Express, MongoDB, Multer |
| Dashboard (`traffic-monitor`) | React, Vite, Tailwind CSS, Framer Motion |

## Run it

You need Python 3.11 or 3.12, Node.js and MongoDB. Use three terminals.

```bash
# 1. AI service: http://localhost:5000
cd traffic-ai
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

```bash
# 2. API: http://localhost:4000
cd traffic-backend
cp .env.example .env            # then add your MongoDB URI
npm install
npm start
```

```bash
# 3. Dashboard: http://localhost:5173
cd traffic-monitor
npm install
npm run dev
```

On a Mac, AirPlay Receiver may already be using port 5000. Turn it off in System Settings if the AI service won't start.

## Limitations

- Accuracy has not been measured on a held-out test set yet.
- In videos, vehicles are counted per frame and not tracked, so the same car is counted more than once.
- Near-miss distance is measured in pixels, so it depends on the camera angle.

## Author

**Yaqoob Samoon** · [GitHub](https://github.com/Yaqoob-Samoon) · [LinkedIn](https://www.linkedin.com/in/yaqoob-samoon-2a981a265/)
