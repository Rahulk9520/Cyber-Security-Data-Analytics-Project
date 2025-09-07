# Cyber-Security Data Analytics Project

**Advanced Intrusion Detection Systems for IoT/IIoT using Machine Learning**  
*By Rahul Kumar*

---

## Table of Contents
- [Project Overview](#project-overview)
- [Motivation](#motivation)
- [Datasets](#datasets)
- [Methodology](#methodology)
- [Machine Learning Models](#machine-learning-models)
- [Installation & Requirements](#installation--requirements)
- [Usage](#usage)
- [Directory Structure](#directory-structure)
- [Results & Performance](#results--performance)
- [Key Findings](#key-findings)
- [References](#references)
- [Contact](#contact)

---

## Project Overview

This project implements a comprehensive cyber-security data analytics platform focusing on **Intrusion Detection Systems (IDS)** for IoT and Industrial IoT environments. The system leverages advanced machine learning algorithms to analyze network traffic patterns and detect various cyber-attacks using real-world telemetry data from IoT devices and network infrastructure.

The project demonstrates end-to-end implementation of the **Data Science Lifecycle** including business understanding, data mining, cleaning, exploration, feature engineering, predictive modeling, and data visualization for cybersecurity applications.

---

## Motivation

The rapid proliferation of IoT and IIoT devices has significantly increased the attack surface for cybersecurity threats. Traditional intrusion detection methods are inadequate for IoT environments due to:

- **Limited computational resources** on IoT devices
- **Heterogeneous data sources** from various IoT sensors
- **Lack of realistic datasets** containing both telemetry data and attack scenarios
- **Need for real-time detection** capabilities

This project addresses these challenges by utilizing comprehensive datasets and applying multiple machine learning techniques to build robust intrusion detection models tailored for IoT/IIoT environments.

---

## Datasets

### 1. NSL-KDD Dataset
- **Purpose**: Network intrusion detection benchmarking
- **Features**: 41 attributes including network flow characteristics
- **Classes**: 5 categories (Normal, DoS, Probe, R2L, U2R)
- **Records**: 125,973 training samples, 22,544 test samples

### 2. TON_IoT Telemetry Dataset
- **Source**: UNSW Canberra Cyber Range and IoT Labs
- **Content**: Heterogeneous IoT/IIoT sensor data with telemetry information
- **Features**: 17 attributes from various IoT sensors (thermostat, GPS, weather, modbus, etc.)
- **Records**: 401,119 samples
- **Attack Types**: 9 different cyber-attacks (DoS, DDoS, ransomware, backdoor, injection, XSS, password cracking, MITM, scanning)

---

## Methodology

### Data Science Lifecycle Implementation:

1. **Business Understanding**: Define objectives for cyber-attack detection in IoT environments
2. **Data Mining**: Gather NSL-KDD and TON_IoT datasets
3. **Data Cleaning**: Handle missing values, anomalous data, and inconsistencies
4. **Data Exploration**: Analyze feature distributions and attack patterns
5. **Feature Engineering**: Apply label encoding, normalization, and feature selection
6. **Predictive Modeling**: Implement and evaluate multiple ML algorithms
7. **Data Visualization**: Generate performance metrics and confusion matrices

### Attack Scenarios Covered:
- **Scanning**: Port scanning and reconnaissance attacks
- **DoS/DDoS**: Denial of service attacks targeting IoT devices
- **Ransomware**: Malware that encrypts IoT device data
- **Backdoor**: Unauthorized remote access to IoT systems
- **Injection**: Malicious code injection into IoT applications
- **Cross-Site Scripting (XSS)**: Web-based attacks on IoT interfaces
- **Password Cracking**: Brute force and dictionary attacks
- **Man-in-the-Middle (MITM)**: Interception of IoT communications

---

## Machine Learning Models

### Algorithms Implemented:
1. **Decision Tree**: Fast tree-based classification
2. **Random Forest**: Ensemble method with multiple decision trees
3. **Logistic Regression**: Linear classification approach
4. **Multi-Layer Perceptron (MLP)**: Neural network classifier
5. **K-Nearest Neighbors (KNN)**: Instance-based learning algorithm

### Evaluation Metrics:
- **Accuracy**: Overall correctness of predictions
- **Precision**: Ratio of true positives to predicted positives
- **Recall**: Ratio of true positives to actual positives
- **F1-Score**: Harmonic mean of precision and recall
- **ROC-AUC**: Area under the receiver operating characteristic curve
- **Training/Testing Time**: Model efficiency metrics

---

## Installation & Requirements

**Prerequisites:**
- Python 3.7+
- Jupyter Notebook
- Required libraries: pandas, numpy, scikit-learn, matplotlib, seaborn

**Install dependencies:**
