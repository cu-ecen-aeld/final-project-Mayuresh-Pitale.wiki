# Project Overview: Smart Edge Sensor Node with Local Machine Learning Inference

**Project Goals and Motivation**
In modern industrial settings, transmitting continuous, high-frequency machine vibration data to a central cloud server is bandwidth-intensive and introduces significant latency. The goal of this project is to build a localized predictive maintenance edge node. It captures high-frequency vibration data via a custom character driver, passes it through an IPC pipeline, and runs a lightweight Machine Learning Autoencoder locally to detect anomalies. 

**Hardware & Connectivity Diagram**
* Host: Raspberry Pi 4B (Power: 5V/3A via USB-C)
* Sensor: MPU6050 6-DoF IMU Sensor
* I2C Bus: GPIO 2 (SDA), GPIO 3 (SCL)
* Interrupts: GPIO 4 to MPU INT
* Power: 3.3V to VCC, GND to GND

**Target Build System**
The project will use **Buildroot** to generate the custom, minimal Linux root filesystem.

**Selected Hardware Platform**
* **Target:** Raspberry Pi 4B (Supported x86_64 host environment for building).
* **Support Details:** The Raspberry Pi 4B is fully supported by the base Buildroot configurations (`raspberrypi4_64_defconfig`). The device tree will be overlaid to enable the `i2c-bcm2835` hardware bus for the sensor.

**Open Source Projects**
* TensorFlow Lite for Microcontrollers (C++ ML inference engine): https://github.com/tensorflow/tflite-micro
* Buildroot (OS generation): https://github.com/buildroot/buildroot
* Linux Kernel (Custom character driver): https://github.com/torvalds/linux

**Previous Assignment Content**
I do not intend to use previous assignment content. The driver, application, and buildroot configurations will be developed specifically for this final deliverable. 

**Previously Discussed Course Content**
* **Linux Kernel Driver Development:** Building character drivers, utilizing `file_operations` (`.read`, `.open`), and managing memory.
* **Concurrency & Threading:** Utilizing `pthreads` to run concurrent processes.
* **Interrupts and Deferred Work:** Using kernel interrupts mapped to GPIO pins and managing I2C reads via workqueues.

**New Content (Not Yet Discussed)**
* **POSIX Message Queues:** Implementing `mq_open` and `mq_send` for high-speed IPC.
* **Local Machine Learning on the Edge:** Cross-compiling the TensorFlow Lite C++ API within a Buildroot package and executing a `.tflite` flatbuffer.

**Other Course Integration**
I do not intend to use this project with another course. 

**Source Code Organization**
The project will be split across two new public repositories:
* **Build System Repository:** Will hold the Buildroot external tree and defconfigs. (Link to be added)
* **Source Code Repository:** Will hold the kernel character driver and the user-space C++ application. (Link to be added)

**Team Members**
This is a single-member project. 
* **Member:** Mayuresh Rajesh Pitale
* **Role:** Full-stack development (Systems Architecture, Kernel Driver Engineering, and User-Space Application Development).

**Shared Schedule Page**
* **Link to Project Kanban Board:** https://github.com/users/Mayuresh-Pitale/projects/1