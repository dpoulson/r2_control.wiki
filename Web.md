## Configure Apache
Apache is used for web control of R2. A sample config is included in the code, and activating it just needs the following commands running:

```
sudo rm /etc/apache2/sites-enabled/000-default.conf
sudo ln -s /home/pi/r2_control/controllers/www/apache.conf /etc/apache2/sites-enabled/000-r2.conf
sudo /etc/init.d/apache2 restart
```

Once this is done you should be able to access the web interface at http://pi_ip/

There is also a newer version of the web interface at http://pi_ip/v2/

