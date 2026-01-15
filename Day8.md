## MQTT-Based Temperature & Humidity Data Pipeline using M5Core2 and Raspberry Pi

### Objective
This lab demonstrates an end-to-end IoT data pipeline using the MQTT publish/subscribe model.  
Sensor data (temperature and humidity) is collected from an M5Stack Core2 and a PCT2075 sensor, transmitted via MQTT to a Raspberry Pi, stored in a CSV file, and visualized for analysis.

---

### Learning Outcomes
After completing this lab, students are able to:

- Understand the MQTT publish/subscribe communication model  
- Configure an MQTT broker (Mosquitto) on a Raspberry Pi  
- Program M5Core2 to publish sensor data over Wi-Fi  
- Implement Python-based MQTT publishers and subscribers  
- Store IoT data in CSV format and perform basic visualization  
- Integrate multiple sensor nodes with a local and global master architecture  

---

### Hardware Requirements
- M5Stack Core2  
- Raspberry Pi Zero W2  
- PCT2075 Temperature Sensor  
- Micro-USB / USB-C Cable  
- Laptop
---

### Software Requirements
- Mosquitto MQTT Broker (on Raspberry Pi)  
- Python 3  
- Required Python libraries:
  ```bash
  pip3 install paho-mqtt adafruit-circuitpython-pct2075
Arduino IDE with M5Stack Unified Library

System Architecture
End Devices:

M5Core2 with AHT20 (Temperature + Humidity)

Raspberry Pi with PCT2075 (Temperature only, humidity as placeholder)

Local Master (Raspberry Pi Zero W2)

Runs MQTT broker (Mosquitto)

Collects data from multiple publishers

Global Master (optional extension)

Aggregates data from multiple local masters

Step-by-Step Procedure
1. Enable I2C on Raspberry Pi
bash
코드 복사
sudo raspi-config
# Interface Options → I2C → Enable
2. Install Required Libraries
bash
코드 복사
pip3 install adafruit-circuitpython-pct2075 paho-mqtt
3. MQTT Broker Setup (Raspberry Pi)
bash
코드 복사
sudo apt update
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
4. M5Core2 Configuration
Use Arduino IDE with M5Stack Unified Library

Modify the MQTT broker IP address in the sketch

Publish:

Location

Temperature

Humidity

Topic example:

bash
코드 복사
iot/m5core2/sensor
5. Raspberry Pi Subscriber (Local Master)
Run the MQTT consumer script:

bash
코드 복사
python3 mqtt_consumer_avg.py
This script:

Subscribes to sensor topics

Logs data to a CSV file

Computes average values

Supports real-time visualization

Task 3: RPi with PCT2075 Sensor
Purpose
Integrate a temperature-only sensor (PCT2075) into the same MQTT pipeline, maintaining compatibility with the global master by including a humidity placeholder.

Publisher Setup (Raspberry Pi)
Edit MQTT broker address in:

bash
코드 복사
rpi_publisher_pct2075.py
Run:

bash
코드 복사
python3 rpi_publisher_pct2075.py
Published fields:

Location

Temperature (from PCT2075)

Humidity (placeholder value)

Key Results
Successful real-time transmission of sensor data via MQTT

CSV-based logging for time-series analysis

Multi-node architecture validated (M5Core2 + PCT2075)

Average temperature computation on the subscriber side

What We Learned
Practical understanding of MQTT-based IoT pipelines

Sensor interfacing using I2C and Python/Arduino

End-to-end data flow: Sensor → MQTT → Broker → Subscriber → Storage → Visualization

Design of scalable architectures using local and global master nodes

Files
mqtt_consumer_avg.py – MQTT subscriber and CSV logger

rpi_publisher_pct2075.py – PCT2075 MQTT publisher

M5Core2 Arduino sketch – Wi-Fi + MQTT sensor publisher

