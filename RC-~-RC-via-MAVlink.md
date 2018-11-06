## Introduction

MAVLink or Micro Air Vehicle Link is a protocol for communicating with small unmanned vehicles (and between onboard drone components). It is designed as a header-only message marshaling library. MAVLink was first released in early 2009 by Lorenz Meier under LGPL license.

It is used most commonly for communication between a Ground Control Station (GCS) and and unmanned vehicle, and in the inter-communication of the subsystems of the vehicle. It can be used to transmit telemetry data such as the orientation of the UAV, its GPS location, and speed. However due to its bi-directional nature it can also be used to command the UAV in terms of uploading mission data, change flight-modes, or control the UAV.

## History
Since its launch in 2009 MAVLink has become a de-facto standard used in UAV airospace and robotics applications.
It has been deployed in a number of versions:

* MAVLink v1.0: Widely adopted around 2013. Still used by a number of legacy peripherals.
* MAVLink 2.0: Current/recommended major version. Adopted by major users early 2017.
    
The MAVLink 2.0 C/C++ and Python libraries are backwards compatible with MAVLink 1.0 (support both protocols).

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

    `CTS_PROTECTION=auto`

5.  Unplug your regular RC-Receiver from PixHawk and(!) cut power 
6.  Connect your AirPi serial to Telem1 of your PixHawk (you may also use Telem2, following settings need to modified accordingly) 
    ![EZ-WifiBroadcast_PixHawk_Pinout_sm.jpg](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_RC%20via%20MAVlink/EZ-WifiBroadcast_PixHawk_Pinout_sm.jpg)
7.  Connect to your PixHawk via Mission Planner (USB) and open the Full-Parameter-Tree. Configure the following Parameters:  
    `SERIAL1_BAUD=57`  
    `SERIAL1_PROTOCOL=1` (for EZ-WifiBroacast >= v1.6 final choose `=2` for MAVlink 2)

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

8.  Save the parameters and power off your Pixhawk (also cut USB connection to PC as it powers your PixHawk as well)

9.  Now power everything up again: Pixhawk + AirPi and your GroundPi

10.  Once up and running connect your Taranis via USB to the GroundPi
     
     You will notice a small "USB icon" showing on the Taranis Display. It is now in USB-Joystick Mode / Depending on 
     your OpenTX version it might even prompt you to choose the mode) 

     ![Taranis USB Icon](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_RC%20via%20MAVlink/TaranisUSB_Joystick.JPG)

11. Connect your PixHawk via USB to PC and connect via Mission Planner
12. Go the the RC-Calibration dialog and happily see the RC Channels moving :-)
13. Perform the RC-Calibration
14. Check Failsafe Settings 
 
    Arm ArduCopter **- remove Props first!! -** and throttle up. This is essential since FailSafe won't kick-in when not 
    in flight. Test both scenarios:
    1. **Unplug USB-JoyStick  --> FailSafe should be initiated**

    2. **Power-Off GroundPi   --> FailSafe should be initiated**

15. Go Flying and have fun!




