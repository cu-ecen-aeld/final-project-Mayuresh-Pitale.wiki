# Project Overview: Smart Edge Sensor Node with Local Machine Learning Inference

## 1. Project Goals and Motivation
In modern industrial settings, transmitting continuous, high-frequency machine vibration data to a central cloud server is bandwidth-intensive and introduces significant latency. The **Smart Edge Sensor Node with Local Machine Learning Inference** is a localized predictive maintenance edge node. It captures high-frequency vibration data via a custom character driver, processes it through a real-time IPC pipeline, and runs a native C++ Machine Learning Inference engine (Autoencoder math) locally to detect anomalies without cloud dependency.

## 2. System Architecture Deep Dive
The system is decoupled into three distinct operational layers, optimized for the Raspberry Pi 4:

<img width="661" height="671" alt="AESD" src="https://github.com/user-attachments/assets/99b2feac-44af-42fa-8bc4-353c500fab30" />

### Layer A: The Custom Operating System 
* **Configuration:** Built from scratch using **Buildroot** targeting the `aarch64` architecture.
* **Optimizations:** A minimal root filesystem stripped of unnecessary daemons to maximize CPU availability for inference. The `config.txt` was manually tuned to enable the `i2c-arm` hardware bus and map GPIO 4 for hardware interrupts.
* **Deployment:** Utilized `OVERRIDE_SRCDIR` workflows and manual cross-compilation to ensure rapid synchronization between local development and the target hardware.

### Layer B: Kernel Space
* **Driver:** A custom Linux character device driver (`vibra_sensor.ko`).
* **Hardware Interface:** Communicates with the **LIS331 accelerometer** over I2C.
* **Interrupt Handling:** The driver registers a hardware IRQ (IRQ 40) to the sensor's INT1 pin. This ensures the driver only wakes up when the sensor has a new data sample ready, preventing CPU-intensive busy-waiting.
* **User Interface:** Data is exposed to user space via the `/dev/vibra_sensor` node using standard `.read` and `.open` file operations.

### Layer C: User Space 
A high-performance C++ multithreaded application utilizing `pthreads`.
* **Thread 1 (Sensor Reader):** Polls `/dev/vibra_sensor` and captures 3-axis acceleration data.
* **Thread 2 (Inference Engine):** A native C++ implementation of an Autoencoder's reconstruction logic. 
* **Anomaly Logic:** It computes the **Mean Squared Error (MSE)** between the live vibration data and a pre-calibrated baseline. If the MSE crosses a defined threshold (e.g., during a motor imbalance), the system flags a red **[ANOMALY DETECTED]** alert.

## 3. Hardware Platform & Schematics

**Selected Hardware Platform**
* **Target Host:** Raspberry Pi 4B (Broadcom BCM2711).
* **Sensor:** LIS331 (3-Axis High-G Digital Accelerometer).

**Wiring Mapping (RPi 4B to LIS331):**
| RPi 4B Pin | Function | LIS331 Pin | Purpose |
| :--- | :--- | :--- | :--- |
| Pin 1 | 3.3V Power | VCC | Powers the sensor logic |
| Pin 6 | Ground | GND | Common ground |
| Pin 3 | GPIO 2 (SDA) | SDA | I2C Data Line |
| Pin 5 | GPIO 3 (SCL) | SCL | I2C Clock Line |
| Pin 7 | GPIO 4 | INT1 | Triggers Kernel Interrupts |

## 4. Open Source Projects & Toolchains
* **Buildroot:** Used for generating the custom Linux kernel and rootfs.
* **Aarch64-buildroot-linux-gnu-toolchain:** Cross-compiler toolchain used for building the user-space application.
* **I2C-Tools:** Essential for sensor register calibration and hardware "wake-up" commands.

## 5. Implementation Challenges & Evolution
* **From TFLite to Native C++:** Transitioned from external TFLite libraries to a native C++ MSE engine to resolve library dependency conflicts in the minimal Buildroot environment and improve execution speed.
* **Interrupt Debugging:** Resolved a "frozen" application issue by identifying that the LIS331 starts in power-down mode; implemented I2C register initialization to enable hardware interrupts.
* **Build System Caching:** Overcame persistent Buildroot caching issues ("Ghost Binaries") by utilizing manual cross-compilation and `sync` commands to ensure binary integrity on the SD card.

## 6. Student Video Demos
* [[Mayuresh Pitale Final Project Video]]https://github.com/cu-ecen-aeld/final-project-Mayuresh-Pitale/wiki/Mayuresh's-Final-Project-Video