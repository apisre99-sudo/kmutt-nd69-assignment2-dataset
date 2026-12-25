# KMUTT ND69 — Assignment #2: Data Collection

**ผู้จัดทำ:** [อภิชาติ 5901]

## 1. Voice Commands Dataset (`voice_dataset/`)
- **Hardware:** ES3C28P (ES8311 MEMS Mic, 16 kHz, 16-bit Mono PCM, 1.0 s `.wav`)
- **Classes (30 files/class):**
  - `forward` (เดินหน้า) | `backward` (ถอยหลัง) | `left` (เลี้ยวซ้าย) | `right` (เลี้ยวขวา) | `stop` (หยุด)
  - `_silence_` (เสียงพื้นหลัง) | `_unknown_` (คำพูดอื่นๆ)

## 2. IMU Motion Dataset (`imu_dataset/`)
- **Hardware:** Waveshare ESP32-S3-Touch-LCD-2.8 (`ws28p`, QMI8658 6-DOF IMU, 50 Hz, 2.0 s `.csv`)
- **Classes (30 files/class):**
  - `idle` | `shake` | `lift` | `walk` | `run`