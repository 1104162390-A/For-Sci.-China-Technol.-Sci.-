# LEGO-inspired Modular Platform for Reconfigurable and Intelligent Soft Electronics

This repository contains the experimental data and supplementary materials for the manuscript submitted to *Science China-Technological Sciences*.

---

## Authors

**Dapeng Wang<sup>a,b,c</sup>, Yahui Li<sup>d</sup>, Mingyuan Wang<sup>a,b,c</sup>, Haozhe Wen<sup>d</sup>, Bingtian Han<sup>a,b,c</sup>, Shiji Yuan<sup>f</sup>, Chuizhou Meng<sup>a,b,c,e*</sup>, Teng Liu<sup>a,b,c*</sup>, Shijie Guo<sup>a,b,c</sup>, Yuanjin Zheng<sup>d*</sup>**

<sup>a</sup> Engineering Research Center of Ministry of Education for Intelligent Rehabilitation Device and Detection Technology, Tianjin, 300401, P. R. China  
<sup>b</sup> Hebei Key Laboratory of Smart Sensing and Human-Robot Interaction, School of Mechanical Engineering, Hebei University of Technology, Tianjin 300401, P. R. China  
<sup>c</sup> School of Mechanical Engineering, Hebei University of Technology, Tianjin 300401, P. R. China  
<sup>d</sup> School of Electrical and Electronic Engineering, Nanyang Technological University, Singapore, 639798, Singapore  
<sup>e</sup> Research Institute of Wearable Electronic Materials & Devices, School of Materials Science & Engineering, Zhejiang Sci-Tech University, Hangzhou 310018, P. R. China  
<sup>f</sup> School of Interdisciplinary Science, Beijing Institute of Technology, Beijing, 100081, P. R. China  

*Dapeng Wang and Yahui Li contributed equally to this work.*

**Corresponding authors:**  
- Chuizhou Meng: mcz@zstu.edu.cn  
- Teng Liu: 2016002@hebut.edu.cn  
- Yuanjin Zheng: YJZHENG@ntu.edu.sg  

Tel.: +86-022-60438188

---

## Abstract

Soft electronics are well-suited for wearable systems due to their ability to conform to the human body. However, most existing designs are built for specific tasks and lack flexibility for reuse or expansion. Here, we develop a modular soft-electronic platform that connects sensing, control, actuation, and power modules through a flexible version of the Controller Area Network (CAN) bus. Each module has a defined function and can be added, removed, or replaced without changing the rest of the system. We apply the platform in two representative scenarios: a static pressure-mapping insole and a dynamic limb-mounted motion recognition system. The insole integrates a 32-channel pressure sensor grid for high-resolution plantar load monitoring during postural tasks. When adhered onto the thigh and/or shank, the system leverages inertial sensing and an onboard Long Short-Term Memory (LSTM)-Convolutional Neural Network (CNN) model to classify seven daily activities with real-time feedback. These demonstrations showcase the platform’s adaptability across static and dynamic use cases, offering a solution toward reconfigurable, intelligent soft electronics for wearable and interactive applications.

**Keywords:** modular soft electronics, CAN bus communication, motion sensing, human activity recognition

---

## Repository Contents

| File Name | Description | Corresponding Figure |
| :--- | :--- | :--- |
| `Raw Experimental Data 1.csv` | Ultimate Tensile Test Data [1mm/s] | Fig. R6a |
| `Raw Experimental Data 2.csv` | Ultimate Tensile Test Data [40mm/s] | Fig. R6b |
| `Raw Experimental Data 3.csv` | Tensile Cyclic Life Test Data [100% stretch rate per cycle] | Fig. R6d |
| `Raw Experimental Data 4.csv` | Tensile Cyclic Life Test Data [50% stretch rate per cycle] | Fig. R6c |
| `Sci. China Technol. Sci. 1.mp4` | Supplementary video demonstration | Fig. R6a, Fig. R6b |
| `Sci. China Technol. Sci. 2.mp4` | Supplementary video demonstration | Fig. R6d |
| `Sci. China Technol. Sci. 3.mp4` | Supplementary video demonstration | Fig. R7 |

---

## Usage

The CSV files contain raw experimental data that can be used to reproduce the results and figures presented in the manuscript. The MP4 files provide visual demonstrations of the platform in action.
