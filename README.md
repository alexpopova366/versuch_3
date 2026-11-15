<h1 align="center">Versuch 3</h1>

<p align="center">
  <b>Reading a BMP280 sensor over SPI and printing it over UART, on an STM32F429ZI</b><br>
  Step 3 of a microcontroller lab course, RWTH Aachen University
</p>

<p align="center">
  <img alt="C" src="https://img.shields.io/badge/C-STM32%20HAL-A8B9CC?logo=c&logoColor=white">
  <img alt="STM32F429ZI" src="https://img.shields.io/badge/MCU-STM32F429ZI-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="Level" src="https://img.shields.io/badge/Level-beginner-2EA44F">
</p>

## Overview

A beginner example of the basic STM32 peripherals. Once per second the board reads temperature and
pressure from a Bosch BMP280 over SPI1 and sends the values as text over USART3. The code also contains
first attempts with an I2C LCD and the ADC (commented out in `main.c`).

## How it works

```mermaid
flowchart LR
    bmp[BMP280] -- SPI1 --> mcu[STM32F429ZI] -- "USART3, once per second" --> pc[Serial terminal]
```

- **Driver:** `Core/Src/bmp280.c` with `bmp280_init_default_params`, `bmp280_init`, and `bmp280_read_float`.
- **Output:** temperature and pressure as text.

## Running it

1. Wire the BMP280 to SPI1 (SCK, MISO, MOSI, chip select) and 3.3 V.
2. Open `versuch_3A.ioc` / the project in STM32CubeIDE, build, and flash.
3. Open a serial terminal on the ST-LINK port.

```
versuch_3/
├── Core/Src/main.c, bmp280.c
├── Core/Inc/bmp280.h
├── Drivers/        STM32 HAL and CMSIS
└── versuch_3A.ioc  STM32CubeMX configuration
```

## Author

**Aleksandra Popova**, RWTH Aachen University.
