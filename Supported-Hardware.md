## Supported Raspberry PIs

EZ-WiFiBroadcast as of now supports the follwing Pi models:
* Raspberry Pi A+ *
* Raspberry Pi 1B+ *
* Raspberry Pi 2B
* Raspberry Pi Pi3B (**NOT** the new Pi3B+)
* Raspberry Pi Zero *
* Raspberry Pi Zero W *
* Odroid-W (not available anymore ...)

### *Notes 
AirPi: The CPUs are around 75% maxxed out with standard settings (6Mbit bitrate, 8/4/1024 FEC). Two AirPi WiFi dongles and bitrates above about 9Mbit/s (depending on FEC settings etc.) will not be possible.

GroundPi: Raspberry Pi1 and Pi Zero are not supported anymore from version 1.3 on. Use a Pi2 or Pi3.- i.e: **GroundPi needs to be at least a Pi2**


## Supported Cameras
* Raspberry Pi Camera Module V1 ("V1.3" on the PCB)
* Raspberry Pi Camera Module V2 ("V2.1" on the PCB)

For using 3rd party cameras via HDMI please refer to the [HDMI-in cards](https://github.com/bortek/EZ-WifiBroadcast/wiki/AddOns-~-HDMI-in-Cards) Section


Pay attention to the version number of the wifi adapter, manufacturers often use a completely different chipset with a different version number!

## Supported Wifi cards

| Name                     | Dual bands 2.4/5.8 | TX Power | Chip | Diversity | RC |Notes| Available in 2018           |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| CSL 300Mbit              | X   | 30mW   | RT5572 | X  |    | low range on 5g due to stock antenna     |X|
| ALFA AWUS036NHA          |2.4 | 280mW  | AR9271 |    | X  | 2.3ghz capable                           |X|
| ALFA AWUS051NH v2        | X   | 330mW  | RT3572 |    |    | stock antenna 5db gain, pattern too flat ||
| ALFA AWUS052NH v2        | X   | 330mW  | RT3572 | X  |    | stock antenna 5db gain, pattern too flat ||
| ALFA AWUS1900            | X   |    ?    | RTL8814 | X  |    | 4 antennas, support coming soon          |X|
| ALFA AWUS036ACH          | X   |   ?     | RTL8812 | X  |    | 2 antennas, support coming soon          |X|
| ALFA AWUS036AC           | X   |    ?    | RTL8812 | X  |    | 2 antennas, support coming soon          |X|
| Ubiquiti Wifistation     |  2.4   | >800mW | AR9271 |    | X  | 2.3ghz capable                           |?|
| Ubiquiti Wifistation EXT | 2.4    | >800mW | AR9271 |    | X  | 2.3ghz capable                           |?|
| TPLink TL-WN722N V1      |  2.4   | 60mW   | AR9271 |    | X  | 2.3ghz capable                           |X|
| TPLink TL-WDN3200        | X   |        | RT5572 | X  |    |                                          ||
| Rosewill RNX-N600UBE     | X   |        | RT5572 | X  |    |                                          ||
| AW-NU138                 |  2.4   | 50mW   | AR9271 |    | X  | 2.3ghz capable, needs good cooling       |?|
| AW-NU137                 |   2.4  | 70mW   | AR9271 |    | X  | I-PEX antenna connection                 |?|

### **AWUS036NHA**
This adapter will provide around 280mW output power. Ranges of several kilometers have been reported (with directional antennas though).
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=G%2Bnb%2FcnfLEByfpIAnz2OrQ%3D%3D&fcc_id=UQ23668)
* [WikiDevi](https://wikidevi.com/wiki/ALFA_Network_AWUS036NHA)

### **Ubiquit Wifistations**
This adapter is quite large, but seems to have a good quality amp on it. Useable TXPower is not yet determined, but should be slightly higher than the AWUSH036NHA.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=KhauP%2FSwGKHZGHiW1vSYvA%3D%3D&fcc_id=SWX-M2USB)
* [WikiDevi](https://wikidevi.com/wiki/Ubiquiti_Networks_WiFiStation_EXT)

### **TL-WN722N V1**
This adapter will provide around 60mW output power. Range should be roughly around 800-1000m with 2.1dbi stock antennas.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=%2BnZ3HSATHmzb0LSclLcZxA%3D%3D&fcc_id=TE7WN722NV2)
* [WikiDevi](https://wikidevi.com/wiki/TP-LINK_TL-WN722N_v1.x)


_**NOTE:**_ There have been reports that the TL-WN722N V1 seems to be replaced by V2 and V3 versions. These new versions use a completely different chipset and are _not_ compatible. Consider asking the seller for the version, if it says "V2" or "V3" on the back of the dongle it's the wrong chipset!

_**NOTE:**_ The PCB antenna causes packetloss and bad reception under certain circumstances. It is recommended to disconnect the antenna by moving the SMD component like shown in the below picture:
![TP-Link_722N-mod.jpg](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/Hardware_Supported%20WiFi%20adapters/TP-Link_722N-mod.jpg)

### AW-NU138
This adapter is very small, output power about 50mW. The internal antenna can be de-soldered and replaced with an external antenna. Since it's very small it runs quite warm, good cooling is needed.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=ykivyt9MWET01uFkCm0wFQ%3D%3D&fcc_id=TLZ-NU138)
* [WikiDevi](https://wikidevi.com/wiki/AzureWave_AW-NU138)

### AW-NU137
Very similar to the NU138. Reported power is 70mW. I-PEX antenna connector allows for light weight build.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=jytSwagyYGHU0hdXERQMgw%3D%3D&fcc_id=TLZ-NU137)
* [WikiDevi](https://wikidevi.com/wiki/AzureWave_AW-NU137)

### **CSL 300Mbit stick**
This adapter provides around 30mw output power. Range on 5Ghz is not very high, around 200-300m. Stock antennas are not usable on 5Ghz, as they are simple 2.4Ghz 2.1dbi sleeved-dipole antennas.

When used as an Rx dongle, bad blocks can occur when the received signal strength is higher than -20dbm. This can be worked-around by using more than one adapter and pointing antennas in different directions / polarizations.



### **AWUS051NH V2**
This adapter will provide around 330mw output power. Range on 5Ghz is around 800-1000m. Stock antenna is not recommended because they have 5dbi gain, which will give a too-flat radiation pattern.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=Zt%2FSNy554HdjzOSrRCsXWA%3D%3D&fcc_id=UQ205)
* [WikiDevi](https://wikidevi.com/wiki/ALFA_Network_AWUS051NH_v2)


### **AWUS052NH**
This adapter will provide around 330mw output power. This is the same adapter as the 051NH, but with two TX chains. Stock antennas are not recommended because they have 5dbi gain, which will give a too-flat radiation pattern.
* [FCC info](https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=Y&application_id=%2Bu5qotWPb%2Bs2uhh6%2B1t9RA%3D%3D&fcc_id=2AB87572)
* [WikiDevi](https://wikidevi.com/wiki/Awus052nh)

## Finding alternatives

In general the WiFi dongles with the following chipsets work:
* Atheros AR9271
* Ralink RT2070, RT2770, RT2870, RT3070, RT3071, RT3072, RT3370, RT3572, RT5370, RT5372, RT3573, RT5572
* MediaTek MT7601

For cheap alternatives check out the usual computer stores and maybe consider Aliexpress. Be a little careful, some cards are of questionable quality. However, often, brandname wifi modules or USB sticks originally made for applications like Smart-TVs etc. are offered for a very good price.


A good way to find out more about wifi sticks and modules offered online is to look for product numbers, chipsets, or even better an FCC ID. With those, try to find high-res internal photos of the cards, to find out the chipset and the amps used.

Search the web for those numbers and also these two very helpful sites:
* https://fccid.io/ (FCC documents which contain internal photos)
* https://wikidevi.com/wiki/ (general infos and sometimes photos)

When you have found photos, google for the numbers on the amps to find a datasheet giving a rough estimate about the expectable output power.

It would be nice if you report back your findings in case you tried a wifi card that is not listed here.


## External amp
Another way to increase output power is to use a low-power wifi stick combined with an external amp like this "2W" amp:

https://www.banggood.com/2_4G-2W-Radio-Signal-Booster-Antenna-Feeder-For-DJI-Phantom-Multirotor-TX-Extend-Range-p-986756.html?rmmds=search

Real output power is around 600mW with a low-power AR9271 stick.


## Supported Display Options 
Virtually any screen/monitor connected to the HDMI port on your Pi will work. Besides that the following displays have been successfully tested:
 - Samsung 32 inch TV connected via HDMI to Pi.
 - Pi Official Screen connected to CSI port on your Pi. Resolution 800x480.
 - An LCD module from old 17 inch laptop with eBay driver [(for example this)](http://www.ebay.com/itm/HDMI-VGA-2AV-Lcd-controller-Board-VS-TY2662-V1-for-LCD-panel-Only-driver-board-/181596796562?hash=item2a48033692:g:TGEAAOSwQJhUdwFZ) using 1920x1080 to HDMI on Pi. Default FPS.
 - Goggles One (1920x1080) (set to fixed 1920x1080 resolution in config.txt!)
 - Headplay HD (1280x800)
 - Fatshark Base HD (1280x720)
 - Fatshark HDO (960x720)
 - Fatshark HD1/2/3 (800x600) (set to fixed 800x600 resolution in config.txt!)
 - Yuneec Skyview

Please note that the monitor has to be connected and powered before the Pi is powered because the auto-detection only works at start-up. You can define your (custom) monitor resolution in config.txt statically though to be able to connect the monitor after the Pi is already running.