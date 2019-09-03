Some Details about the various bits of hardware. For a quick list of what is supported, check the [[Hardware Support]] page.

### Adafruit 16 channel PWM i2c controller

All servos are controlled via the Adafruit controller over i2c. One controller will be in the body, another in the dome. If more than 16 channels are needed in either dome or body, than alterations need to be made to the main code. 
The controllers will utilize a separate 6v power supply to drive the servos.

### Sabertooth Dual Motor controller

[https://www.dimensionengineering.com/products/sabertooth2x32](https://www.dimensionengineering.com/products/sabertooth2x32)

This communicates using a serial protocol with checksums to ensure reliable communication. The python library for this can be found here:

* https://github.com/dpoulson/SabertoothPacketSerial

### Syren Motor controller

[https://www.dimensionengineering.com/products/syren10](https://www.dimensionengineering.com/products/syren10)

This communicates using a serial protocol with checksums to ensure reliable communication. The python library for this can be found here:

* https://github.com/dpoulson/SabertoothPacketSerial

### ODrive

[https://odriverobotics.com/](https://odriverobotics.com/)

This is an open source dual brushless motor controller. Full instructions for setup are on the odrive website, but just doing:

pip install odrive

should be enough.

### TeeCees lights

### RSeries Logics

### REON Holoprojector boards

### Flthy Holoprojector system

### CBI and Data panel lighting

### JEDI PSIs

## Other hardware

* i2c Monitoring system
* ESP8266 modules
* Mobile dongle for remote internet
* USB Wifi for hotspot

