# Introduction
This wiki page contains preliminary software ICD of the EPS module. Next, it will be merged with a main documentation of the EPS.

# EPS block diagram
The EPS contains two AVR microcontrollers, which are responsible for:
* MPPT regulation,
* LCLs control,
* Battery charging/discharging control,
* HK recording,
* EPS thermal management.
* ...

Because the EPS module is critical, to communicate with the OBC, the AVR microcontrollers use two independent I2C buses (in slave mode).

# Turn-on sequence
The sequence is performed at every turn-on of the EPS module:
* Battery pack health check. If a voltage at the battery pack is more than 5.00V, this means that the battery is good. Otherwise, the EPS performs an emergency procedure: BATTERY_IS_DEATH.
* ...
* MPPT regulation is turned-on.
* Now LCLs for OBC and COMM are turned-on.

# Sail opening sequence
According to [EPS PDR documentation](https://github.com/PW-Sat2/Documentation/raw/master/eps/pwsat2_b_eps_pdr_2015-08.pdf), 2.1.12.5 chapter, the EPS contains LCLs (Latch-up Current Limiters - it works like controlled, current-protected transistor switches). The LCLs are responsible for to switch-on supply voltages for thermal knives. Thermal knives (resistors) are placed within the Sail subsystem.

LCLs which are responsible for to switch voltages on for the Sail:
* LCL_SAIL_0
* LCL_SAIL_1

The LCLs are redundant. This means that: if the LCL_SAIL_0 or/and the LCL_SAIL_1 are switched on, the Sail subsystem starts deployment sequence.

If the OBC needs to open the Sail, the OBC sends commands sequence to EPS, through I2C bus. Commands sequence for deployment procedure:
* OBC sends a command to EPS: 'LCL_SAIL_0 ON',
* OBC waits 120s (TBC during test campaign),
* OBC sends a command to EPS: 'LCL_SAIL_0 OFF',
* OBC sends a command to EPS: 'LCL_SAIL_1 ON',
* OBC waits 300s (TBC during test campaign),
* OBC sends a command to EPS: 'LCL_SAIL_1 OFF'.

Simultaneously (during deployment sequence) telemetry shall be recorded to a Flash memory. Recorded data during the Sail deployment procedure:
* battery voltage and currents (1 voltage and 2 currents),
* battery temperatures (2 temperatures),
* gyrosope data (3 single-axis gyroscopes, connected through SPI bus, connected directly to OBC),
* EPS board telemetry (voltages, currents, temperatures),
* Video recording.

Gyroscope data and EPS telemetry should be live transmitted to GS. The live transmission increases probability to receive gyroscope data (gyroscope data are useful for DT team). There is very small probability to receive any data during a next communication session but we have to try it (we have to receive recorded video).