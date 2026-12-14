# Autonomous HVAC Inspection and Smart Maintenance System

## Project Overview

An autonomous HVAC inspection system integrating hexapod robotics and multi-modal computer vision to identify and report defects in HVAC duct systems.

The project aims to improve the safety and efficiency of HVAC maintenance by enabling robotic inspection of difficult-to-access duct environments.

## Key Objectives

- Develop an autonomous robotic platform for HVAC duct inspection.
- Detect cracks and corrosion using AI-based computer vision.
- Navigate confined and uneven inspection environments.
- Generate inspection results to support maintenance decisions.

## Hardware Components

- Hiwonder JetHexa Hexapod Robot
- NVIDIA Jetson Nano
- LiDAR Sensor
- Depth Camera
- LED Lighting Module

## Technologies and Tools

- Python
- ROS (Robot Operating System)
- YOLOv8
- OpenCV
- TensorRT
- Computer Vision
- Robotics and Autonomous Navigation

## AI-Based Defect Detection

The computer vision component uses YOLOv8 to identify two HVAC defect categories:

- Cracks
- Corrosion

The development process includes dataset collection, annotation, preprocessing, model training, and evaluation.

## Project Scope

The robot is designed to inspect HVAC duct environments and identify visible defects. It focuses on detection, reporting, and inspection support rather than performing physical repairs.

## Project Status

Graduation project in development at the University of Dubai.

## Future Improvements

- Improve defect detection accuracy and reliability.
- Enhance autonomous navigation and obstacle avoidance.
- Integrate inspection results into a maintenance dashboard.
- Improve real-time robotic inspection capabilities.

## Acknowledgment

Developed as part of the Computer Engineering graduation project at the University of Dubai.

