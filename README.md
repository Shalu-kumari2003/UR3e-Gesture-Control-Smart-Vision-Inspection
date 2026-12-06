# UR3e-Gesture-Control-Smart-Vision-Inspection
# UR3e Gesture Control + Smart Vision Inspection

Control a **Universal Robots UR3e** cobot with **hand gestures** (MediaPipe), inspect parts with a **second camera** (OpenCV shape detection + Teachable Machine classification), and move the robot TCP above any detected object using a **camera-to-robot calibration**. Everything runs from a single Tkinter GUI.

> ⚠️ **SAFETY WARNING**
> This software moves a real industrial robot. Always keep the **emergency stop within reach**, test in `--sim` mode first, start with low speeds, and make sure the workspace is clear of people and obstacles. This is a research/educational project and comes with **no warranty**. You are responsible for a proper risk assessment of your setup.

---

## Features

- **Gesture control (MediaPipe Gesture Recognizer)** – Stop, Pause, Resume, Start, Home, Cancel and Align using hand gestures, with a hold-time debounce for each gesture.
- **Safety-first command logic** – STOP / PAUSE / CANCEL are *bypass* commands (always accepted, abort motion). HOME / START are *sequenced* and need a **keyboard ACK** (Enter / Y) before the robot moves.
- **Smart Vision Inspection** – Edge/contour-based detection of Circle, Square, Rectangle and Cylinder-like parts inside an adjustable ROI.
- **Teachable Machine classification** – Optional `.h5` model runs in its own thread so the video never lags.
- **Camera → robot calibration** – Click the TCP tip in the camera image to capture points, solve an affine transform, and see the RMS error.
- **Click-to-align** – Click any detected object (or any point) and the TCP moves above it at a safe hover height.
- **Alignment sequence queue** – Queue multiple objects and run them one after another.
- **Hold-to-move jogging** – Polyscope-style jog pad (Base or Tool frame) with a safe speed cap and a watchdog.
- **Hardened for real use** – auto-reconnect (dashboard, RTDE, both cameras), workspace limits, calibration validation, stale-frame protection, move timeouts, final-position checks, and a GUI loop that survives exceptions.
- **Simulation mode** – Run everything without a robot (`--sim`).

---

## Demo

https://drive.google.com/file/d/1YfGqn3nN39RFc0wJ662NSsGCWP9MkxO1/view?usp=drive_link
https://drive.google.com/file/d/1rKBHPRNNyVA2iUv0uEmXWp-KeXXFezQL/view?usp=drive_link
---

## Hardware Requirements

| Item | Notes |
|------|-------|
| Universal Robots **UR3e** | Other UR e-Series / CB3 robots should work but are untested |
| PC with Python 3.9+ | Windows is the primary tested platform (DirectShow/MSMF backends); Linux/macOS should work |
| **Webcam #1** | Hand-gesture camera |
| **Webcam #2** | Object-inspection camera (mounted looking at the work area) |
| Network connection | PC and robot on the same subnet (default robot IP: `192.168.1.11`) |

### Robot setup (one time)

1. On the teach pendant, enable **Remote Control** (needed for the Dashboard `play` / `stop` / `pause` commands).
2. Make sure the dashboard server (port `29999`) and RTDE (port `30004`) are reachable from the PC.
3. Set the robot to **Run** mode (the app requires robot mode `RUNNING`).
4. Check that the firewall on the PC does not block these ports.

---

## Installation

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate

