# 🚪 Automatic Door Code Generator

An automated firmware generation tool designed to streamline development for sensor-driven automation systems. This project bridges the gap between hardware configuration and embedded software, generating optimized, production-ready C++ code based on user-defined peripheral inputs and safety thresholds.

Developed to demonstrate modular embedded systems design, state-machine architecture, and clean code practices.

---

## 🛠️ System Architecture & Logic Flow

The system relies on a robust **Finite State Machine (FSM)** to handle real-time sensor inputs and motor control securely, preventing deadlocks and handling unexpected hardware behavior.

### Core States:
1. **IDLE / CLOSED:** Door is securely closed; continuously polling primary sensors (PIR, Ultrasonic, or RFID).
2. **OPENING:** Trigger received; motor driver initiates acceleration profile.
3. **HOLD / OPEN:** Door is fully open; a software timer ticks down while safety sensors monitor the clearance zone.
4. **CLOSING:** Timer expires; door begins closing. If the safety sensor trips, the system instantly reverts to the **OPENING** state to prevent injury or damage.
5. **EMERGENCY STOP:** Triggered via hardware interrupt for manual override.

---

## 🚀 Key Engineering Features Demonstrated

* **Modular C++ Architecture:** Fully decoupled driver logic. Swapping an ultrasonic sensor for a PIR motion sensor only requires changing the low-level driver interface, not the core state machine.
* **Hardware Interrupt Handling:** Utilizes hardware interrupts for safety-critical inputs (like emergency stop buttons and obstacle-detection loops) to guarantee real-time response.
* **Edge-Case Safety Logic:** Built-in debouncing for sensors, timeout calibration guards (in case a motor jams), and automatic reverse-on-obstacle logic.
* **Resource Optimization:** Optimized for memory-constrained microcontrollers (e.g., ATmega328P, ESP32) using minimal global variables and avoiding blocking `delay()` functions.

---

## 💻 Tech Stack & Hardware Concepts

* **Languages:** C / C++ (Embedded)
* **Frameworks:** Arduino IDE / PlatformIO
* **Hardware Target Concepts:** GPIO configuration, PWM (Pulse Width Modulation) for motor speed control, Timers/Counters, and External Interrupts.
