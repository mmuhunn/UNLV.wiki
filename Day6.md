## 📦 Components

### 1. Firmware (Arduino)
- `IMU_SD_ST_AGEQ.ino`
  - Samples accelerometer & gyroscope at 100Hz
  - Applies low-pass filtering and Madgwick sensor fusion
  - Saves data to SD card in CSV format

### 2. Dataset
- CSV files such as:
  - `walk.csv`
  - `run.csv`
  - `wave.csv`
  - `SP.csv`
  - `SRR.csv`

- Each file contains: 'timestamp', 'ax_smooth', 'ay_smooth', 'az_smooth', 'gx_smooth', 'gy_smooth', 'gz_smooth', 'roll', 'pitch', 'yaw'

### 3. Machine Learning
- Python script:
- Windowing (1s, overlap)
- Feature extraction (mean, std, energy, etc.)
- Classification using MLP (and optionally SVM, RF, DT)

## ▶️ Usage

### Data Collection
1. Upload firmware to M5Stack Core2  
2. Open Serial Monitor (115200 baud)  
3. Press `s` to start recording  
4. Perform motion  
5. Press `s` again to stop  
6. Retrieve CSV from SD card  

### Model Training
```bash
pip install -r requirements.txt
python m5imu_MLP_classifier.py
🎯 Goal
Build a complete pipeline from embedded IMU sensing → signal processing → machine learning classification.

