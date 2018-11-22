## iNAV RC via Serial Protocol and EZ-WBC

### NOTES
* only atheros chipsets support RC via EZ-WBC. [Supported SOCs](https://github.com/bortek/EZ-WifiBroadcast/wiki/Hardware-~-Supported-SOCs)
* review your INAV board here before buying and connecting [iNAV boards](https://github.com/iNavFlight/inav/tree/master/docs)
* only uninverted rc serial connections can be made
* recommended and tested baud rate for RC is 115200

### EZ-WBC Settings

* Access * BOTH * EZ-WBC sd card settings in the wifibroadcast-1.txt
* Choose a serial protocol. Edit the line “RC=disabled” to read either “RC=sumd” or “RC=ibus”
* Set the RC baud rate. Edit the line “FC_RC_BAUDRATE=“ to read “FC_RC_BAUDRATE=115200”

### INAV Configurator Settings

* Connect your flight controller to the configurator and open the Ports tab 
* Turn on “Serial RX” on the Uart you have connected the wire from the Pi tx pin. Now save settings
* Open the Configuration tab. Under Receiver Mode select “RX_SERIAL” and the protocol you choose earlier in EZ-WBC settings. Now save settings

### Hardware

* Connect the Pi tx pin to your flight controller uart rx pin. This is the uart you have selected in the configurator. This uart might also be shared and/or labeled as the designated serial rx pin (serial rx, sbus, ppm) it depends on your board. 

![EZ-WBC_iNav_02.jpg](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_iNav_RC_via_IBUS/EZ-WBC_iNav_02.jpg)