# Embedded Firmware Learning Path

Learn in sequence and consult the exact reference manual for your selected MCU.

## Stage 1 â€” MCU and hardware foundations
- CPU/core, registers, buses and memory map.
- Flash, SRAM, stack, heap and memory-mapped peripherals.
- Clock tree, reset sources, boot modes and startup sequence.
- GPIO electrical modes, input thresholds and pin multiplexing.
- Datasheet versus reference manual versus board schematic.

**Practice:** Identify your MCU, find its datasheet/reference manual, locate GPIO and clock sections, and document one pin's alternate functions and electrical limits.

## Stage 2 â€” Bare-metal Embedded C
- Fixed-width integer types and register masks.
- `volatile` for observable memory-mapped access, and its limitations.
- Superloop architecture and cooperative state machines.
- Header/source separation, interfaces and error returns.
- Startup code and linker concepts (introductory).

**Practice:** Write a host-side register simulator, then port a simple GPIO example using vendor-documented register definitions.

## Stage 3 â€” GPIO, timers and interrupts
- Input/output configuration, pull-up/down and alternate functions.
- Polling versus interrupts.
- Timer counters, prescalers, auto-reload and compare/capture.
- Interrupt vectors, priorities and ISR constraints.
- Debouncing and event-driven design.

**Practice:** Button-to-LED event, periodic timer event and measured interrupt-response exercise.

## Stage 4 â€” ADC, PWM and watchdog
- ADC resolution, reference voltage, sampling time and quantisation.
- Sensor scaling, calibration and noise.
- PWM frequency, duty cycle and timer channels.
- Watchdog purpose, refresh rules and recovery.
- Low-power modes where supported.

**Practice:** Safely sample a low-voltage sensor, convert raw counts using documented calibration, and drive an appropriate low-voltage load through a correctly rated interface.

## Stage 5 â€” Serial and peripheral buses
- UART framing, baud rate, parity, stop bits and buffering.
- SPI mode, clock polarity/phase, chip select and timing.
- I2C addressing, ACK/NACK, pull-ups and bus recovery.
- DMA concepts and non-blocking driver design.
- Timeouts and error states.

**Practice:** Implement or inspect one interface at a time. Record bus captures when suitable instruments are available.

## Stage 6 â€” CAN and industrial connectivity
- CAN identifiers, arbitration, data frames and error handling.
- RS-485 electrical layer and half/full duplex.
- Modbus RTU framing, addressing, CRC and timing.
- Defensive protocol-parser design.

**Practice:** Begin with host-side frame parsers and simulators before physical transceiver tests.

## Stage 7 â€” HAL, drivers and BSP
- Application, service, driver, HAL and hardware layers.
- Driver APIs, initialisation, read/write and error handling.
- Board pin maps, clock setup and peripheral configuration.
- Vendor HAL versus direct register access.
- Portability, configuration and dependencies.

**Practice:** Document one driver API and test its logic on host where possible; then validate on target hardware.

## Stage 8 â€” RTOS fundamentals
- Tasks/threads, scheduling and priorities.
- Queues, semaphores, mutexes, event flags and software timers.
- ISR-to-task communication.
- Race conditions, deadlocks, priority inversion and stack sizing.
- Latency, jitter and deadline reasoning.

**Practice:** Build sensor-acquisition and telemetry tasks. Measure timing rather than assuming task period equals execution timing.

## Stage 9 â€” Debugging and validation
- Compiler warnings, map files and build configurations.
- GDB breakpoints, stepping, watchpoints and call stacks.
- SWD/JTAG concepts and target connection.
- UART logs, logic analyser and oscilloscope use.
- Fault isolation, reproducible bug reports and regression tests.

**Practice:** Record a real defect, reproduce it, gather evidence, identify root cause, fix it and add a regression test.

## Platform progression
1. Use an accessible ESP32 board for GPIO, timers, ADC, PWM and connectivity.
2. Add an STM32 board to deepen Cortex-M, register-level and vendor-HAL understanding.
3. Compare implementations and document MCU-specific versus portable C elements.

Exact peripheral names, register layouts, pin capabilities and toolchains depend on the selected part and board revision.
