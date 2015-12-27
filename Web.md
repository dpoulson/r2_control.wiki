## Apache config
The basic web interface for r2_control is in /home/pi/r2_control/controllers/www, and this needs configuring in /etc/apache2/sites-enabled/000-default. 

Edit the config file and set DocumentRoot to the above location

`sudo vi /etc/apache2/sites-enabled/000-default`