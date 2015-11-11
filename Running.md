How to run:

Connect to the Pi and run:

_git clone https://github.com/dpoulson/r2_control.git_

This will make a directory called r2_control. Change into this directory:

_cd r2_control_

Next you must create a [main.cfg](https://github.com/dpoulson/r2_control/wiki/main.cfg) file to tell it how your servos are arranged amongst other things. Once created, you can start the process up with:

_sudo python main.py _

The program will stay running. Meanwhile, open another terminal session on the Pi and you can test the program by executing:

curl http://127.0.0.1:5000/

This will give you a list of API end points you can connect to, for example,

curl http://127.0.0.1:5000/servo/PP1/1/10

will instruct PP1 (Pie Panel 1) to open (position 1) over 10 'ticks'

Position is given as a float between 0 and 1, 0 being closed and 1 being open.