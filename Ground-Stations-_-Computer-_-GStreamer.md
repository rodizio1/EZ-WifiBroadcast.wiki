## Displaying the video stream on an android device, iPhone/iPad, Windows PC, Linux PC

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

### Windows:
#### Gstreamer:
[Gstreamer 32-Bit Windows](https://gstreamer.freedesktop.org/data/pkg/windows/1.10.2/gstreamer-1.0-x86-1.10.2.msi)
[Gstreamer 64-Bit Windows](https://gstreamer.freedesktop.org/data/pkg/windows/1.10.2/gstreamer-1.0-x86_64-1.10.2.msi)

Use the following commandline:
`gst-launch-1.0.exe udpsrc port=5000 ! h264parse ! avdec_h264 ! autovideosink sync=false`

Set `FORWARD_STREAM=raw` in wifibroadcast-1.txt to send a raw h264 stream

Some people reported the necessity to add the gst-launch-1.0.exe application to their firewall exception list, see this video for more info: https://www.youtube.com/watch?v=eHCfyWhEAvI

#### GstreamerHUD:
Another Option is GStreamerHUD, see Github page here:
https://github.com/MovLab2/GStreamerHUD

[Direct Setup Download](https://www.dropbox.com/sh/5ys4jbvdgxg09cb/AABCm-OIjh5NI4WTDnr6KNw4a?dl=0&preview=GStreamerHUD.msi)

In case you get an error message that "api-ms-win-crt-runtime-l1-1-0.dll" is missing see [here](https://support.microsoft.com/en-ph/help/2999226/update-for-universal-c-runtime-in-windows) and [here](https://answers.microsoft.com/en-us/windows/forum/windows8_1-performance/error-message-api-ms-win-crt-runtime-l1-10dll-is/3a72ff02-cf73-4536-baf7-bdfd2f132a9e)

See [here](https://www.youtube.com/watch?v=eHCfyWhEAvI) for a video: 

### Linux:
Install gstreamer using the package management system of your linux distribution

Use the following commandline:

`gst-launch-1.0 udpsrc port=5000 ! h264parse ! avdec_h264 ! autovideosink sync=false`