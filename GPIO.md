There is a GPIO module so you can use the standard pins on the Raspberry Pi to control things. This should be enabled by default, or you can add 'GPIO' to the list of plugins in the [[main.cfg]]

You should find a [[gpio.cfg]] file in the main config directory, this just has two entries. 

logfile: This is the file to log activity to
gpio_configfile: This is the config file containing the pin definitions, default is [[`gpio_pins.cfg`]]