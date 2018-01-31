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
```
[audio]
sounds_dir=./sounds
volume=0.3
```
* _**sounds_dir**_ is the location of the directory holding all the MP3 files
* _**volume**_ is the default volume to start up with (from 0 to 1, 1 being full volume)

### scripts
Sets up the scripting module
```
[scripts]
script_dir=./scripts
```
* _**script_dir**_ is the location of the directory holding all the script files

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

### teecees
Adds teecees dome lighting with custom firmware onto the i2c bus
```
[teecees]
address=0x04
```
* _**address**_ is the i2c bus address for the module

### rseries
Adds rseries dome lighting with custom firmware onto the i2c bus
```
[rseries]
address=0x04
```
* _**address**_ is the i2c bus address for the module

### flthy
Adds flthy HP lighting system
```
[flthy]
address=0x19
```
* _**address**_ is the i2c bus address for the module