pip install mediapipe opencv-python numpy pillow ur-rtde tensorflow
# Optional – recommended for Teachable Machine .h5 models on Keras 3:
pip install tf-keras
```

Or use a `requirements.txt`:

```text
mediapipe
opencv-python
numpy
pillow
ur-rtde
tensorflow
tf-keras
```

```bash
pip install -r requirements.txt
```

> On first run the app automatically downloads `gesture_recognizer.task` into a `models/` folder (internet required once).

---

## Quick Start

**Dry run (no robot, safe for testing the GUI and gestures):**

```bash
python T9_Cobot_Control_v2.py --sim --camera 0 --obj-camera 1
```

**Real robot:**

```bash
python T9_Cobot_Control_v2.py --ip 192.168.1.11 --camera 0 --obj-camera 1
```

---

## Command-Line Options

| Option | Default | Description |
|--------|---------|-------------|
| `--ip` | `192.168.1.11` | Robot IP address |
| `--sim` | off | Simulated robot, no hardware needed |
| `--camera` | `0` | Gesture camera index |
| `--obj-camera` | `1` | Object-inspection camera index |
| `--width`, `--height` | `640`, `360` | Gesture camera resolution |
| `--obj-res` | `1280x720` | Object camera resolution |
| `--home-file` | `ur_home_position.json` | Where HOME is stored |
| `--calib-file` | `ur_cam_calib.json` | Where calibration is stored |
| `--tm-model` | `keras_Model.h5` | Teachable Machine model |
| `--tm-labels` | `labels.txt` | Teachable Machine labels |
| `--ack-timeout` | `10.0` | Seconds to wait for keyboard ACK |
| `--home-speed` / `--home-accel` | `0.3` / `0.6` | HOME joint move (rad/s, rad/s²) |
| `--max-reach` | `0.45` | Max TCP radius from base for vision moves (m) |
| `--z-min` / `--z-max` | `-0.15` / `0.55` | Allowed TCP Z range in base frame (m) |
| `--config` | none | JSON config file (CLI flags override it) |

### Config file (optional)

Instead of long command lines, create `config.json`:

```json
{
  "ip": "192.168.1.11",
  "camera": 0,
  "obj-camera": 1,
  "obj-res": "1280x720",
  "max-reach": 0.40,
  "z-min": -0.10,
  "z-max": 0.50
}
```

```bash
python T9_Cobot_Control_v2.py --config config.json
```

---

## Gesture Commands

| Gesture | Command | Hold time | Type | What it does |
|---------|---------|-----------|------|--------------|
| ✋ Open Palm | `STOP` | 0.3 s | **Bypass** | Stops the program and aborts any motion |
| ✊ Closed Fist | `PAUSE` | 0.5 s | **Bypass** | Pauses the program / aborts motion |
| 👎 Thumb Down | `CANCEL` | 0.6 s | **Bypass** | Cancels a pending HOME / START |
| ☝️ Pointing Up | `RESUME` | 1.0 s | Sequenced | Resumes a PAUSED program |
| 👍 Thumb Up | `START` | 1.2 s | Sequenced | Move to HOME, then restart the program (needs ACK) |
| ✌️ Victory | `HOME` | 1.5 s | Sequenced | Move to HOME (needs ACK) |
| 🤟 I Love You | `ALIGN` | 1.2 s | Sequenced | Align TCP above the selected object |

**Keyboard:** `Enter` / `Y` = ACK, `Esc` / `N` = Cancel.

HOME and START are never triggered by a gesture alone – you must confirm on the keyboard (can be disabled with the checkbox in the GUI, not recommended).

---

## GUI Overview

| Tab | Purpose |
|-----|---------|
| **Control & Log** | Robot status, set HOME, manual command buttons, gesture table, sequence progress, main log |
| **TM Center Align** | Queue detected objects and run an alignment sequence; option to bypass the loaded Polyscope program |
| **Camera Control** | Focus, zoom, brightness, contrast, resolution, grayscale, snapshot, ROI editing, Canny / min-area tuning, detected objects list |
| **TCP Calibration & Jog** | Hold-to-move jog pad, calibration point capture, hover Z and align speed |

---

## Step-by-Step Workflow

### 1. Set HOME
Jog the robot (or use the pendant) to a safe home pose, pause/stop the program, then click **Set HOME from current TCP**. It is saved to `ur_home_position.json`.

### 2. Calibrate the object camera
1. Open **TCP Calibration & Jog** and enable **Calibration Click Mode**.
2. Jog the TCP so its tip is visible in the object camera.
3. Click the tip in the camera image – the pixel and the robot XY are recorded.
4. Repeat for **at least 3 points, well spread across the image and not on a line** (5–8 is better).
5. Click **Compute & Save Calibration**. The RMS error is shown (rejected above 10 mm; ≤ 5 mm is good).

Calibration is saved to `ur_cam_calib.json` together with the camera resolution. Alignment is **blocked** if the camera resolution later differs from the calibrated one.

### 3. Align to objects
- Click a detected object in the camera view, **or**
- Select it in the list and use the `ALIGN` gesture / button, **or**
- Queue several objects in **TM Center Align** and press **Run Sequence**.

Set **Safe Hover Z** and **Align Speed** in the calibration tab first.

---

## Teachable Machine Setup (optional)

1. Train an image model at [teachablemachine.withgoogle.com](https://teachablemachine.withgoogle.com/).
2. Export → **TensorFlow → Keras** and download the zip.
3. Place `keras_Model.h5` and `labels.txt` in the project folder (or pass `--tm-model` / `--tm-labels`).
4. The predicted class and confidence are shown on the video and in the GUI.

If the model is missing or fails to load, the app keeps running with TM disabled.

---

## Safety Features

- Bypass commands (STOP / PAUSE / CANCEL) always work, even mid-sequence
- Keyboard ACK required for HOME / START, with timeout
- Robot must be connected, not faulted/protective-stopped, and in `RUNNING` mode before any move
- Workspace limits: max reach, min reach (base clearance) and Z range, applied to every vision target
- All sequence targets validated **before** the first motion
- Stale camera frame protection (`FRAME_MAX_AGE`)
- Calibration validation: minimum points, collinearity check, RMS limit, resolution match
- Move timeout and final position/joint error check
- Jog speed cap (0.10 m/s), 30 s jog failsafe, 50 ms speed watchdog, live workspace guard
- Automatic reconnection for dashboard, RTDE and cameras
- Atomic file writes for HOME and the gesture model download

---

## Generated Files

| File / folder | Description |
|---------------|-------------|
| `ur_home_position.json` | Saved HOME pose and joint angles |
| `ur_cam_calib.json` | Camera calibration points, matrix and resolution |
| `ur_gesture_log.txt` | Persistent log of all actions |
| `captures/` | Snapshots from the object camera |
| `models/gesture_recognizer.task` | Auto-downloaded MediaPipe model |

Add these to `.gitignore` (see below) – they are specific to your machine and setup.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Cannot connect to the robot` | Check IP, network, Remote Control enabled, firewall |
| Dashboard commands fail | Robot must be in **Remote Control** mode |
| "robot mode is IDLE / POWER_OFF" | Power on and release brakes on the pendant |
| Camera won't open | Use **Scan Cams**, close other apps using the webcam, try another index |
| Alignment refused: "camera feed is stale" | Camera disconnected or frozen – check USB |
| Alignment refused: resolution mismatch | Set the same resolution used for calibration, or recalibrate |
| Target rejected (reach / Z limit) | Adjust `--max-reach`, `--z-min`, `--z-max` or the Safe Hover Z |
| Calibration rejected (RMS too large) | Re-capture points more precisely, spread over the image |
| Teachable Machine "Disabled: …" | Install `tf-keras`, check model/labels paths |
| Gestures not recognized | Better lighting, keep the hand fully in frame, hold the gesture for the full hold time |

