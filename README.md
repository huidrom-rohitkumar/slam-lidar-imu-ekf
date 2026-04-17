# LiDAR–IMU Sensor Fusion for SLAM (EKF)

## Overview
This project implements a real-time Simultaneous Localization and Mapping (SLAM) system by fusing LiDAR and IMU data using an Extended Kalman Filter (EKF). The system is designed for navigation in GPS-denied environments.

## Problem Statement
Single sensors (LiDAR or IMU) are insufficient for long-term localization due to drift and noise. The goal is to combine complementary sensor modalities to achieve robust and accurate state estimation.

## Approach
- Designed a multi-stage pipeline:
  - IMU pre-integration (high-frequency motion estimation)
  - LiDAR scan matching (low-frequency correction)
  - EKF-based sensor fusion
- Implemented across:
  - MATLAB (offline simulation and validation)
  - ROS2 (distributed system pipeline)
  - Python (lightweight embedded version)

## Architecture
- Asynchronous sensor streams (IMU ~200 Hz, LiDAR ~10 Hz)
- EKF state estimation with prediction + correction steps
- Modular design for experimentation and deployment

## Results
- Achieved consistent trajectory estimation on benchmark datasets
- Observed drift reduction with sensor fusion compared to standalone methods
- Identified limitations in absence of loop closure

## Key Learnings
- Importance of multi-sensor fusion in CPS systems
- Trade-offs between accuracy and computational constraints
- Failure modes in long-horizon estimation systems

## Future Work
- Integrate loop closure (pose graph optimization)
- Add visual-inertial fusion
- Optimize for real-time embedded deployment

## Status
🚧 Initial README. Code and results will be added incrementally.
