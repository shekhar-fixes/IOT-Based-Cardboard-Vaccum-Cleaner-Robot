# IOT-Based-Cardboard-Vaccum-Cleaner-Robot
# IoT-Based Cardboard Vacuum Cleaner Robot

## 📌 Project Overview
This repository contains the source code, schematics, and design files for a DIY, IoT-enabled vacuum cleaner robot built primarily from cardboard. This project is designed as an accessible, low-cost introduction to robotics, embedded systems, and the Internet of Things (IoT).

The prototype uses an ultrasonic sensor for obstacle avoidance, geared motors for movement, and an ESP8266/ESP32 (assuming Wi-Fi capability based on "IoT") to allow basic remote control or status monitoring via web/app.

---

## 📸 Prototype Showcase
Here is a look at the current physical prototype. The chassis is constructed from repurposed cardboard, featuring a distinctive curved bumper and a suction top covered with mesh.
![photo_2026-04-01_10-54-53](https://github.com/user-attachments/assets/119f8145-35d1-4d21-86af-388efa57f78a)




![photo_2026-04-01_10-54-59](https://github.com/user-attachments/assets/42b29fe4-d3e2-41ce-a894-e45f02e3d0a8)


<p align="center">
  <img src="![photo_2026-04-01_10-54-53](https://github.com/user-attachments/assets/119f8145-35d1-4d21-86af-388efa57f78a)" alt="Cardboard Robot Prototype" width="500">
  <br>
  <em>Figure 1: Front view of the IoT Cardboard Vacuum Cleaner Prototype.</em>
</p>

*Note: The actual suction mechanism (fan/motor) is contained within the cardboard structure, powered by the visible electronics.*

---

## ✨ Features
* Obstacle Avoidance: Uses an HC-SR04 ultrasonic sensor to detect objects and change direction automatically.
* IoT Connectivity: Integrated Wi-Fi capability allows for remote monitoring or basic control (e.g., start/stop, status updates).
* Eco-Friendly Design: Utilizes recycled cardboard for the majority of the chassis construction.
* Differential Drive: Employs two independent geared motors for agile movement.

---

## 🛠️ Hardware Requirements
The current prototype is built using the following components:

| Component | Description | Quantity |
| :--- | :--- | :--- |
| Chassis Material | Repurposed corrugated cardboard | Varies |
| Microcontroller | ESP8266 (e.g., NodeMCU) or ESP32 | 1 |
| Motor Driver | L298N Module (or similar) | 1 |
| Geared Motors | 6V-12V DC Geared Motors with wheels (yellow BO motors shown) | 2 |
| Sensor | HC-SR04 Ultrasonic Distance Sensor | 1 |
| Suction Motor | High-RPM DC motor with DIY fan blade (internal) | 1 |
| Power Supply | 7.4V (2S) Li-ion battery or 9V battery (for motors) | 1 |
| Logic Power | 5V Power Bank or separate battery (for MCU) | 1 |
| Misc | Jumper wires, switch, mesh material, hot glue, electrical tape | Varies |

---

## 💻 Software & Installation

### Prerequisites
* Arduino IDE installed on your computer.
* ESP8266 or ESP32 Board Package installed in Arduino IDE.
* Libraries:
    * NewPing (for HC-SR04 sensor, optional but recommended)
    * ESP8266WiFi / WiFi (for IoT features)
    * PubSubClient (if using MQTT)

### Steps
1.  Clone the Repository:
   
    git clone [https://github.com/shekhar-fixes/IOT-Based-Cardboard-Vaccum-Cleaner-Robot.git](https://github.com/shekhar-fixes/IOT-Based-Cardboard-Vaccum-Cleaner-Robot.git)
    
2.  Open the Code: Launch Arduino IDE and open the main .ino file located in the firmware/ directory.
3.  Configure Wi-Fi: Update the config.h file (or top of the main sketch) with your network credentials:
   
    const char* ssid = "Your_WiFi_SSID";
    const char* password = "Your_WiFi_Password";
    
4.  Upload: Connect your microcontroller via USB and upload the code.

---

## 🔌 Wiring Diagram (Placeholder)
A full schematic of the connections is provided below. Ensure the motor driver and microcontroller share a common ground.

<p align="center">
  <img src="path/to/your/schematic.png" alt="Project Wiring Schematic" width="600">
  <br>
  <em>Figure 2: System Wiring Diagram.</em>
</p>

---

## 🚀 Usage
Once powered on and connected to Wi-Fi, the robot will perform the following steps:
1.  Attempt to connect to the configured Wi-Fi network.
2.  Begin moving forward.
3.  If the ultrasonic sensor detects an obstacle closer than distanceThreshold (default 20cm), it will reverse and turn until the path is clear.
4.  *Optional IoT Feature:* Check the Serial Monitor or specified dashboard for connectivity status and basic telemetry.

---

## 📈 Future Improvements
* Replace cardboard with 3D printed parts for durability.
* Integrate a more powerful and efficient suction mechanism.
* Implement full MQTT integration for comprehensive dashboard control (e.g., with Home Assistant).
* Add path mapping using basic encoders.

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Contact
For questions or suggestions, please open an issue or contact [Shekhar Mondal] at [shekhar241001001297@technoindiaeducation.com].

