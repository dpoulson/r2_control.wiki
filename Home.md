# r2_control

Python code to control an R2D2 (or other astromech) from a Raspberry Pi over i2c

A Raspberry Pi is connected to Adafruit i2c servo controllers (http://www.adafruit.com/products/815)

A python program will run to give a REST API for doing most control. 

main.py

* Loads in the main config file [format]
* Parses config file for various attached hardware
* Loads objects to control hardware
* Sets up REST API for control

Accepts:

http://127.0.0.1:5000/

[Running the program](https://github.com/dpoulson/r2_control/wiki/Running)