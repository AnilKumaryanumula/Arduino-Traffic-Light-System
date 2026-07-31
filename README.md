# Arduino-Traffic-Light-System
Arduino traffic light control system with a 7-segment countdown display built in Wokwi.
# 🚦 Arduino Traffic Light System

An Arduino Uno-based traffic light controller with a 7-segment countdown display.

## 📌 Features

- Automatic Red → Green → Yellow sequence
- 7-segment countdown timer
- Built using Arduino Uno
- Simulated in Wokwi

## 🛠 Components

- Arduino Uno
- Common Anode 7-Segment Display
- Red LED
- Yellow LED
- Green LED
- Jumper Wires

## 🔌 Pin Connections

| Component | Arduino Pin |
|----------|-------------|
| Red LED | D10 |
| Yellow LED | D11 |
| Green LED | D12 |
| Segment a | D2 |
| Segment b | D3 |
| Segment c | D4 |
| Segment d | D5 |
| Segment e | D6 |
| Segment f | D7 |
| Segment g | D8 |
| COM1 | 5V |
| COM2 | 5V |

## ▶️ How it Works

- 🔴 Red light counts from 9 to 0.
- 🟢 Green light counts from 9 to 0.
- 🟡 Yellow light counts from 3 to 0.
- The cycle repeats continuously.

## 🖥 Simulation

Built and tested using **Wokwi Simulator**.

## 📷 Output

Add your project screenshot in the `images` folder.

## 🚀 Future Improvements

- Pedestrian crossing button
- Two-digit countdown display
- Vehicle detection using IR sensors
- IoT-based traffic monitoring

## 👨‍💻 Author

Your Name
