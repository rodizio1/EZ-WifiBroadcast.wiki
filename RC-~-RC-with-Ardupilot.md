## Fundamentals of RC Control via MAVLink
MAVLink defines certain message types one of which is the so called "[RC_CHANNELS_OVERRIDE](https://mavlink.io/en/messages/common.html#RC_CHANNELS_OVERRIDE)" message type. These messages are used to command the Flight Controller (FC) to ignore all inputs from the regular RC-Receiver (SBUS, SUMD, CPPM...) and instead overwrite the according RC channels with the information that is sent as a payload with the RC_CHANNELS_OVERRIDE messages. Thus this feature can be used to override the RC Transmitter and control the UAV from a GCS but it can also be used as the sole way to fly the drone. There is no need to have a actual (regular RC receiver) connected to the FC.

## Pros and Cons
Since the RC_CHANNELS_OVERRIDE is an integral part of the bi-directional MAVLink telemetry protocol both Telemetry and RC can happily co-exist on the very same transmission medium. WifiBroadcast sends telemetry alongside the HD-video stream that means that only a single HF-Link between GCS and aircraft is required. 

**One HF-Link to rule all aspects of modern UAV operations: Video + Telemetry + Control**

Pros:
* Only single HF-Link (WiFi) required
* weight savings
* cost savings
* reduced complexity (wiring)
* less interference between multiple HF-components
* only 1 UART port on FC occupied for RC+Telemetry
* High bandwidth 
* Ultra low latency

Cons:
* Currently limited to 8Ch (due to legacy MAVLink v1 support only) 

## Input Devices / Joysticks
In order to allow conveniently controlling the aircraft the user needs some sort of Joystick gimbals to sensitively have control over the aircraft flight maneuvers. For this HID-compatible USB-Joysticks can be used as input device. For the sake of simplicity this input device will referred to as Joystick in the following.
The Joystick simply connects via USB to the GroundPi and gets recognized automatically by the system. All standard HID-compatible joysticks can be used, however we recommend using a decent quality joystick with good quality gimbals and a narrow stick dead-band. Also regular RC-Transmitters with a USB-port (normaly used for flight simulators) can be used.

The following Joysticks are known to work perfectly with EZ-WifiBroadcast:
* FrSky Taranis X9D
* FrSky Taranis X9D+
* FrSky Taranis X9E
* [GeeekPi Raspberry Pi USB-Joystick controller](https://www.robotshop.com/en/joystick-controller-board-raspberry-pi.html) 


## Setting up MAVlink RC-Control with ArduPilot
The following walks you trough on how to setup MAVlink RC-Control using a Taranis and ArduCopter (PixHawk)

1.  Duplicate the currently used Model in your Taranis and assign a new name (e.g.: "MyQuad" -> "MyQuad EZ-WBC")
2.  Switch to the new Model "MyQuad EZ-WBC"
3.  Enter the "MODEL SETUP" Screen and turn "`Internal RF Mode=OFF`" and "`External RF Mode=OFF`".

    This deactivates the internal and external RF module to not cause any HF-interference.
    For an external module it is good practice to even remove it physically from the radio. (Some HF-modules do not
    respect the "OFF"-Setting and will transmit HF anyway)

4.  Edit the wifibroadcast-1.txt in the boot partition (both AirPi & GroundPi) and set:

    `TELEMETRY_TRANSMISSION=wbc`

    `TELEMETRY_UPLINK=mavlink`

    `RC=mavlink`

    `CTS_PROTECTION=Y`

5.  Unplug your regular RC-Receiver from PixHawk and(!) cut power 
6.  Connect your AirPi serial to Telem1 of your PixHawk (you may also use Telem2, following settings need to modified accordingly) 
    ![EZ-WifiBroadcast_PixHawk_Pinout_sm.jpg](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_RC_with_Ardupilot/EZ-WifiBroadcast_PixHawk_Pinout_sm.jpg)
7.  Connect to your PixHawk via Mission Planner (USB) and open the Full-Parameter-Tree. Configure the following Parameters as decrsibed [here](https://github.com/bortek/EZ-WifiBroadcast/wiki/RC-%7E-RC-via-MAVlink/_edit#flight-controller-serial-port-setup-via-mission-planner)
8.  Save the parameters and power off your Pixhawk (also cut USB connection to PC as it powers your PixHawk as well)

9.  Now power everything up again: Pixhawk + AirPi and your GroundPi

10.  Once up and running connect your Taranis via USB to the GroundPi
     
     You will notice a small "USB icon" showing on the Taranis Display. It is now in USB-Joystick Mode / Depending on 
     your OpenTX version it might even prompt you to choose the mode) 

     ![Taranis USB Icon](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_RC_with_Ardupilot/TaranisUSB_Joystick.JPG)

11. Connect your PixHawk via USB to PC and connect via Mission Planner
12. Go the the RC-Calibration dialog and happily see the RC Channels moving :-)
13. Perform the RC-Calibration
14. Check Failsafe Settings 
 
    Arm ArduCopter **- remove Props first!! -** and throttle up. This is essential since FailSafe won't kick-in when not 
    in flight. Test both scenarios:
    1. **Unplug USB-JoyStick  --> FailSafe should be initiated**

    2. **Power-Off GroundPi   --> FailSafe should be initiated**

15. Go Flying and have fun!

## Flight Controller Serial Port Setup via Mission Planner
The Pixhawk Flight controller has 2 serial ports dedicated to telemetry
* `Telem1` (aka Serial1) is for MAVLink communication with flow control support. (high power port up to 1A)
* `Telem2` (aka Serial2) is for MAVLink communication with flow control support. 

The telemetry ports can be configured through Mission Planner (GCS) by setting the parameters listed below.  
Open the `Config/Tuning` | `Full Parameter Tree` page.

Set the baudrate of the respective telemetry port to 57600 baud. For telemetry ports used for MAVLink communication you may select to use MAVLink1 by setting the SERIALx_PROTOCOL to “1” or MAVLink2 by setting SERIALx_PROTOCOL to “2”.

Go ahead and set:  
`SERIAL1_BAUD=57`  
`SERIAL1_PROTOCOL=1` (for EZ-WifiBroacast >= v1.6 final choose `=2` for MAVlink 2)

![ArduPilot_Serial_Config_01.JPG](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_RC_with_Ardupilot/ArduPilot_Serial_Config_01.JPG)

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

![ArduPilot_Serial_Config_02.JPG](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_RC_with_Ardupilot/ArduPilot_Serial_Config_02.JPG)

Now we are finished. After saving the parameters to the FC (Save Parameters Button), power cycle your FC and you should see all your OSD elements happily populated with the correct telemetry informations. Also [RC Control via MAVlink](https://github.com/bortek/EZ-WifiBroadcast/wiki/RC-~-RC-via-MAVlink) should work now!

**Note:** If you want to learn more specific details about SRx_Parameters consult this [comprehensive MAVlink documentation at ardupilot.org](http://ardupilot.org/copter/docs/parameters.html#sr1-parameters). 






