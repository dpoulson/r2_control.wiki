# PS Move Controller

### Script: controllers/psmove/r2_psmove.py

This will take in various key combinations (specified in keys1.csv and keys2.csv in the same directory) and make API calls to the main r2_control system to trigger commands such as scripts, servo actions, or sounds. 
It also sends direct commands to the Sabertooth and Syren via the [SabertoothPacketSerial](https://github.com/dpoulson/SabertoothPacketSerial) library.

keys.csv takes the format of:

* key combination
* action on combination press
* action on combination release