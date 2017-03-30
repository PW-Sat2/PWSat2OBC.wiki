# Beacon

* **Assumption**: Beacon size must fit to one frame

* **Unknown&ToDo**: _How often do we refresh content of beacon. Problem is at the same time COMM buffer could be not empty and we cant check what is there without sending a frame. In beacon mode this buffer is cleared up what causes possible risk of data loss e.g. buffer filled with experiment`s data (refresh each 30 min)_

## Content

* Uptime - last reset
* Reset counter - meassured from the begginig of mission
* Mission time
* VCC x N - all of them?
* Temperatures x N (without calculations - straight meassurements from indicators)
* Device statuses
  * Sail
  * SADSy
  * 4xAntenna
* Error counters - Fail indicator for each device
  * COMM
  * EPS
  * IMTQ
  * Gyro
  * I2C bus fail indicator
* Experiments info
  * on/off
* Spinning velocity
* Magnetometers
* FLASH free size
* COMM
  * RF - reflected power from TX port
