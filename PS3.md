# PS3 Controller

### Script: controllers/ps3/r2_ps3.py

This will take in various key combinations (specified in keys.csv in the same directory) and make API calls to the main r2_control system to trigger commands such as scripts, servo actions, or sounds. 
It also sends direct serial commands to the speed controllers that run the main drive and dome, dependant on inputs from the controllers analog axis, using the [SabertoothPacketSerial](https://github.com/dpoulson/SabertoothPacketSerial) library. 
inputs.txt describes the key combination string to use, and the keys.csv takes the format of:

* key combination
* action on combination press
* action on combination release

