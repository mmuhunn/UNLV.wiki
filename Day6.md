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
# Decision Tree Classifier Results (IMU Activity Recognition)
```

# Decision Tree Classifier
## 1. Overview
This page summarizes the results of the **Decision Tree classifier** applied to IMU-based human activity recognition using data collected from the M5Stack Core2.

Classes:
- SP
- SRR
- run
- walk
- wave

Each sample was segmented into 1-second windows (100 Hz), and statistical features (mean, std, min, max, mean-square) were extracted from:
- ax, ay, az
- gx, gy, gz
- roll, pitch, yaw

The dataset was split into Train / Validation / Test (60% / 20% / 20%).

---

## 2. Decision Tree Structure

<img width="2200" height="900" alt="decision_tree_dt" src="https://github.com/user-attachments/assets/7b91c508-308c-458e-84fb-784375343ba8" />

The optimal tree depth was selected using validation log-loss.
Key observations:
- The root node splits on **pitch_max**, indicating orientation change is a strong discriminative feature.
- Further splits use **ay_mean** and **yaw_max**, showing that vertical acceleration and heading variation separate actions such as walking, running, and waving.
- Several leaf nodes reach **gini = 0**, meaning perfect class purity for those motion patterns.

---

## 3. ROC Curves (One-vs-Rest)

<img width="1280" height="960" alt="roc_auc_dt_test" src="https://github.com/user-attachments/assets/fb2369fa-9f4f-4413-b42f-911fc612836a" />

Test-set AUC scores:

| Class | AUC |
|-------|-----|
| SP    | 0.98 |
| SRR   | 0.95 |
| run   | 1.00 |
| walk  | 1.00 |
| wave  | 1.00 |

The near-perfect AUC values indicate that the extracted IMU features provide strong separability among activities, especially for dynamic motions such as running, walking, and waving.

---

## 4. Performance Summary (Test Set)

- High classification accuracy with shallow tree (max_depth ≈ 4)
- Interpretable rules:
  - Orientation (pitch, yaw) dominates the first-level splits.
  - Acceleration statistics refine separation between similar motions.
- Advantages:
  - Easy to visualize and explain.
  - Fast training and inference.
- Limitations:
  - Potential overfitting if depth increases.
  - Performance may degrade with more complex or noisy motion classes.

---

## 5. Conclusion

The Decision Tree model demonstrates that:

- Simple statistical features from IMU signals are sufficient for high-accuracy activity classification.
- Orientation-related features (roll, pitch, yaw) play a critical role in distinguishing motion patterns.
- Tree-based models provide both strong performance and interpretability, making them suitable as a baseline for embedded activity recognition systems.

