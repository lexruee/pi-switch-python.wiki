# Controlling Conrad Remote Power Sockets
In this short tutorial we are going to build a simple circuit to switch a Conrad Remote Power Socket.

What we need is a Raspberry Pi, a Conrad Remote Power Socket and a RF433 Transmitter with ASK modulation.

The shopping list below is for users in Switzerland (sry for that):

* [RF433 Transmitter](http://shop.boxtec.ch/433mhz-link-kit-p-40971.html)
* [Conrad Remote Power Socket](http://www.conrad.ch/ce/de/product/1219999/Funk-Schalter-Set-Zwischenstecker-4teilig-Reichweite-max-im-Freifeld-30-m-Einsatzort-Innenbereich?ref=searchDetail)
* [Raspberry Pi](http://www.conrad.ch/ce/de/product/1316978/Raspberry-Pi-2-Model-B-1-GB-ohne-Betriebssystem?ref=list)
* Extra hardware like micro usb power supply cable, mini sd card, jumper wires


## Circuit
![rf433_bb](https://cloud.githubusercontent.com/assets/649340/6886140/6d7c4c74-d634-11e4-8ea9-0b8d431d196e.png)

The figire above is self-explanatory. We use GPIO17 for sending the data signal.
```
yellow wire <=> data <--> GPIO17
black wire <=> ground <--> ground
red wire <=> 5 Volt Vcc <--> 5 Volt Vcc 
```

## Hardware

### Remote power socket
![image](https://cloud.githubusercontent.com/assets/649340/6886160/1bbd0710-d635-11e4-8a00-e1c26cd3fe36.png)

Set both rotary switches to one.
The first rotary switch is responsible for the address group. 
The second one is used to set the channel code.


* [Conrad webshop](http://www.conrad.ch/ce/de/product/1219999/Funk-Schalter-Set-Zwischenstecker-4teilig-Reichweite-max-im-Freifeld-30-m-Einsatzort-Innenbereich?ref=searchDetail)

### RF433MHZ Transmitter / Receiver
![](http://cdn.instructables.com/FDM/Y7JT/HM8DG3PH/FDMY7JTHM8DG3PH.LARGE.jpg)

* modulation: ASK
* frequency: 433MHz
<p>
</p>
* [Boxtec webshop](http://shop.boxtec.ch/433mhz-link-kit-p-40971.html)


## Code
The code below turns on a remote power socket with address group 1 and channel code 1.
It waits 3 seconds and turns off the remote power socket.

```python
import pi_switch
import time

address_group = 1 # Address group (1..4)
channel = 1 # Channel (1..4)

switch = pi_switch.RCSwitchB(address_group, channel)
switch.enableTransmit(0) # use WiringPi pin 0 <=> GPIO17

switch.switchOn()
time.sleep(3)
switch.switchOff()
```