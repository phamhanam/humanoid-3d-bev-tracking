# Bipedal-Aware 3D BEV Tracking & Human Intention Forecasting

> **Real-time 3D Bird's-Eye-View (BEV) pedestrian tracking and 1.5s crossing-risk forecasting under bipedal humanoid camera oscillations (`16.0 ms/frame` @ `62.6 FPS`).**

[![Open In Colab](https://img.shields.io/badge/Open_in-Colab-blue?logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/162E1aEhfj7T36p7RcUVh_iFSnL-VY1YG?usp=sharing)

<!-- Performance & Result Highlights -->
<p align="left">
  <img src="https://img.shields.io/badge/Latency-16.0_ms_%2F_62.6_FPS-00C853?style=for-the-badge" alt="FPS"/>
  <img src="https://img.shields.io/badge/BEV_RMSE--72%25_(0.159m)-0EA5E9?style=for-the-badge" alt="BEV RMSE"/>
  <img src="https://img.shields.io/badge/ID_Switches-0-success?style=for-the-badge" alt="ID Switches"/>
  <img src="https://img.shields.io/badge/IMU_Sync_Corr-0.96-F59E0B?style=for-the-badge" alt="IMU Sync"/>
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge" alt="License"/>
</p>

<!-- Tech Stack -->
<p align="left">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Ultralytics-YOLO26n-111F68?style=for-the-badge" alt="YOLO26"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/SciPy-Hungarian-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy"/>
  <img src="https://img.shields.io/badge/FilterPy-3D_Kalman_Filter-4B5563?style=for-the-badge" alt="Kalman Filter"/>
  <img src="https://img.shields.io/badge/Sensor_Fusion-Camera_%2B_IMU-7C3AED?style=for-the-badge" alt="Sensor Fusion"/>
  <img src="https://img.shields.io/badge/Google_Colab-T4_GPU-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Google Colab"/>
  <img src="https://img.shields.io/badge/NVIDIA-CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA CUDA"/>
</p>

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
