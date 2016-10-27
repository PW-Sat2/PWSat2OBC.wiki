# In every mode:
* Counter is counting up to Sail deployment

# Safe mode
Nothing is turned on, except (every other subsystem is diabled by LCL):
* OBC
* EPS
* COMM (RX + beacon) (if battery level is below TBD lower the beacon frequency, if battery level is below TBD turn it off completely)
* iMTQ (internal detumbling mode) (if battery level is below TBD turn it off by sending command)

# Operational Mode
Every subsystem can be turned on by OBC
* COMM is waiting for packets
* COMM is transmitting beacon
* iMTQ is detumbling (Paweł algorithm TBC)
* PLD is enabled, sensors are working
* Saving TM data to internal memory



# State transition
## Oper -> Safe
Every module shoud be equiped in FDIR.
FDIR should check if every sensor is in correct range, if not -> Safe.
Checks for every channel can be disabled via TC.

## Safe -> Oper
On TC.