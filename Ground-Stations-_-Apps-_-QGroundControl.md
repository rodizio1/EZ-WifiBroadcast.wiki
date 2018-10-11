## Displaying the video stream on a Mobile App (Android / iOS )

Connect your device either via USB Tethering, Wifi-Hotspot or Ethernet-Hotspot to the Wifibroadcast RX.

### Android
[FPV_VR app in Playstore](https://play.google.com/store/apps/details?id=constantin.fpv_vr.wifibroadcast)
[Usage information and source code](https://github.com/Consti10/FPV_VR_2018)
Set `FORWARD_STREAM=raw` in wifibroadcast-1.txt to send a raw h264 stream to the FP_VR app.

[Tower app](https://play.google.com/store/apps/details?id=org.droidplanner.android)
- Set `FORWARD_STREAM=rtp` in wifibroadcast-1.txt to send a RTP encapsulated h264 stream to the app.
- Set video port in Tower app settings to 5000. See [here](https://github.com/DroidPlanner/Tower/wiki/Custom-video-stream) for instructions.

[QGroundControl App](https://play.google.com/store/apps/details?id=org.mavlink.qgroundcontrol)
Set `FORWARD_STREAM=rtp` in wifibroadcast-1.txt to send use a RTP encapsulated h264 video stream to the app.



### iPhone/iPad:
[Fishing FanCam app](https://itunes.apple.com/us/app/fishing-fancam/id1187600031)

- Click on the eye icon (on the bottom right)
- Now a debug screen appears, select all on the upper bar, delete all parameters and set:

`udpsrc port=5000 ! h264parse ! avdec_h264 ! autovideosink sync=false`

Set `FORWARD_STREAM=raw` in wifibroadcast-1.txt to send a raw h264 stream
