
### Connection
Vcc - 3,3V  
TX - RX  
RX - TX  
GND - GND
   
### Additional Information

More Infos can be found here: [#1190](https://github.com/arendst/Sonoff-Tasmota/issues/1190).  
     
### Device Images
![1](https://user-images.githubusercontent.com/14855001/34748935-615ded3e-f59f-11e7-9f40-320c0a8e14df.jpg)  
![2](https://user-images.githubusercontent.com/14855001/34748936-6178bf9c-f59f-11e7-9d54-7270bc330d64.jpg)  
![3](https://user-images.githubusercontent.com/14855001/34748937-6190b1c4-f59f-11e7-96fd-ae2a489fb5f4.jpg)  
![4](https://user-images.githubusercontent.com/14855001/34748938-61aabfe2-f59f-11e7-9c79-f98f1d771b04.jpg)  
![5](https://user-images.githubusercontent.com/14855001/34748939-61c42248-f59f-11e7-8173-d7269cc9fa91.jpg)  
![6](https://user-images.githubusercontent.com/14855001/34748940-61e9a220-f59f-11e7-9fbc-6b0c7f2113fa.jpg)  
![7](https://user-images.githubusercontent.com/14855001/34749157-2fc38d00-f5a0-11e7-89c0-3cd91e443803.jpg)   
   
### GPIO Config

    { "SM-PW701E",
        0,                  // GPIO0
        0,                  // GPIO1
        0,                  // GPIO2
        0,                  // GPIO3
        GPIO_LED1_INV,      // GPIO4 Blue Led
        0,                  // GPIO5
        0,                  // GPIO6
        0,                  // GPIO7
        0,                  // GPIO8
        0,                  // GPIO9
        0,                  // GPIO10
        0,                  // GPIO11
        GPIO_REL1,          // GPIO12 Red Led + Relay
        GPIO_KEY1,          // GPIO13 Button
        0,                  // GPIO14
        0,                  // GPIO15
        0,
        0                   // ADC0 A0 Analog input
      },

