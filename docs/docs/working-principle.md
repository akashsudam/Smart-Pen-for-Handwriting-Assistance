# Working Principle – Smart Pen

## 1. Motion Detection

The MPU6500 IMU captures the movement of the pen through its accelerometer and gyroscope.

## 2. Sensor Data Acquisition

ESP32-WROOM-32 receives the six-axis sensor measurements.

## 3. Motion Processing

The acquired motion information is processed to prepare digital handwriting stroke information.

## 4. Stroke Data Storage

The generated handwriting information is intended to be stored in ESP32 internal flash memory.

## 5. Bluetooth Communication

Bluetooth Classic SPP provides wireless communication between the ESP32 and a computer.

## 6. Digital Handwriting

The computer-side application processes the received information and represents handwriting digitally.

## 7. Character Recognition

A basic character-matching algorithm compares handwriting patterns against available character representations to identify supported characters.

## Overall Workflow

```text
Pen Movement
     |
 MPU6500
     |
 ESP32
     |
Motion Processing
     |
Stroke Information
     |
Bluetooth SPP
     |
 Computer
     |
Digital Handwriting
     |
Character Matching
     |
Recognized Text
```

## Technical Note

An IMU does not directly measure absolute pen-tip position. Accurate handwriting reconstruction requires additional motion estimation, calibration, filtering and stroke segmentation.
