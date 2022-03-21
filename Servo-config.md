### Servo
Entries in the main.cfg servo entry define the number and name of the adafruit PWM modules that are used to drive the servos. You need one entry per board.

```
[DEFAULT]
address=0x40
logfile=servo_body.log
```

* _**address**_ is the i2c bus address of the module. Default is 0x40. This should be different for each module
* _**logfile**_ is the name of the file to log commands to.

Check [[servo_location_list.cfg]] for file format of the servo definitions


