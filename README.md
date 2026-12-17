<div align="center">

# Houssem-Eddine Lahmar

**Electrical Engineer · MSc. in Signals, Systems and Data (SSD)**

**Embedded Firmware Engineering Enthusiast · Embedded & FPGA · IoT · AI (ML / DL / Transformers)**

**PhD Student in Electrical Engineering – Embedded Systems and Artificial Intelligence**

[![Portfolio](https://img.shields.io/badge/Portfolio-houssemlahmar.github.io-0A7E8C?style=for-the-badge&logo=githubpages&logoColor=white)](https://houssemlahmar.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/houssem-eddine-lahmer-681864203/)
[![ENIT Mail](https://img.shields.io/badge/ENIT_Mail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:houssemeddine.lahmar@etudiant-enit.utm.tn)
[![Outlook](https://img.shields.io/badge/Outlook-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:Houssemeddine.lahmer@outlook.com)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:houssemeddinelahmer4@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HoussemLahmar)
![Profile Views](https://komarev.com/ghpvc/?username=HoussemLahmar&color=blueviolet&label=Profile+Views&style=for-the-badge)

**🌐 [houssemlahmar.github.io](https://houssemlahmar.github.io/)**

**[🇬🇧 English](#english) | [🇫🇷 Français](#francais)**

</div>

---

<a id="english"></a>

# 🇬🇧 English

**[About](#about-en) · [Experience](#experience-en) · [Education](#education-en) · [PhD Research](#research-en) · [Skills](#skills-en) · [Projects](#projects-en) · [Contact](#contact-en)**

<a id="about-en"></a>

## 👋 About Me

Electrical Engineer graduated from **ENIT** (**École Nationale d'Ingénieurs de Tunis**, National Engineering School of Tunis), specialized in **SMART** (**Advanced Reconfigurable Real-Time Microelectronic Systems**), and holder of an **MSc. in Signals, Systems and Data (SSD)** from ENIT.

My recent **Final Year Project (PFE)** at **Actia Engineering Services** focused on **Permanent Magnet Synchronous Motor (PMSM) fault diagnosis**, particularly **Inter-Turn Short Circuit (ITSC) detection**, through vibration and current signal fusion combined with **machine learning** techniques. The same topic is also my **M2 SSD research master's thesis**.

My background spans **firmware development**, **embedded and real-time systems**, **IoT architectures**, **signal processing**, **edge AI** (ML, Deep Learning, Transformers, quantization), and **robotics**, with a strong interest in designing **robust, intelligent, and industry-oriented solutions**.

I am currently pursuing a **PhD in Electrical Engineering (Embedded Systems and Artificial Intelligence)** at the **Laboratory of Research in Automatic Control (LARA)**, **ENIT, University of Tunis El Manar**, on **energy-efficient FPGA accelerators for quantized Transformers in edge medical devices**.

🌐 **Personal website:** [houssemlahmar.github.io](https://houssemlahmar.github.io/)

```c
struct Houssem {
    char *role   = "MSc. SSD | PhD Student | Embedded Firmware Engineering Enthusiast | Embedded & FPGA | IoT | ML/DL";
    char *motto  = "In embedded systems, timing is everything.";
    char *code[] = {"C", "C++", "Python", "Rust", "VHDL", "Assembly", "MATLAB"};
    char *hw[]   = {"FPGA (Artix-7, Zynq)", "STM32", "STM32MP157-DK2", "ESP32", "Jetson Nano", "BeagleBone", "Raspberry Pi"};
    char *rtos[] = {"FreeRTOS", "Linux PREEMPT-RT", "Embedded Linux"};
    char *ai[]   = {"PyTorch", "TensorFlow/Lite", "Transformers", "Quantization (Brevitas)", "TinyML", "OpenCV", "YOLO", "Scikit-learn"};
    char *fpga[] = {"Vivado", "Vitis HLS", "hls4ml", "FINN", "ONNX"};
    char *focus[]= {"Embedded Systems", "FPGA Acceleration", "Edge AI", "IoT", "Real-Time Control", "Robotics", "Biomedical Signals"};
    char *phd    = "Quantized Transformers on FPGA | Edge Medical Devices | LARA, ENIT";
};
```

---

<a id="experience-en"></a>

## 💼 Experience

| Period | Role | Organization | Type |
|---|---|---|---|
| 2026 – 2029 | **PhD Research: Energy-Efficient FPGA Accelerators for Quantized Transformers in Edge Medical Devices** | LARA, ENIT | Doctoral research (academic) |
| Feb–Aug 2026 | **Final Year Project: Predictive Maintenance / PMSM Fault Diagnosis** | Actia Engineering Services | Final-year engineering internship (PFE) |
| Jun–Jul 2025 | **Research Intern: Robotics & Vision** | LARA Lab, ENIT | Research internship |
| Jan 2025 – Present | **Instructor** (C/C++, Python, Embedded, RTOS, LaTeX, Git) | Z Training | Teaching activity |
| Sep 2024 – Present | **IoT Intern: Acoustic Predictive Maintenance** | DbSense | Internship |
| Jul–Aug 2024 | **IoT Intern: Azure IoT Lab Deployment** | C4I Tunisie | Internship |
| Feb–Apr 2024 | **Firmware Intern: FreeRTOS Error Handler** | Wattnow | Internship |
| Jul 2023 | **Industrial Intern: Maintenance (CMMS)** | SAFRAN Tunisie | Internship |

*Sorted by start date, most recent first. Overlapping activities keep their actual dates. None of these entries is permanent employment.*

### 🎓 PhD Research Project: LARA, ENIT *(2026 – 2029)*
> **Energy-Efficient FPGA Accelerators for Quantized Transformers in Edge Medical Devices**: a model–hardware co-design project, from the PyTorch model to a measured FPGA prototype

- **Goal**: run quantized Transformers on low-power FPGAs (Artix-7, Zynq) for wearable medical signals (near-infrared, ECG, PPG), with inference at the edge instead of the cloud
- **Phase 1, Foundations**: literature review (attention accelerators, integer-only quantization, linear attention, head pruning, hls4ml and FINN flows), floating-point reference models (SST-Transformer for near-infrared signals, ECG Transformer), cost profiling
- **Phase 2, Hardware-aware quantization**: quantization-aware training with Brevitas, mixed INT8/INT4 precision, integer softmax, GELU and LayerNorm, knowledge distillation with a hardware-cost term in the loss
- **Phase 3, FPGA architecture**: streaming HLS kernels (systolic matrix multiplication, tiled attention), analytical latency/energy/resource model, design-space exploration on Artix-7 and Zynq UltraScale+
- **Phase 4, Prototype**: Zynq integration (AXI, driver), SIL/PIL/HIL validation, power measurements against an embedded GPU and an STM32H7
- **Phase 5, Application validation**: non-invasive glucose estimation (MARD, Clarke error grid) and ECG arrhythmia classification, open release of the flow with bit-exact test vectors
- *Ongoing research: the phases above are the planned work from my thesis proposal, not completed results.*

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

<a id="education-en"></a>

## 🎓 Education

| Degree | Institution | Years |
|---|---|---|
| **PhD in Electrical Engineering** – Embedded Systems and Artificial Intelligence (Laboratory of Research in Automatic Control – LARA) | **ENIT**, University of Tunis El Manar | 2026 – 2029 |
| Engineering Degree in Electrical Engineering, **SMART** specialization (Advanced Reconfigurable Real-Time Microelectronic Systems) | **ENIT**: National Engineering School of Tunis | 2022 – 2026 |
| **Research Master's Degree (M2) in Signals, Systems and Data (SSD)**, research thesis: PMSM ITSC fault diagnosis, same topic as the PFE | **ENIT**: National Engineering School of Tunis | 2022 – 2026 |
| MP Preparatory Classes (Math-Physics) | **IPEIN**: Nabeul | 2020 – 2022 |
| Mathematics Baccalaureate | Lycée Nahj El Menzah, Béni Khalled | 2020 |

---

<a id="research-en"></a>

## 🔬 Doctoral Research

> **Energy-Efficient FPGA Accelerators for Quantized Transformers in Edge Medical Devices**
> Laboratory of Research in Automatic Control (LARA) · ENIT, University of Tunis El Manar · 2026 – 2029
> Supervision: Prof. Hajer Bouzaouache (thesis director) · Dr. Yassine Manai (co-supervisor)

**Context.** Wearable medical devices (near-infrared sensors, ECG, PPG) continuously produce multichannel signals whose reliable interpretation calls for increasingly expressive AI models. Transformers handle these signals well, but their memory, compute and energy costs push inference to the cloud, at the expense of latency, privacy and network dependency. This work takes a **model–hardware co-design** approach to run quantized Transformers directly on low-power FPGAs (Artix-7, Zynq).

**Research axes**

- **Quantization and integer-only inference**: hardware-aware, mixed INT8/INT4, with integer softmax, GELU and LayerNorm
- **FPGA and AI acceleration**: streaming attention architecture (tiled, linear or sparse attention, head pruning), systolic matrix multiplication, double buffering
- **Hardware–software co-design**: PyTorch → Brevitas/ONNX → HLS → bitstream flow, AXI integration on Zynq, SIL/PIL/HIL validation, bit-exact verification
- **Energy and latency optimization**: analytical performance model (latency, energy, LUT/DSP/BRAM) driving multi-objective design-space exploration
- **Embedded medical AI applications**: non-invasive glucose estimation from near-infrared signals (SST-Transformer) and ECG arrhythmia classification

**Research targets (from the PhD proposal)**

| Metric | Target |
|---|---|
| Quantization accuracy loss | < 1 % versus the floating-point model |
| Latency | < 10 ms per signal window |
| Power | < 500 mW |
| Energy efficiency | ≥ 5× (inferences per joule) versus an embedded GPU reference |
| Latency versus microcontroller | ≥ 10× lower than an ARM Cortex-M7 |
| Analytical model error | < 10 % versus measurements |
| Deliverable | Open, bit-exact verifiable PyTorch-to-bitstream flow |

*These are research targets defined in the PhD proposal, not experimentally validated results.*

---

<a id="skills-en"></a>

## 🛠️ Tech Stack

### Technical Profile

| Level | Domains |
|---|---|
| **Practical experience** (internships, final-year project, projects) | Embedded C/C++ and firmware (STM32, ESP32) · FreeRTOS and real-time systems · Embedded Linux (STM32MP157-DK2, BeagleBone Black) · Edge AI: CNN1D, ONNX Runtime, INT8 post-training quantization on embedded Linux · IoT (Azure IoT Hub, acoustic predictive maintenance) · Signal processing and sensor fusion · Industrial predictive maintenance · ROS2, PX4 and YOLO (research internship) |
| **Academic projects** | FPGA design and VHDL (SMART specialization) · Linux kernel module for real-time motor control (BeagleBone Black) · Control systems and PID · MATLAB/Simulink electric powertrain modelling (FOC, BMS) |
| **Research focus and learning (PhD, in progress)** | Transformer architectures and attention accelerators · Quantization-aware training (Brevitas) and integer-only inference · HLS and FPGA flows (Vitis HLS, hls4ml, FINN) · Hardware–software co-design, AXI, analytical performance modelling · Energy-efficient medical Edge AI |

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

### 🧩 Core Competencies

| Domain | Competencies |
|---|---|
| **01 · AI / ML / DL** | `Machine Learning` `Deep Learning` `CNN` `RNN / LSTM` `Transformers & Attention` `Transfer Learning` `Quantization (PTQ)` `Model Optimization` `Edge AI` |
| **02 · Embedded Systems / FPGA** | `FPGA Design` `VHDL` `High-Level Synthesis (HLS)` `SoC Architectures` `Hardware-Software Co-Design` `Hardware Acceleration` `Embedded Linux` `RTOS` `Low-Power Embedded Systems` |
| **03 · Signal & Data Processing** | `DSP` `FIR / IIR Filtering` `FFT` `Time-Series Analysis` `Data Preprocessing` `Feature Extraction` `Sensor Fusion` `Statistical Analysis` `Anomaly Detection` |
| **04 · System Optimization** | `Real-Time Computing` `Energy-Efficient Computing` `Memory & Resource Optimization` `Performance Benchmarking` `Edge Computing` |

> 🔭 **Research focus (PhD, in progress):** `Quantization-Aware Training (QAT)` `Knowledge Distillation` `Linear / Sparse Attention` `Attention Head Pruning` `Verilog / RTL` `AXI / DMA` `PPA Optimization` `BERT / ViT architectures`. These are topics I am studying within my doctoral research, not yet claimed as professional experience.

---

<a id="projects-en"></a>

## 💻 Projects

*Reverse chronological order, using only dates documented in this profile or in the project repositories. More projects and details on my [personal website](https://houssemlahmar.github.io/).*

### Dated Projects

| Project | Period | Type | Technologies | Description |
|---|---|---|---|---|
| **[RTOS Sensor Monitoring System](https://github.com/HoussemLahmar/rtos-sensor-monitoring-system)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/rtos-sensor-monitoring-system?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/rtos-sensor-monitoring-system?style=social) | Nov 2026 | Personal project, host-based simulation | C11, C++17, FreeRTOS (POSIX port), CMake, Unity, GoogleTest, Python, GitHub Actions | Hardware-free firmware for a condition-monitoring node: 5 periodic tasks, HAL boundary, C++17 virtual hardware with fault injection, CRC16-protected UART protocol, automated unit, integration and stress tests. Not validated on an MCU. |
| **PMSM Fault Diagnosis (PFE + M2 SSD Thesis)** | Feb – Aug 2026 | Research project (final-year project and master's thesis) | Python, Keras, ONNX, ONNX Runtime, C/C++, Embedded Linux, STM32MP157-DK2, MATLAB, NI cDAQ | ITSC detection (ML + CNN1D), FP32/INT8 ONNX export, C/C++ inference under Linux on STM32MP157-DK2, pipeline from current sensor → signal processing → model → diagnosis, validated on a test bench |
| **Drone Trajectory Tracking** | Jun – Jul 2025 | Research internship project (LARA) | ROS2, Gazebo, PX4, YOLO, Jetson Nano | Autonomous drone with embedded object detection, validated in SITL & HITL |
| **BEV Modelling & Simulation** | 2025 – 2026 | Academic project, simulation | MATLAB/Simulink, PMSM, FOC | Full electric powertrain: FOC, regenerative braking, BMS |
| **Quadcopter Drone Control** | 2025 | Academic / personal project | STM32F407, ESP32, FreeRTOS, BLDC, IMU | Full flight controller with wireless ESP32 gamepad |

### Projects with Undocumented Dates

Grouped by technical category, without implying any chronological ranking. Star and fork badges are live.

| Project | Type | Technologies | Description |
|---|---|---|---|
| **[BeagleBone Black Real-Time Motor Control](https://github.com/HoussemLahmar/BeagleBone-Black-Real-Time-DC-Motor-Speed-Control)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/BeagleBone-Black-Real-Time-DC-Motor-Speed-Control?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/BeagleBone-Black-Real-Time-DC-Motor-Speed-Control?style=social) | Practical project (hardware) | C, Linux kernel module, Real-Time Linux, BeagleBone Black, PWM, ADC, encoder | Closed-loop DC motor speed control on embedded RT Linux: custom kernel module integrating ADC feedback, encoder measurement, PWM generation and a PID controller. |
| **[Adaptive Real-Time Scheduler](https://github.com/HoussemLahmar/Adaptive-Real-Time-Scheduler)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/Adaptive-Real-Time-Scheduler?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/Adaptive-Real-Time-Scheduler?style=social) | Academic reimplementation of a published paper (IEOM 2022), host-side simulation | C, GCC | 3-tier priority queues with round-robin, adaptive time quanta, circular linked lists, CLI and waiting/turnaround metrics. The paper's sleep (energy) feature is not implemented yet. |
| **[STM32 Data Logger](https://github.com/HoussemLahmar/STM32_data_logger)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/STM32_data_logger?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/STM32_data_logger?style=social) | Practical project (hardware) | C, STM32 (ADC, UART), Python, pyserial, CSV | STM32 firmware acquiring analog sensor data and streaming it over UART to a Python script that logs it to CSV and plots it live. |
| **[Embedded ML Library](https://github.com/HoussemLahmar/Embedded-ML-Library)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/Embedded-ML-Library?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/Embedded-ML-Library?style=social) | Library under development | C/C++, fixed-point arithmetic, ESP32, STM32, PlatformIO, CMake | On-device training and inference for linear regression, logistic regression and linear SVM, with fixed-point arithmetic and no heap allocation, plus sensor/actuator I/O utilities and an ESP32 IMU example. |
| **[PID Controller Simulator](https://github.com/HoussemLahmar/PID-Controller-Simulator)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/PID-Controller-Simulator?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/PID-Controller-Simulator?style=social) | Simulation tool | Python, Matplotlib | Modular PID simulator with DC motor and inverted pendulum plant models, disturbance injection, response plots and JSON export. |

### Other Projects (repository links to be added)

| Project | Domain | Technologies |
|---|---|---|
| **RISC-V Processor** | Digital hardware architecture | VHDL, FPGA |
| **Connected Myoelectric Glove** | Biomedical embedded AI | EMG, C, ESP32, ML |
| **Digital Thermometer in Rust** | Firmware | Rust, AVR |
| **RT Signal Processing Framework** | Digital signal processing | Python, NumPy, SciPy |
| **NASA NEO Hazard Prediction** | Machine learning | Python, scikit-learn |
| **Custom Memory Allocator** | Systems programming | C, pthread |

*Source repositories for this last group are not linked yet, so no description beyond domain and technologies is given.*

<a id="contact-en"></a>

## 📫 Contact

| | |
|---|---|
| 🌐 Website | [houssemlahmar.github.io](https://houssemlahmar.github.io/) |
| LinkedIn | [houssem-eddine-lahmer](https://www.linkedin.com/in/houssem-eddine-lahmer-681864203/) |
| ENIT e-mail | houssemeddine.lahmar@etudiant-enit.utm.tn |
| Outlook | Houssemeddine.lahmer@outlook.com |
| Gmail | houssemeddinelahmer4@gmail.com |
| GitHub | [HoussemLahmar](https://github.com/HoussemLahmar) |

![GitHub followers](https://img.shields.io/github/followers/HoussemLahmar?style=social) ![Profile Views](https://komarev.com/ghpvc/?username=HoussemLahmar&color=blueviolet&label=Profile+Views&style=flat)

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=HoussemLahmar&show_icons=true&hide_border=true) ![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=HoussemLahmar&layout=compact&hide_border=true)

<div align="right">

[⬆ Back to top](#houssem-eddine-lahmar) · [🇫🇷 Version française](#francais)

</div>

---

<a id="francais"></a>

# 🇫🇷 Français

**[À propos](#about-fr) · [Expérience](#experience-fr) · [Formation](#education-fr) · [Recherche doctorale](#research-fr) · [Compétences](#skills-fr) · [Projets](#projects-fr) · [Contact](#contact-fr)**

<a id="about-fr"></a>

## 👋 À propos

Ingénieur en génie électrique diplômé de l'**ENIT** (**École Nationale d'Ingénieurs de Tunis**), spécialisé en **SMART** (**Systèmes Microélectroniques Avancés Reconfigurables et Temps Réel**), et titulaire d'un **Mastère en Signaux, Systèmes et Données (SSD)** de l'ENIT.

Mon récent **Projet de Fin d'Études (PFE)** chez **Actia Engineering Services** a porté sur le **diagnostic des défauts des moteurs synchrones à aimants permanents (PMSM)**, en particulier la **détection des courts-circuits inter-spires (ITSC)**, par fusion de signaux de vibration et de courant combinée à des techniques de **machine learning**. Ce même sujet constitue mon **mémoire de Mastère de recherche M2 SSD**.

Mon parcours couvre le **développement de firmware**, les **systèmes embarqués et temps réel**, les **architectures IoT**, le **traitement du signal**, l'**IA embarquée (edge AI)** (ML, Deep Learning, Transformers, quantification) et la **robotique**, avec un fort intérêt pour la conception de **solutions robustes, intelligentes et orientées industrie**.

Je prépare actuellement un **doctorat en Génie Électrique (Systèmes embarqués et intelligence artificielle)** au sein du **Laboratoire de Recherche en Automatique (LARA)**, **ENIT, Université de Tunis El Manar**, sur les **accélérateurs FPGA économes en énergie pour Transformers quantifiés dans les dispositifs médicaux embarqués**.

🌐 **Site personnel :** [houssemlahmar.github.io](https://houssemlahmar.github.io/)

```c
struct Houssem {
    char *role   = "MSc. SSD | Doctorant | Embedded Firmware Engineering Enthusiast | Embedded & FPGA | IoT | ML/DL";
    char *motto  = "En systèmes embarqués, le timing est primordial.";
    char *code[] = {"C", "C++", "Python", "Rust", "VHDL", "Assembly", "MATLAB"};
    char *hw[]   = {"FPGA (Artix-7, Zynq)", "STM32", "STM32MP157-DK2", "ESP32", "Jetson Nano", "BeagleBone", "Raspberry Pi"};
    char *rtos[] = {"FreeRTOS", "Linux PREEMPT-RT", "Embedded Linux"};
    char *ai[]   = {"PyTorch", "TensorFlow/Lite", "Transformers", "Quantization (Brevitas)", "TinyML", "OpenCV", "YOLO", "Scikit-learn"};
    char *fpga[] = {"Vivado", "Vitis HLS", "hls4ml", "FINN", "ONNX"};
    char *focus[]= {"Systèmes embarqués", "Accélération FPGA", "Edge AI", "IoT", "Commande temps réel", "Robotique", "Signaux biomédicaux"};
    char *phd    = "Transformers quantifiés sur FPGA | Dispositifs médicaux embarqués | LARA, ENIT";
};
```

---

<a id="experience-fr"></a>

## 💼 Expérience

| Période | Poste | Organisation | Type |
|---|---|---|---|
| 2026 – 2029 | **Recherche doctorale : Accélérateurs FPGA économes en énergie pour Transformers quantifiés dans les dispositifs médicaux embarqués** | LARA, ENIT | Recherche doctorale (académique) |
| Fév–Août 2026 | **PFE : Maintenance prédictive / Diagnostic des défauts PMSM** | Actia Engineering Services | Stage d'ingénieur de fin d'études (PFE) |
| Juin–Juil 2025 | **Stagiaire de recherche : Robotique & Vision** | Laboratoire LARA, ENIT | Stage de recherche |
| Janv 2025 – Présent | **Formateur** (C/C++, Python, Embarqué, RTOS, LaTeX, Git) | Z Training | Activité d'enseignement |
| Sept 2024 – Présent | **Stagiaire IoT : Maintenance prédictive acoustique** | DbSense | Stage |
| Juil–Août 2024 | **Stagiaire IoT : Déploiement d'un laboratoire Azure IoT** | C4I Tunisie | Stage |
| Fév–Avr 2024 | **Stagiaire Firmware : Gestionnaire d'erreurs FreeRTOS** | Wattnow | Stage |
| Juil 2023 | **Stagiaire industriel : Maintenance (GMAO)** | SAFRAN Tunisie | Stage |

*Classées par date de début, de la plus récente à la plus ancienne. Les activités qui se chevauchent conservent leurs dates réelles. Aucune de ces entrées n'est un emploi permanent.*

### 🎓 Projet de recherche doctorale : LARA, ENIT *(2026 – 2029)*
> **Accélérateurs FPGA économes en énergie pour Transformers quantifiés dans les dispositifs médicaux embarqués** : un projet de co-conception modèle–matériel, du modèle PyTorch jusqu'à un prototype FPGA mesuré

- **Objectif** : exécuter des Transformers quantifiés sur des FPGA basse consommation (Artix-7, Zynq) pour des signaux médicaux portables (proche infrarouge, ECG, PPG), avec une inférence en périphérie plutôt que dans le cloud
- **Phase 1, Fondations** : revue de littérature (accélérateurs d'attention, quantification entière, attention linéaire, élagage des têtes, flots hls4ml et FINN), modèles de référence en virgule flottante (SST-Transformer pour les signaux proche infrarouge, Transformer ECG), profilage des coûts
- **Phase 2, Quantification consciente du matériel** : apprentissage avec quantification simulée (Brevitas), précision mixte INT8/INT4, softmax, GELU et LayerNorm entiers, distillation de connaissances avec un terme de coût matériel dans la fonction de perte
- **Phase 3, Architecture FPGA** : noyaux HLS en flux (multiplication matricielle systolique, attention par tuiles), modèle analytique de latence/énergie/ressources, exploration de l'espace de conception sur Artix-7 et Zynq UltraScale+
- **Phase 4, Prototype** : intégration sur Zynq (AXI, pilote), validation SIL/PIL/HIL, mesures de puissance face à un GPU embarqué et un STM32H7
- **Phase 5, Validation applicative** : estimation non invasive du glucose (MARD, grille d'erreur de Clarke) et classification d'arythmies sur ECG, diffusion en code ouvert du flot avec ses vecteurs de test bit-exacts
- *Recherche en cours : les phases ci-dessus correspondent au travail planifié dans ma proposition de thèse, pas à des résultats obtenus.*

### 🔬 PFE : Actia Engineering Services *(Fév 2026 – Août 2026)*
> Maintenance prédictive par ML appliquée aux signaux de fonctionnement des PMSM, également sujet de mon **mémoire de Mastère de recherche M2 SSD**

- **Détection de défauts ITSC** dans les moteurs PMSM triphasés par fusion courant + vibration
- Utilisation du **jeu de données industriel KAIST** et d'un banc d'essai expérimental (NI cDAQ, courant 100 kHz / vibration 25,6 kHz)
- Extraction de caractéristiques statistiques, référence **AdaBoost (SAMME)**, exploration du deep learning sur graphes **(ST-MGCN)**
- Comparaison de **12 algorithmes de ML** (régression logistique, SVM, KNN, CART, Random Forest, Extra Trees, AdaBoost, XGBoost, LightGBM, CatBoost, MLP) avec un **F1 macro > 98,7 %** par moteur
- **CNN 1D résiduel** (Keras/TensorFlow) sur les courants triphasés bruts (fenêtres 2500 × 3) pour l'estimation du **Fault Ratio**, suivi d'une classification *Nearest-Class* SC0–SC7
- **Implémentation embarquée directe sur la carte STM32MP157-DK2** :
  `Python / Keras (CNN1D)` → `export ONNX` → `quantification INT8 ou conservation FP32` → `ONNX Runtime` → `application C/C++ sous Linux embarqué`
  Variante INT8 : taille du modèle réduite d'environ 90 % par rapport au modèle Keras.
- **Système embarqué final** : capteur de courant connecté à la carte → code C/C++ de **traitement du signal** (acquisition, fenêtrage, normalisation Z-score) → inférence du **modèle CNN1D** → sortie de diagnostic (sévérité du défaut ITSC) → **tests sur le banc d'essai**
- Déploiement sur **STM32MP157-DK2** (Cortex-A7, Linux embarqué) pour la maintenance conditionnelle

### 🤖 Stagiaire de recherche : Laboratoire LARA, ENIT *(Juin–Juil 2025)*
- Système de suivi de trajectoire pour drones mobiles : **ROS2, Gazebo, PX4 Autopilot**
- Nœuds ROS en Python et C++ pour la navigation autonome
- Détection d'objets **YOLO** déployée sur **Jetson Nano**, avec tests SITL et HITL

### 🎓 Formateur : Z Training *(Janv 2025 – Présent)*
- C/C++, Python (NumPy/Matplotlib/SciPy), développement embarqué (ESP32/STM32), RTOS, LaTeX, Git/GitHub
- Coaching en développement professionnel : optimisation LinkedIn, rédaction de CV

### 📡 Stagiaire IoT : DbSense *(Sept 2024 – Présent)*
- Solution de maintenance prédictive basée sur l'**analyse de données acoustiques** avec détection d'anomalies par ML

### ☁️ Stagiaire IoT : C4I Tunisie *(Juil–Août 2024)*
- Environnement de laboratoire IoT déployé sur **Azure IoT Hub** avec simulations de données en temps réel, et formations pratiques dispensées à des étudiants et des professionnels

### ⚙️ Stagiaire Firmware : Wattnow *(Fév–Avr 2024)*
- Module de gestion d'erreurs temps réel : **buffer circulaire + FreeRTOS** sur STM32 (UART/SPI), refonte des machines à états finis (FSM)

### 🏭 Stagiaire industriel : SAFRAN Tunisie *(Juil 2023)*
- Support technique à la maintenance industrielle corrective et préventive, gestion des ordres de travail via la GMAO **DimoMaint**

---

<a id="education-fr"></a>

## 🎓 Formation

| Diplôme | Établissement | Années |
|---|---|---|
| **Doctorat en Génie Électrique** – Systèmes embarqués et intelligence artificielle (Laboratoire de Recherche en Automatique – LARA) | **ENIT**, Université de Tunis El Manar | 2026 – 2029 |
| Diplôme d'ingénieur en Génie Électrique, spécialité **SMART** (Systèmes Microélectroniques Avancés Reconfigurables et Temps Réel) | **ENIT** : École Nationale d'Ingénieurs de Tunis | 2022 – 2026 |
| **Mastère de recherche (M2) en Signaux, Systèmes et Données (SSD)**, mémoire de recherche : diagnostic des défauts ITSC des PMSM, même sujet que le PFE | **ENIT** : École Nationale d'Ingénieurs de Tunis | 2022 – 2026 |
| Classes préparatoires MP (Mathématiques-Physique) | **IPEIN** : Nabeul | 2020 – 2022 |
| Baccalauréat Mathématiques | Lycée Nahj El Menzah, Béni Khalled | 2020 |

---

<a id="research-fr"></a>

## 🔬 Recherche doctorale

> **Accélérateurs FPGA économes en énergie pour Transformers quantifiés dans les dispositifs médicaux embarqués**
> Laboratoire de Recherche en Automatique (LARA) · ENIT, Université de Tunis El Manar · 2026 – 2029
> Encadrement : Pr. Hajer Bouzaouache (directrice de thèse) · Dr. Yassine Manai (co-encadrant)

**Contexte.** Les dispositifs médicaux portables (capteurs proche infrarouge, ECG, PPG) produisent en continu des signaux multicanaux dont l'interprétation fiable exige des modèles d'IA de plus en plus expressifs. Les Transformers les traitent bien, mais leur coût en mémoire, en calcul et en énergie renvoie l'inférence vers le cloud, au prix de la latence, de la confidentialité et de la dépendance au réseau. Ces travaux adoptent une approche de **co-conception modèle–matériel** pour exécuter des Transformers quantifiés directement sur des FPGA basse consommation (Artix-7, Zynq).

**Axes de recherche**

- **Quantification et inférence entière** : consciente du matériel, en précision mixte INT8/INT4, avec softmax, GELU et LayerNorm entiers
- **FPGA et accélération de l'IA** : architecture d'attention en flux (attention par tuiles, linéaire ou creuse, élagage des têtes), multiplication matricielle systolique, double tampon mémoire
- **Co-conception matériel-logiciel** : flot PyTorch → Brevitas/ONNX → HLS → bitstream, intégration AXI sur Zynq, validation SIL/PIL/HIL, vérification bit à bit
- **Optimisation de l'énergie et de la latence** : modèle analytique de performances (latence, énergie, LUT/DSP/BRAM) pour une exploration multi-objectif de l'espace de conception
- **Applications d'IA médicale embarquée** : estimation non invasive du glucose à partir de signaux proche infrarouge (SST-Transformer) et classification d'arythmies sur ECG

**Cibles de recherche (proposition de thèse)**

| Métrique | Cible |
|---|---|
| Perte de précision due à la quantification | < 1 % par rapport au modèle en virgule flottante |
| Latence | < 10 ms par fenêtre de signal |
| Puissance | < 500 mW |
| Efficacité énergétique | ≥ 5× (inférences par joule) par rapport à un GPU embarqué de référence |
| Latence face à un microcontrôleur | ≥ 10× plus faible qu'un ARM Cortex-M7 |
| Erreur du modèle analytique | < 10 % par rapport aux mesures |
| Livrable | Flot ouvert PyTorch-bitstream, vérifiable bit à bit |

*Ce sont des cibles de recherche définies dans la proposition de thèse, et non des résultats validés expérimentalement.*

---

<a id="skills-fr"></a>

## 🛠️ Compétences techniques

### Profil technique

| Niveau | Domaines |
|---|---|
| **Expérience pratique** (stages, projet de fin d'études, projets) | C/C++ embarqué et firmware (STM32, ESP32) · FreeRTOS et systèmes temps réel · Linux embarqué (STM32MP157-DK2, BeagleBone Black) · IA embarquée : CNN1D, ONNX Runtime, quantification INT8 post-entraînement sous Linux embarqué · IoT (Azure IoT Hub, maintenance prédictive acoustique) · Traitement du signal et fusion de capteurs · Maintenance prédictive industrielle · ROS2, PX4 et YOLO (stage de recherche) |
| **Projets académiques** | Conception FPGA et VHDL (spécialité SMART) · Module noyau Linux pour la commande de moteur en temps réel (BeagleBone Black) · Systèmes de commande et PID · Modélisation MATLAB/Simulink d'une chaîne de traction électrique (FOC, BMS) |
| **Axes de recherche et apprentissage (doctorat, en cours)** | Architectures Transformer et accélérateurs d'attention · Entraînement conscient de la quantification (Brevitas) et inférence entière · Flots HLS et FPGA (Vitis HLS, hls4ml, FINN) · Co-conception matériel-logiciel, AXI, modélisation analytique de performances · IA médicale embarquée économe en énergie |

### Langages
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![VHDL](https://img.shields.io/badge/VHDL-543978?style=for-the-badge&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-e16737?style=for-the-badge&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-525252?style=for-the-badge&logoColor=white)

### Embarqué & Matériel
![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![STM32MP157](https://img.shields.io/badge/STM32MP157--DK2-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberry-pi&logoColor=white)
![Jetson Nano](https://img.shields.io/badge/Jetson%20Nano-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![BeagleBone](https://img.shields.io/badge/BeagleBone-black?style=for-the-badge&logoColor=white)

### FPGA & Co-conception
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

### IA · ML · DL · Transformers · DSP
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

### Robotique & Cloud
![ROS2](https://img.shields.io/badge/ROS2-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-EF5C2D?style=for-the-badge&logoColor=white)
![Azure IoT](https://img.shields.io/badge/Azure_IoT-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-3C5280?style=for-the-badge&logo=eclipsemosquitto&logoColor=white)

### 🧩 Compétences clés

| Domaine | Compétences |
|---|---|
| **01 · IA / ML / DL** | `Machine Learning` `Deep Learning` `CNN` `RNN / LSTM` `Transformers & mécanismes d'attention` `Transfer Learning` `Quantification (PTQ)` `Optimisation de modèles` `Edge AI` |
| **02 · Systèmes embarqués / FPGA** | `Conception FPGA` `VHDL` `Synthèse de haut niveau (HLS)` `Architectures SoC` `Co-conception matériel-logiciel` `Accélération matérielle` `Linux embarqué` `RTOS` `Systèmes embarqués basse consommation` |
| **03 · Traitement du signal & des données** | `DSP` `Filtrage FIR / IIR` `FFT` `Analyse de séries temporelles` `Prétraitement des données` `Extraction de caractéristiques` `Fusion de capteurs` `Analyse statistique` `Détection d'anomalies` |
| **04 · Optimisation système** | `Calcul temps réel` `Calcul économe en énergie` `Optimisation mémoire & ressources` `Benchmarking de performances` `Edge Computing` |

> 🔭 **Axes de recherche (doctorat, en cours) :** `Entraînement conscient de la quantification (QAT)` `Distillation de connaissances` `Attention linéaire / creuse` `Élagage des têtes d'attention` `Verilog / RTL` `AXI / DMA` `Optimisation PPA` `Architectures BERT / ViT`. Ces sujets sont étudiés dans le cadre de mes travaux de thèse et ne sont pas présentés comme une expérience professionnelle acquise.

---

<a id="projects-fr"></a>

## 💻 Projets

*Ordre chronologique inverse, en utilisant uniquement les dates documentées dans ce profil ou dans les dépôts des projets. Plus de projets et de détails sur mon [site personnel](https://houssemlahmar.github.io/).*

### Projets datés

| Projet | Période | Type | Technologies | Description |
|---|---|---|---|---|
| **[RTOS Sensor Monitoring System](https://github.com/HoussemLahmar/rtos-sensor-monitoring-system)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/rtos-sensor-monitoring-system?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/rtos-sensor-monitoring-system?style=social) | Nov 2026 | Projet personnel, simulation sur hôte | C11, C++17, FreeRTOS (POSIX port), CMake, Unity, GoogleTest, Python, GitHub Actions | Firmware sans matériel pour un nœud de surveillance conditionnelle : 5 tâches périodiques, couche HAL, matériel virtuel C++17 avec injection de défauts, protocole UART protégé par CRC16, tests unitaires, d'intégration et de stress automatisés. Non validé sur MCU. |
| **Diagnostic des défauts PMSM (PFE + mémoire M2 SSD)** | Fév – Août 2026 | Projet de recherche (PFE et mémoire de mastère) | Python, Keras, ONNX, ONNX Runtime, C/C++, Linux embarqué, STM32MP157-DK2, MATLAB, NI cDAQ | Détection ITSC (ML + CNN1D), export ONNX FP32/INT8, inférence C/C++ sous Linux sur STM32MP157-DK2, chaîne capteur de courant → traitement du signal → modèle → diagnostic, validée sur banc d'essai |
| **Suivi de trajectoire de drone** | Juin – Juil 2025 | Projet de stage de recherche (LARA) | ROS2, Gazebo, PX4, YOLO, Jetson Nano | Drone autonome avec détection d'objets embarquée, validé en SITL et HITL |
| **Modélisation & simulation d'un VE à batterie (BEV)** | 2025 – 2026 | Projet académique, simulation | MATLAB/Simulink, PMSM, FOC | Chaîne de traction électrique complète : FOC, freinage régénératif, BMS |
| **Contrôle de drone quadricoptère** | 2025 | Projet académique / personnel | STM32F407, ESP32, FreeRTOS, BLDC, IMU | Contrôleur de vol complet avec manette sans fil ESP32 |

### Projets aux dates non documentées

Regroupés par catégorie technique, sans impliquer de classement chronologique. Les badges d'étoiles et de forks sont dynamiques.

| Projet | Type | Technologies | Description |
|---|---|---|---|
| **[BeagleBone Black Real-Time Motor Control](https://github.com/HoussemLahmar/BeagleBone-Black-Real-Time-DC-Motor-Speed-Control)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/BeagleBone-Black-Real-Time-DC-Motor-Speed-Control?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/BeagleBone-Black-Real-Time-DC-Motor-Speed-Control?style=social) | Projet pratique (matériel) | C, module noyau Linux, Linux temps réel, BeagleBone Black, PWM, ADC, encodeur | Régulation de vitesse en boucle fermée d'un moteur DC sous Linux temps réel embarqué : module noyau personnalisé intégrant le retour ADC, la mesure de l'encodeur, la génération PWM et un correcteur PID. |
| **[Adaptive Real-Time Scheduler](https://github.com/HoussemLahmar/Adaptive-Real-Time-Scheduler)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/Adaptive-Real-Time-Scheduler?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/Adaptive-Real-Time-Scheduler?style=social) | Réimplémentation académique d'un article publié (IEOM 2022), simulation sur hôte | C, GCC | Files de priorité à 3 niveaux avec round-robin, quanta de temps adaptatifs, listes circulaires chaînées, CLI et métriques d'attente/rotation. La fonction de mise en veille (énergie) décrite dans l'article n'est pas encore implémentée. |
| **[STM32 Data Logger](https://github.com/HoussemLahmar/STM32_data_logger)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/STM32_data_logger?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/STM32_data_logger?style=social) | Projet pratique (matériel) | C, STM32 (ADC, UART), Python, pyserial, CSV | Firmware STM32 acquérant des données de capteurs analogiques et les transmettant par UART à un script Python qui les enregistre en CSV et les trace en direct. |
| **[Embedded ML Library](https://github.com/HoussemLahmar/Embedded-ML-Library)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/Embedded-ML-Library?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/Embedded-ML-Library?style=social) | Bibliothèque en développement | C/C++, arithmétique en virgule fixe, ESP32, STM32, PlatformIO, CMake | Entraînement et inférence embarqués pour la régression linéaire, la régression logistique et le SVM linéaire, en virgule fixe et sans allocation dynamique, avec des utilitaires d'E/S capteurs/actionneurs et un exemple IMU sur ESP32. |
| **[PID Controller Simulator](https://github.com/HoussemLahmar/PID-Controller-Simulator)**<br>![Stars](https://img.shields.io/github/stars/HoussemLahmar/PID-Controller-Simulator?style=social) ![Forks](https://img.shields.io/github/forks/HoussemLahmar/PID-Controller-Simulator?style=social) | Outil de simulation | Python, Matplotlib | Simulateur PID modulaire avec modèles de procédé (moteur DC, pendule inversé), injection de perturbations, tracés de réponse et export JSON. |

### Autres projets (liens vers les dépôts à ajouter)

| Projet | Domaine | Technologies |
|---|---|---|
| **Processeur RISC-V** | Architecture matérielle numérique | VHDL, FPGA |
| **Gant myoélectrique connecté** | IA biomédicale embarquée | EMG, C, ESP32, ML |
| **Thermomètre numérique en Rust** | Firmware | Rust, AVR |
| **Framework de traitement du signal temps réel** | Traitement numérique du signal | Python, NumPy, SciPy |
| **Prédiction du risque des astéroïdes proches de la Terre (NASA NEO)** | Apprentissage automatique | Python, scikit-learn |
| **Allocateur mémoire personnalisé** | Programmation système | C, pthread |

*Les dépôts sources de ce dernier groupe ne sont pas encore liés ; seuls le domaine et les technologies sont donc indiqués.*

<a id="contact-fr"></a>

## 📫 Contact

| | |
|---|---|
| 🌐 Site web | [houssemlahmar.github.io](https://houssemlahmar.github.io/) |
| LinkedIn | [houssem-eddine-lahmer](https://www.linkedin.com/in/houssem-eddine-lahmer-681864203/) |
| E-mail ENIT | houssemeddine.lahmar@etudiant-enit.utm.tn |
| Outlook | Houssemeddine.lahmer@outlook.com |
| Gmail | houssemeddinelahmer4@gmail.com |
| GitHub | [HoussemLahmar](https://github.com/HoussemLahmar) |

![Abonnés GitHub](https://img.shields.io/github/followers/HoussemLahmar?style=social) ![Vues du profil](https://komarev.com/ghpvc/?username=HoussemLahmar&color=blueviolet&label=Vues+du+profil&style=flat)

![Statistiques GitHub](https://github-readme-stats.vercel.app/api?username=HoussemLahmar&show_icons=true&hide_border=true) ![Langages principaux](https://github-readme-stats.vercel.app/api/top-langs/?username=HoussemLahmar&layout=compact&hide_border=true)

<div align="right">

[⬆ Retour en haut](#houssem-eddine-lahmar) · [🇬🇧 English version](#english)

</div>
