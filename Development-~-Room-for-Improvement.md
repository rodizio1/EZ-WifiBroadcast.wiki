## Latency on the decoding (receiver) side

### Vsync
Currently, video decoding on the receiver side is done use a modified hello_video.bin. hello_video.bin is an example program supplied by the Raspberry foundation for decoding h264 video using the Pi h264 hardware decoder.

The modifications to the original hello_video.bin (thanks a lot to RCGroups forum member "mmormota") make sure that the video playback is smooth by looking for frame delimiters in the videostream and delaying the playback of each frame until a new vsync has occured.

There are two issues with that though:

1. Since vsync (with 60Hz monitor refresh-rate) occurs about once every 16.6ms, this also means, that on average, each frame gets delayed by about 16.6/2 = ~8ms, i.e. it increases latency by about 8ms.
2. Looking for the frame delimiter is done "in software" using the main CPU, this adds significant processing overhead, i.e. the hello_video.bin process has higher CPU usage



What could be improved about that:

1. Since the two clocks (that is, at the transmitter end, the camera frame clock generating frames with, let's say 60fps and, on the receiving end, the HDMI display which also usually runs with 60Hz) are not synchronized, we see latency increasing and decreasing in a sawtooth pattern, best case would be 0ms of additional latency waiting for vsync on the receiving side, worst case would be 16.6ms of waiting. If we had a way of synchronizing the display on the receiving end, we could always keep the latency added near 0ms (maybe 1-2ms in practice), which would reduce average latency by about 7ms as well as reduce jitter from 16ms to around 1-2ms.

2. Use of the GPU for parsing the h264 stream and looking for delimiters, see the links about the gst-mmal project below for more information and code examples.

 
### Frame buffering
Several frames are buffered inside the GPU when decoding. According to different postings on the Raspberry forum, this can be reduced to one frame by setting some parameter (max_dec_frame_buffering=1). If we can reduce the buffering by only one frame, we would already save about 16ms of latency, two frames would be 32ms!





### Links
- https://www.raspberrypi.org/forums/viewtopic.php?t=41584
- https://www.raspberrypi.org/forums/viewtopic.php?t=41053
- https://gridforums.nvidia.com/default/topic/752/benchmarks/vdi-click-to-photon-with-raspberry-pi/
- https://www.raspberrypi.org/forums/viewtopic.php?t=157049
- https://github.com/raspberrypi/firmware/search?utf8=%E2%9C%93&q=SLICE&type=
- https://gstreamer.freedesktop.org/data/events/gstreamer-conference/2016/John%20Sadler%20-%20Smooth%20video%20on%20Raspberry%20Pi%20with%20gst-mmal%20(Lightning%20Talk).pdf
- https://github.com/youviewtv/gst-mmal




## Latency on the encoding (transmitter) side

See here: https://www.rcgroups.com/forums/showpost.php?p=38225602&postcount=3214
