EZ-WiFiBraodcast as of now supports the follwing SOCs - **(NOTE: RX Pi needs to be at least a Pi2)**:
* Raspberry Pi A+ *
* Raspberry Pi 1B+ *
* Raspberry Pi 2B
* Raspberry Pi Pi3B (NOT the new Pi3B+)
* Raspberry Pi Zero *
* Raspberry Pi Zero W *
* Odroid-W

Supported Cameras are:
* Raspberry Pi Camera Module V1 ("V1.3" on the PCB)
* Raspberry Pi Camera Module V2 ("V2.1" on the PCB)

### *Notes 
TX: The CPUs are around 75% maxxed out with standard settings (6Mbit bitrate, 8/4/1024 FEC). Two TX dongles and bitrates above about 9Mbit/s (depending on FEC settings etc.) will not be possible.

RX: Raspberry Pi1 and Pi Zero are not supported anymore from version 1.3 on. Use a Pi2 or Pi3.