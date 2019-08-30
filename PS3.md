# PS3 Controller

### Script: controllers/ps3/r2_ps3.py

This will take in various key combinations (specified in <config_dir>/ps3_keys.csv) and make API calls to the main r2_control system to trigger commands such as scripts, servo actions, or sounds. 
It also sends direct serial commands to the speed controllers that run the main drive and dome, dependant on inputs from the controllers analog axis.

Currently it can use the [SabertoothPacketSerial](https://github.com/dpoulson/SabertoothPacketSerial) library, and also the ODrive controllers using their own python modules

inputs.txt describes the key combination string to use, and the keys.csv takes the format of:

* key combination
* action on combination press
* action on combination release

## Pairing a controller

First of all, download the sixpair code and compile it

```
cd
wget http://www.pabr.org/sixlinux/sixpair.c
gcc -o sixpair sixpair.c -lusb
```

Plug in the controller to use via a mini-usb cable and run the sixpair program

```sudo sixpair```

This will allow the controller to connect to the Raspberry Pi via bluetooth. The PS3 controllers are very old school, and don't pair like many modern devices. 

Next, we need to configure bluetooth

``` sudo bluetoothctl ```

This will give you a new prompt. From here type the following:

``` 
agent on
default-agent
scan on
```

Plug in the controller again via USB, and you should then get a prompt to authorise a new service. Type 'yes' and your controller should be paired. Unplug it, press the PS button, and it should connect after a few seconds.

Once connected, it will show up as a standard joystick.
