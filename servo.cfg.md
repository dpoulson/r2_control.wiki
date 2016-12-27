### Setup
The main.cfg can have many servo sections, but by default will have just two. One for the dome, and one for the body. Each has their own servo.cfg file, which is specified in the config section of main.cfg

### servo.cfg file format:

number, name, min, max, home

* _number_ is the channel number on the Adafruit controller.
* _name_ is a name given to this servo.
* _min_ is the minimum position for this servo.
* _max_ is the maximum position for this servo.
* _home_ is the default home position on power up or if the HOME command is sent.

The min and max positions can be found by experimentation. This stops the servo trying to go too far, and lets you specify a relative position when sending commands. 



