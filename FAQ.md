* What is the lowest latency I can achieve? 110ms. Although most setups are in the 125ms range.

* What kind of range can I expect? Depends. 
Common setups easily achieve 1-3 km. Long range builds have achieved 25 km and more!

* How long does WBC take to regain a lost “connection”? Instantaneous. 
WBC behaves similarly to analog radio. If the signal is disrupted it will come back almost instantly once the interference is eliminated.

* What are my WBC frequency options so I don’t conflict with my rc transmitter? 
Best solution is use WBC for RC-control as well (All-In-One System, AIO). Besides ease of use it will give you maximum range due to lowest possible HF-interference (even if you consider using other frequencies like e.g. UHF). Otherwise WBC can run on 2.4ghz(most common) or 5.8ghz depending on your WiFi dongles. Some dongles are capable of 2.3ghz, however interference has been reported with 2.4ghz transmitters. You also need to adhere to your local regulations and laws. 2.3ghz is prohibited in most countries.

* Do I need a WiFi dongle for video, another for telemetry, and another for rc control? 
No. At a minimum one WiFi dongle per pi is all that is needed. You can use more than one transmitter dongle however to achieve what is referred to as TX-diversity.

* Can I run WBC on this other board (Orange Pi, Banana Pi, BeagleBoard)?
Short answer, No. Several limitations apply: WBC OS is raspian, the tx pi requires a raspivid compatible camera, the tx pi makes use of Broadcom gpu natively outputting h.264, code is optimized for the rpi. NOTE:There is some flexibility on the RX side.

* Can I use this other WiFi dongle that’s not on the list?
Perhaps but most likely not. We welcome testing but WBC relies on WiFi capable of monitor mode and packet injection. Only some chips are capable of this and then must have compatible drivers.

* Why can’t I just use the pi onboard WiFi for WBC?
* Why am I getting so many artifacts in my image?
* Why do I get a low power warning?
* How many WiFi dongles can I use?
* Where are you finding these WiFi dongles?
* Is this legal?
* Can someone else watch my video stream?
* Where did my recorded video go?
* Why is the OSD not on the video recording?
* What is diversity?
* Is latency going to improve in future updates?
* How much transmission power is being output?
* What do these numbers mean on the OSD display?
* Which rc protocols are supported?
* Which telemetry protocols are supported?
* What is Dronebridge and how is it different?
* How can I support this project?
* What is an AirPi / GroundPi? Since EZ-Wifibroadcast is a bi-directional link both Raspberries (on the aircraft and at the ground) transmit and receive. Therefore at times it can be confusing and misleading to talk about TX (Transmitter) and RX (Receiver). Hence new terms were formed "AirPi" = Raspberry on the aircraft; "GroundPi" = "Raspberry on the Ground. 