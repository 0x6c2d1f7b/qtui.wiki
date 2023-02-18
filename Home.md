# Welcome to the qtui wiki!

'QT UI' is small standalone user interface for Pinephone.

Pinephone is NOT and Android phone and it does not run on Qualcomm SoC. It's essentially embedded Linux computer with Display, Wifi, LTE and Allwinner A64 SoC. It can boot from MicroSD card or internal eMCC storage device. 

This UI is built by buildroot to small (~ 300 MB) disk image and requires 'vault' file to be fully functional.

<img src="https://user-images.githubusercontent.com/125125677/219826599-9d155740-807f-4a0f-b6d3-59a2ee23c3e8.png" width="600">

## Features

OOB-Comm software is small embedded Linux firmware and simple user interface. It allows you to message and voice call between devices, with various network configurations and with ephemeral approach. 

* Linux kernel, QT based user interface
* OOB-Comm communication software stack
* 10 peers communication 
* Messages point-to-point
* Full Duplex Voice point-to-point
* Double layered tunneling with selectable protocols
* One-Time-Pad encryption
* Communication is ephemeral
* Simple QML based UI
* Interacts with system via files and backend components with FIFO's
* Still highly experimental self learning project for C++ & QML
* WIFI and LTE connection
* Feel free to improve this!

## Small constellation

When devices are keyed to constellation, they can connect point-to-point with each others. In networks, where devices are behind NAT connection - like cellular networks, you can utilize gateway server in public location to circumvent NAT. In this scenario, this server element does not store any details on communication content or identifying data of communication parties.

<img src="https://user-images.githubusercontent.com/125125677/219827007-db111aae-43f8-4616-a324-1d7b31cac4d3.png" width="300">

If devices are located to tactical networks, fiber connection or similar - they can be configured for direct connection between each others.

By default system has ten participants and they can connect, message and voice call between each others. 

## Fundamental difference

Even pinephone hardware looks like an mobile phone - concept of OOB-Comm is far from mobile phones. First difference is that devices are not registered anyhow to any infrastructure element (like Telco's subscriber database). Secondly, all communication is ephemeral - meaning everything happens without store-and-forward functionality and none of communication is written to local storage on devices or anywhere in server storage. Ephemeral nature of this communication, requires also participants to be available at the same time with devices connected. Third, concept of One-Time-Pad means that cryptography is Quantum Proof and always out-of-band keyed as well.

Delivering device and keys to another party requires always physical meet.

## Connecting for Comms

Solution is based on direct tunneled connection between devices. Any communication between parties requires this connection and it's handled separately from communication itself. Meaning you need to connect before communication. 

* To message between devices, you need first select device to connect. Then send Message.
* To have speech between devices, you need first select device to connect. Then activate Voice.

<img src="https://user-images.githubusercontent.com/125125677/219827106-1104f843-ae46-4db4-86e9-768f6f6611ca.png" width="600">

## Battery lifetime: ~ 3.5 h

Here is current discharge graph measured by me, when device is in idle mode with WIFI and LTE connected. IDLE mode here is 3 CPU cores stopped and one running.

![hot-standby-time](https://user-images.githubusercontent.com/125125677/219827151-7fd93cc4-2827-42c0-a777-d324b491a42e.png)

## User interface

### Front page

<img src="https://user-images.githubusercontent.com/125125677/219826303-baf8ea1d-955d-4bdb-9b6f-8148ed9eb404.png" width="600">

### Messaging page

<img src="https://user-images.githubusercontent.com/125125677/219828186-c6e10ef7-b263-4ad6-970a-1a171e302e47.png" width="400">

### Settings page

<img src="https://user-images.githubusercontent.com/125125677/219828857-73fde360-687a-43a5-8112-b83e843da897.png" width="600">



## Demo video

Bellow is link to Youtube video:

[![Out-Of-Band with Pinephone](http://img.youtube.com/vi/zXR6hkyDF2g/0.jpg)](http://www.youtube.com/watch?v=zXR6hkyDF2g "Out-Of-Band with Pinephone")