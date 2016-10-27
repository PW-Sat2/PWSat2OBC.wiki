# Telecommands

## go to safe mode
Parameters: none

Response: none

## request full telemetry
Parameters: none

Response: send full telemetry for enabled subsystems

Satellite sends full telemetry for every enabled subsystem.

## enable full telemetry
Parameters: none (or time) TBC

Response: none

For 5 (TBD) minutes satellite sends full telemetry for every enabled subsystem each 10 seconds (TBD).

## emergency sail deployment
Parameters: none

Response: none

Command works only in safe mode.
Satellite only deploys sail without turning on any other subsystems and disables iMTQ.

## sail experiment
Parameters: none

Response: [see below]

* Turn on all satellite dynamics measurements (gyro + magnetometers (PLD + iMTQ)) for TBD seconds and write them to memory
* Turn on CAMs and record TBD seconds to memory
* Start sending dynamics data for TBD seconds
* Turn on thermal knives
* After TBD seconds interleave dynamics data with image (50/50% TBC)
* After TBD seconds return to operational mode

## SunS experiment
Parameters: none

Response: ???

???

## Sunpointing
Parameters: none

Response: none

* Enable PLD (gyro + mgtm)
* Start sending full telemetry for TBD seconds
* Start sunpointing algorithm
* TBD disabling algorithm

## Detumble
Parameters: which detumbling (Paweł vs iMTQ)

Response: none

* If sunpointing enabled than disable it
* Enable detumbling (algorithm depend on parameter)

## Take photo
Parameters: which camera, (TBD photo count)

Response: photo

* Turn on CAM (parameter)
* Take photo and record it to memory
* Send photo to ground

## Perform power cycle
Parameters: none

Response: none

* Disable all subsystems
* Send command to EPS to perform full power cycle