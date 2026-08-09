# ESP32 Fall Detection System

An ESP32-based fall detection system designed to monitor sudden changes in motion using the MPU6050 accelerometer and gyroscope, with local and Telegram-based alerts.

## 📌 Project Overview

This project is an embedded safety system designed to help detect possible falls. The ESP32 processes motion data from the MPU6050 sensor and activates a local alert using a buzzer and LED. It also sends a Telegram notification through Wi-Fi when a programmed fall-detection condition is triggered.

## 🎯 Objectives

- Detect sudden changes in motion using the MPU6050.
- Process sensor data using an ESP32.
- Provide local alerts through an LED and buzzer.
- Send fall alerts through Telegram using Wi-Fi.
- Provide a push-button mechanism to cancel an active alert.
- Develop a compact and low-cost embedded safety prototype.

## 🛠️ Hardware Components

- ESP32
- MPU6050 Accelerometer & Gyroscope
- Buzzer
- LED
- Push Button
- Connecting Wires

## 💻 Technologies Used

- Embedded C/C++
- Arduino IDE
- ESP32
- MPU6050
- I²C Communication
- GPIO
- Wi-Fi
- Telegram Bot
- Universal Telegram Bot Library
- Sensor Interfacing
- Embedded Systems
- IoT

## ⚙️ How It Works

1. The MPU6050 continuously measures acceleration and motion.
2. The ESP32 receives sensor data through I²C communication.
3. The programmed logic analyzes the acceleration values.
4. When the defined fall-detection condition is detected, the ESP32 activates the LED and buzzer.
5. A Telegram notification is sent through Wi-Fi.
6. The user can press the push button to cancel the active local alert.
7. The system then returns to normal monitoring.

## 🚨 Alert System

The system provides two types of alerts:

### Local Alert
- LED turns ON.
- Buzzer turns ON.

### Remote Alert
A Telegram message is sent:

> 🚨 FALL DETECTED!
> Please check the elder person immediately.

## 👨‍💻 My Role

I independently designed and developed the complete project, including hardware selection, circuit integration, MPU6050 sensor interfacing, ESP32 programming, fall-detection logic, Wi-Fi connectivity, Telegram alert implementation, push-button control, testing, debugging, and troubleshooting.

## 📁 Project Files

- `Fall_detection.ino` — Main ESP32 source code.
- `README.md` — Project documentation.

## 🚀 Future Improvements

- GPS-based location tracking.
- Cloud-based monitoring dashboard.
- Machine-learning-based fall classification.
- Emergency contact notification.
- Mobile application integration.
- Wearable device integration.
- Improved fall-detection accuracy using multiple motion parameters.

## 📷 Project Demonstration

Project photographs, circuit diagrams, and demonstration materials can be added to this repository.

## 📄 Project Type

**Individual Academic Project**

**Field:** Biomedical and Robotics Engineering
