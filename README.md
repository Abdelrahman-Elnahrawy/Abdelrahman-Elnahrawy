# Abdelrahman Elnahrawy

Embedded software and hardware engineer, Cairo, Egypt. I write bare-metal C and FreeRTOS firmware for ARM Cortex-M and ESP32/ESP8266, and I carry the board from schematic to bench bring-up.

## Selected work

**[Home_Control](https://github.com/Abdelrahman-Elnahrawy/Home_Control)** — home control and monitoring firmware deployed as a 13-node ESP8266/ESP32 fleet publishing over MQTT.
Decision: mutual TLS through BearSSL with certificate fingerprint pinning, plus a captive portal so a node that loses its network recovers itself; OTA images are ECDSA-signed and served over HTTPS.
Proves: 13 nodes on one broker, with no plaintext link anywhere in the path.

**PIC/AVR dispenser firmware** — three dispenser products shipped on PIC and AVR, including RTC/EEPROM handling and an XC8 configuration layer.
Decision: the I2C driver runs in interrupt context instead of blocking, so the control loop keeps executing while the bus clocks.
Proves: a 462-line ISR-driven I2C driver, in products that shipped three times.

**FOC + SVPWM motor drive, Tiva C (Cortex-M4)** — closed-loop field-oriented control with current and position sensing, running on FreeRTOS.
Decision: the control law was validated in MATLAB/Simulink before it touched hardware, so bring-up was about the inverter and not about the maths.
Proves: a 469-net, 2-layer inverter board in KiCad and Eagle, brought up on the bench with a logic analyser and oscilloscope.

## Stack
Firmware: C, ARM Cortex-M0+/M4, FreeRTOS (including a custom EDF scheduler fork with PendSV/SysTick handling and MSP/PSP separation), ESP-IDF, PlatformIO, register-level peripheral work, MQTT/S, TLS, OTA.
Hardware: KiCad, Eagle, schematic capture through board bring-up, logic analyser, oscilloscope, PWM and sensor integration, closed-loop stepper with encoder feedback.
Tooling: Python (PyQt6, 3.5k-line desktop application), Git, GNU Make, Keil, STM32Cube, TivaWare. Yocto and Rust in progress.

## Currently
Available for remote embedded and edge-AI roles since December 2026. Previously Senior Embedded Systems Instructor at AMIT Learning, where I authored a 111-hour IoT diploma covering bare-metal C, Cortex-M drivers, RTOS mechanics, linker scripts and edge security.

Building in the open: an e-paper smart bookmark — SPI display driver and power budget on ESP32, PlatformIO. Learning: TinyML and edge inference on microcontrollers, Rust basics, Yocto. None of these are shipped work yet.

## Contact
[abdelrahman.elnahrawy.eng@gmail.com](mailto:abdelrahman.elnahrawy.eng@gmail.com) · [LinkedIn](https://www.linkedin.com/in/abdelrahman-elnahrawy-eng) · [abdelrahman-elnahrawy.github.io](https://abdelrahman-elnahrawy.github.io)
