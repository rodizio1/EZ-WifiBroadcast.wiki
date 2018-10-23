![img](https://github.com/richardbmx/EZ-WifiBroadcast/blob/develop/logo115.png?raw=true)

## Welcome to the EZ-WifiBroadcast wiki!  
**Please read through this page and other sub-pages before you start asking questions on the forum.**

### Download
This is the download link to the latest release candidate of EZ-WifiBroadcast. 
Release candidate: 
v1.6RC6 [EZ-Wifibroadcast-1.6RC6.zip on Google Drive](https://drive.google.com/open?id=1OgKU4dQoQWsV4T4tVOjq_XM0VrXMXaxs) or [from mirror on Freehoster (beware of ads)](https://www.file-upload.net/en/download-13063079/EZ-Wifibroadcast-1.6RC6.zip.html)

Last stable version. Does not support radio control.Stable version: 
v1.5 [EZ-Wifibroadcast-1.5.zip on Gdrive](https://drive.google.com/uc?id=0B8ke2EKPqvORdDNkSTdwNDZQZnc&export=download)

### Installation / Setup
- _**IMPORTANT: Read and follow the [wiring instructions](https://github.com/bortek/EZ-WifiBroadcast/wiki/Hardware-~-Propper-Wiring)**_
- Download the sdcard image and unzip it
- Write it onto two (minimum 2GB) SD cards. One for transmitter Pi and another for Receiver Pi. See instructions on [this page](https://www.raspberrypi.org/documentation/installation/installing-images/) on how to write .img files on SD cards. Pi with the camera connected will act as AirPi, without camera will act as GroundPi. 
- Insert each SD card into each Raspberry Pi and boot them up.
- _**AGAIN: Read and follow the [wiring instructions](https://github.com/bortek/EZ-WifiBroadcast/wiki/Hardware-~-Propper-Wiring)**_

### Configuration
- Do not change anything for first tests. The system will start the first time on a frequency in the 2.4GHz band
- If everything runs as intended, put each SD Card in Windows computer or anything that has a text editor (Tablet, Smartphone),and edit wifibroadcast-1.txt configuration options. Other options are available osdconfig.txt and apconfig.txt. NOTE:it is good practice to have all settings identical in both sd cards
- See under [configuration options](https://github.com/bortek/EZ-WifiBroadcast/wiki/Software-~-Basic-configuration-options) and the "Setup Sections" in the sidebar for more info