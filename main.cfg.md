main.cfg is the file read on initial start up. This tells the program what modules are connected. 

### DEFAULT
There must be at least a [DEFAULT] section with the following details:

```    
    [DEFAULT]
    busid=1
    logdir=/home/pi/r2_control/logs
    logfile=debug_main.log
    logtofile=true
    modules=body,dome
    plugins=scripts,audio
```    

* _**busid**_ is the i2c bus for your Pi. Normally on older models this is 0, and 1 on newer ones. You can see by doing:

```
    sudo i2cdetect -y 0
    sudo i2cdetect -y 1
```

One of those commands should return a list of all connected devices.
* _**logdir**_ sets the directory to put log files (should be a USB device mounted somewhere)
* _**logfile**_ sets the file name to log for the main program
* _**logtofile**_ sets if the log files should be written
* _**modules**_ comma separated list of internal modules to activate
* _**plugins**_ comma separated list of plugins to activate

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
logdir=./logs
address=0x04
interval=0.5
```
* _**logdir**_ is the directory that the log files will be put in
* _**address**_ is the i2c bus address for the module
* _**interval**_ is how often in seconds the log data should be read

