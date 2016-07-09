# Things needed:
## Hardware
* EFM32GG Starter Kit
* Serial Port (for example  FT4232 Mini Module)
* DeviceMock

## Software
* Toolchain (see [[How to build]])
* Python 2

# Connections
* Starter Kit to PC (mini USB cable)
* If using FT4232, make sure required pins are connected (VBUS and VCC, V3V3 and VIO)
* DeviceMock to PC
* PC <-> Starter Kit:
 * RX from serial port to TX on starter kit (pin PD4)
 * TX from serial port to RX on starter kit (pin PD5)
 * RTS from serial port to RST on starter kit
 * GND from serial port to GND on starter kit
* Starter Kit <-> DeviceMock
 * GND
 * I2C bus: SDA (PC4), SCL (PC5)

# Serial ports
Two serial ports are used in integration tests:
 1. Terminal (called `OBC_COM`) used by tests to control behavior of OBC software 
 1. DeviceMock (called `MOCK_COM`) used to simulate all devices that OBC needs to communicate with

> For some reason DeviceMock serial port is not closed between tests which causes next tests to fail. This issue can be workarouned by setting Latency Timer to 1ms (default is 16ms). On Windows this can be done in Device Manager -> USB Serial Port (<MOCK_COM>) -> Properties -> Port Settings -> Advanced -> Set Latency Timer to 1

# Integration tests
Integration tests are written using Python and nosetests. In order to execute, information about serial ports is required which provied by setting `MOCK_COM` and `OBC_COM` environment variables to proper names (like `COM42` on Windows). Some IDEs (like Pycharm) allow to set environment variables per run configuration so it might not be neccessary to set these variables on system level.

Before running integration tests Starter Kit must be programmed with software being tested. 

# Running using CMake
Integration tests can be run using CMake. For simplicity used serial ports can be set as CMake entries:

`cmake -DMOCK_COM=COM42 -DOBC_COM=43 ..\src`

or you can use make `edit_cache`, set ports, configure -> regenerate

After that integration tests can be ran by calling `integration_tests` target is used build system. For Makefiles it will be:

`make integration_test`

That target depends on `pwsat` and `pwsat.flash` targets, so before running tests newest version of software will be built and programmed to Starter Kit.