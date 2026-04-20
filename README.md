# 🔥 Analytics for Boiler Efficiency

A structured analytics solution for evaluating boiler performance using **time-series data**, **lag correction**, and **thermodynamic calculations**.

---

## 🚀 Live Demo
👉 https://vkjfetr-bot.github.io/Analytics-for-Boiler-Efficiency/

---

## 📌 Problem Statement

Boiler efficiency calculation from raw plant data is often **incorrect and unstable** due to:

- Time mismatch between coal firing and steam generation
- Improper energy calculations
- Difficulty in computing steam properties from tables

---

## ⚙️ Solution Overview

This project solves these issues using a structured, engineering-based approach.

---

## 1. Coal–Steam Time Mismatch

### 1.1 Problem
- Coal combustion and steam generation are not instantaneous  
- Time delay exists due to combustion and heat transfer  
- Direct comparison leads to incorrect efficiency  

### 1.2 Solution

#### 1.2.1 Lag Identification (Correlation Method)
- Steam data is shifted from lag 0 to N  
- Correlation between coal GCV and steam output is computed  
- Lag with maximum correlation is selected  
- This represents actual combustion delay  

#### 1.2.2 Data Alignment
- Steam data is shifted using identified lag  
- Coal and steam data are aligned correctly  

---

## 2. Incorrect Efficiency Calculation

### 2.1 Problem
- Mismatched energy input/output leads to unstable efficiency  

### 2.2 Solution

#### 2.2.1 Direct Method
- Steam energy = Flow × (h - hf)  
- Coal energy = Coal flow × GCV  
- Efficiency = Output / Input  

#### 2.2.2 Indirect Method (ASME PTC 4)
- Calculates all losses:
  - Flue gas loss  
  - Moisture loss  
  - Unburnt carbon  
  - Radiation loss  
- Efficiency = 100 − Total losses  

---

## 3. Steam Property Calculation

### 3.1 Problem
- Steam tables are not directly usable in real-time systems  

### 3.2 Solution

#### 3.2.1 Library-Based Method
- Uses IAPWS standard  
- Input: Pressure & Temperature  
- Output: Enthalpy  

#### 3.2.2 Curve Fitting
- Regression-based equation  
- Faster for large datasets  

#### 3.2.3 Custom Equation
- Optimized for plant-specific range  

---

## 4. Final Analytics Flow

1. Collect raw plant data (coal, steam, pressure, temperature)  
2. Identify lag using correlation  
3. Shift steam data  
4. Calculate steam enthalpy  
5. Compute efficiency (Direct + Indirect)  
6. Analyze trends and losses  

---

## 📊 Features

- Real-time dashboard UI  
- Lag detection visualization  
- Efficiency trend analysis  
- Heat loss breakdown  
- Steam thermodynamic calculations  

---

## 🛠️ Tech Stack

- HTML  
- CSS  
- JavaScript  
- Chart.js  

---

## 📈 Key Highlight

✔️ Converts raw plant data into **actionable efficiency insights**  
✔️ Aligns data scientifically instead of naive comparison  
✔️ Industry-standard methodology (ASME PTC 4)

---

## 📬 Author

Vratraj Joshi
