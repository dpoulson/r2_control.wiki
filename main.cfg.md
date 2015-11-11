main.cfg is the file read on initial start up. This tells the program what modules are connected. There must be at least a [DEFAULT] section with the following details:

    
    [DEFAULT]
    busid=1
    pipe=/tmp/r2_commands.pipe
    debug=true
    debug_lcd=true
    

busid is the i2c bus for your Pi. Normally on older models this is 0, and 1 on newer ones. You can see by doing:

    _sudo i2cdetect -y 0_
    _sudo i2cdetect -y 1_

One of those commands should return a list of all connected devices.
