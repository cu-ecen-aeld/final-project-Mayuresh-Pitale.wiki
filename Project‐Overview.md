![alt](url)# Project Overview: Smart Edge Sensor Node with Local Machine Learning Inference

## 1. Project Goals and Motivation
In modern industrial settings, transmitting continuous, high-frequency machine vibration data to a central cloud server is bandwidth-intensive and introduces significant latency. The goal of this project is to build a localized predictive maintenance edge node. It captures high-frequency vibration data via a custom character driver, passes it through an IPC pipeline, and runs a lightweight Machine Learning Autoencoder locally to detect anomalies. 


## 2. System Architecture Deep Dive
The system is cleanly decoupled into three distinct operational layers:

<img width="661" height="671" alt="AESD" src="https://github.com/user-attachments/assets/c7f8f2e5-7aae-43c7-96e5-59edff734718" />


### Layer A: The Custom Operating System 
* **Configuration:** Built from scratch using Buildroot targeting the `aarch64` architecture.
* **Optimizations:** Stripped down to remove unnecessary daemons, minimizing boot time and maximizing CPU availability for the inference engine. The device tree (`bcm2711-rpi-4-b.dtb`) is patched to explicitly enable the `i2c-bcm2835` hardware bus and expose GPIO pins for hardware interrupts.

### Layer B: Kernel Space
* **Driver:** A custom Linux character device driver (`MPU6050_driver.ko`).
* **Hardware Interface:** Communicates with the MPU6050 over I2C.
* **Interrupt Handling:** To avoid busy-waiting and CPU hogging, the driver registers a hardware IRQ to the sensor's INT pin. When the FIFO buffer is full, the sensor triggers the interrupt. 
* **Deferred Work:** The Top-Half interrupt handler acknowledges the hardware, while a Bottom-Half Workqueue safely executes the I2C reads and copies the raw bytes to a kernel ring buffer.
* **User Interface:** Data is safely exposed to user space via the `/dev/MPU6050_sensor` node using standard `.read` and `.open` file operations.

### Layer C: User Space 
A C/C++ multithreaded application utilizing `pthreads`.
* **Thread 1 (Sensor Reader):** Continuously polls `/dev/MPU6050_sensor`.
* **IPC Pipeline:** Thread 1 formats the data and pushes it into a **POSIX Message Queue** (`mq_open`). 
* **Synchronization:** `pthread_mutex_t` and condition variables ensure that memory is locked during transit and the inference thread sleeps efficiently when the queue is empty.
* **Thread 2 (Inference Engine):** Loads a pre-trained TensorFlow Lite Autoencoder flatbuffer (`.tflite`). It consumes the queue data, computes the Mean Squared Error (MSE) of the vibration wave reconstruction, and flags an anomaly if the MSE crosses a defined threshold.

## 3. Hardware Platform & Schematics

**Selected Hardware Platform**
* **Target:** Raspberry Pi 4B (Supported x86_64 host environment for building).
* **Support Details:** The Raspberry Pi 4B is fully supported by the base Buildroot configurations (`raspberrypi4_64_defconfig`). The device tree will be overlaid to enable the `i2c-bcm2835` hardware bus for the sensor.
* **Target Host:** Raspberry Pi 4B (Broadcom BCM2711, Quad core Cortex-A72). 
* **Sensor:** MPU6050 6-DoF IMU (Accelerometer & Gyroscope).

**Wiring Mapping (RPi 4B to MPU6050):**
| RPi 4B Pin | RPi Function | MPU6050 Pin | Purpose |
| :--- | :--- | :--- | :--- |
| Pin 1 | 3.3V Power | VCC | Powers the sensor logic |
| Pin 6 | Ground | GND | Common ground |
| Pin 3 | GPIO 2 (SDA) | SDA | I2C Data Line |
| Pin 5 | GPIO 3 (SCL) | SCL | I2C Clock Line |
| Pin 7 | GPIO 4 | INT | Triggers Kernel Interrupts |

## 4. Target Build System
The project will use **Buildroot** to generate the custom, minimal Linux root filesystem.

## 5. Open Source Projects
* TensorFlow Lite for Microcontrollers (C++ ML inference engine): https://github.com/tensorflow/tflite-micro
* Buildroot (OS generation): https://github.com/buildroot/buildroot
* Linux Kernel (Custom character driver): https://github.com/torvalds/linux

## 6. Previous Assignment Content
I do not intend to use previous assignment content. The driver, application, and buildroot configurations will be developed specifically for this final deliverable. 

## 7. Previously Discussed Course Content
* **Linux Kernel Driver Development:** Building character drivers, utilizing `file_operations` (`.read`, `.open`), and managing memory.
* **Concurrency & Threading:** Utilizing `pthreads` to run concurrent processes.
* **Interrupts and Deferred Work:** Using kernel interrupts mapped to GPIO pins and managing I2C reads via workqueues.

## 8. New Content
* **POSIX Message Queues:** Implementing `mq_open` and `mq_send` for high-speed IPC.
* **Local Machine Learning on the Edge:** Cross-compiling the TensorFlow Lite C++ API within a Buildroot package and executing a `.tflite` flatbuffer.

## 9. Other Course Integration
I do not intend to use this project with another course. 

## 10. Source Code Organization
The project will be split across two new public repositories:
* **Build System Repository:** Will hold the Buildroot external tree and defconfigs. https://github.com/Mayuresh-Pitale/final-project-edge-node-buildroot
* **Source Code Repository:** Will hold the kernel character driver and the user-space C++ application. https://github.com/cu-ecen-aeld/final-project-Mayuresh-Pitale

## 11. Shared Schedule Page
* **Link to Project Kanban Board:** https://github.com/users/Mayuresh-Pitale/projects/4