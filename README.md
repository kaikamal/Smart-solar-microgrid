# A Smart Solar Tracking System with IoT Intelligent Control of End-Devices

An Arduino-based solar tracking and islanded microgrid control prototype paired with an Android companion app for monitoring and device control. Designed to manage both critical loads (enclosure heating in sub-zero climates) and shiftable loads using low-cost, off-the-shelf hardware.

## Repository Structure
- `I2C_Controller.ino` — Firmware for the primary Arduino Uno (I2C controller writer) powered by the battery bank; reads the photoresistor, runs the three-input hysteresis control logic, and logs telemetry to microSD.
- `I2C_Client.ino` — Firmware for the secondary Arduino Uno (I2C peripheral receiver) powered via the solar charge controller's load output; receives I2C commands and detects battery discharge cut-offs.
- `app/` — Android companion application (Java, Android Jetpack) for monitoring system state and controlling end-devices.

## System Overview
- **Dual-Line Load Management:** Separates power distribution between a critical demand line (portable 5 V heater) and a shiftable load line (12 V / 10 W LED load) switched via 5 V relays.
- **Three-Input Hysteresis Control:** Switches shiftable loads based on ambient light intensity, a 24-hour direct-sunlight loop counter with adaptive adjustment, and battery discharge cut-off state.
- **Dual-Microcontroller I2C Architecture:** Communicates over I2C (`SDA`, `SCL`, `GND`); because the peripheral Arduino is powered by the solar charge controller's load output, a low-battery disconnect (`10.7 V`) automatically cuts its power and signals the controller without extra voltage-divider power drain.

## Tech Stack & Hardware
- **Languages & Frameworks:** Java, C/C++, Android Jetpack, Arduino Framework
- **Development Tools:** Arduino IDE 2.2.1, Android Studio Giraffe 2022.3.1, Gradle (Kotlin DSL)
- **Hardware & Protocols:** Two Arduino Uno boards (I2C), 100 W 12 V solar panel, PWM solar charge controller, 12 V lead-acid battery bank, photoresistor, 5 V relays, DC-DC step-down converter, microSD module

## Related Publication
- D. Zubov, A. Aljarbouh, A. Kupin, and G. Batayeva, *"PV-driven Smart Islanded Microgrid: Intelligent I2C Arduino-based Demand Energy Management,"* **CEUR Workshop Proceedings**, Vol. 3736 (ICyberPhyS-2024), pp. 180–190, 2024. ([Paper PDF](https://ceur-ws.org/Vol-3736/paper16.pdf))
