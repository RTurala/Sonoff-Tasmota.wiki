## SHT30 Shield High Precision Humidity & Temperature (I2C)

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_sht30_shield_v1.0.0.jpg" align="right" width=220>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_sht30_shield_v2.0.0.jpg" align="right" width=250>

From the [Wemos SHT30 shield specs](https://wiki.wemos.cc/products:d1_mini_shields:sht30_shield) the SDA pin on the SHT30 shield is connected to D2 and the SCL pin to D1. 

_Note: v1.0.0 is retired, but v2.0.0 has the same pining._

### Tasmota Configuration
In the Configuration -> Configure Module page, select the following:
* **D2 GPIO4** : **06 I2C SDA**
* **D1 GPIO5** : **05 I2C SCL**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_sht30_config_marked.jpg">

### Tasmota Main
After reboot of the device the temperature and humidity are displayed.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_sht30_main_marked.jpg">