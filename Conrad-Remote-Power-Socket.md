## Circuit
![rf433_bb](https://cloud.githubusercontent.com/assets/649340/6886140/6d7c4c74-d634-11e4-8ea9-0b8d431d196e.png)


```
yellow wire <=> data
black wire <=> ground
red wire <=> 5 Volt Vcc
```

## Hardware

### Remote power socket
![image](https://cloud.githubusercontent.com/assets/649340/6886160/1bbd0710-d635-11e4-8a00-e1c26cd3fe36.png)

* [Conrad webshop](http://www.conrad.ch/ce/de/product/1219999/Funk-Schalter-Set-Zwischenstecker-4teilig-Reichweite-max-im-Freifeld-30-m-Einsatzort-Innenbereich?ref=searchDetail)

### RF433MHZ Transmitter / Receiver
![](http://cdn.instructables.com/FDM/Y7JT/HM8DG3PH/FDMY7JTHM8DG3PH.LARGE.jpg)

* modulation: ASK
* frequency: 433MHz
<p>
</p>
* [Boxtec webshop](http://shop.boxtec.ch/433mhz-link-kit-p-40971.html)


## Code

```python
import pi_switch

address_group = 1 # Address group (1..4)
channel = 2 # Channel (1..4)

switch = pi_switch.RCSwitchB(address_group, channel)
switch.enableTransmit(0) # use WiringPi pin 0 <=> GPIO17

switch.switchOn()
switch.switchOff()
```
