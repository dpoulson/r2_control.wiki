# Raspberry Pi Core
The core is a base install of Raspbian, you can follow any one of hundreds of install guides around the net. Make sure to get all the latest updates on there, and to expand the filesystem to fill the memory card. An 8Gb card is recommended as a minimum. Use the lite version of Rasbian, and not a desktop based version. Running a desktop is just a waste of resources and r2_control is not tested against it. There would probably be issues with sound at least. 

This has only been tested on a Pi3 and Pi4, and I'm unlikely to try to get it working on a Pi5 at least in the near future. There are some fundamental changes that make it harder, not least of which is the loss of the audio jack output on the Pi5.

Below are the manual steps to install. There is also a premade image to use. Beware this is still in testing 

[https://r2-control.s3.amazonaws.com/2023-10-11-r2_control-lite.img](https://r2-control.s3.amazonaws.com/2023-10-11-r2_control-lite.img)

Code for generating these images can be found here: [https://github.com/dpoulson/pi-gen-r2_control](https://github.com/dpoulson/pi-gen-r2_control)


## Extra packages
Once the base Pi is set up, you will need some extra packages

```
sudo apt-get update
sudo apt-get -y upgrade
sudo apt-get install apache2 php libapache2-mod-php python3-flask build-essential python3-pip python3-dev python3-pygame git bluetooth blueman bluez-hcidump checkinstall libusb-dev libbluetooth-dev joystick pkg-config i2c-tools libsdl1.2-dev libffi-dev python3-monotonic python3-future python3-gunicorn gunicorn
```

## Download code
Next, as the pi user in their home directory, check out the latest version of the r2_control code from github

```
git clone https://github.com/dpoulson/r2_control.git
```
## Add python libraries
Some extra python libraries are required for some scripts. Please note that the latest versions of PiOS require a virtual environment and I have not had chance to look into the install process for these.

```
sudo pip install requests
sudo pip install serial
sudo pip install mysmbus
sudo pip install Adafruit-PCA9685
sudo pip install configparser
sudo pip install RPi.GPIO
sudo pip install SabertoothPacketSerial
```

or, change into the r2_control directory and run:

``` sudo pip install -r requirements.txt ```

## Setup i2c
Follow the directions here to setup and configure i2c on your Pi

https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c

## R2 Control service
In the root directory of r2_control is a service file that will ensure that the code will start on boot, and restart in the event of a crash. To set this up:

```
sudo cp /home/pi/r2_control/r2_control.service /lib/systemd/system/
sudo systemctl enable r2_control
sudo systemctl start r2_control
```

Disable onboard wifi. The bluetooth and onboard wifi use the same antenna, and if you use both the range will be drastically reduced. Edit /boot/config.txt and add this line:

```
dtoverlay=disable-wifi
```

## Next steps

* Configure r2_control [[Config Files]]
* Reboot

## Optional steps

* Configure hotspot
* Configure dial back VPN

If you have a HDMI display hooked up, you may find the jackplug audio doesn't work, this is because the audio is defaulting to the HDMI connection. To disable hdmi audio, edit /boot/config.txt, find the line:
```
dtoverlay=vc4-kms-v3d
```
and change it to:
```
dtoverlay=vc4-kms-v3d,noaudio
```