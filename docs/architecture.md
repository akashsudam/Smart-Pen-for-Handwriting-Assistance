# Smart Pen – System Architecture

## Overview

The Smart Pen architecture consists of three main sections:

1. Motion sensing.
2. Embedded processing and communication.
3. Computer-side handwriting processing.

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Hardware
        A[Pen Movement]
        B[MPU6500 IMU]
        C[ESP32-WROOM-32]
        D[Motion Processing]
        E[Internal Flash]
        F[Bluetooth Classic SPP]

        A --> B
        B --> C
        C --> D
        D --> E
        D --> F
    end

    subgraph Computer
        G[Computer Application]
        H[Stroke Processing]
        I[Digital Handwriting]
        J[Character Matching]
        K[Digital Text]

        F --> G
        G --> H
        H --> I
        H --> J
        J --> K
    end
```

## Architecture Description

**MPU6500:** Captures three-axis acceleration and angular velocity.

**ESP32-WROOM-32:** Acts as the main controller for sensor acquisition and embedded processing.

**Internal Flash:** Provides non-volatile storage for handwriting information.

**Bluetooth Classic SPP:** Provides wireless serial communication between ESP32 and a computer.

**Computer Application:** Processes the received information for digital handwriting representation and character matching.

## Data Flow

Pen Movement → MPU6500 → ESP32 → Motion Processing → Bluetooth Communication → Computer → Digital Handwriting and Character Recognition.

