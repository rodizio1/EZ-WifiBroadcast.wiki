## Displaying the video stream via _**Tower**_

Connect your device either via USB Tethering, Wifi-Hotspot or Ethernet-Hotspot to the GroundPi.

## Android
[Tower app](https://play.google.com/store/apps/details?id=org.droidplanner.android) 
The link is broken because Tower is now (end of 2018) a dead app. Its development did stopped in 2016, and it has now disappeared from google play ...
So we don't advice to use it !

- Set `FORWARD_STREAM=rtp` in wifibroadcast-1.txt to send a RTP encapsulated h264 stream to the app.
- Set video port in Tower app settings to 5000. See [here](https://github.com/DroidPlanner/Tower/wiki/Custom-video-stream) for instructions.

### Tower App settings

For telemetry, set protocol to "UDP" and leave default server port 14550. Click on "Connect".

For video, change settings according to the following screenshots. Please note, the Tower App will not display the video stream if it doesn't receive telemetry. First make sure that telemetry works, then configure video!

![Tower_Settings_Android_2_sm.png](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/GCS_Tower/Tower_Settings_Android_1_sm.png)
![Tower_Settings_Android_2_sm.png](https://raw.githubusercontent.com/bortek/EZ-WifiBroadcast/develop/wiki-content/GCS_Tower/Tower_Settings_Android_2_sm.png)