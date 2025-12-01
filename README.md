Automatic Anesthesia Regulation & Patient Monitoring System

This project is an IoT-based smart medical system designed to monitor a patient’s vital signs and automatically regulate anesthesia delivery based on real-time physiological data.
The system ensures safer surgical operations by continuously analyzing parameters such as heart rate, SpO₂, and temperature to determine whether anesthesia should be increased, decreased, or stopped.

---

🩺 Project Overview

Traditional anesthesia delivery requires constant manual monitoring, which can lead to human error.
This system automates the process using sensors and an ESP8266 microcontroller:

- Captures real-time vitals using MAX30100 (Heart Rate & SpO₂) and a temperature sensor.
- Displays patient status on an OLED display.
- Sends data to cloud/remote monitoring via WiFi.
- Controls a servo-motor-based anesthesia valve to regulate dosage automatically.
- Implements decision logic based on safe physiological thresholds.

---

📡 Features

- Real-time heart rate and oxygen saturation monitoring
- Temperature monitoring
- Automatic anesthesia control using servo motor
- OLED display for live vitals
- WiFi-enabled remote monitoring
- Safety cutoffs during abnormal vitals
- Battery-powered / portable design

---

🔧 Hardware Components

- ESP8266 NodeMCU
- MAX30100 (Heart Rate & SpO₂ sensor)
- Temperature sensor (e.g., TMP36/DS18B20)
- SSD1306 OLED Display
- Servo motor (for anesthesia valve control)
- External power supply (AAA batteries)
- Connecting wires, breadboard, etc.


🛠️ Software & Libraries

The project uses the following Arduino libraries:

- Adafruit_GFX
- Adafruit_SSD1306 (OLED display)
- Wire.h (I2C communication)
- ESP8266WiFi.h (WiFi connectivity)
- MAX30100 library for heart rate/SpO₂


▶️ How It Works

1. Sensors continuously collect heart rate, SpO₂, and temperature.
2. ESP8266 analyzes the vitals in real time.
3. Based on preset medical thresholds:
   - If vitals are normal → anesthesia remains stable
   - If vitals drop → reduce/stop anesthesia
   - If vitals rise beyond safe limit → increase anesthesia dose
4. A servo motor adjusts the anesthesia valve accordingly.
5. OLED shows vitals, while WiFi can broadcast data to a mobile/PC dashboard.



📥 How to Run the Project

1. Clone this repository:
2. Install required Arduino libraries.
3. Connect the circuit as shown.
4. Upload the Arduino code to NodeMCU.
5. Power the system and observe vitals on OLED and motor actuation.



📊 Future Improvements

- Integration with cloud dashboards (Blynk, Firebase, Thingspeak)
- AI/ML-based anesthesia prediction
- Emergency buzzer alerts
- ECG integration
- Compact PCB design for final prototype


⚠️ Disclaimer

This is a student academic project and NOT a certified medical device.
Do not use it on real patients.




