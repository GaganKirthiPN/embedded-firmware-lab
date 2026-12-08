# Embedded Firmware Lab

A practical firmware engineering laboratory for microcontroller architecture, bare-metal Embedded C, peripheral drivers, communication interfaces, RTOS concepts, debugging and board bring-up.

**Learning loop:** Read the datasheet â†’ understand the hardware â†’ implement â†’ build â†’ test â†’ measure â†’ debug â†’ document â†’ revise.

## Start here
1. Read [the learning path](docs/LEARNING-PATH.md).
2. Identify your exact board and MCU using [the board record](templates/BOARD-RECORD.md).
3. Use [the experiment template](templates/EXPERIMENT.md) for each hardware activity.
4. Read [hardware safety](docs/HARDWARE-SAFETY.md) before wiring.
5. Track genuine progress in [PROGRESS.md](PROGRESS.md).

## Learning areas
| Area | Focus |
|---|---|
| MCU architecture | Core, memory map, clocks, reset and boot |
| Bare-metal C | Register access, superloop and state machines |
| GPIO, timers, interrupts | Pin configuration, timing and event handling |
| ADC, PWM, watchdog | Sensor acquisition, output control and recovery |
| UART, SPI, I2C | Peripheral drivers and bus behaviour |
| CAN, RS-485, Modbus | Industrial and automotive communication |
| HAL / BSP | Driver layering and board support |
| RTOS | Tasks, queues, synchronization and timing |
| Debugging | GDB, SWD/JTAG, logs and lab instruments |

## Platform strategy
Start with hardware you can reliably access. Your ESP32 experience is useful for GPIO, ADC, PWM and connectivity. Add an STM32 Cortex-M board for deeper register-level, interrupt, timer and HAL practice. Do not assume different MCU variants share pinouts or peripheral capabilities.

## Repository map
- `01-mcu-architecture/` â€” core, memory, clocks, reset and boot.
- `02-bare-metal/` â€” GPIO, timers, interrupts and state machines.
- `03-peripheral-drivers/` â€” ADC, PWM, UART, SPI and I2C.
- `04-communication-protocols/` â€” CAN, RS-485 and Modbus.
- `05-hal-and-bsp/` â€” driver layers and board configuration.
- `06-rtos/` â€” tasks, queues, synchronization and timing.
- `07-debugging/` â€” GDB, SWD/JTAG and instrument notes.
- `08-board-bringup/` â€” first-power-on and validation records.
- `09-mini-projects/` â€” integrated firmware projects.
- `docs/`, `templates/`, `tests/` â€” references and repeatable records.

## Definition of done
A firmware exercise is complete only when the exact target and toolchain are recorded, relevant documentation is cited, code builds, normal and failure cases are tested, hardware observations are recorded where applicable, and limitations are stated. A host simulation is not evidence of a physical hardware test.

## Related repositories
- [Master Roadmap](https://github.com/GaganKirthiPN/embedded-engineering-roadmap)
- [C/C++ Programming Lab](https://github.com/GaganKirthiPN/c-cpp-programming-lab)
- [Engineering Resources](https://github.com/GaganKirthiPN/embedded-systems-resources)
- [Engineering Datasets](https://github.com/GaganKirthiPN/embedded-engineering-datasets)
- [Edge AI / TinyML](https://github.com/GaganKirthiPN/edge-ai-tinyml-lab)
- [Validation & Testing](https://github.com/GaganKirthiPN/embedded-validation-testing-lab)
- [Industry Projects](https://github.com/GaganKirthiPN/embedded-industry-projects)

## Safety and integrity
Check voltage, current limits, polarity, pin absolute-maximum ratings and interface compatibility before wiring. Do not connect mains or high-energy battery systems directly to development boards. Use appropriately rated, isolated and current-limited equipment under qualified supervision. Never invent measurements or claim a test was performed when it was not.
