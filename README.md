[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/GQ3rLaMP)
[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-2e0aaae1b6195c2367325f4f02e2d04e9abb55f0b24a779b69b11b9e10269abc.svg)](https://classroom.github.com/online_ide?assignment_repo_id=21451617&assignment_repo_type=AssignmentRepo)
# I2C-Based Sensor Integration Project

**Platform:** TIVA TM4C Launchpad  
**Communication Protocol:** I2C (Standard Mode)  
**Peripherals:** UART0, I2C0, PWM (M0PWM0), WTIMER0  

---
## 👨‍🏫 GitHub Collaboration

Map your solution out within teams, show me your thought process in a file, and just upload it to your repository as a text file.

For every commit you make, you MUST write a relevant description that lets us know what change you made in the code. This is beneficial for us and your fellow groupmates.

## 📘 Overview
This project demonstrates how to use the **I2C communication protocol** to interface with multiple external devices. It connects an RGB color sensor, IMU, LCD, and servo motor to the TIVA Launchpad, allowing real-time color detection, motion-based control, and data visualization via LCD and serial terminal.

The goal is to gain hands-on experience with **I2C bus communication** — a key skill in embedded systems and industrial applications.

---

## 🧩 Components
- TIVA TM4C Launchpad  
- TCS34725 RGB Color Sensor  
- MPU6050 6-DOF IMU (Accelerometer + Gyroscope)  
- 16x2 I2C LCD Display  
- Angular Servo Motor  
- Two 4.7kΩ Pull-up Resistors  
- Serial Terminal (PuTTY, Tera Term, YAT, etc.)

---

## ⚙️ Project Structure

### **Part 1 – Module Setup & Testing**
Each module is tested individually before integration.

#### 1. WTIMER0 (Wide Timer)
- Generates a 1 ms delay for timing functions.  
- Press **SW1** to toggle between UART and WTIMER test modes.  
- In WTIMER mode:  
  - Red LED blinks at 2 Hz.  
  - Press **SW2** to cycle through onboard LEDs (R → B → G).

#### 2. UART0
- Communication between Launchpad and PC terminal.  
- Baud rate: **57,600**  
- Sends strings, integers, and floats using `sprintf()`.  
- Updates the terminal every second.

#### 3. I2C0
- Operates at **Standard-Mode (100 kHz)**.  
- Required functions:  
  - `I2C0_Init()`  
  - `I2C0_Receive()`  

#### 4. TCS34725 RGB Color Sensor
- Detects the module via ID register.  
- Configures and enables color sensing.  
- Displays color data through UART and onboard LEDs.

#### 5. MPU6050 IMU
- Detected via **WHO_AM_I** register.  
- Configured for gyro and accelerometer readings.  
- Displays tilt angle data through UART.

#### 6. 16x2 I2C LCD
- Displays your **first and last name** centered on screen.  
  - First name (Row 1)  
  - Last name (Row 2)  
- Sequence:  
  1. Show first name  
  2. Wait 1 second  
  3. Show last name  
  4. Wait 1 second  
  5. Clear and repeat  

#### 7. Servo Motor
- Performs rotation sequence with 1-second delay between each angle:  
0 -> -45 -> 0 -> 45 -> -90 -> 0 -> 90 -> 0


---

### **Part 2 – Full System Integration**
All modules work together in the final system.

#### 🧠 System Behavior
- The **MPU6050** controls servo rotation based on tilt.  
- The **servo** moves an RGB paper strip in front of the **TCS34725** color sensor.  
- The **color sensor** detects which color (R, G, or B) is facing it.  
- The corresponding **LED** on the Launchpad lights up.  
- The **LCD** displays:  
- Detected color  
- Measured tilt angle  
- The **UART terminal** shows the same information for debugging.

#### 🔘 Button Controls
- **SW1:** Start the color detection process.  
- **SW2:** After color detection, updates the LCD and UART display with the current color and angle.

---

## 💻 Peripherals Used
| Peripheral | Function |
|-------------|-----------|
| **UART0** | Serial communication with PC |
| **I2C0** | Communication with sensors and LCD |
| **M0PWM0** | Controls servo motor position |
| **WTIMER0** | Provides timing and delay functionality |

---

## 🧠 Learning Outcomes
- Configure and use the **I2C bus** with multiple devices.  
- Integrate **sensors, actuators, and displays** into a complete system.  
- Use **UART** for serial debugging and monitoring.  
- Implement servo control based on sensor data.

---

## 🧰 Tools & Software
- **Code Composer Studio**, **Keil uVision**, or **Energia**  
- **PuTTY**, **Tera Term**, or **YAT** (Serial Terminal)  
- **TIVA TM4C123** or **TM4C129** Launchpad

---


---

## ⚠️ Notes
In the starter code, fill in the required macros:
- `CONSTANT_FILL` → Replace with correct constant values.  
- `CODE_FILL` → Write necessary implementation code.

Follow in-code comments carefully for guidance.

---

## 🧾 License
This project is intended for **educational use**.  
Feel free to modify and share with proper credit.

---

## 👨‍💻 Author
**Your Name**  
Toby Pham
Tri Nguyen
Benjamin Thai
Ryan Thipavong
California State University Long Beach

---

