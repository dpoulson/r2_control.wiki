servo.conf file format:

i2c_bus_id, number, name, min, max, home

* _i2c_bus_id_ is the id built into the Adafruit controller. If you've not soldered any of the jumpers then this will be 0x40
* _number_ is the channel number on the Adafruit controller.
* _name_ is a name given to this servo.
* _min_ is the minimum position for this servo.
* _max_ is the maximum position for this servo.
* _home_ is the default home position on power up or if the HOME command is sent.

The min and max positions can be found by experimentation. This stops the servo trying to go too far, and lets you specify a relative position when sending commands. 

