# What is a Microcontroller?

A **microcontroller** is a compact integrated circuit that functions as a complete computer on a single chip. It is designed to control electronic devices and execute dedicated tasks automatically within embedded systems. Unlike a general-purpose computer, a microcontroller is optimized to run a specific program repeatedly with low power consumption and high reliability.

## Core Components of a Microcontroller

A typical microcontroller integrates three essential components:

### **1. Central Processing Unit (CPU)**
Executes program instructions and performs arithmetic and logical operations.

### **2. Memory**
- **Flash:** Stores the program.
- **RAM:** Holds temporary data during execution.
- **EEPROM:** Retains information even when power is removed (present in many MCUs).

### **3. Input/Output Peripherals (I/O)**
Interfaces that allow communication with external devices such as sensors, motors, displays, communication modules, and actuators.

Common peripherals include:

- Timers  
- Analog-to-Digital Converters (ADC)  
- PWM modules  
- UART  
- SPI  
- I²C  

## Common Examples of Microcontrollers

Some widely used microcontrollers include:

- **ATmega328P** (Arduino Uno)  
- **ESP32**  
- **STM32 family**  
- **PIC**  
- **8051 family**

The choice of microcontroller depends on factors such as processing power, memory capacity, communication interfaces, energy consumption, and application requirements.

## Role of the Microcontroller in a Flight Controller

The microcontroller acts as the **central processing unit** of the drone’s flight controller. It is responsible for collecting sensor data, processing it in real time, and generating precise control signals that keep the aircraft stable and responsive.

---

### Sensor Data Acquisition

The microcontroller continuously reads information from onboard sensors, including:

- [**Accelerometer**](IMU/accelerometer.md) – measures linear acceleration  
- [**Gyroscope**](IMU/gyroscope.md) – measures angular velocity  
- [**Magnetometer**](IMU/magnetometer.md) – determines heading  
- [**Barometer**](barometer.md) – estimates altitude  


This data allows the microcontroller to determine the drone’s **orientation, movement, altitude, and heading**.

---

### Real-Time Processing and Control Algorithms

To maintain stable flight, the microcontroller uses algorithms such as:

- **Sensor fusion** – combines multiple sensor inputs for accurate attitude estimation  
- **PID control (Proportional–Integral–Derivative)** – calculates corrections needed to stabilize the drone  

These calculations must be performed within **milliseconds**, ensuring fast reaction to changes in motion or external disturbances.

---

### Motor Control and Maneuver Execution

After processing sensor data, the microcontroller generates:

- **PWM signals**  
- **Digital control signals**

These are sent to the **Electronic Speed Controllers (ESCs)**, which adjust the speed of each brushless motor.

This enables maneuvers such as:

- Takeoff and landing  
- Hovering  
- Turning  
- Pitch, roll, and yaw  
- Rapid stabilization during turbulence  

---

### Communication and System Management

The microcontroller also manages communication with external modules:

- **GPS**  
- **Radio receiver**  
- **Telemetry systems**  
- **Additional sensors or peripherals**

It can perform safety-related tasks such as:

- Battery voltage monitoring  
- Failsafe activation  
- Return-to-home procedures  
- Autonomous navigation modes  

---

### Real-Time Operation

All tasks must be executed in **real time**, often within microseconds to milliseconds.  
This ensures:

- Stable flight  
- Accurate control  
- Fast response to pilot commands  
- Safe operation under changing conditions  

---

The microcontroller’s ability to integrate sensor data, run control algorithms, and command motors makes it the **core component** of any modern drone flight controller.


## STM32F411CEU6

The microcontroller used in this project is the STM32F411CEU6 is a 32-bit microcontroller developed by STMicroelectronics and based on the ARM Cortex-M4 architecture. It is designed for high-performance embedded applications such as drones, robotics, industrial automation, IoT devices, and real-time control systems.

It operates at a clock frequency of up to 100 MHz and includes 512 KB of Flash memory for program storage and 128 KB of SRAM for data processing. The Cortex-M4 core also features a Floating Point Unit (FPU) and Digital Signal Processing (DSP) instructions, making it well suited for mathematical calculations, sensor data processing, motor control, and digital filtering.

## Main Peripherals of the STM32F411CEU6

The **STM32F411CEU6** includes a wide variety of integrated peripherals that allow it to communicate with external devices, process analog and digital signals, and perform real-time control tasks without requiring additional hardware.

---

### **General-Purpose Input/Output (GPIO)**
Configurable pins used as digital inputs or outputs to interface with switches, LEDs, relays, sensors, and other electronic components.

### **Timers and Counters**
High‑resolution timers used to generate precise delays, measure frequency, create PWM signals, and control motors or servos. Essential for real‑time embedded applications.

### **Analog-to-Digital Converter (ADC)**
Converts analog voltages from sensors into digital values. Commonly used with temperature sensors, potentiometers, current sensors, and battery monitoring.

### **USART/UART**
Provides asynchronous serial communication with GPS modules, Bluetooth modules, computers, and wireless transceivers.

### **SPI (Serial Peripheral Interface)**
High‑speed synchronous communication interface for displays, memory devices, sensors, wireless modules, and other high‑speed peripherals.

### **I²C (Inter-Integrated Circuit)**
Two‑wire communication protocol widely used for sensors, EEPROMs, RTCs, and IMUs such as the MPU6050.

### **USB 2.0 Full-Speed**
Enables direct communication with a computer for programming, debugging, firmware updates, or data transfer.

### **Direct Memory Access (DMA)**
Transfers data between peripherals and memory without continuous CPU intervention, improving efficiency and freeing processing time.

### **Nested Vectored Interrupt Controller (NVIC)**
Handles hardware interrupts with very low latency, allowing immediate responses to sensor updates, communication requests, or timer events.

### **Pulse Width Modulation (PWM)**
Generated by timer peripherals to control brushless motors through ESCs, adjust LED brightness, or position servo motors.

---

Together, these peripherals enable the **STM32F411CEU6** to perform complex embedded applications such as drone flight control, robotics, industrial automation, Internet of Things (IoT) devices, and real‑time data acquisition systems. Its combination of high processing performance and versatile peripherals makes it one of the most popular microcontrollers for advanced embedded designs.


