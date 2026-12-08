<div align="center">

# Houssem-Eddine Lahmar

**Electrical Engineer · MSc. in Signals, Systems and Data (SSD)**

**Embedded Firmware Engineering Enthusiast · Embedded & FPGA · IoT · AI (ML / DL / Transformers)**

**PhD Student in Electrical Engineering – Embedded Systems and Artificial Intelligence**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/houssem-eddine-lahmer-681864203/)
[![ENIT Mail](https://img.shields.io/badge/ENIT_Mail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:houssemeddine.lahmar@etudiant-enit.utm.tn)
[![Outlook](https://img.shields.io/badge/Outlook-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:Houssemeddine.lahmer@outlook.com)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:houssemeddinelahmer4@gmail.com)
[![GitHub](https://img.shields.io/badge/Portfolio-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HoussemLahmar)
![Profile Views](https://komarev.com/ghpvc/?username=HoussemLahmar&color=blueviolet&label=Profile+Views&style=for-the-badge)

**[🇬🇧 English](#english) | [🇫🇷 Français](#francais)**

</div>

---

<a id="english"></a>

# 🇬🇧 English

## 👋 About Me

Electrical Engineer graduated from **ENIT** (**École Nationale d'Ingénieurs de Tunis**, National Engineering School of Tunis), specialized in **SMART** (**Advanced Reconfigurable Real-Time Microelectronic Systems**), and holder of an **MSc. in Signals, Systems and Data (SSD)** from ENIT.

My recent **Final Year Project (PFE)** at **Actia Engineering Services** focused on **Permanent Magnet Synchronous Motor (PMSM) fault diagnosis**, particularly **Inter-Turn Short Circuit (ITSC) detection**, through vibration and current signal fusion combined with **machine learning** techniques. The same topic is also my **M2 SSD research master's thesis**.

My background spans **firmware development**, **embedded and real-time systems**, **IoT architectures**, **signal processing**, **edge AI** (ML, Deep Learning, Transformers, quantization), and **robotics**, with a strong interest in designing **robust, intelligent, and industry-oriented solutions**.

I am currently pursuing a **PhD in Electrical Engineering (Embedded Systems and Artificial Intelligence)** at **LARA – Laboratoire de Recherche en Automatique**, **ENIT, University of Tunis El Manar**, on **energy-efficient FPGA accelerators for quantized Transformers in edge medical devices**.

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
| **PhD in Electrical Engineering** – Embedded Systems and Artificial Intelligence (LARA – Laboratoire de Recherche en Automatique) | **ENIT**, University of Tunis El Manar | 2026 – Present |
| MP Preparatory Classes (Math-Physics) | **IPEIN**: Nabeul | 2020 – 2022 |
| Mathematics Baccalaureate | Lycée Nahj El Menzah, Béni Khalled | 2020 |

---

## 🔬 Doctoral Research

> **Energy-Efficient FPGA Accelerators for Quantized Transformers in Edge Medical Devices**
> LARA – Laboratoire de Recherche en Automatique · ENIT, University of Tunis El Manar · 2026 – Present

Wearable medical devices (near-infrared sensors, ECG, PPG) continuously produce multichannel signals whose reliable interpretation calls for increasingly expressive AI models. Transformers handle these signals well, but their memory, compute and energy costs push inference to the cloud, at the expense of latency, privacy and network dependency. My doctoral work takes a **model–hardware co-design** approach to run quantized Transformers directly on low-power FPGAs (Artix-7, Zynq).

- **Hardware-aware quantization**: mixed INT8/INT4, with integer softmax, GELU and LayerNorm
- **Streaming attention architecture** on FPGA: tiled, linear or sparse attention, attention-head pruning
- **Analytical performance model** (latency, energy, LUT/DSP/BRAM) to drive design-space exploration
- **Open, bit-exact verifiable flow**: PyTorch → Brevitas/ONNX → HLS → bitstream
- **Target applications**: non-invasive glucose estimation from near-infrared signals, and ECG arrhythmia classification

*Ongoing research: the goals above come from my thesis proposal and are not yet results.*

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

### 🧩 Core Competencies

| Domain | Competencies |
|---|---|
| **01 · AI / ML / DL** | `Machine Learning` `Deep Learning` `CNN` `RNN / LSTM` `Transformers & Attention` `Transfer Learning` `Quantization (PTQ)` `Model Optimization` `Edge AI` |
| **02 · Embedded Systems / FPGA** | `FPGA Design` `VHDL` `High-Level Synthesis (HLS)` `SoC Architectures` `Hardware-Software Co-Design` `Hardware Acceleration` `Embedded Linux` `RTOS` `Low-Power Embedded Systems` |
| **03 · Signal & Data Processing** | `DSP` `FIR / IIR Filtering` `FFT` `Time-Series Analysis` `Data Preprocessing` `Feature Extraction` `Sensor Fusion` `Statistical Analysis` `Anomaly Detection` |
| **04 · System Optimization** | `Real-Time Computing` `Energy-Efficient Computing` `Memory & Resource Optimization` `Performance Benchmarking` `Edge Computing` |

> 🔭 **Research focus (PhD, in progress):** `Quantization-Aware Training (QAT)` `Knowledge Distillation` `Linear / Sparse Attention` `Attention Head Pruning` `Verilog / RTL` `AXI / DMA` `PPA Optimization` `BERT / ViT architectures`. These are topics I am studying within my doctoral research, not yet claimed as professional experience.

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

<div align="right">

[⬆ Back to top](#houssem-eddine-lahmar) · [🇫🇷 Version française](#francais)

</div>

---

<a id="francais"></a>

# 🇫🇷 Français

## 👋 À propos

Ingénieur en génie électrique diplômé de l'**ENIT** (**École Nationale d'Ingénieurs de Tunis**), spécialisé en **SMART** (**Systèmes Microélectroniques Avancés Reconfigurables et Temps Réel**), et titulaire d'un **Mastère en Signaux, Systèmes et Données (SSD)** de l'ENIT.

Mon récent **Projet de Fin d'Études (PFE)** chez **Actia Engineering Services** a porté sur le **diagnostic des défauts des moteurs synchrones à aimants permanents (PMSM)**, en particulier la **détection des courts-circuits inter-spires (ITSC)**, par fusion de signaux de vibration et de courant combinée à des techniques de **machine learning**. Ce même sujet constitue mon **mémoire de Mastère de recherche M2 SSD**.

Mon parcours couvre le **développement de firmware**, les **systèmes embarqués et temps réel**, les **architectures IoT**, le **traitement du signal**, l'**IA embarquée (edge AI)** (ML, Deep Learning, Transformers, quantification) et la **robotique**, avec un fort intérêt pour la conception de **solutions robustes, intelligentes et orientées industrie**.

Je prépare actuellement un **doctorat en Génie Électrique (Systèmes embarqués et intelligence artificielle)** au sein du **LARA – Laboratoire de Recherche en Automatique**, **ENIT, Université de Tunis El Manar**, sur les **accélérateurs FPGA économes en énergie pour Transformers quantifiés dans les dispositifs médicaux embarqués**.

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

## 💼 Expérience

| Période | Poste | Entreprise |
|---|---|---|
| Fév–Août 2026 | **PFE : Maintenance prédictive / Diagnostic des défauts PMSM** | Actia Engineering Services |
| Juin–Juil 2025 | **Stagiaire de recherche : Robotique & Vision** | Laboratoire LARA, ENIT |
| Janv 2025 – Présent | **Formateur** (C/C++, Python, Embarqué, RTOS, LaTeX, Git) | Z Training |
| Sept 2024 – Présent | **Stagiaire IoT : Maintenance prédictive acoustique** | DbSense |
| Juil–Août 2024 | **Stagiaire IoT : Déploiement d'un laboratoire Azure IoT** | C4I Tunisie |
| Fév–Avr 2024 | **Stagiaire Firmware : Gestionnaire d'erreurs FreeRTOS** | Wattnow |
| Juil 2023 | **Stagiaire industriel : Maintenance (GMAO)** | SAFRAN Tunisie |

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

## 🎓 Formation

| Diplôme | Établissement | Années |
|---|---|---|
| Diplôme d'ingénieur en Génie Électrique, spécialité **SMART** (Systèmes Microélectroniques Avancés Reconfigurables et Temps Réel) + **Mastère M2 SSD** (Signaux, Systèmes et Données), mémoire de recherche : diagnostic des défauts ITSC des PMSM, même sujet que le PFE | **ENIT** : École Nationale d'Ingénieurs de Tunis | 2022 – 2026 |
| **Doctorat en Génie Électrique** – Systèmes embarqués et intelligence artificielle (LARA – Laboratoire de Recherche en Automatique) | **ENIT**, Université de Tunis El Manar | 2026 – Présent |
| Classes préparatoires MP (Mathématiques-Physique) | **IPEIN** : Nabeul | 2020 – 2022 |
| Baccalauréat Mathématiques | Lycée Nahj El Menzah, Béni Khalled | 2020 |

---

## 🔬 Recherche doctorale

> **Accélérateurs FPGA économes en énergie pour Transformers quantifiés dans les dispositifs médicaux embarqués**
> LARA – Laboratoire de Recherche en Automatique · ENIT, Université de Tunis El Manar · 2026 – Présent

Les dispositifs médicaux portables (capteurs proche infrarouge, ECG, PPG) produisent en continu des signaux multicanaux dont l'interprétation fiable exige des modèles d'IA de plus en plus expressifs. Les Transformers les traitent bien, mais leur coût en mémoire, en calcul et en énergie renvoie l'inférence vers le cloud, au prix de la latence, de la confidentialité et de la dépendance au réseau. Mes travaux de thèse adoptent une approche de **co-conception modèle–matériel** pour exécuter des Transformers quantifiés directement sur des FPGA basse consommation (Artix-7, Zynq).

- **Quantification consciente du matériel** : précision mixte INT8/INT4, avec softmax, GELU et LayerNorm entiers
- **Architecture d'attention en flux** sur FPGA : attention par tuiles, linéaire ou creuse, élagage des têtes d'attention
- **Modèle analytique de performances** (latence, énergie, LUT/DSP/BRAM) pour guider l'exploration de l'espace de conception
- **Flot ouvert et vérifiable bit à bit** : PyTorch → Brevitas/ONNX → HLS → bitstream
- **Applications visées** : estimation non invasive du glucose par signaux proche infrarouge, et classification d'arythmies sur ECG

*Recherche en cours : les objectifs ci-dessus proviennent de ma proposition de thèse et ne sont pas encore des résultats.*

---

## 🛠️ Compétences techniques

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

## 💻 Projets

### 🔬 Recherche & Académique (2025–2026)

| Projet | Technologies | Description |
|---|---|---|
| **Diagnostic des défauts PMSM (PFE + mémoire M2 SSD)** | Python, Keras, ONNX, ONNX Runtime, C/C++, Linux embarqué, STM32MP157-DK2, MATLAB, NI cDAQ | Détection ITSC (ML + CNN1D), export ONNX FP32/INT8, inférence C/C++ sous Linux sur STM32MP157-DK2, chaîne capteur de courant → traitement du signal → modèle → diagnostic, validée sur banc d'essai |
| **Modélisation & simulation d'un VE à batterie (BEV)** | MATLAB/Simulink, PMSM, FOC | Chaîne de traction électrique complète : FOC, freinage régénératif, BMS |
| **Suivi de trajectoire de drone** | ROS2, Gazebo, PX4, YOLO, Jetson Nano | Drone autonome avec détection d'objets embarquée, validé en SITL et HITL |

### ⚙️ Temps réel & Embarqué (2025)

| Projet | Technologies | Description |
|---|---|---|
| **Contrôle de drone quadricoptère** | STM32F407, ESP32, FreeRTOS, BLDC, IMU | Contrôleur de vol complet avec manette sans fil ESP32 |

<div align="right">

[⬆ Retour en haut](#houssem-eddine-lahmar) · [🇬🇧 English version](#english)

</div>
