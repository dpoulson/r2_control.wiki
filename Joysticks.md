### Joystick script
In r2_control/controllers/ there is a script called joystick_wrapper.sh. This can be enabled with the associated r2_joy.service. Install the service with:

```
sudo cp /home/pi/r2_control/controllers/r2_joy.service /lib/systemd/system/
sudo systemctl enable r2_joy
```

Now, once the Pi is restarted the wrapper script will run and restart on crash. To select which controller to use, a file must be created:

```
echo ps3 > /home/pi/r2_control/controllers/.current
```

Changing ps3 to the desired control system.

## API call to select joystick
There is also an API call to select the joystick (which writes to the .current file)

* /joystick/list will list all possible joysticks
* /joystick/<<stick>> will select 'stick' as the joystick
