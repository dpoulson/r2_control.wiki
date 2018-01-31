main.cfg is the file read on initial start up. This tells the program what modules are connected. 

### DEFAULT
There must be at least a [DEFAULT] section with the following details:

```    
    [DEFAULT]
    busid=1
    debug=true
    debug_lcd=true
```    

* _**busid**_ is the i2c bus for your Pi. Normally on older models this is 0, and 1 on newer ones. You can see by doing:

```
    sudo i2cdetect -y 0
    sudo i2cdetect -y 1
```

One of those commands should return a list of all connected devices.

* _**debug**_ sets up console debug

* _**debug_lcd**_ sets up debug messages to a connected LCD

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
config_file=sero_dome.cfg
```

* _**address**_ is the i2c bus address of the module. Default is 0x40. This should be different for each module
* _**config_file**_ is the name of the file with channel definitions for this module. See [Servo Config](https://github.com/dpoulson/r2_control/wiki/servo.cfg) for details on configuring.

### lcd
Sets up an i2c LCD screen

### audio
Sets up the audio module

### scripts
Sets up the scripting modul

### monitoring

### teecees
Adds teecees dome lighting with custom firmware onto the i2c bus

### rseries
Adds rseries dome lighting with custom firmware onto the i2c bus

### flthy
