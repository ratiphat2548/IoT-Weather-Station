# 🌤️ IoT Weather Station & Smart Drainage System

## 📖 Overview
This project is an Internet of Things (IoT) Weather Station designed to monitor environmental conditions, evaluate weather risks, and actively respond to them. Built around the **Arduino UNO R4 WiFi**, the system not only collects weather data but also features an automated water management system and real-time alerts.

## ✨ Core Functions
The system architecture is divided into 4 main pillars:
* **📊 Monitoring:** Displays real-time environmental data directly on a local I2C LCD screen attached to the device.
* **⚙️ Controlling:** Allows users to manually control a diaphragm water pump to drain excess water via a Node-RED web dashboard.
* **☁️ Data Storage:** Logs all sensor data directly into Google Sheets in real-time for historical tracking and analysis.
* **🔔 Notification:** Sends instant alerts via LINE Notify when abnormal weather conditions are detected, along with routine weather summaries every 30 minutes.

## 🛠️ Hardware Components
* **Microcontroller:** Arduino UNO R4 WiFi
* **Rain Detection:** Raindrop Sensor (detects rain presence) and Water Level Sensor inside a rain gauge (measures water volume)
* **Wind Speed:** Anemometer integrated with an IR Sensor Module to detect rotation speed
* **Air Quality:** MQ135 Sensor (measures gas/PPM levels)
* **Temperature & Humidity:** DHT11 Sensor
* **Display:** I2C LCD
* **Actuator:** Diaphragm Pump (for water drainage)

## 💻 Tech Stack & Software
* **Hardware Programming:** C/C++ (Arduino IDE)
* **Dashboard & Logic Flow:** Node-RED (Accessible via PC and Smartphone)
* **Database:** Google Sheets API
* **Alert System:** LINE Notify API
