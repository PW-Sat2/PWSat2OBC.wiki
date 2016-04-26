# Purposes

# Mockups hardware schematic

       ---------          ----------         ----------          ----------
       |       | I2C/SPI  |        |  UART   |        |   USB    |        |
       |  OBC  | <======> |   AVR  | <=====> | FT4232 | <======> |   PC   |
       |       |    ||    |        |         |        |          |        |
       ---------    ||    ----------         ----------          ----------
                    ||
                    vv
               ------------
               |          |
               |  Logic   |
               | Analyzer |
               |          |
               ------------


Hardware parts:
* OBC dev board - EFM32GG990F1024
* AVR microcontroller (e.g. Arduino Mini Pro)
* FT4232H - Serial over USB converter
* [Optional] Logic Analyzer (Saleae etc.)


* [Optional] AVR programmer

# Interfaces
* Mock exposes I2C and SPI interface as slave
* UART is used to communicate with PC 

All interfaces should be exposed twice allowing easy connection of logic analyzer

# Mockups software overview

AVR acts as a catch-all slave device. Relaying on i2c clock-streching is communicates with PC using UART. Software on PC can interpret and prepare response that will be sent back to master device. In case of SPI there are two possible solutions: write dedicated AVR software that will be able to act as specific device or introduce some loop on OBC to ignore bytes not starting with specific preamble (should be possible with gyro). 

Software parts:
* AVR serial-to-i2c converter - written in C
* PC device mocks - written in Python

All software stuff around mockups are located in [device-mock](https://github.com/PW-Sat2/device-mock) repository.

# Benchmarks

* I2C - 6ms per 15 bytes in write-read scenario