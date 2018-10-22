## Introduction to Standard RC Protocols
There is a large number of RC protocols out there, of which some are universal and others are proprietary to a single vendor. If you are not familiar with the wide variety of RC protocols you might find the following link helpful: [comprehensive Overview on RC protocols ](https://oscarliang.com/pwm-ppm-sbus-dsm2-dsmx-sumd-difference/) 

In order to understand why EZ-Wifibroadcast supports only a rather small subset of protocols the following information is needed as a background: 
* Some protocols such as PWM, PCM, PPM and CPPM are based upon a technology called "Pulse Width Modulation". In order to render this type of technique possible the hardware generating these signals needs a very precise timing circuit. Often this is achieved with a osculating crystal. One when the timing of the signal is absolutely perfect it can by decoded correctly.
* Other protocols are based upon a serial connection. Timing is less critical here because the protocol itself can correct for small deviations. 

Now if we have a look at the Raspberry Pi we easily can observe that there is no crystal and therefore exact timing is rather difficult. This gets even more difficult when considering that the Bus- and CPU frequencies are variable on top of that. This renders the generation of a precisely timed signal a difficult task. To say it with different words:  It is not entirely impossible but it takes a lot of effort and coding skill and it consumes quite a significant amount of CPU cycles.

This is the reason why EZ-WifiBroadcast only supports RC protocols that are based upon a serial connection.

**Supported protocols are:**
1. SUMD (Graupner/JR)
2. IBUS (FlySky)
3. SRXL / XBUS Mode B (Multiplex)

**Why is SBUS not supported? It is a serial protocol.**

SBUS indeed is a serial protocol. However it has an inverted signal and a non-standard baudrate of 100.000 baud. The RaspberryPi serial port can not be configured to this non-standard baudrate, nor can the signal be inverted. Therefore SBUS sadly is not possible as of now. There is a slight chance that this could be possible with a software-serial but again the above mentioned limitations apply: complex coding / higher CPU load.

There is a prototype implementation of SBUS readily available but it is not 100% bug free. It needs work. If you are a skilled coder and want to have a try just open an issue on the repository. We are happy to share the code. 