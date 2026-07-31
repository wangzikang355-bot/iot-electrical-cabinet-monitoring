# IoT-Based Electrical Distribution Cabinet Monitoring System

ESP32-based IoT monitoring system for electrical distribution cabinets with real-time electrical parameter measurement, temperature monitoring, local web dashboard and Blynk Cloud integration.

---

## Overview

This project was developed to provide real-time monitoring of electrical distribution cabinets used in industrial environments.

The system continuously measures electrical parameters and cabinet temperatures while providing both local and cloud-based monitoring with configurable alarm functions.

---

## Features

- Real-time voltage, current, power and energy monitoring
- Frequency and power factor measurement
- Three-point cabinet temperature monitoring
- Local responsive web dashboard
- Blynk Cloud remote monitoring
- CSV data export
- Configurable alarm thresholds
- Overvoltage and undervoltage protection
- Overcurrent alarm
- Overtemperature alarm
- Sensor failure detection
- Energy reset function
- Wi-Fi AP/STA mode
- Automatic reconnection
- Persistent parameter storage

---

## Hardware

- ESP32 DevKit V1
- PZEM-004T V3 Energy Meter
- DS18B20 Temperature Sensors ×3
- Active Buzzer
- LEDs

---

## Software

- Arduino IDE
- C++
- HTML
- CSS
- JavaScript
- Blynk IoT
- REST API

---


## System Architecture

                           Electrical Distribution Cabinet
                                        │
         ┌──────────────────────────────┼──────────────────────────────┐
         │                              │                              │
         ▼                              ▼                              ▼
  PZEM-004T V3                    DS18B20 #1                    DS18B20 #2
 Energy Meter                  Temperature Sensor           Temperature Sensor
         │                              │                              │
         └──────────────┬───────────────┴───────────────┬──────────────┘
                        │                               │
                        ▼                               ▼
                              DS18B20 #3
                         Temperature Sensor
                                      │
                                      ▼
                                   ESP32
                                      │
      ┌───────────────┬───────────────┼────────────────┬─────────────────┐
      ▼               ▼               ▼                ▼                 ▼
Data Acquisition  Alarm Logic    Local Web UI     REST API        Blynk Cloud
 & Filtering     & Thresholds     (HTML/CSS/JS)                  Remote Monitor
      │               │               │                │                 │
      └───────────────┴───────────────┴────────────────┴─────────────────┘
                                      │
                                      ▼
                                 End User

---

## Web Dashboard

<img width="1170" height="2400" alt="8c9a99b9f82e590acace566e9b265f13" src="https://github.com/user-attachments/assets/12b6d582-de8e-4fa4-99d6-cd9dd549c885" />
<img width="1170" height="2421" alt="91586f51546406fb2134bc4df3a6cab4" src="https://github.com/user-attachments/assets/41e6cbac-b028-4beb-998e-3b2734d67c4a" />
<img width="1170" height="2409" alt="9ba79d462e9da797bf1d24724ceb40a4" src="https://github.com/user-attachments/assets/f4f235f5-a2d8-4f34-9c4e-5c6273fd6af8" />


---

## Blynk Dashboard
<img width="1170" height="2400" alt="8c9a99b9f82e590acace566e9b265f13" src="https://github.com/user-attachments/assets/105fbe07-8578-4a07-8e49-b18639851316" />
<img width="1170" height="2421" alt="91586f51546406fb2134bc4df3a6cab4" src="https://github.com/user-attachments/assets/6ca85b9a-fb34-4a65-9325-c303a852137d" />
<img width="1170" height="2409" alt="9ba79d462e9da797bf1d24724ceb40a4" src="https://github.com/user-attachments/assets/cd548794-795a-444b-ac53-795af0713762" />






