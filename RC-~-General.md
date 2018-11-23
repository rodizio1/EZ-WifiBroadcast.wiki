### NOTES
* only atheros chipsets support RC via EZ-WBC. ([Supported WiFi Adapters](https://github.com/bortek/EZ-WifiBroadcast/wiki/Hardware-~-Supported-WiFi-adapters))
* recommended and tested baud rate for RC is 115200
* CTS protection must be enabled in EZ-WBC settings 

## General Description of RC control via EZ-WBC
Essentially there are 2 ways in which EZ-WBC facilitates RC control, rc via mavlink (ardupilot) or rc via a serial protocol (iNAV, Betaflight, Cleanflight). If you have a flight controller which can be controlled by  MAVLink RC_CHANNELS_OVERRIDE messages then that is the recommended solution. Since the RC_CHANNELS_OVERRIDE is an integral part of the bi-directional MAVLink telemetry protocol both Telemetry and RC can happily co-exist on the very same transmission medium. WifiBroadcast sends telemetry alongside the HD-video stream that means that only a single HF-Link between GCS and aircraft is required. 

**One HF-Link for all aspects of modern UAV operations: Video + Telemetry + Control**

* Only single HF-Link (WiFi) required
* weight savings
* cost savings



## Input Devices / Joysticks
In order to allow conveniently controlling the aircraft the user needs some sort of Joystick gimbals to sensitively have control over the aircraft flight maneuvers. For this HID-compatible USB-Joysticks can be used as input device. For the sake of simplicity this input device will referred to as Joystick in the following.
The Joystick simply connects via USB to the GroundPi and gets recognized automatically by the system. All standard HID-compatible joysticks can be used, however we recommend using a decent quality joystick with good quality gimbals and a narrow stick dead-band. Also regular RC-Transmitters with a USB-port (normaly used for flight simulators) can be used.

The following Joysticks are known to work perfectly with EZ-WifiBroadcast:
* FrSky Taranis X9D
* FrSky Taranis X9D+
* FrSky Taranis X9E
* [GeeekPi Raspberry Pi USB-Joystick controller](https://www.robotshop.com/en/joystick-controller-board-raspberry-pi.html) 

