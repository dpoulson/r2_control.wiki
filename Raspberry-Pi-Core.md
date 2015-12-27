# Raspberry Pi Core
The core is a base install of raspbian, you can follow any one of hundreds of install guides around the net. Make sure to get all the latest updates on there, and to expand the filesystem to fill the memory card. An 8Gb card is recommended as a minimum. 

## Extra packages
Once the base Pi is set up, you will need some extra packages

`sudo apt-get install apache2 php5 libapache2-mod-php5 python-flask python-smbus bluetooth blueman bluez-hcidump checkinstall libusb-dev libbluetooth-dev joystick pkg-config`

## Download code
Next, as the pi user in their home directory, check out the latest version of the r2_control code from github

git clone https://github.com/dpoulson/r2_control.git

## Apache config
The basic web interface for r2_control is in /home/pi/r2_control/controllers/www, and this needs configuring in /etc/apache2/sites-enabled/000-default. 

Edit the config file and set DocumentRoot to the above location

`sudo vi /etc/apache2/sites-enabled/000-default`

## Init scripts