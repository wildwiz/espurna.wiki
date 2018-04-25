ZLD-44EU-W is a WI-FI power strip manufactured by Chinese Zhilde, featuring four sockets plus an USB power supply.
All the four socket and the power supply are switchable and software-controlled. 

![ZLD-44EU-W](images/zld-44eu-w.jpg)

The hardware is based on TYW-E2S WI-FI module, already mentioned by gn0st1c along with the TYW-E3S 
in https://github.com/xoseperez/espurna/issues/657 and documented 
in https://docs.tuya.com/en/hardware/WiFi-module/wifi-e1s-module.html

![ZLD-44EU-W](images/tywe2s.jpg)

While the TYM-E3S module exposes all the pins required to reprogram the device, the TYM-E2S does not expose on the edge connector the GPIO0, required to put the ESP8266/85 in bootstrap mode. 

![GPIO0](images/tywe2s-pins.jpg)

There is a test pad on the back of the device, that needs to be temporary shorted to ground during programming. 
Note that once the espurna FW is onboard, updates and changes can be done with the OTA feature of the firmware without accessing the device again.

After flashing the device, the SWITCH #1 is associated with the socket closest to the power cord (rightmost in the picture above). The others follow and SWITCH #4 is the closest to the USB sockets. The usb power supply is controlled by SWITCH #5