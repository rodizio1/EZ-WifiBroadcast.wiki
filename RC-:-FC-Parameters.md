# ArduPilot
## Serial Port Setup
The Pixhawk Flight controler has 2 serialports dedicated to telemetry
* Telem1 (aka Serial1) is for MAVLink communication with flow control support. (high power port up to 1A)
* Telem2 (aka Serial2) is for MAVLink communication with flow control support. 

**Setup via Mission Planner:**

The telemetry ports can be configured through Mission Planner (GCS) by setting the parameters listed below.  
Open the `Config/Tuning` | `Full Parameter Tree` page.
