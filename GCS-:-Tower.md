## Displaying the video stream on a Mobile App (Android / iOS )

Connect your device either via USB Tethering, Wifi-Hotspot or Ethernet-Hotspot to the Wifibroadcast RX.

### Android
[Tower app](https://play.google.com/store/apps/details?id=org.droidplanner.android)
- Set `FORWARD_STREAM=rtp` in wifibroadcast-1.txt to send a RTP encapsulated h264 stream to the app.
- Set video port in Tower app settings to 5000. See [here](https://github.com/DroidPlanner/Tower/wiki/Custom-video-stream) for instructions.

***
## Tower App settings

For telemetry, set protocol to "UDP" and leave default server port 14550. Click on "Connect".

For video, change settings according to the following screenshots. Please note, the Tower App will not display the video stream if it doesn't receive telemetry. First make sure that telemetry works, then configure video!

![Tower-settings-1](https://github.com/bortek/EZ-WifiBroadcast/blob/master/wiki-content/Tower-Settings-1-small.png)
![Tower-settings-2](https://github.com/bortek/EZ-WifiBroadcast/blob/master/wiki-content/Tower-Settings-2-small.png)