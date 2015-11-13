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

pipe gives the name of the pipe for direct commands (not yet used)

debug sets up console debug

debug_lcd sets up debug messages to a connected LCD

Other config sections are:

* body - Sets up an adafruit servo module for the body
* dome - Sets up an adafruit servo module for the dome
* lcd - Sets up an i2c LCD screen
* dome_lights - Adds dome lighting (teecees or rseries) with custom firmware onto the i2c bus
* audio - Sets up the audio module
* scripts - Sets up the scripting module
* front_hp - for REON HPs i2c control
* rear_hp
* top_hp
* front_psi - for VADER PSI i2c control
* rear_psi


