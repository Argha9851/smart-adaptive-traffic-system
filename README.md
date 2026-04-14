# 🚦 Smart Adaptive Traffic Management System

> **An Arduino Uno-based embedded control system** that dynamically adjusts traffic signal timings using real-time IR sensor data — with shockwave prevention, night mode, emergency override, and live LCD monitoring.

📍 *Control Systems Project | Dept. of Electronics & Communication Engineering | IEM Kolkata*

**Team:** Arghadeep Pandit · Aditya Nayak · Ayan Das · Asmita Dasgupta · Anubhab Sarkar

---

## 📌 Problem Statement

Traditional traffic signal systems use **fixed timing** regardless of actual traffic conditions — causing unnecessary delays on empty lanes and congestion on busy ones. This project replaces fixed timers with a **real-time sensor-driven adaptive control model**.

---

## ⚙️ System Architecture

The system operates across four functional stages:

```
IR Sensors → Arduino Uno (Density Computation + Adaptive Algorithm)
           → LED Traffic Signals + I2C LCD Display + Serial Monitor
```

| Stage | Function |
|-------|----------|
| **Input** | IR sensors detect real-time vehicle presence per lane |
| **Processing** | Density score computed (Low / Medium / High) |
| **Decision** | Adaptive algorithm determines green signal duration |
| **Output** | LEDs updated + LCD refreshed + Serial Monitor logged |

---

## 🔧 Hardware Components

| Component | Pin(s) | Type |
|-----------|--------|------|
| IR Sensor — Lane 1 Front | D2 | Digital Input |
| IR Sensor — Lane 1 Back | D3 | Digital Input |
| IR Sensor — Lane 2 Front | D4 | Digital Input |
| IR Sensor — Lane 2 Back | D5 | Digital Input |
| LED — Lane 1 (Red / Yellow / Green) | D6, D7, D8 | Digital Output |
| LED — Lane 2 (Red / Yellow / Green) | D9, D10, D11 | Digital Output |
| LCD Display (I2C) | A4 (SDA), A5 (SCL) | I2C |
| LDR Sensor | A0 | Analog Input |

---

## 🤖 Adaptive Signal Control Algorithm

### Traffic Density Scoring

| Sensor Condition | Density Level | Score |
|-----------------|--------------|-------|
| No vehicle detected | Low | 10 |
| One sensor active | Medium | 50 |
| Both sensors active | High | 90 |

### Switching Logic

| Condition | Action |
|-----------|--------|
| No vehicles in active lane | Switch after minimum 5s green hold |
| Vehicles present in active lane | Maintain green — do not switch |
| Congestion clears mid-cycle | Switch to next lane immediately |
| Opposite lane has higher density | Prioritize opposite lane at next switch |

---

## 🧩 Software Modules (Embedded C/C++ — Arduino IDE)

1. **Sensor Reading Module** — Polls all IR sensor inputs (active LOW logic)
2. **Traffic Density Calculation Module** — Maps sensor states to Low/Medium/High
3. **Adaptive Control Algorithm** — Core decision engine for signal timing
4. **Shockwave Prevention Module** — Enforces minimum 5s green time per lane
5. **Mode Control Module** — Manages all operating modes via serial commands
6. **Signal Transition Module** — Implements realistic Green → Yellow → Red sequence
7. **Display & Monitoring Module** — Updates LCD + streams logs to Serial Monitor

---

## 🔄 Operating Modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Normal** | Default | Adaptive control based on live sensor data |
| **Night** | LDR detects low light | All signals switch to blinking yellow |
| **Emergency** | Serial command | Priority green granted to designated lane |
| **Pedestrian** | Serial command | All signals turn red for safe crossing |

---

## ✅ Testing & Results

| Test Area | Method | Result |
|-----------|--------|--------|
| IR Sensor Detection | Manual blocking/unblocking | Correct LOW/HIGH readings ✅ |
| Signal Transitions | Visual LED observation | Green → Yellow → Red verified ✅ |
| Density Computation | Varied sensor combos | Low/Medium/High labels correct ✅ |
| Night Mode | LDR covered to simulate low light | Yellow blink activated automatically ✅ |
| Manual Modes | Serial commands (1, 2, p, n, m, a) | All modes switched correctly ✅ |
| Minimum Green Hold | Lane cleared immediately after green start | 5s hold enforced, no early switch ✅ |

---

## 🛠️ Tools & Technologies

| Category | Details |
|----------|---------|
| Microcontroller | Arduino Uno |
| Programming Language | Embedded C/C++ (Arduino IDE) |
| Sensors | IR Sensors (×4), LDR Sensor |
| Display | 16×2 I2C LCD |
| Actuators | LEDs (Red, Yellow, Green × 2 lanes) |
| Communication | Serial Monitor (9600 baud) |

---

## 🔭 Future Scope

- **IoT Integration** — ESP32/Raspberry Pi + cloud platform (AWS IoT, Firebase) for city-wide monitoring
- **Deep Learning** — Replace IR sensors with YOLO-based camera pipeline for vehicle counting
- **Reinforcement Learning** — Predictive signal timing using historical traffic data
- **V2I Communication** — Vehicle-to-Infrastructure protocols for proactive control
- **Emergency Vehicle Detection** — Siren-detection microphones or GPS-based auto lane clearing
- **Solar Power** — Energy-independent deployment at rural or temporary intersections

---

## 📁 Repository Structure

```
smart-traffic-management/
├── src/
│   └── traffic_control.ino       # Main Arduino sketch
├── docs/
│   ├── Control_System_Report.pdf # Full project report
│   └── circuit_diagram.jpg       # Hardware wiring diagram
├── hardware/
│   └── pin_mapping.md            # Pin configuration reference
└── README.md
```

---

## 👤 Authors

**Arghadeep Pandit** | B.Tech ECE, IEM Kolkata
📧 arghadeep2nddec@gmail.com | 🔗 [LinkedIn](https://www.linkedin.com/in/arghadeeppanditb7946528b)

**Team Members:** Aditya Nayak · Ayan Das · Asmita Dasgupta · Anubhab Sarkar

---

> *This project demonstrates how embedded systems and sensor-based automation can deliver a cost-effective, intelligent solution to real-world urban traffic management.*
