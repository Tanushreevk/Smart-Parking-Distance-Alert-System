# ?? Smart Parking Distance Alert System

## ?? Project Overview

The **Smart Parking Distance Alert System** is an Arduino-based embedded system designed to detect the distance of nearby objects and provide automatic visual and audio alerts.

The system uses an **HC-SR04 ultrasonic sensor** to measure the distance between the sensor and an object. Arduino processes the measured distance and activates an LED and buzzer according to predefined safety thresholds.

The project was designed and tested virtually using the **Wokwi Arduino Simulator**.

---

## ?? Objective

To design and simulate a smart distance monitoring system that detects nearby objects and provides automatic warning alerts based on predefined distance thresholds.

---

## ??? Components Used

- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- LED
- Resistor
- Buzzer
- Wokwi Arduino Simulator

---

## ?? Working Principle

The HC-SR04 ultrasonic sensor sends an ultrasonic pulse through its TRIG pin.

When the pulse reaches an object, it is reflected back to the sensor. The ECHO pin detects the returning signal, and Arduino measures the time taken for the echo to return.

The distance is calculated using:

**Distance = (Time × Speed of Sound) / 2**

Arduino then compares the measured distance with predefined threshold values.

| Distance | LED | Buzzer | Status |
|----------|-----|--------|--------|
| > 30 cm | OFF | OFF | ?? Safe |
| 16–30 cm | ON | OFF | ?? Caution |
| = 15 cm | ON | ON | ?? Warning |

---

## ?? Pin Connections

| Component | Pin | Arduino Pin |
|-----------|-----|-------------|
| HC-SR04 | VCC | 5V |
| HC-SR04 | GND | GND |
| HC-SR04 | TRIG | D9 |
| HC-SR04 | ECHO | D10 |
| LED | Anode | D7 |
| LED | Cathode | GND through resistor |
| Buzzer | 1:1 | D6 |
| Buzzer | 1:2 | GND |

---

## ?? Program

The Arduino program continuously measures the distance and controls the LED and buzzer according to the detected distance.

The complete source code is available in:

`Arduino_Code/Smart_Parking_Distance_Alert.ino`

---

## ?? Simulation

The project was simulated using **Wokwi** without requiring physical hardware.

### Circuit

![Circuit](Screenshots/Circuit.png)

### Safe Condition — 40 cm

![Safe Condition](Screenshots/Safe_Condition.png)

### Caution Condition — 25 cm

![Caution Condition](Screenshots/Caution_Condition.png)

### Warning Condition — 10 cm

![Warning Condition](Screenshots/Warning_Condition.png)

---

## ?? Results

The system successfully detected simulated object distances and responded according to the predefined thresholds.

- At **40 cm**, the system indicated a safe condition.
- At **25 cm**, the LED was activated to indicate caution.
- At **10 cm**, both the LED and buzzer were activated to indicate a warning.

---

## ?? Applications

- Smart parking assistance
- Vehicle proximity detection
- Obstacle detection
- Robotics
- Safety monitoring systems

---

## ?? Learning Outcomes

Through this project, the following concepts were explored:

- Arduino programming
- Ultrasonic distance measurement
- Sensor interfacing
- Digital input and output
- Threshold-based decision making
- LED and buzzer control
- Virtual embedded-system simulation using Wokwi

---

## ????? Project Type

**Internship Task 2 — Embedded Systems**

**Platform:** Arduino UNO + Wokwi Simulation

**Project:** Smart Parking Distance Alert System

---

## ?? Documentation

Additional project documentation is available in the `Documentation` folder.

---

## ?? Author

**Tanushree V Katti**
