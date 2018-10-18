## Welcome to the EZ-WifiBroadcast wiki!  
**Please read through this page and other sub-pages before you start asking questions on the forum.**

### Download
These are direct download links to images.


Release candidate: v1.6RC6 [EZ-Wifibroadcast-1.6RC6.zip on Google Drive](https://drive.google.com/open?id=1OgKU4dQoQWsV4T4tVOjq_XM0VrXMXaxs) or [from mirror on Freehoster (beware of ads)](https://www.file-upload.net/en/download-13063079/EZ-Wifibroadcast-1.6RC6.zip.html)

Release candidate: v1.6RC5 [EZ-Wifibroadcast-1.6RC5.zip on Google Drive](https://drive.google.com/file/d/18Q9vlwughGxd8plWHXzevAyhqgZdQ7SA/view?usp=sharing) or [from mirror on Freehoster (beware of ads)](https://www.file-upload.net/en/en/download-12976556/EZ-WifiBroadcast-1.6RC5.zip.html)

Release candidate: v1.6RC4 [EZ-Wifibroadcast-1.6RC4.zip on Google Drive](https://drive.google.com/open?id=1jg-V4uSFQtPljdrRjgkrIdidkTj8kHjm) or [from mirror on Freehoster (beware of ads)](https://en.file-upload.net/en/en/download-12976560/EZ-Wifibroadcast-1.6RC4.zip.html)

Release candidate: v1.6RC3 [EZ-Wifibroadcast-1.6RC3.zip on Google Drive](https://drive.google.com/open?id=1gcVUFHVF88LHg6KTvCBZtw5CV_btmbFg) or [from mirror on Freehoster (beware of ads)](https://www.file-upload.net/en/download-12889765/EZ-Wifibroadcast-1.6RC3.zip.html)

Release candidate: v1.6RC2 [EZ-Wifibroadcast-1.6RC2.zip on Google Drive](https://drive.google.com/uc?id=0B8ke2EKPqvORa1dhdGJQM3pfR28&export=download) or [from mirror on Freehoster (beware of ads)](https://en.file-upload.net/download-12774875/EZ-Wifibroadcast-1.6RC2.zip.html)

Release candidate: v1.6RC1 [ez16rc1.zip on Freehoster](https://en.file-upload.net/download-12769426/ez16rc1.zip.html)

Stable version: v1.5 [EZ-Wifibroadcast-1.5.zip on Gdrive](https://drive.google.com/uc?id=0B8ke2EKPqvORdDNkSTdwNDZQZnc&export=download) or [from mirror](https://1drv.ms/u/s!AICL89CL69nXhpsK)

Stable version: v1.4 [EZ-Wifibroadcast-1.4.zip](https://drive.google.com/open?id=0BxyIDQpjwq9YWk9mLWR1b0JENDg) or [from mirror](https://drive.google.com/uc?id=0B8ke2EKPqvORR0lXVGptSEhwOU0&export=download)

BETA version: v1.3 [EZ-Wifibroadcast-1.3beta.zip](https://docs.google.com/uc?id=0B8ke2EKPqvORazlSb3hxS0hOOTA&export=download)

Stable version: v1.2 [EZ-wifibroadcast-1.2.zip](https://drive.google.com/uc?id=0B8ke2EKPqvORRmdUenJ0WmtFc1U&export=download)

Stable version: v1.0 [ez-wifibroadcast-1.0.zip](https://docs.google.com/uc?id=0B8ke2EKPqvORQU5RYi1EbEpQMUE&export=download)


### Installation / Setup
- _**IMPORTANT: Read and follow the [wiring instructions](https://github.com/bortek/EZ-WifiBroadcast/wiki/Hardware-:-Propper-Wiring)**_
- Download the sdcard image and unzip it
- Write it onto two (minimum 2GB) SD cards. One for transmitter Pi and another for Receiver Pi. See instructions on [this page](https://www.raspberrypi.org/documentation/installation/installing-images/) on how to write .img files on SD cards. Pi with the camera connected will act as AirPi, without camera will act as GroundPi. 
- Insert each SD card into each Raspberry Pi and boot them up.
- _**AGAIN: Read and follow the [wiring instructions](https://github.com/bortek/EZ-WifiBroadcast/wiki/Hardware-:-Propper-Wiring)**_

### Configuration
- Put SD Card in Windows computer or anything that has a text editor (Tablet, Smartphone), edit wifibroadcast-1.txt and change frequency (`FREQ=`) to your needs.
- Do not change anything else for first tests
- If everything runs as intended, change configuration options in wifibroadcast-1.txt, osdconfig.txt and apconfig.txt
- See under [configuration options](https://github.com/bortek/EZ-WifiBroadcast/wiki/Software-:-Basic-configuration-options) and the "Setup Sections" in the sidebar for more info
