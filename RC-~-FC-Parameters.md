# ArduPilot
## Setup via Mission Planner

### Serial Port Setup
The Pixhawk Flight controller has 2 serial ports dedicated to telemetry
* `Telem1` (aka Serial1) is for MAVLink communication with flow control support. (high power port up to 1A)
* `Telem2` (aka Serial2) is for MAVLink communication with flow control support. 

The telemetry ports can be configured through Mission Planner (GCS) by setting the parameters listed below.  
Open the `Config/Tuning` | `Full Parameter Tree` page.

Set the baudrate of the respective telemetry port to 57600 baud. For telemetry ports used for MAVLink communication you may select to use MAVLink1 by setting the SERIALx_PROTOCOL to “1” or MAVLink2 by setting SERIALx_PROTOCOL to “2”.

Go ahead and set:  
`SERIAL1_BAUD=57`  
`SERIAL1_PROTOCOL=1` (for EZ-WifiBroacast >= v1.6 final choose `=2` for MAVlink 2)

![ArduPilot_Serial_Config_01.JPG](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_FC%20Parameters/ArduPilot_Serial_Config_01.JPG)

### Stream Rates Setup
Arducopter supports so called "telemetry streaming". You can choose from different subsets of telemetry information and how often you want the Flight Controller (FC) to stream that particular set of data per second (defined in Hz). These parameters are the so called `SRx_Parameters` where x represents the serial port number. In this walk-through we are using `Telem1` (aka Serial1) - hence X=1.

In order not to transmit telemetry data too often over our radio link, we have to select just the necessary data (the right subsets of information) and at the same time find a good compromise on how often this data should be send and thus be updated.
The following parameters have to be found working very reliably:

`SR1_ADSB=5`  
`SR1_EXT_STAT=2`  
`SR1_EXTRA1=4`  
`SR1_EXTRA2=4`  
`SR1_EXTRA3=2`  
`SR1_PARAMS=10`  
`SR1_POSITION=2`  
`SR1_RAW_CTRL=0`  
`SR1_RAW_SENS=2`  
`SR1_RC_CHAN=2`  

![ArduPilot_Serial_Config_02.JPG](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_FC%20Parameters/ArduPilot_Serial_Config_02.JPG)

Now we are finished. After saving the parameters to the FC (Save Parameters Button), power cycle your FC and you should see all your OSD elements happily populated with the correct telemetry informations. Also [RC Control via MAVlink](https://github.com/bortek/EZ-WifiBroadcast/wiki/RC-~-RC-via-MAVlink) should work now!

**Note:** If you want to learn more specific details about SRx_Parameters consult this [comprehensive MAVlink documentation at ardupilot.org](http://ardupilot.org/copter/docs/parameters.html#sr1-parameters). 


