# Mayuresh Pitale Final Project Video

## Overview
This page provides an overview of **Mayuresh Pitale's** contribution to the **VibraEdge Sentinel** (Smart Edge Sensor Node) project for ECEN 5013. My focus was on the end-to-end integration of the embedded Linux system, kernel-level sensor interfacing, and native C++ inference.

## Video Outline

**Link to Video:** [INSERT YOUR GOOGLE DRIVE OR YOUTUBE LINK HERE]

**The video demonstrates:**
* **System Boot & Driver Loading:** Powering on the Raspberry Pi 4 with a custom Buildroot image and inserting the `vibra_sensor.ko` kernel module.
* **I2C Communication:** Using `i2cdetect` to verify the LIS331 accelerometer is active and recognized on the I2C bus at address `0x1c`.
* **Real-time Anomaly Detection:**
    * Launching the `vibra_app` to demonstrate a **Baseline [NORMAL]** state with the motor running smoothly.
    * Physically introducing a vibration/imbalance to trigger a real-time **[ANOMALY DETECTED]** alert via the native C++ Mean Squared Error (MSE) inference engine.

## Challenges

My most difficult challenges when implementing this project were:
* **Buildroot Source Persistence:** Overcoming the "Ghost Binary" issue where Buildroot continued to package old Sprint 2 executables from the cache. I resolved this by utilizing `OVERRIDE_SRCDIR` and manual cross-compilation workflows to ensure the latest AI-driven code was deployed.
* **Interrupt-Driven Data Flow:** Debugging application freezes during initialization. This was traced to the sensor starting in "Power-Down" mode, requiring precise I2C register configuration (`i2cset`) to wake the hardware and trigger the necessary interrupts.
* **Sensor Data Normalization:** Calibrating the MSE math to handle raw 16-bit accelerometer data. The initial model was overly sensitive, requiring a shift to custom scaling values to distinguish between electrical noise and true physical motor anomalies.

## Lessons Learned

The most important topics I learned from this project were:
* **Advanced Buildroot Management:** How to effectively manage custom packages and troubleshoot the `dl/` and `output/build/` directories to ensure rapid development cycles.
* **Kernel-to-User Synchronization:** Implementing a multi-threaded C++ application that safely synchronizes real-time sensor data retrieval from a character device with a high-speed mathematical inference engine.
* **Hardware Debugging Tools:** Utilizing `i2ctools` (`i2cget`, `i2cset`, `i2cdetect`) as a vital bridge between high-level software logic and low-level hardware registers.