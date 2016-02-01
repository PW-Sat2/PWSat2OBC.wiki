# Purposes

# Mockups hardware schematic

       ---------          ----------         ----------          ----------
       |       |    I2C   |        |  UART   |        |   USB    |        |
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

# Mockups software overview

Software parts:
* AVR serial-to-i2c converter - written in C
* PC device mocks - written in Python

All software stuff around mockups are located in [device-mock](https://github.com/PW-Sat2/device-mock) repository.

# Benchmarks

* I2C - 6ms per 15 bytes in write-read scenario