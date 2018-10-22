## Displaying the video stream via _**Mission Planner**_

Connect your device either via USB Tethering, Wifi-Hotspot or Ethernet-Hotspot to the GroundPi.

## Windows:
### Introduction
Mission Planner is a Ground Control Station (GCS) for all types of vehicles based upon the [ArduPilot](http://ardupilot.org/) open source autopilot system, e.g. [ArduPlane](http://ardupilot.org/plane/index.html), [ArduCopter](http://ardupilot.org/copter/index.html), [ArduRover](http://ardupilot.org/rover/index.html) or newest to the family [ArduSub](https://www.ardusub.com/). It is compatible with Windows only. It can be used as a configuration utility or as a dynamic control supplement for your autonomous vehicle. Here are just a few things you can do with Mission Planner:
  * Flash firmware (the software) into the autopilot board (i.e. Pixhawk series) that controls your vehicle.
  * Setup, configure, and tune your vehicle for optimum performance.
  * Plan, save and load autonomous missions into the autopilot with simple point-and-click way-point entry on Google or other maps.
  * Download and analyze mission logs created by the autopilot.
  * Interface with a PC flight simulator to create a full hardware-in-the-loop UAV simulator.
  * Monitor your vehicle’s status while in operation.
  * Record telemetry logs which contain much more information than the on-board autopilot logs.
  * View and analyze the telemetry logs.
  * Operate your vehicle in FPV (first person view)

### Setting up Mission Planner with EZ-WifiBroadcast.
In order to use Mission Planner in conjunction with EZ-WifiBroadcast it is necessary to forward all telemetry to the PC. In this walk through I will choose to do it the most convenient way, namely using the Wifi-Hotspot feature running off the GroundPi. So let's gets get started.
1. Enable the WiFi-Hotspot on your GroundPi by editing the wifibroadcast_1.txt. Set the following parameters:  
   `TELEMETRY_UPLINK=mavlink`  
   `ENABLE_RC=mavlink`  
   `WIFI_HOTSPOT=Y`
2. Next power on your Air- and GroundPi
3. With your PC connect to the Wifi-Hotspot named "EZ-Wifibroadcast" (password = wifibroadcast)
4. Next open up a Command Prompt (press `Win+R` -> type: `cmd.exe` -> Press `Enter`)
5. Next we are going to find out what the IP of our GrondPi is. Type `ipconfig` -> press `Enter`
   Watch out for the Standardgateway of your Wifi-Connection. It should read something like: `Standardgateway .....: 192.168.2.1` - this is the IP Adress of your GroundPi. Perfect!
6. Now start Mission Planner and choose `TCP`as the method to connect. Hit the `Connect Button` and enter the IP of your GroundPi: `192.168.2.1`. next select the port to connect to (the port does not need to be changed - the default is `5670`)
7. Now here we are. Your Mission Planner should now happily connect to your Flight Controller (FC) through the EZ-WifiBroadcast radio link. Once the initial parameter set has been transferred you can either enjoy your fancy real time telemetry or go ahead and configure your autonomous vehicle.


