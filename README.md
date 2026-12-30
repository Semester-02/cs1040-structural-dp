# CS1040 — Structural Design Patterns

Java implementations of the seven Gang of Four (GoF) structural design patterns from the **CS1040 — Program Construction** lecture series (Semester 02, Department of Computer Science and Engineering, University of Moratuwa).

## Patterns

| Pattern | Source File | Domain Example |
|---|---|---|
| Adapter | [`RobotCar.java`](RobotCar.java) | Sharp GP2D120 voltage-to-distance sensor wrapper |
| Bridge | [`SmartGreenHouse.java`](SmartGreenHouse.java) | `AgroBot` (`WaterBot`, `FertilizerBot`) decoupled from `SACModule` hardware |
| Composite | [`PlantStatusMonitor.java`](PlantStatusMonitor.java) | Hierarchical plant telemetry tree (`LeafPlant`, `CompositePlant`) |
| Decorator | [`SmartCardPay.java`](SmartCardPay.java) | Smart card authentication with OTP and TFA decorators |
| Facade | [`FaceRecognition.java`](FaceRecognition.java) | Unified `Image` loader over pixel buffers (uses [`image-data.file`](image-data.file)) |
| Flyweight | [`TheSimsGame.java`](TheSimsGame.java) | Shared intrinsic character polygon models via `SimFactory` |
| Proxy | [`RobotWorker.java`](RobotWorker.java) | `SafeRobot` safety-checked proxy for `SixAxisRobot` |

## Overview

```mermaid
flowchart LR
    S[Structural Design Patterns] --> AD["Adapter<br/>RobotCar"]
    S --> BR["Bridge<br/>SmartGreenHouse"]
    S --> CO["Composite<br/>PlantStatusMonitor"]
    S --> DE["Decorator<br/>SmartCardPay"]
    S --> FA["Facade<br/>FaceRecognition"]
    S --> FL["Flyweight<br/>TheSimsGame"]
    S --> PR["Proxy<br/>RobotWorker"]
```

## Build and Run

Requires JDK 17 or later:

```bash
javac -d out *.java
java -cp out RobotCar
```

Replace `RobotCar` with `SmartGreenHouse`, `PlantStatusMonitor`, `SmartCardPay`, `FaceRecognition`, `TheSimsGame`, or `RobotWorker` to run each example.
