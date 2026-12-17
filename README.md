# Industrial RS485/Modbus RTU Sensor Node

A 4-layer industrial sensor node designed in **Altium Designer**, based on the **STM32F103** microcontroller. The board reads local temperature and humidity data over **I2C** and transmits it over a rugged **RS485 Modbus RTU** bus.

![3D PCB Render](Images/3D PCB.png)

---

## Key Features

- **MCU:** STM32F103C8T6 minimum system with 8MHz HSE crystal, RC reset, BOOT0 pull-down, and 5-pin SWD programming header.
- **Sensor Interface:** SHT40 digital temperature/humidity sensor connected via **I2C2** (`PB10`/`PB11`) with 4.7kΩ pull-up resistors.
- **Industrial Communication:** SP3485 3.3V half-duplex RS485 transceiver connected to **USART1** (`PA9`/`PA10`), with `PA8` controlling DE/RE and a 10kΩ pull-down for default receive mode.
- **Bus Protection:** 120Ω termination resistor, 4.7kΩ fail-safe bias resistors, and bidirectional TVS diodes placed directly at the RS485 connector.
- **Power Architecture:** 5V-to-3.3V AMS1117 LDO with reverse-polarity Schottky diode (`SS54B`), resettable PTC fuse (`MF-MSMF050-2`), and bulk + 100nF decoupling on all power rails.
- **4-Layer Stackup:** `Signal / GND / PWR / Signal` for controlled impedance and low-noise return paths.
- **Mechanical:** 4x unplated M3 mounting holes and labeled silkscreen.

---

## System Architecture

```text
[SHT40 Sensor] --(I2C)--> [STM32F103] --(USART1)--> [SP3485] --(A/B Diff Pair)--> [RS485 Connector]
                              |
                       [SWD Header / Reset]
                              ^
                    [5V Input -> Protection -> AMS1117-3.3]
