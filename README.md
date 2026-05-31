<div align="center">

# 🚗 Finding Lane Lines

### Computer Vision • OpenCV • Autonomous Driving

![Python](https://img.shields.io/badge/Python-Computer%20Vision-blue?style=for-the-badge\&logo=python\&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Image%20Processing-green?style=for-the-badge)
![Autonomous Vehicles](https://img.shields.io/badge/Domain-Self--Driving%20Cars-orange?style=for-the-badge)
![Computer Vision](https://img.shields.io/badge/Focus-Lane%20Detection-red?style=for-the-badge)
![Udacity](https://img.shields.io/badge/Udacity-Self--Driving%20Car%20Engineer-blueviolet?style=for-the-badge)

</div>

---

<img src="examples/laneLines_thirdPass.jpg" width="480" alt="Lane Detection Example"/>

---

## Overview

One of the most fundamental perception tasks in autonomous driving is identifying lane boundaries.

In this project, I developed a computer vision pipeline capable of detecting lane lines from road images and video streams using classical image-processing techniques implemented with OpenCV.

The project was completed as part of the **Udacity Self-Driving Car Engineer Nanodegree**, where students progressively build the perception, localization, planning, and control components required for autonomous vehicles.

---

## Skills Demonstrated

### Computer Vision

* Color space filtering
* Region of interest masking
* Edge detection
* Hough Transform line detection
* Geometric lane estimation

### Python & OpenCV

* Image processing pipelines
* Video frame processing
* Visualization and debugging
* Numerical computation

### Autonomous Driving Concepts

* Lane boundary detection
* Road perception
* Feature extraction
* Real-time image analysis

---

## Detection Pipeline

The lane detection workflow consists of:

```text
Input Image
      ↓
Color Selection
      ↓
Grayscale Conversion
      ↓
Gaussian Blur
      ↓
Canny Edge Detection
      ↓
Region of Interest Mask
      ↓
Hough Line Transform
      ↓
Lane Extrapolation
      ↓
Output Frame
```

The final result overlays the detected lane lines onto the original image or video frame.

---

## Results

The pipeline was successfully applied to:

* Static road images
* Road video sequences
* Different lane geometries
* Variable lighting conditions

Example output:

<img src="examples/laneLines_thirdPass.jpg" width="480" alt="Lane Detection Example"/>

---

## Project Files

| File               | Description                                  |
| ------------------ | -------------------------------------------- |
| P1.ipynb           | Main project notebook                        |
| report.pdf         | Original project report submitted to Udacity |
| test_videos_output | Processed output videos                      |
| examples           | Example images and intermediate results      |

---

## Looking Back

This project was originally completed in 2019 during the Self-Driving Car Engineer Nanodegree.

At the time, lane detection was implemented using classical computer vision techniques:

* Canny edge detection
* Hough transforms
* Geometric filtering

Modern autonomous driving systems increasingly rely on:

* Deep neural networks
* Semantic segmentation
* Multi-camera perception
* Sensor fusion

Nevertheless, classical approaches remain valuable for understanding the foundations of machine perception and explainable vision pipelines.

---

## Original Report

This repository preserves the original project report submitted during the Nanodegree.

The report documents:

* development iterations
* design decisions
* identified shortcomings
* proposed improvements

Including ideas such as segmentation-based approaches that later became standard components of modern perception stacks.

---

## Historical Context

This project forms part of the Udacity Self-Driving Car Engineer Nanodegree portfolio.

Subsequent projects in the program covered:

* Advanced Lane Finding
* Traffic Sign Classification
* Behavioral Cloning
* Extended Kalman Filters
* Localization
* Path Planning
* Vehicle Control

Together these projects provide a practical introduction to the perception and decision-making systems used in autonomous vehicles.

---

## Academic Integrity

This repository is shared for educational and portfolio purposes.

Students are responsible for producing their own work. Reusing or submitting this project as coursework would constitute plagiarism.

Copyright © Sabrina Palis.

