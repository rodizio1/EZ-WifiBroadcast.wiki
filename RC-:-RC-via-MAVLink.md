## Introduction

MAVLink or Micro Air Vehicle Link is a protocol for communicating with small unmanned vehicles (and between onboard drone components). It is designed as a header-only message marshaling library. MAVLink was first released early 2009 by Lorenz Meier under LGPL license.

It is used mostly for communication between a Ground Control Station (GCS) and and unmanned vehicle, and in the inter-communication of the subsystems of the vehicle. It can be used to transmit telemetry data such as the orientation of the vehicle, its GPS location and speed. However due to its bi-directional nature I can also be used to command the aircraft in terms of uploading mission data, change flight-modes or control the aircraft altogether.

## History
Since its launch in 2009 MAVLink has become a de-facto standard used in UAV airospace and robotic applications.
It has been deployed in a number of versions:

* MAVLink v1.0: Widely adopted around 2013. Still used by a number of legacy peripherals.
* MAVLink 2.0: Current/recommended major version. Adopted by major users early 2017.
    
The MAVLink 2.0 C/C++ and Python libraries are backwards compatible with MAVLink 1.0 (support both protocols).

## Fundamentals of RC Control cia MAVLink
MAVLink defines certain message types one of which is the so called "[RC_CHANNELS_OVERRIDE](https://mavlink.io/en/messages/common.html#RC_CHANNELS_OVERRIDE)" message type. These messages are used to command the Flight Controller (FC) to ignore all inputs from the regular RC-Receiver (SBUS, SUMD, CPPM...) and instead overwrite the according RC channles with the information that is send as a payload with the RC_CHANNELS_OVERRIDE messages. Thus this feature can be used to override the RC Transmitter and control the drone from a GCS but it can also be used as a sole way to fly the drone. There is no need to have a actual (regular RC receiver) connected to the FC.

## Pros and Cons
Since the RC_CHANNELS_OVERRIDE is an integral part of the bi-directional MAVLink telemetry protocol both Telemetry and RC can happily co-exist on the very same transmission media. WifiBroadcast sends telemetry alongside the HD-video stream that means that only a single HF-Link between GCS and aircraft is required. 

**One HF-Link to rule all aspects of modern UAV operations: Video + Telemetry + Control**

Pros:
* Only single HF-Link (WiFi) required
* weight savings
* cost savings
* reduced complexity (wiring)
* less interference between multiple HF-components
* only 1 UART port on FC occupied for RC+Telemetry
* High bandwidth 
* Ultra low latency

Cons:
* Currently limited to 8Ch (due to legacy MAVLink v1 support only) 



