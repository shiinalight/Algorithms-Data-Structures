# 📈 Harry Plotter – Lab 1  
Interactive Function Plotter with Zoom, Pan, Extrema & Bar Chart Visualization

This project is an interactive Java Swing application for visualizing mathematical
functions, exploring data, and understanding concepts such as zeros, extrema,
zooming, panning, and bar-chart (or histogram) visualization.

It was developed as part of **Lab 1 – Instrumentation / Plotting Project**.

---

## 🚀 Features

### ✔️ Function Plotting
- Plot **sin(x)**, **cos(x)**, and **0.1x² – 2**
- Add/remove functions dynamically via checkboxes
- Smooth rendering using `Graphics2D` and anti-aliasing
- Adjustable sampling resolution for more accurate plots

### ✔️ Zoom & Pan
- **Mouse wheel** → Zoom in/out around cursor  
- **Drag selection** → Box zoom  
- **Arrow keys** → Pan horizontally/vertically  
- **ESC** or Reset button → Go back to original view  

### ✔️ Zero & Extrema Detection
- Automatic detection of:
  - **Zeros** (function crosses x-axis)
  - **Local maxima**
  - **Local minima**
- Highlighted points with colored markers:
  - 🔴 red circles for zeros  
  - 🔵 blue triangles for maxima  
  - 🟢 green triangles for minima  

### ✔️ Load Data File
Load a plain-text `.txt` file containing numerical values.  
Examples:
1
2
3
2
4
