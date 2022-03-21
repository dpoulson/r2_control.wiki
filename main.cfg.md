main.cfg is the file read on initial start up. This tells the program what modules are connected. 

### DEFAULT
There must be at least a [DEFAULT] section with the following details:

```    
    [DEFAULT]
    busid=1
    logdir=/home/pi/r2_control/logs
    logfile=debug_main.log
    logtofile=true
    servos=body,dome
    plugins=Scripts,Audio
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
* _**servos**_ comma separated list of servo modules to activate
* _**plugins**_ comma separated list of plugins to activate

### Available Plugins
* flthy - FlthyMcNasty HP system
* rseries - Rseries or any other LogicEngine based system (such as AstroPixels)
* psi_matrix - PSI using a matrix of RGB LEDs
* Scripts - Allow writing and running of scripts to chain commands from a single button/action
* Audio - Play audio files
* vader - VADER PSI boards
* teecees - Standard Teecees logics and PSIs
* Dome - Dome movement and positioning (TBD)
* GPIO - Use the Pi GPIO pins to trigger actions
* Smoke - Trigger a smoke device
