# Raspberry Pi Core
The core is a base install of raspbian, you can follow any one of hundreds of install guides around the net. Make sure to get all the latest updates on there, and to expand the filesystem to fill the memory card. An 8Gb card is recommended as a minimum. 

## Extra packages
Once the base Pi is set up, you will need some extra packages

```
sudo apt-get install apache2 php libapache2-mod-php python-flask build-essential python-pip python-dev python-smbus git bluetooth blueman bluez-hcidump checkinstall libusb-dev libbluetooth-dev joystick pkg-config i2c-tools
```

## Download code
Next, as the pi user in their home directory, check out the latest version of the r2_control code from github

```
git clone https://github.com/dpoulson/r2_control.git
```
## Add python libraries
Some extra python libraries are required for some scripts. It is preferable to clone the repos and install in development modes.

```
git clone git@github.com:dpoulson/SyrenPacketSerial.git
git clone git@github.com:dpoulson/SabertoothPacketSerial.git
git clone https://github.com/adafruit/Adafruit_Python_GPIO.git
git clone https://github.com/adafruit/Adafruit_Python_PCA9685.git
sudo pip install -e SyrenPacketSerial
sudo pip install -e SabertoothPacketSerial
sudo pip install -e Adafruit_Python_GPIO
sudo pip install -e Adafruit_Python_PCA9685
```

## Setup i2c
Follow the directions here to setup and configure i2c on your Pi

https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c

## R2 Control service
In the root directory of r2_control is a service file that will ensure that the code will start on boot, and restart in the event of a crash. To set this up:

```
sudo cp /home/pi/r2_control/r2_control.service /lib/systemd/system/
sudo systemctl enable r2_control
```
## Logging
Create the log directory

```
mkdir /home/pi/r2_control/logs
```

Logging should be done onto a pen drive or similar, to allow easy removal for reviewing data, and to stop wearing out of the raspberry pi SD card.

## Next steps
* Configure r2_control
* Reboot


