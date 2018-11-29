# Flashing Wemos with Tasmota
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos-d1-mini-pro-v1.0.0.jpg" width=225>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos-d1-mini-v2.2.0.jpg" width=200>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos-d1-mini-v3.0.0.jpg" width= 225>

Follow [these](https://github.com/arendst/Sonoff-Tasmota/wiki/PlatformIO) steps to flash a Wemos D1 Mini with Tasmota firmware and add the following lines at the end of platformio.ini:

```
[env:wemos-d1-mini]
platform = espressif8266
framework = arduino
board = esp01_1m
board_flash_mode = dout
build_flags = -Wl,-Tesp8266.flash.1m0.ld -DMQTT_MAX_PACKET_SIZE=1000
lib_deps = PubSubClient, NeoPixelBus, IRremoteESP8266, ArduinoJSON
extra_scripts = pio/strip-floats.py

; *** Serial Monitor options
monitor_baud = 115200

; *** Upload Serial reset method for Wemos and NodeMCU
upload_resetmethod = nodemcu
upload_speed = 115200
;upload_port = COM6

; *** Upload file to OTA server using SCP
;upload_port = user@host:/path
;extra_scripts = pio/strip-floats.py, pio/sftp-uploader.py

; *** Upload file to OTA server using HTTP
;upload_port = domus1:80/api/upload-arduino.php
;extra_scripts = pio/strip-floats.py, pio/http-uploader.py
```

From the Menu -> PlatformIO -> Run Other Target... (F7) and choose PIO Upload (wemos-d1-mini), this compiles tasmota and uploads the firmware to the Wemos device connected to usb.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/platformio_run_other_target.jpg" width=625>

# Configure Tasmota for Wemos
## Generic Module
In the Configuration -> Configure Module page, select **Module Type: "18 Generic"** (releases before 5.12.0 this was called "Wemos D1 Mini").  After Saving the settings, the WEMOS reboots with the Generic configuration. The first time you switch to "18 Generic" you will NOT see all the options as seen in the picture below YET. You have to save "18 Generic" first and when you go there again after the reboot you get the long table where you can change all the pin's parameters. These steps are confirmed to also work with the Wemos D1 mini PRO v2.0.0.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/tasmota_module_config.jpg">

# Wemos and Devices
Below a list of devices supported by Tasmota and Wemos

- [Wemos D1 Mini and SHT30 Shield High Precision Humidity ](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-SHT30-Shield-High-Precision-Humidity-&-Temperature)

- [Wemos D1 Mini and DHT22 (DHT21, AM2301, AM2302, AM2321) Shield Humidity & Temperature](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-DHT22-(DHT21,-AM2301,-AM2302,-AM2321)-Shield-Humidity-&-Temperature)

- [Wemos D1 Mini and DHT11 Shield Humidity & Temperature](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-DHT11-Shield-Humidity-&-Temperature)

- [Wemos D1 Mini and HC-SR501 PIR Motion Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-HC-SR501-PIR-Motion-Sensor)

- [Wemos D1 Mini and AM312 PIR Motion Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-AM312-PIR-Motion-Sensor)

- [Wemos D1 Mini and RCWL 0516 Microwave Radar Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-RCWL-0516-Microwave-Radar-Sensor)

- [Wemos D1 Mini and TSL2561 Luminosity Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-TSL2561-Luminosity-Sensor)

- [Wemos D1 Mini and DH1750 Luminosity Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-DH1750-Luminosity-Sensor)

- [Wemos D1 Mini and WS2812B RGB Shield](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-WS2812B-RGB-Shield)

- [Wemos D1 Mini and WS2812B/WS2813B Ledstrip](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-WS2812B---WS2813B-Ledstrip)

- [Wemos D1 Mini and VEML6070 UV Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-VEML6070-UV-Sensor)

- [Wemos D1 Mini and BME280 Temperature, Humidity and Pressure Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-BME280-Temperature,-Humidity-and-Pressure-Sensor)

- [Wemos D1 Mini and BME680 Temperature, Humidity, Pressure and Gas Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-BME680-Temperature,-Humidity,-Pressure-and-Gas-Sensor)

- [Wemos D1 Mini and HC-SR04 Ultrasonic Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-HC-SR04-Ultrasonic-Sensor)

- [Wemos D1 Mini and Nova Fitness SDS011 Laser Dust Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-Nova-Fitness-SDS011-Laser-Dust-Sensor)

- [Wemos D1 Mini and MH-Z19B CO2 Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-MH-Z19B-CO2-Sensor#mh-z19b-co2-sensor-serial)

- [Wemos D1 Mini and MPR121 I2C Proximity Capacitive Touch Sensor Controller](https://github.com/arendst/Sonoff-Tasmota/wiki/MPR121)

- [Wemos D1 Mini and LM75AD I2C Temperature Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/LM75AD)

- [Wemos D1 Mini and Broadcom Avago APDS-9960 Ambient Light and RGB Color Sensing, Proximity Sensing and Gesture Detection Sensor](https://github.com/arendst/Sonoff-Tasmota/wiki/APDS-9960)

- [Wemos D1 Mini and Microchip MCP23008 / MCP23017 I2C GP INPUT](https://github.com/arendst/Sonoff-Tasmota/wiki/MCP23008-MCP23017)

- [Wemos D1 Mini and RDM6300](https://github.com/arendst/Sonoff-Tasmota/wiki/Wemos-D1-Mini-and-RDM6300)

- [Wemos D1 Mini and PCA9685: 16-channel, 12-bit PWM I²C-bus LED controller](https://github.com/arendst/Sonoff-Tasmota/wiki/PCA9685)

- [Wemos D1 Mini and DS3231 External RTC](https://github.com/arendst/Sonoff-Tasmota/wiki/DS3231---External-RTC)