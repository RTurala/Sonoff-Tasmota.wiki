## RCWL-0516 Microwave Radar Sensor (single pin)

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/rcwl0516-microwave-radar-sensor-front.jpg" align=right width=200>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/rcwl0516-microwave-radar-sensor-back.jpg" align=right width=200>

RCWL-0516 microwave radar sensor module Human body induction switch module Intelligent sensor Features:
1. transmission signal processing control chip RCWL-9196
2. wide operating voltage range: 4.0-28.0V
3. compared with the traditional infrared feeling PIR, with the penetrating detection capability 
4. block time, distance adjustable
5. output 3.3V power supply

See [RCWL-0516 Microwave Radar Sensor](https://ita.ovh/files/rcwl-0516.pdf) and [Github RCWL-0516](https://github.com/jdesbonnet/RCWL-0516) for more information.

Buy example: [RCWL 0516 Microwave Radar Sensor](https://aliexpress.com/item/RCWL-0516-microwave-radar-sensor-module-Human-body-induction-switch-module-Intelligent-sensor/32816228153.html)

### Connecting the RCWL-0516 to a Wemos Mini D1

| Wemos   |RCWL-0516  |
|---|---|
|GND   |GND   |
|5V   |VIN   |
|D1 (gpio05)   |OUT   |

### Tasmota Configuration
In the Configuration -> Configure Module page, select the following:
1. **Module Type : 18 Generic**
2. **D1 GPIO05 : 09 Switch1**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos-rcwl0516-config-marked.jpg" width=350>

### Tasmota Main
After reboot of the device the console displays the status of switch1.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos-rcwl0516-console-marked.jpg" width=350>