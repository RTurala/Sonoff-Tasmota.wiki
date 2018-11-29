
* Itead Product Page: http://sonoff.itead.cc/en/products/sonoff/sonoff-basic
* Itead Shop: https://www.itead.cc/sonoff-wifi-wireless-switch.html
* Itead Wiki: https://www.itead.cc/wiki/Sonoff

## Serial Connection

Please see the [Hardware Preparation](https://github.com/arendst/Sonoff-Tasmota/wiki/Hardware-Preparation) page for general instructions.

<img alt="Sonoff Basic connection diagram" src="https://user-images.githubusercontent.com/2870104/30516551-ed12d69e-9b42-11e7-8373-1bfbbf346839.png" width="50%" align="right" />

You need to access the serial interface. The **four serial pins** (3V3, Rx, Tx, GND) are available in the middle of the PCB, right next to the on-board button. Newer version of the Sonoff module provide five pins below the button, ignore the pin furthest away from the Button (GPIO14) if available. The square pin right next to the button is the 3.3V line.

For flashing the sonoff basic V1.1, please hold the button while connecting the Plus Pole. The LED remains off until the flashing process is done and the board is rebooted.

The Sonoff Basic switch doesn't have memory to support all of the default services defined in user_config.h out of the box. If your switch is powering up but is showing a solid-blink-reset pattern see [this FAQ entry for advice.](https://github.com/arendst/Sonoff-Tasmota/wiki/Troubleshooting#running-out-of-memory)

## GPIO Locations

![gpios](https://cdn.instructables.com/F8Q/0U89/J1WEQK7J/F8Q0U89J1WEQK7J.MEDIUM.jpg)

* GPIO 03 - RX PIN
* GPIO 01 - TX PIN
* GPIO 04 - Second image (must solder wire to pin on ESP chip)
* GPIO 14 - Below GND PIN

![](http://tinkerman.cat/wp-content/uploads/2016/06/pinout_back.jpg)

![gpio 14](http://evertdekker.com/wp/wp-content/gallery/sonoff/p1010285.jpg)