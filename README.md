# Telemachus DAQ

Custom STM32F401-based flight data acquisition (DAQ) board designed in **KiCad 10** for **Turner Fenton Rocketry (TFRA)**. Built to record high-G acceleration, barometric altitude, inertial/orientation telemetry, GNSS data, and onboard flash logs throughout powered ascent and recovery.

## Schematic Preview

<img alt="Telemachus DAQ Schematic" src="docs/schematic.svg" width="100%" />

## Hardware Overview

- **Microcontroller:** `STM32F401CCU6` (ARM Cortex-M4, UFQFPN-48)
- **Bus Architecture:** Shared 3.3 V I2C bus (`PB6` = `I2C1_SCL`, `PB7` = `I2C1_SDA`) with external `4.7 kΩ` pull-up resistors (`R1`, `R2`), SPI flash (`SPI1` + `FLASH_CS`), GNSS (`J3`), and SWD debug (`J1`)
- **Power Input & Protection:** `2S LiHV` battery input (`J2`, `VBAT_In`, `7.6 V` nominal / `8.7 V` max) with `D2` (`MBR120LSF`), `D3` (`SMF10A`, LCSC `C207254`) TVS surge clamp across `VBAT` and `GND`, and `U7` (`MCP1703AT-3302E/MB`) 3.3 V regulator
- **Target Operating Voltage:** `3.3 V`

### Onboard Sensors & Peripherals

| Designator | Part Number | Function / Sensor Type | Interface / Notes |
| :--- | :--- | :--- | :--- |
| `U2` | **ADXL375BCCZ** | High-G 3-Axis Accelerometer | I2C1 (`I2C1_SCL`, `I2C1_SDA`), `3.3 V` |
| `U3` | **BME690** | Environmental Sensor (Gas, Temp, Humidity, Pressure) | I2C1 (`I2C1_SCL`, `I2C1_SDA`), `3.3 V` |
| `U4` | **LSM6DSV32XTR** | 6-Axis IMU / Accelerometer & Gyroscope | I2C1 (`I2C1_SCL`, `I2C1_SDA`), `3.3 V` |
| `U5` | **BMP585** | High-Precision Barometric Altimeter | I2C1 (`I2C1_SCL`, `I2C1_SDA`), `3.3 V` |
| `U6` | **W25Q128JVSIQ** | Serial NOR Flash Memory | SPI1 (`SPI1_SCK`, `SPI1_COPI`, `SPI1_CIPO`, `FLASH_CS`) |
| `J3` | **GNSS_SAM_M10Q** | GNSS Connector | `GNSS_TX`, `GNSS_RX`, `GNSS_PPS`, `GNSS_RESET`, `+3V3` |
| `J1` | **Conn_ST_STDC14** | SWD Programming & Debug Header | `SWDIO`, `SWCLK`, `NRST`, `+3V3` |

## Project Roadmap

| Version | Milestone | Status | Date Completed |
| :--- | :--- | :--- | :--- |
| **v0.1** | Initial block architecture and sensor selection | Done | 2026-11-15 |
| **v0.2** | Core MCU (`U1`) and sensor IC (`U2`–`U5`) schematic wiring, decoupling capacitors, and I2C bus | Done | 2026-11-19 |
| **v0.3** | Power supply regulation (`+3V3`), surge protection (`D3`), GNSS (`J3`), SWD (`J1`), status LED (`D1`), and SPI flash (`U6`) | Done | 2026-11-25 |
| **v0.4** | PCB component placement, routing, and Design Rule Check (DRC) | Planned | — |
| **v1.0 (Rev A)** | PCB fabrication, assembly, and flight bring-up | Planned | — |

## Repository Structure

- `Components/` — Custom symbols, footprints, and 3D models imported for the project
- `docs/` — Schematic SVG export (`schematic.svg`) and documentation assets
- `telemachus_daq.kicad_pro` — KiCad project configuration and net classes
- `telemachus_daq.kicad_sch` — Main hardware schematic
- `telemachus_daq.kicad_pcb` — PCB layout file
- `.gitignore` — Excludes KiCad local UI state (`*.kicad_prl`), lock files, and `*-backups/` directories

## Credits & Component Libraries

- Schematic symbols, PCB footprints, and 3D models were sourced from **[SnapMagic](https://www.snapmagic.com/)** (formerly SnapEDA) and **[Ultra Librarian](https://www.ultralibrarian.com/)** (via **[STMicroelectronics](https://www.st.com/)**).
- Assembly part sourcing and LCSC component codes referenced via **[JLCPCB](https://jlcpcb.com/)**.
- Built using **[KiCad EDA](https://www.kicad.org/)**.