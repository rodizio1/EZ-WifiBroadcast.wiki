## Displaying the video stream via _**Mission Planner**_

Connect your device either via USB Tethering, Wifi-Hotspot or Ethernet-Hotspot to the GroundPi.

## Windows:
### Introduction
Mission Planner is a Ground Control Station (GCS) software for all types of vehicles based upon the [ArduPilot](http://ardupilot.org/) open source autopilot system, e.g. [ArduPlane](http://ardupilot.org/plane/index.html), [ArduCopter](http://ardupilot.org/copter/index.html), [ArduRover](http://ardupilot.org/rover/index.html) or newest to the family [ArduSub](https://www.ardusub.com/). It is compatible with Windows only. It can be used as a configuration utility or as a dynamic control supplement for your autonomous vehicle. Here are just a few things you can do with Mission Planner:
  * Flash firmware (the software) into the autopilot board (i.e. Pixhawk series) that controls your vehicle.
  * Setup, configure, and tune your vehicle for optimum performance.
  * Plan, save and load autonomous missions into the autopilot with simple point-and-click way-point entry on Google or other maps.
  * Download and analyze mission logs created by the autopilot.
  * Interface with a PC flight simulator to create a full hardware-in-the-loop UAV simulator.
  * Monitor your vehicle’s status while in operation.
  * Record telemetry logs which contain much more information than the on-board autopilot logs.
  * View and analyze the telemetry logs.
  * Operate your vehicle in FPV (first person view)

### Setting up bi-directional telemetry with EZ-WifiBroadcast.
In order to use Mission Planner in conjunction with EZ-WifiBroadcast it is necessary to forward all telemetry to the PC. In the course of this walk-through we will choose to do it the most convenient way, namely using the Wifi-Hotspot feature running off the EZ-WifiBroadcast GroundPi. Before we start make sure you have read and followed the section on how to setup [RC via MAVlink](https://github.com/bortek/EZ-WifiBroadcast/wiki/RC-:-RC-via-MAVlink) and setting [FC Parameters](https://github.com/bortek/EZ-WifiBroadcast/wiki/RC-:-FC-Parameters). Those things are prerequisites for the following to work properly.

Now, Let's gets get started:
1. Enable the WiFi-Hotspot on your GroundPi by editing the wifibroadcast_1.txt. Set the following parameters:  
   `TELEMETRY_UPLINK=mavlink`  
   `ENABLE_RC=mavlink`  
   `WIFI_HOTSPOT=Y`
2. Next power on your Air- and GroundPi
3. With your PC connect to the Wifi-Hotspot named "EZ-Wifibroadcast" (password = wifibroadcast)
4. Next open up a Command Prompt (press **Win+R** -> type: `cmd.exe` -> Press **Enter**)
5. Next we are going to find out the IP of our GroundPi. Type `ipconfig` -> press **Ente**r
   Watch out for the Standardgateway of your Wifi.  
   It should read something like: `Standardgateway .....: 192.168.2.1` - Awesome! This is the IP address of your GroundPi. 
6. Let's see if we can Ping that thing. Type `ping 192.168.2.1` -> **Press Enter**. Are you getting a reply? Perfect!
6. Now start Mission Planner and choose `TCP`as the method to connect. Press the **Connect Button** and enter the IP of your GroundPi: `192.168.2.1`. Next select the port to connect to (nothing needs to be changed - the default is `5670`)
7. Now! Here we are! - Your Mission Planner should now happily connect to your Flight Controller (FC) through the EZ-WifiBroadcast radio link. Once the initial parameter set has been transferred you can either enjoy your fancy real time telemetry or go ahead and configure your autonomous vehicle in-style.

### Setting up HD-Video forwarding to Mission Planner Heads Up Display (HUD)

