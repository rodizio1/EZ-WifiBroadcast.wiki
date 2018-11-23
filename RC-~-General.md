### NOTES
* only atheros chipsets support RC via EZ-WBC. ([Supported WiFi Adapters](https://github.com/bortek/EZ-WifiBroadcast/wiki/Hardware-~-Supported-WiFi-adapters))
* recommended and tested baud rate for RC is 115200
* CTS protection must be enabled in EZ-WBC settings 

## General Description of RC control via EZ-Wifibroadcast 
WifiBroadcast is cabable of direct control of your model by transmitting your control data alongside the HD-video stream. This potentially means that only a single HF-Link between ground and aircraft is required for all your needs. Essentially there are two ways in which EZ-WBC facilitates RC control, rc via mavlink (ardupilot) or rc via a serial protocol (iNAV, Betaflight, Cleanflight). 

* If you have a flight controller which can be controlled by MAVLink RC_CHANNELS_OVERRIDE messages then that is the recommended solution. Since the RC_CHANNELS_OVERRIDE is an implimentation of the bi-directional MAVLink telemetry protocol both Telemetry and RC can happily co-exist on the very same transmission medium. [RC with Ardupilot](https://github.com/bortek/EZ-WifiBroadcast/wiki/RC-~-RC-with-Ardupilot)

* If your flight controller cannot be controlled by MAVLink RC_CHANNELS_OVERRIDE messages you can still use EZ-WBC for RC control. You must have a flight controller that accepts one of the following uninverted serial receiver protocols: MSP, SUMD (Graupner/JR), IBUS (FlySky), SRXL / XBUS Mode B (Multiplex). [RC with iNAV](https://github.com/bortek/EZ-WifiBroadcast/wiki/RC-~-RC-with-iNav)

If you meet any of these requirements you can eliminate your old radio receiver. As described in this wiki you will configure software and hardware and then plug-in a supported usb joystick (or transmitter) into the GroundPi. The inputs will be sent to the AirPi and forwarded on to your flight controller.
