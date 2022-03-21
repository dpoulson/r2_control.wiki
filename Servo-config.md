### body
Sets up an adafruit servo module for the body. 
```
[body]
address=0x40
config_file=servo_body.cfg
```

* _**address**_ is the i2c bus address of the module. Default is 0x40. This should be different for each module
* _**config_file**_ is the name of the file with channel definitions for this module. See [Servo Config](https://github.com/dpoulson/r2_control/wiki/servo.cfg) for details on configuring.

### dome
Sets up an adafruit servo module for the dome. 
```
[dome]
address=0x42
config_file=servo_dome.cfg
```

* _**address**_ is the i2c bus address of the module. Default is 0x40. This should be different for each module
* _**config_file**_ is the name of the file with channel definitions for this module. See [Servo Config](https://github.com/dpoulson/r2_control/wiki/servo.cfg) for details on configuring.


### monitoring
The monitoring module is for the optional hardware monitoring system. This will monitor battery status, current draw, and many other things, and log the data to a csv file.
```
[monitoring]
address=0x04
interval=0.5
```
* _**logdir**_ is the directory that the log files will be put in
* _**address**_ is the i2c bus address for the module
* _**interval**_ is how often in seconds the log data should be read
