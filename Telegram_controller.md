### Telegram controller

## Install dependencies
pip install python-telegram-bot --upgrade

## Config bot

## Set up to auto start
```
sudo cp /home/pi/r2_control/controllers/telegram_bot/telegram_bot.service /lib/systemd/system/
sudo systemctl enable telegram_bot
```