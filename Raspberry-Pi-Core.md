# Raspberry Pi Core
The core is a base install of raspbian, you can follow any one of hundreds of install guides around the net. Make sure to get all the latest updates on there, and to expand the filesystem to fill the memory card. An 8Gb card is recommended as a minimum. 

## Extra packages
Once the base Pi is set up, you will need some extra packages

```
sudo apt-get install apache2 php libapache2-mod-php python-flask python-smbus bluetooth blueman bluez-hcidump checkinstall libusb-dev libbluetooth-dev joystick pkg-config i2c-tools
```

## Download code
Next, as the pi user in their home directory, check out the latest version of the r2_control code from github

```
git clone https://github.com/dpoulson/r2_control.git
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

## Configure Apache
Apache is used for web control of R2. A sample config is included in the code, and activating it just needs the following commands running:

```
sudo rm /etc/apache2/sites-enabled/000-default.conf
sudo ln -s /home/pi/r2_control/controllers/www/apache.conf /etc/apache2/sites-enabled/000-r2.conf
sudo /etc/init.d/apache2 restart
```

Once this is done you should be able to access the web interface at http://pi_ip/

