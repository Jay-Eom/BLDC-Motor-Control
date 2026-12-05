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

## Experiments

| No. | Experiment | Key point | Status |
|---|---|---|---|
| 01 | [GPIO: HAL vs register](docs/01-gpio-hal-vs-register/) | HAL functions reduce to register writes | 🔄 In progress |
| 02 | [TIM1 PWM generation](docs/02-tim1-pwm-generation/) | PWM frequency and duty from clock settings | ⬜ Planned |
| 03 | [Complementary PWM with deadtime](docs/03-complementary-pwm-deadtime/) | Preventing shoot-through in a half-bridge | ⬜ Planned |
| 04 | [Six-step commutation](docs/04-six-step-commutation/) | Switching sequence that spins the motor | ⬜ Planned |

## Repository structure
```
stm32g4-bldc-control/
├── docs/              # Experiment reports (one folder per experiment)
│   ├── 01-gpio-hal-vs-register/
│   ├── 02-tim1-pwm-generation/
│   ├── 03-complementary-pwm-deadtime/
│   └── 04-six-step-commutation/
├── firmware/          # STM32CubeIDE projects, same numbering as docs/
├── captures/          # Logic analyzer screenshots and data
├── hardware/          # Circuit analysis: gate driver, MOSFET, bootstrap, current sensing
└── troubleshooting/   # Issues found and how they were diagnosed
```

## Tools

| Tool | Purpose |
|---|---|
| STM32CubeMX | Pin and clock configuration, code generation |
| STM32CubeIDE | Editing, building, and debugging firmware |
| Motor Control Workbench (X-CUBE-MCSDK) | Reference project for board pin mapping |
| STM32CubeProgrammer | Flashing and option byte configuration |
| PulseView | Logic analyzer capture and measurement |
