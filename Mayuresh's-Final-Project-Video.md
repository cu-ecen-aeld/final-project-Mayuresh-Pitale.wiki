## Overview
This page provides an overview of **Mayuresh Pitale's** contribution to the **VibraEdge Sentinel** (Smart Edge Sensor Node) project for ECEN 5013. My focus was on the end-to-end integration of the embedded Linux system, kernel-level sensor interfacing, and native C++ inference.

## Video Outline

**Link to Video:** [here](https://drive.google.com/file/d/1a3ioYFN5JV2iKHHggrW1dPj_m5HPAkjq/view?usp=drive_link)

**The video demonstrates:**
* **System Boot & Driver Loading:** Powering on the Raspberry Pi 4 with a custom Buildroot image and inserting the `vibra_sensor.ko` kernel module.
* **I2C Communication:** Using `i2cdetect` to verify the LIS331 accelerometer is active and recognized on the I2C bus at address `0x1c`.
* **Real-time Anomaly Detection:**
    * Launching the `vibra_app` to demonstrate a **Baseline [NORMAL]** state with the motor running smoothly.
    * Physically introducing a vibration/imbalance to trigger a real-time **[ANOMALY DETECTED]** alert via the native C++ Mean Squared Error (MSE) inference engine.

## Challenges

My most difficult challenges when implementing this project were:
* **Buildroot Source Persistence:** Overcoming the "Ghost Binary" issue where Buildroot persistently packaged old Sprint 2 executables from the cache. I resolved this by utilizing `OVERRIDE_SRCDIR` and manual cross-compilation workflows to ensure the latest AI-driven code was correctly deployed to the target.
* **Segment Faults & I2C Wake-up:** Debugging initial application crashes caused by attempting to access a non-existent I2C bus. I learned that a fresh Buildroot flash disables the I2C controller by default, requiring a manual update to `config.txt` (`dtparam=i2c_arm=on`) to enable the hardware pins.
* **Bypassing TensorFlow Lite Dependencies:** Encountering "Missing Library" errors and circular dependencies when trying to run TFLite on a minimal Buildroot image. I successfully refactored the project to use a native C++ Mean Squared Error (MSE) engine, maintaining the "Smart Edge" functionality without the massive overhead of external ML libraries.
* **Kernel-to-User Synchronization:** Debugging application freezes during initialization. This was traced to the sensor starting in "Power-Down" mode, requiring precise I2C register configuration (`i2cset`) to wake the hardware and trigger the interrupts necessary to unblock the driver's `read()` function.
* **Sensor Data Normalization:** Calibrating the MSE math to handle raw 16-bit accelerometer data. The initial model was overly sensitive (Redlining), requiring a shift to custom scaling values to distinguish between electrical noise and true physical motor anomalies.

## Lessons Learned

The most important topics I learned from this project were:
* **The "Sync" Command Importance:** Learning that Linux caches disk writes in RAM. I discovered that failing to run `sync` after a `dd` flash or a `cp` command often left the SD card with corrupted or outdated code, leading to hours of phantom debugging.
* **Advanced Buildroot Management:** Mastering the `dl/` and `output/build/` directory structures to troubleshoot package builds and ensure rapid development cycles in a cross-compiled environment.
* **Cross-Compilation Toolchains:** Gaining experience using the `aarch64-buildroot-linux-gnu-g++` toolchain directly to bypass complex build systems when performing rapid "trial-and-error" calibration of sensor math.
* **Hardware Debugging Tools:** Utilizing `i2ctools` (`i2cget`, `i2cset`, `i2cdetect`) as a vital bridge between high-level software logic and low-level hardware registers.