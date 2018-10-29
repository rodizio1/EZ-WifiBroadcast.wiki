## Setting up telemetry and OSD

### 1. configure general OSD and telemetry parameters in wifibroadcast-1.txt (both on AirPi and GroundPi)

- Set the Pi's serial port baudrate to the same baudrate as the serial telemetry data stream coming from the flight control. E.g. `FC_TELEMETRY_BAUDRATE=57600` if your flightcontrol sends it's telemetry data using 57600 baud.

- For the onboard Pi serial port leave default `FC_TELEMETRY_SERIALPORT=/dev/serial0`, if using an external USB2Serial adapter, set `FC_TELEMETRY_SERIALPORT=/dev/ttyUSB0`

- If you want to connect your flight controller to the AirPi and use wifibroadcast for telemetry transmission, leave `TELEMETRY_TRANSMISSION=wbc`

- If you have some other means of transmitting the telemetry to the ground (e.g. an LRS with serial downlink or 3DR dongles) choose `TELEMETRY_TRANSMISSION=external` to receive the telemetry stream on the ground Pi serial port. If using external telemetry transmission, also configure `EXTERNAL_TELEMETRY_SERIALPORT_GROUND=` and `EXTERNAL_TELEMETRY_SERIALPORT_GROUND_BAUDRATE=`

NOTE: Before Release 1.6 there is a bug and a workaround that can (but not necessarily will) cause telemetry data corruption. Read [this](https://github.com/bortek/EZ-WifiBroadcast/issues/31) for details.

### 2. Configure telemetry protocol and OSD options in osdconfig.txt (only on the GroundPi)

- Choose the telemetry protocol used, Mavlink is default, other options supported are Frsky and Lightweight telemetry (LTM). E.g.: `#define LTM`

- Choose graphical OSD options you would like to have enabled in osdconfig.txt. Should be self-explanatory.

Generally, try to configure your flight control so that it does not send out unnecessary large amounts of data to keep the packet rate as low as possible.

The received telemetry data stream will also be saved in text and raw form to an USB memory stick automatically for later review.


### 3. Wiring
- Connect the serial port TX pin of your flight controller to the serial port RX pin on the Pi. _**WARNING:**_ The Pi uses 3.3V logic level on the serial ports, make sure your flight control also uses 3.3V. 5V might destroy the Pi serial port! (See [https://pinout.xyz/](https://pinout.xyz/) for pinout).

- For a Pixhawk follow this link ([http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html](http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html)), but don't connect the red + 5V.

![RaspberryPi_Pixhawk_wiring1.jpg](http://ardupilot.org/dev/_images/RaspberryPi_Pixhawk_wiring1.jpg)

Example of a Pi zero W H (H for already soldered hat) connected with a PixHawk 3 Pro :

![Yes21_airPi_Pixhawk_wiring.jpg](https://github.com/bortek/EZ-WifiBroadcast/blob/develop/wiki-content/Software_Advanced_Telemetry%20and%20OSD/Yes21_airPi_Pixhawk_wiring.jpg
)
- For Cleanflight/Betaflight/Inav/etc.: Do not send an inverted serial signal, the Pi doesn't support this. When using a Naze32 clone with softserial, disable this on the CLI with e.g. `set telemetry_inversion = OFF` (may differ depending on firmware used)

- Power the system up, you should see the received data and decoded data counters for telemetry (last two numbers in the RSSI display in the upper left corner) increasing. If the first number stays at zero, there is no telemetry being transmitted/received, re-check wiring, baudrate and flight control settings in that case. If the first number increases, but the second number stays at zero, there is data being received, but it cannot be decoded, usually this is caused by wrong baudrate settings or wrong telemetry protocol chosen.


***

# OSD RSSI and packet display

![OSD](https://github.com/bortek/EZ-WifiBroadcast/blob/develop/wiki-content/Software_Advanced_Telemetry%20and%20OSD/WBC_OSD.png)

| Number | Desciption|
|:------:|:----------|
|1       | Best signal strength received from all cards (in the example above, card Rx3 has the best signal strength).|
|2       | Lost packets. (Too many lost packets will lead to badblocks and thus visible glitches. If this number is constantly counting up you have either interference, bad wiring or (only with Ralink RX cards) have the transmitter too near to the receiver.) |
|3       | Number of received packets. |
|4       | Graphical best signal strength.|
|5       | RSSI signal ?|
|6       | Live video bitrate. Number in parentheses is the maximum available bitrate that was measured.|
|7       | - |
|8       | - | 
|9       | Video bitrate (the bitrate that raspivid has been set to). |
|10      | CTS mode.|
|11      | sent/lost packets for R/C and telemetry uplink. |
|12      | signal strength for R/C and telemetry uplink. |
|13      | CPU use/temperature of AirPi. |
|14      | CPU use/temperature of GroundPi. |
|15      | GPS Heading in degrees. |
|16      | GPS Speed. |
|17      | GPS height (MSL). |
|18      | Climb/Fall rate in m/s. |
|19      | - |
|20      | - |
|21      | Distance to Home/Starting point. |
|22      | GPS Latitude. |
|23      | GPS Longitude. |
|24      | Flight mode. |
|25      | Aircraft's Battery voltage. |
|26      | Aircraft's Battery consumption. |
|27      | Number of GPS satellites acquired. |
|28      | Signal strength and number of received packets for each individual RX cards. |

Where does this info belong to? I think this is for the old RC5 OSD, right?
- _Below that you find packet statistics. First number is badblocks, i.e. errors that could not be corrected by the FEC, these lead to visible glitches. Obviously, you want to keep that number as low as possible. Second number is  Third number is . The two numbers in parenthes show received and decoded telemetry packets._

