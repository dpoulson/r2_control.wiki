### Setup
The main.cfg can have many servo sections, but by default will have just two. One for the dome, and one for the body. Each has their own servo_`<location>`_list.cfg file. Where `<location>` is usually `dome` or `body`. These correspond to the servos line in main.cfg. 

### servo config file format:

```
0,TopArm,290,570,290
1,BotArm,250,530,250
2,RLD,560,380,560
3,LLD,210,370,210
4,DATA,140,660,140
11,ENABLE_DOME,300,500,0
12,ENABLE_DRIVE,300,500,0
```

number, name, min, max, home

* _number_ is the channel number on the Adafruit controller.
* _name_ is a name given to this servo.
* _min_ is the minimum position for this servo.
* _max_ is the maximum position for this servo.
* _home_ is the default home position on power up or if the HOME command is sent.

The min and max positions can be found by experimentation. This stops the servo trying to go too far, and lets you specify a relative position when sending commands. There is a handy utility, js_cal.py, in the root of this repo to help you find the correct positions