---

## Project Structure

```text
.
├── T9_Cobot_Control_v2.py     # main application
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── config.example.json        # optional example config
├── keras_Model.h5             # (optional, your Teachable Machine model)
├── labels.txt                 # (optional)
└── docs/                      # screenshots / demo GIF
```

---

## Suggested `.gitignore`

```gitignore
venv/
__pycache__/
*.pyc
models/
captures/
ur_home_position.json
ur_cam_calib.json
ur_gesture_log.txt
config.json
```

---

## Roadmap / Ideas

- Orientation (rotation) alignment for rectangular parts
- Pick-and-place integration with a gripper
- Homography calibration for tilted cameras
- Hand-pose-based jogging
- Docker / packaged executable

---

## Contributing

Issues and pull requests are welcome. Please test changes in `--sim` mode before submitting.


## Acknowledgements

- [MediaPipe](https://developers.google.com/mediapipe) – gesture recognition
- [OpenCV](https://opencv.org/) – vision processing
- [ur_rtde](https://sdurobotics.gitlab.io/ur_rtde/) – UR robot interface
- [Teachable Machine](https://teachablemachine.withgoogle.com/) – image classification
- Universal Robots – UR3e

## Disclaimer

This project is not affiliated with or endorsed by Universal Robots, Google, or Teachable Machine. Use at your own risk.
