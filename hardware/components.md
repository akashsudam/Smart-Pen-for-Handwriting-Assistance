# Hardware Components

## 1. ESP32-WROOM-32

The ESP32-WROOM-32 acts as the main controller.

Responsibilities:
- Sensor interfacing.
- Motion data acquisition.
- Embedded processing.
- Bluetooth Classic communication.
- Internal flash storage management.

## 2. MPU6500 IMU Sensor

The MPU6500 is a six-axis inertial measurement unit.

It includes:
- Three-axis accelerometer.
- Three-axis gyroscope.

It provides acceleration and angular velocity measurements used for motion tracking.

## 3. Internal Flash Memory

The ESP32 internal flash provides non-volatile storage for handwriting stroke information.

## 4. Bluetooth Classic

Bluetooth Classic SPP enables wireless serial communication between the ESP32 and a computer.

## Component Summary

| Component | Function |
|---|---|
| ESP32-WROOM-32 | Embedded processing |
| MPU6500 | Motion sensing |
| Internal Flash | Data storage |
| Bluetooth Classic SPP | Wireless communication |
