How to run:

Connect to the Pi and run:

_git clone https://github.com/dpoulson/r2_control.git_

This will make a directory called r2_control. Change into this directory:

_cd r2_control_

Next you must create a [servo.conf](https://github.com/dpoulson/r2_control/wiki/servo.conf) file to tell it how your servos are arranged amongst other things. Once created, you can start the process up with:

_sudo ./R2_Servo_Control.py_

The program will stay running. Meanwhile, open another terminal session on the Pi and you can test the program by executing:

_echo P4,0.5,5 > /tmp/r2_commands.pipe_

This tells it to move the servo you called P4 to its midway position (0.5), over a duration of 5 seconds. 

Current limitations:

* duration control means nothing at the moment - servo will move as quick as possible
* i2c address is hard coded for now
* init script coming soon for auto startup.
* Lots of bugs!