# BLDC Motor Control on STM32G431

From GPIO registers to six-step commutation and FOC (Field-Oriented Control)
BLDC motor control firmware built step by step on the STM32G431.

Each experiment documents the circuit analysis, register-level code,
calculations, and logic analyzer measurements.

## Goal

To understand how a robot actuator works by building each layer myself.

## Hardware
- Board: STMicroelectronics B-G431B-ESC1
- Motor: RS2205-2300
- Tools: (사용한 측정 도구 기입)

| Stage | Topic | Actuator layer | Status |
|---|---|---|---|
| 1 | Six-step commutation (GPIO → PWM → dead-time → commutation) | Power stage | 🔄 In progress |
| 2 | FOC (Field-Oriented Control) | Control loop | ⬜ Planned |
| 3 | Current sensing, logging, and protection | Sensing | ⬜ Planned |
| 4 | Closed-loop position control with magnetic encoder | Sensing + control loop | ⬜ Planned |
| 5 | CAN / ROS 2 integration | Communication | ⬜ Planned |

## Photos
![STM32 board](Media/STM32.png)
