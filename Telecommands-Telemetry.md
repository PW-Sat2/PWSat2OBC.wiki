# Telecommands

## Go to Safe Mode
* Parameters: none
* Response: none

Performs on-board commands sequence:
> * Just go to safe mode.

## Request for full telemetry
* Parameters: none
* Response: send full telemetry for enabled subsystems

Satellite sends full telemetry for every enabled subsystem.

## Enable full telemetry
* Parameters: none (or time) [TBC]
* Response: none

For 5 [TBD] minutes satellite sends full telemetry for every enabled subsystem each 10 seconds (TBD).

## Emergency SAIL deployment
* Parameters: none
* Response: none

For safety reasons, this command works only in safe mode.
Satellite only deploys sail without turning on any other subsystems and disables iMTQ.

## Perform SAIL experiment
* Parameters: none
* Response: [see below]

Performs on-board commands sequence:
> * Turn off ADCS' actuators.
> * Turn on all satellite dynamics measurements (gyroscopes + magnetometers (PLD + iMTQ)) for [TBD] seconds and write them to memory.
> * Turn on CAMs and record [TBD] seconds to memory.
> * Start sending dynamics data for [TBD] seconds.
> * Turn on thermal knives.
> * After [TBD] seconds interleave dynamics data with image (50/50% TBC).
> * After [TBD] seconds return to operational mode.

All payload data are stored in memory. Next, the payload data can be downloaded on demand.

## Perform Sunpointing experiment
* Parameters: experiment duration; sampling frequency
* Response: ACK

Performs on-board commands sequence:
> * Enable PLD (gyro + mgtm)
> * Start sending full telemetry for TBD seconds
> * Start sunpointing algorithm
> * Disable algorithm

## Detumble
* Parameters: which detumbling (Paweł vs iMTQ)
* Response: none

Performs on-board commands sequence:
> * If sunpointing enabled than disable it
> * Enable detumbling (algorithm depend on parameter)

## Take a photo
* Parameters: which camera, (TBD photo count)
* Response: photo

Performs on-board commands sequence:
> * Turn on CAM (parameter)
> * Take photo and record it to memory
> * Send photo to ground

## Perform full power cycle
* Parameters: none
* Response: none

Performs on-board commands sequence:
> * Disable all subsystems
> * Send command to EPS to perform full power cycle


## SunS experiment
* Parameters: experiment duration; sampling frequency
* Response: ACK

Performs on-board commands sequence:
> * OBC disables ADCS detumbling
> * Start record data: SunS RAW values, SunS ref RAW values (lowest skew & jitter possible), gyroscopes (rate)
> * Experiment stop (data are stored in memory)