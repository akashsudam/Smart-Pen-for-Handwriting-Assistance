# Bluetooth Communication

## Communication Overview

The proposed Smart Pen system uses Bluetooth Classic Serial Port Profile (SPP) for wireless data transfer between the ESP32-WROOM-32 and a computer.

## Communication Architecture

```mermaid
sequenceDiagram
    participant IMU as MPU6500
    participant ESP as ESP32
    participant BT as Bluetooth SPP
    participant PC as Computer

    IMU->>ESP: Motion Measurements
    ESP->>ESP: Motion Processing
    ESP->>BT: Digital Stroke Information
    BT->>PC: Wireless Data Transfer
    PC->>PC: Process Stroke Information
    PC->>PC: Render Handwriting
    PC->>PC: Character Matching
```

## Communication Process

1. MPU6500 provides motion measurements.
2. ESP32 acquires and processes the information.
3. Processed stroke information is prepared for transmission.
4. Bluetooth Classic SPP transfers the information.
5. The computer receives and processes the data.
6. Digital handwriting and recognized text can be generated.

## Communication Specifications

| Parameter | Description |
|---|---|
| Controller | ESP32-WROOM-32 |
| Communication | Bluetooth Classic |
| Profile | Serial Port Profile (SPP) |
| Receiver | Computer |
| Data | Handwriting stroke information |
