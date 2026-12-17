# Bipedal-Aware 3D BEV Tracking & Human Intention Forecasting

> **Real-time 3D Bird's-Eye-View (BEV) pedestrian tracking and 1.5s crossing-risk forecasting under bipedal humanoid camera oscillations (`16.0 ms/frame` @ `62.6 FPS`).**

[![Open In Colab](https://img.shields.io/badge/Open_in-Colab-blue?logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/162E1aEhfj7T36p7RcUVh_iFSnL-VY1YG?usp=sharing)

[![Python 3.10+](https://shields.io)]()
[![PyTorch](https://shields.io)]()
[![YOLO26](https://shields.io)]()
[![OpenCV](https://shields.io)]()
[![Kalman Filter](https://shields.io)]()
[![Sensor Fusion](https://shields.io)]()

![Demo](assets/demo_preview.gif)

---

## 1. Problem & Motivation
Unlike wheeled AGVs/AMRs, bipedal humanoid robots induce continuous high-frequency 6-DoF oscillations (`±4° Pitch/Roll`, `~2 Hz` gait cycle) onto torso/head-mounted cameras. Even a `5°` uncompensated pitch error at `5.0m` projects a floor-plane distance error exceeding `2.2m`, causing ghost obstacles and severe `ID Switches` in standard 2D trackers (e.g., ByteTrack).

This project implements a lightweight, edge-ready **Camera Motion Compensation (CMC) + 3D BEV Kalman Tracking** pipeline validated on both synthetic 6-DoF shake benchmarks and real-world handheld smartphone + IMU recordings.

---

## 2. System Architecture
```text
[RGB Camera + IMU (Gravity & Gyro)]
         │
         ├──► [1. Visual-Inertial Sync] ──► Optical Flow vs. Gyro Cross-Correlation (r = 0.96)
         │
         ├──► [2. 2D Detector (YOLO26n)] ──► Bounding Boxes & Foot Anchor (u, y2)
         │
         ▼
[3. Gimbal-Lock-Free Gravity CMC + Ray-Plane BEV Projection] (Metric X, Z floor coordinates)
         │
         ▼
[4. 3D Linear Kalman Filter + 2-Stage Hungarian Tracker] (With Yaw-Rate State Rotation)
         │
         ▼
[5. 1.5s Trajectory Forecaster + Safety Gate] ──► CROSSING RISK / UNCERTAIN Fallback
```

---

## 3. Key Results

### A. Quantitative Benchmark (Synthetic 6-DoF Shake with Ground Truth)
| Method | BEV RMSE (m) $\downarrow$ | Mean Error (m) $\downarrow$ | ID Switches $\downarrow$ | Tracking Recall (%) $\uparrow$ | Latency (ms) $\downarrow$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Baseline** (2D ByteTrack, No CMC) | `0.570` | `0.462` | `3` | `91.6%` | — |
| **Ours** (IMU CMC + 3D BEV Kalman) | **`0.159`** (**-72%**) | **`0.136`** | **`0`** | **`98.2%`** | **`16.0 ms` (`62.6 FPS`)** |

### B. Real-World Smartphone + Sensor Logger Validation
* **Visual-Inertial Synchronization:** `r = 0.96` correlation (`Offset = 3.54s`) without hardware trigger.
* **Runtime:** `16.0 ms/frame` (`62.6 FPS`) at `848×480` on Google Colab T4 GPU.
* **Safety:** Early `1.5s` crossing-risk alerts for both pedestrians and cyclists.

### C. Closed-Loop Corridor Navigation Stress Test
* **No CMC (Reactive):** `Min Distance = 0.67m` (wall-hugging oscillation).
* **With CMC + 3D BEV (Velocity-Aware):** **`Min Distance = 1.26m`** (`0` collisions, smooth behind-pedestrian avoidance).

---

## 4. Quickstart (Google Colab)
1. Open the `.ipynb` notebook in Google Colab with **T4 GPU** enabled.
2. Choose `MODE = "synthetic"` (to reproduce the GT benchmark table) or `MODE = "phone_zip"` (to upload your own `.mp4` + Sensor Logger `.zip` with `Gravity.csv` & `Gyroscope.csv`).
3. Run all cells sequentially to generate `demo_web.mp4`, benchmark tables, and closed-loop plots.

---

## 5. Failure Analysis & Future Work
* **Partial Lower-Body Occlusion:** When a cyclist occludes the lower half of a pedestrian (e.g., frame `00:17`), the box bottom `y2` shifts upward to chest level, causing the flat-floor ray projection to overestimate depth (`6.9m` $\rightarrow$ `9.2m`). *Next step:* Fuse monocular/stereo depth fallback (`Depth Anything V2`) whenever aspect-ratio anomalies indicate foot occlusion.
* **Sharp 90° Turns (`Forecast Error @1s = 0.756m`):** Constant-Velocity Kalman forecasting overshoots when pedestrians turn abruptly into side doorways. *Next step:* Upgrade to Constant-Turn-Rate (CTRV) or lightweight Social-LSTM prediction.
