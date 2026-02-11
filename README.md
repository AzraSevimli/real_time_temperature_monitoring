# 🌡️ Real-Time Temperature Monitoring with LM35

## 📌 Project Overview

This project is a **real-time temperature monitoring system** built using an **LM35 temperature sensor** and an Arduino.

The system continuously reads analog data from the LM35 sensor and calculates:

* Output voltage (V)
* Temperature in Celsius (°C)
* Temperature in Fahrenheit (°F)

All values are displayed in real time via the Arduino Serial Monitor with a 1-second refresh interval.

---

## ⚙️ How It Works

1. The LM35 sensor outputs a voltage proportional to temperature.
2. Arduino reads the analog value from pin A0.
3. The analog value is converted to voltage.
4. Voltage is converted to Celsius.
5. Celsius is converted to Fahrenheit.
6. Results are printed to the Serial Monitor every second.

---

## 🧰 Components Used

* Arduino Uno
* LM35 Temperature Sensor
* Breadboard
* Jumper wires

---

## 🖥️ Serial Monitor Output Format

Voltaj; 0.29V | Sicaklik; 29.00°C | 84.20°F |

The system updates every 1000 milliseconds.

---

## 🔌 Technical Features

* Real-time analog signal processing
* Voltage scaling calculation
* Embedded mathematical transformation
* Continuous serial data streaming

---

## 🎯 Learning Outcomes

* Analog sensor calibration
* Real-time data acquisition
* Embedded mathematical modeling

