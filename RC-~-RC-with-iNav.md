## iNav RC via Serial Protocol and EZ-WBC

### NOTES
* only atheros chipsets support RC via EZ-WBC. ([Supported WiFi Adapters](https://github.com/bortek/EZ-WifiBroadcast/wiki/Hardware-~-Supported-WiFi-adapters))
* review your iNav board here before buying and connecting ([iNav boards](https://github.com/iNavFlight/inav/tree/master/docs))
* only uninverted rc serial connections can be made
* recommended and tested baud rate for RC is 115200

### EZ-WBC Settings

1. Edit the wifibroadcast-1.txt in the boot partition (both AirPi & GroundPi) and set:

    `RC=sumd` Or `RC=ibus`

    `CTS_PROTECTION=Y`

    `FC_RC_BAUDRATE=115200`

### iNav Configurator Settings

1. Connect your flight controller to the configurator and open the Ports tab 

2. Turn on “Serial RX” on the Uart you have connected the wire from the Pi tx pin. Now save settings

3. Open the Configuration tab. Under Receiver Mode select “RX_SERIAL” and the protocol you choose earlier in EZ-WBC settings. Now save settings

### Hardware

1. Connect the Pi tx pin to your flight controller uart rx pin. This is the uart you have selected in the configurator. This uart might also be shared and/or labeled as the designated serial rx pin (serial rx, sbus, ppm) it depends on your board. Keep in mind some boards have soft serial capability thereby allowing an uninverted serial connection to be made. NOTE: softserial connections are limited to 19200 baud. This limits you to the msp protocol in EZ-WBC, which is msp v1. Users have had success with msp rc but beware.

2. Test. Power everything while the FC is connected to the iNav configurator and view the receiver tab 

### NOTE ### 
Because most users will want telemetry as well as RC via EZ-WBC: it is worth pointing out that the rx pin from the AirPi will be connected to a different uart(whichever one you assign telemetry in the configurator). Serial RX and telemetry are not allowed to share the same uart in the iNAV configurator.

![EZ-WBC_iNav_02.jpg](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/RC_RC_with_iNav/EZ-WBC_iNav_02.jpg)