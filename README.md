# Motion Activity Recognition with TinyML

A real-time motion activity recognition system built using the **Arduino Nano 33 BLE Sense** and **TinyML**. This project uses the board's built-in inertial sensors to recognize different hand movements and performs inference directly on the microcontroller without requiring an internet connection.

## 📌 Overview

This project demonstrates how machine learning can be deployed on resource-constrained embedded devices. Motion data is collected from the Arduino Nano 33 BLE Sense's built-in accelerometer and gyroscope, used to train a TinyML model in Edge Impulse, and then deployed back to the board for real-time inference.

The system recognizes four different motion activities:

- 🟢 Idle
- 🔵 Rotate Left
- 🟦 Rotate Right
- 🔴 Shake

Each recognized activity is displayed in the Serial Monitor and indicated using the onboard RGB LED.

---

## 🎥 Demo

> *(Add your demo video or GIF here)*

Example:

```
Idle   → Solid Green LED
Shake  → Fast Blinking Red LED
Left   → Solid Blue LED
Right  → Cyan LED
```

---

## ✨ Features

- Real-time motion activity recognition
- TinyML inference running directly on the Arduino
- Built-in IMU (Accelerometer + Gyroscope)
- RGB LED feedback
- Live Serial Monitor predictions
- Offline inference (no cloud required)

---

## 🛠 Hardware

- Arduino Nano 33 BLE Sense
- USB Cable
- Computer running Ubuntu LTS

---

## 💻 Software & Tools

- Arduino IDE
- Edge Impulse Studio
- Arduino CLI
- Edge Impulse CLI
- Node.js
- C++

---

## 🧠 Machine Learning Pipeline

The project follows the TinyML workflow:

1. Collect motion data using the onboard IMU.
2. Upload the dataset to Edge Impulse.
3. Generate spectral features.
4. Train a neural network classifier.
5. Evaluate the model.
6. Deploy the optimized model to the Arduino.
7. Perform real-time inference on-device.

---

## 📊 Model Performance

Training Accuracy:

**92.3%**

Recognized Classes:

| Motion | Description |
|---------|-------------|
| Idle | Board held still |
| Left | Rotate wrist left |
| Right | Rotate wrist right |
| Shake | Shake the board |

---

## 🚦 LED Indicators

| Activity | LED Behavior |
|----------|--------------|
| Idle | 🟢 Solid Green |
| Shake | 🔴 Fast Red Blink |
| Left | 🔵 Solid Blue |
| Right | 🟦 Cyan (Green + Blue) |

---

## 📷 Sample Output

```text
====================================
Motion Activity Recognition
====================================

Detected Motion : Idle
Confidence      : 99.6%

LED Status      : GREEN (Solid)

DSP Time        : 628 ms
Inference Time  : 1 ms

====================================
```

---

## 📂 Project Structure

```
Motion-Activity-Recognition/
│
├── Arduino/
│   └── nano_ble33_sense_fusion.ino
│
├── Dataset/
│
├── Images/
│
├── Demo/
│
├── README.md
│
└── LICENSE
```

---

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/your-username/motion-activity-recognition.git
```

### Open the project

Open the Arduino sketch in the Arduino IDE.

### Install the Edge Impulse Arduino Library

Import the generated Edge Impulse library:

```
Sketch → Include Library → Add .ZIP Library...
```

### Select the board

```
Arduino Nano 33 BLE Sense
```

### Upload

Compile and upload the sketch.

Open the Serial Monitor at:

```
115200 baud
```

Move the board to observe real-time predictions.

---

## 📚 What I Learned

This project introduced me to the complete TinyML workflow, including:

- Embedded machine learning
- Sensor data collection
- Feature engineering
- Model training
- On-device inference
- Embedded systems programming
- Real-time sensor processing
- Hardware and software integration

---

## 🙏 Acknowledgements

This project was developed during the **Bridge Program at Carnegie Mellon University Africa (CMU-Africa)** as part of my first hands-on experience with the Internet of Things (IoT) and TinyML.

Special thanks to the instructors and organizers for creating a practical and engaging learning experience.



