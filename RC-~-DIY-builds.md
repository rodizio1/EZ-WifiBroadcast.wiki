# Community builds for RC-control systems

## careyer's/sepa's builds

### EZ-WifiBroadcast RC-Control system based on FrSky Taranis X9D
This build was meant as a solution to mount everything that is needed for EZ-WifiBroadcast to the handheld Taranis X9D Transmitter. All hardware is neatly contained in a custom milled aluminum enclose which also acts as a heat sink for the Raspberry's CPU. The system still fits snugly into the Taranis transport case. The stock Taranis battery (NiMh) was replaced with two 25650 LiIon cells. Battery lasts for about 6h non-stop operation.  

**Pros:** compact, robust, no cables, extended battery life  
**Cons:** still external HD-Display / Goggles needed, USB-Port occupied by RPi (no USB-configuration of Taranis anymore),no telemetry on Taranis display (see [issue #125](https://github.com/bortek/EZ-WifiBroadcast/issues/125))

Hardware used:
* FrSky Taranis X9D
* Raspberry Pi3B
* TP-Link TL-WN722N v1.10 (2x)
* [3A UBEC Module Low Ripple Bluesky Mini Switch-Mode DC BEC 5V 12V 2-6S Supply](https://www.banggood.com/3A-UBEC-Module-Low-Ripple-Bluesky-Mini-Switch-Mode-DC-BEC-5V-12V-2-6S-Supply-p-993056.html?rmmds=myorder&ID=49553&cur_warehouse=CN)
* 25650 LiIon Cells (2x)
* lots of small parts (SMA and JST connectors, etc...)

Pictures:  
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_01_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_01_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_02_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_02_sm.JPG)

[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_03_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_03_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_04_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_04_sm.JPG)

[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_05_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_05_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_06_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_06_sm.JPG)

[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_07_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_07_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_08_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_08_sm.JPG)

[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_09_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS1_09_sm.JPG)



### All-In-One (AIO) EZ-WifiBroadcast RC-Control system 
This build was meant to address the Cons of the build above. The idea was to build a dedicated EZ-WifiBroadcast transmitter that would rule all aspects of a modern & sophisticated GCS. Basically it should be an AIO solution that would display the HD-Video right away on an integrated display, show telemetry data in a way the user is used to it and allow for RC-Control over MAVlink. Additionally, it should offer a variety of expansion ports such as HDMI and USB. Also the Micro-SD card should easily be accessible. 
Furthermore, the new experiences in relation to suitable high power WiFi adapters should be taken into account to allow for mind boggling long range flights. Last but not least ergonomics and clean and stylish design were added to the requirements list.

Hardware used: 
* Raspberry Pi3B
* [Raspberry Pi 7" Touchscreen Display](https://www.amazon.com/Raspberry-Pi-7-Touchscreen-Display/dp/B0153R2A9I/ref=sr_1_3?ie=UTF8&qid=1539970662&sr=8-3&keywords=raspberry+pi+7+touchscreen+display&dpID=41k7os7jrdL&preST=_SY300_QL70_&dpSrc=srch)
* Ubiquiti Networks WifiStation EXT
* TP-Link TL-WN722N (v1.10) (2x)
* [GeeekPi Raspberry Pi USB-Joystick controller](https://www.robotshop.com/en/joystick-controller-board-raspberry-pi.html)
* [FrSky X9E Replacement Gimbals](https://de.aliexpress.com/item/FrSky-X9E-Taranis-Spare-Part-Throttle-Gimbal-Replacement-Part/32823582308.html) (2x)
* [Logilink UA0139 4 Port USB 2.0-Hub](https://www.amazon.de/USB-2-0-Hub-Smile-4-Port/dp/B0063UWJ4G)
* [MINI DCDC UBEC BEC 2-6s DC 4.5-24V Step Down Module](https://www.banggood.com/MINI-DCDC-UBEC-BEC-2-6s-DC-4_5-24V-Step-Down-Module-for-FPV-Multicopters-p-1106869.html?rmmds=myorder&cur_warehouse=CN) (2x)
* 25650 LiIon Cells (2x)
* [2S Lipo-Battery-Voltage-Indicator] (https://www.banggood.com/1-5S-Lipo-Battery-Voltage-Display-Indicator-Board-p-1073721.html?rmmds=search&ID=47891&cur_warehouse=CN)
* lots of small parts (SMA and JST connectors, etc...)

Pictures:  
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_02_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_02_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_01_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_01_sm.JPG)

[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_03_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_03_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_07_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_07_sm.JPG)

[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_05_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_05_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_06_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_06_sm.JPG)

[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_04_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_04_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_08_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_08_sm.JPG)

[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_09_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_09_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_10_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_10_sm.JPG)

[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_11_sm.JPG" width=320>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_11_sm.JPG)
[<img src="https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_12_sm.JPG" width=320 height=214>](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_Reliable_Setups/FS2_12_sm.JPG)

***
