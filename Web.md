## Apache config
The basic web interface for r2_control is in /home/pi/r2_control/controllers/www.

```
sudo rm /etc/apache2/sites-enabled/000-default.conf
sudo ln -s /home/pi/r2_control/controllers/www/apache.conf /etc/apache2/sites-enabled/000-r2.conf
sudo /etc/init.d/apache2 restart
```
