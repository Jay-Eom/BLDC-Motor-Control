# BLDC Motor Control on STM32G431

From GPIO registers to six-step commutation and FOC (Field-Oriented Control)
BLDC motor control firmware built step by step on the STM32G431.

Each experiment documents the circuit analysis, register-level code,
calculations, and logic analyzer measurements.

## Goal

To understand how a robot actuator works by building each layer myself.

## Hardware

| Item | Model | Notes |
|---|---|---|
| Control board | B-G431B-ESC1 | STM32G431CB (Cortex-M4, 170 MHz), L6387 gate drivers, STL180N6F7 MOSFETs |
| Motor | RS2205 2300KV | 12N14P, 3–4S |
| Power supply | MEC1705 | 0–30 V, 0–5 A, CC/CV |
| Logic analyzer | USB logic analyzer | PWM and deadtime verification |
| Encoder | AS5047P | Stage 4: position control |
| CAN transceiver | TBD | Stage 5: CAN integration |

## Roadmap

| Stage | Topic | Actuator layer | Status |
|---|---|---|---|
| 1 | Six-step commutation (GPIO → PWM → deadtime → commutation) | Power | 🔄 In progress |
| 2 | FOC (Field-Oriented Control) | Control | ⬜ Planned |
| 3 | Current sensing, logging, and protection | Sensing | ⬜ Planned |
| 4 | Closed-loop position control with magnetic encoder | Sensing + Control | ⬜ Planned |
| 5 | CAN / ROS 2 integration | Communication | ⬜ Planned |

## Photos
![STM32 board](Media/STM32.png)
