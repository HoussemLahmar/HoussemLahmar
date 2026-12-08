<div align="center">

# Houssem-Eddine Lahmar

**Electrical Engineer · MSc. in Signals, Systems and Data (SSD)**

**Embedded Firmware Engineering Enthusiast · Embedded & FPGA · IoT · AI (ML / DL / Transformers)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/houssem-eddine-lahmer-681864203/)
[![ENIT Mail](https://img.shields.io/badge/ENIT_Mail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:houssemeddine.lahmar@etudiant-enit.utm.tn)
[![Outlook](https://img.shields.io/badge/Outlook-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:Houssemeddine.lahmer@outlook.com)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:houssemeddinelahmer4@gmail.com)
[![GitHub](https://img.shields.io/badge/Portfolio-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HoussemLahmar)
![Profile Views](https://komarev.com/ghpvc/?username=HoussemLahmar&color=blueviolet&label=Profile+Views&style=for-the-badge)

</div>

---

## 👋 About Me

Electrical Engineer graduated from **ENIT** (**École Nationale d'Ingénieurs de Tunis**, National Engineering School of Tunis), specialized in **SMART** (**Advanced Reconfigurable Real-Time Microelectronic Systems**), and holder of an **MSc. in Signals, Systems and Data (SSD)** from ENIT.

My recent **Final Year Project (PFE)** at **Actia Engineering Services** focused on **Permanent Magnet Synchronous Motor (PMSM) fault diagnosis**, particularly **Inter-Turn Short Circuit (ITSC) detection**, through vibration and current signal fusion combined with **machine learning** techniques. The same topic is also my **M2 SSD research master's thesis**.

My background spans **firmware development**, **embedded and real-time systems**, **IoT architectures**, **signal processing**, **edge AI** (ML, Deep Learning, Transformers, quantization), and **robotics**, with a strong interest in designing **robust, intelligent, and industry-oriented solutions**.

```c
struct Houssem {
    char *role   = "MSc. SSD | Embedded Firmware Engineering Enthusiast | Embedded & FPGA | IoT | ML/DL";
    char *motto  = "In embedded systems, timing is everything.";
    char *code[] = {"C", "C++", "Python", "Rust", "VHDL", "Assembly", "MATLAB"};
    char *hw[]   = {"FPGA (Artix-7, Zynq)", "STM32", "STM32MP157-DK2", "ESP32", "Jetson Nano", "BeagleBone", "Raspberry Pi"};
    char *rtos[] = {"FreeRTOS", "Linux PREEMPT-RT", "Embedded Linux"};
    char *ai[]   = {"PyTorch", "TensorFlow/Lite", "Transformers", "Quantization (Brevitas)", "TinyML", "OpenCV", "YOLO", "Scikit-learn"};
    char *fpga[] = {"Vivado", "Vitis HLS", "hls4ml", "FINN", "ONNX"};
    char *focus[]= {"Embedded Systems", "FPGA Acceleration", "Edge AI", "IoT", "Real-Time Control", "Robotics", "Biomedical Signals"};
};
```

---

## 💼 Experience

| Period | Role | Company |
|---|---|---|
| Feb–Aug 2026 | **Final Year Project: Predictive Maintenance / PMSM Fault Diagnosis** | Actia Engineering Services |
| Jun–Jul 2025 | **Research Intern: Robotics & Vision** | LARA Lab, ENIT |
| Jan 2025 – Present | **Instructor** (C/C++, Python, Embedded, RTOS, LaTeX, Git) | Z Training |
| Sep 2024 – Present | **IoT Intern: Acoustic Predictive Maintenance** | DbSense |
| Jul–Aug 2024 | **IoT Intern: Azure IoT Lab Deployment** | C4I Tunisie |
| Feb–Apr 2024 | **Firmware Intern: FreeRTOS Error Handler** | Wattnow |
| Jul 2023 | **Industrial Intern: Maintenance (CMMS)** | SAFRAN Tunisie |

### 🔬 Final Year Project: Actia Engineering Services *(Feb 2026 – Aug 2026)*
> ML-based predictive maintenance applied to PMSM operating signals, also the topic of my **M2 SSD research master's thesis**

- **ITSC fault detection** in three-phase PMSM motors through current + vibration fusion
- Use of the **KAIST industrial dataset** and an experimental test bench (NI cDAQ, 100 kHz current / 25.6 kHz vibration)
- Statistical feature extraction, **AdaBoost (SAMME)** baseline, exploration of graph deep learning **(ST-MGCN)**
- Comparison of **12 ML algorithms** (logistic regression, SVM, KNN, CART, Random Forest, Extra Trees, AdaBoost, XGBoost, LightGBM, CatBoost, MLP) with **macro F1 > 98.7%** per motor
- **Residual 1D-CNN** (Keras/TensorFlow) on raw three-phase currents (2500 × 3 windows) for **Fault Ratio** estimation, followed by *Nearest-Class* classification SC0–SC7
- **Direct embedded implementation on the STM32MP157-DK2 board**:
  `Python / Keras (CNN1D)` → `ONNX export` → `INT8 quantization or FP32 retention` → `ONNX Runtime` → `C/C++ application on embedded Linux`
  INT8 variant: model size reduced by about 90% compared to the Keras model.
- **Final on-board system**: current sensor connected to the board → C/C++ **signal processing** code (acquisition, windowing, Z-score normalization) → **CNN1D model** inference → diagnostic output (ITSC fault severity) → **tests on the test bench**
- Deployment on **STM32MP157-DK2** (Cortex-A7, embedded Linux) for condition-based maintenance

### 🤖 Research Intern: LARA Lab, ENIT *(Jun–Jul 2025)*
- Trajectory tracking system for mobile drones: **ROS2, Gazebo, PX4 Autopilot**
- ROS nodes in Python & C++ for autonomous navigation
- **YOLO** object detection deployed on **Jetson Nano**, with SITL & HITL testing

### 🎓 Instructor: Z Training *(Jan 2025 – Present)*
- C/C++, Python (NumPy/Matplotlib/SciPy), Embedded Development (ESP32/STM32), RTOS, LaTeX, Git/GitHub
- Professional development coaching: LinkedIn optimization, CV writing

### 📡 IoT Intern: DbSense *(Sep 2024 – Present)*
- Predictive maintenance solution based on **acoustic data analysis** with ML anomaly detection

### ☁️ IoT Intern: C4I Tunisie *(Jul–Aug 2024)*
- IoT lab environment deployed on **Azure IoT Hub** with real-time data simulations, plus hands-on training delivered to students and professionals

### ⚙️ Firmware Intern: Wattnow *(Feb–Apr 2024)*
- Real-time error management module: **circular buffer + FreeRTOS** on STM32 (UART/SPI), refactoring of finite state machines (FSM)

### 🏭 Industrial Intern: SAFRAN Tunisie *(Jul 2023)*
- Technical support for corrective and preventive industrial maintenance, work order management via the **DimoMaint CMMS**

---

## 🎓 Education

| Degree | Institution | Years |
|---|---|---|
| Engineering Degree in Electrical Engineering, **SMART** specialization (Advanced Reconfigurable Real-Time Microelectronic Systems) + **M2 SSD Master's** (Signals, Systems and Data), research thesis: PMSM ITSC fault diagnosis, same topic as the PFE | **ENIT**: National Engineering School of Tunis | 2022 – 2026 |
| MP Preparatory Classes (Math-Physics) | **IPEIN**: Nabeul | 2020 – 2022 |
| Mathematics Baccalaureate | Lycée Nahj El Menzah, Béni Khalled | 2020 |

---

## 🛠️ Tech Stack

### Languages
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![VHDL](https://img.shields.io/badge/VHDL-543978?style=for-the-badge&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-e16737?style=for-the-badge&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-525252?style=for-the-badge&logoColor=white)

### Embedded & Hardware
![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![STM32MP157](https://img.shields.io/badge/STM32MP157--DK2-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberry-pi&logoColor=white)
![Jetson Nano](https://img.shields.io/badge/Jetson%20Nano-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![BeagleBone](https://img.shields.io/badge/BeagleBone-black?style=for-the-badge&logoColor=white)

### FPGA & Co-design
![FPGA](https://img.shields.io/badge/FPGA-D13212?style=for-the-badge&logoColor=white)
![Zynq](https://img.shields.io/badge/Zynq_SoC-ED1C24?style=for-the-badge&logoColor=white)
![Vivado](https://img.shields.io/badge/Vivado-0F9D58?style=for-the-badge&logoColor=white)
![Vitis HLS](https://img.shields.io/badge/Vitis_HLS-5C2D91?style=for-the-badge&logoColor=white)
![hls4ml](https://img.shields.io/badge/hls4ml-2C3E50?style=for-the-badge&logoColor=white)
![FINN](https://img.shields.io/badge/FINN-1F6FEB?style=for-the-badge&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white)

### OS & RTOS
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-003366?style=for-the-badge&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![PREEMPT-RT](https://img.shields.io/badge/PREEMPT--RT-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Embedded Linux](https://img.shields.io/badge/Embedded%20Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### AI · ML · DL · Transformers · DSP
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![Brevitas](https://img.shields.io/badge/Brevitas-Quantization-6E40C9?style=for-the-badge&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-Attention-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

### Robotics & Cloud
![ROS2](https://img.shields.io/badge/ROS2-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-EF5C2D?style=for-the-badge&logoColor=white)
![Azure IoT](https://img.shields.io/badge/Azure_IoT-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-3C5280?style=for-the-badge&logo=eclipsemosquitto&logoColor=white)

---

## 💻 Projects

### 🔬 Research & Academic (2025–2026)

| Project | Technologies | Description |
|---|---|---|
| **PMSM Fault Diagnosis (PFE + M2 SSD Thesis)** | Python, Keras, ONNX, ONNX Runtime, C/C++, Embedded Linux, STM32MP157-DK2, MATLAB, NI cDAQ | ITSC detection (ML + CNN1D), FP32/INT8 ONNX export, C/C++ inference under Linux on STM32MP157-DK2, pipeline from current sensor → signal processing → model → diagnosis, validated on a test bench |
| **BEV Modelling & Simulation** | MATLAB/Simulink, PMSM, FOC | Full electric powertrain: FOC, regenerative braking, BMS |
| **Drone Trajectory Tracking** | ROS2, Gazebo, PX4, YOLO, Jetson Nano | Autonomous drone with embedded object detection, validated in SITL & HITL |

### ⚙️ Real-Time & Embedded (2025)

| Project | Technologies | Description |
|---|---|---|
| **Quadcopter Drone Control** | STM32F407, ESP32, FreeRTOS, BLDC, IMU | Full flight controller with wireless ESP32 gamepad |
