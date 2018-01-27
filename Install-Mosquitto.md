To integrate MQTT in your homeassistant setup, install Mosquitto on your pi with the following steps from your pi user:
```bash
sudo apt-get install mosquitto
sudo update-rc.d mosquitto remove
sudo nano /etc/systemd/system/mosquitto.service
```
Paste and save the following:
```bash
[Unit]
Description=Mosquitto MQTT Broker
Documentation=man:mosquitto(8)
Documentation=man:mosquitto.conf(5)
ConditionPathExists=/etc/mosquitto/mosquitto.conf
After=xdk-daemon.service

[Service]
ExecStart=/usr/sbin/mosquitto -c /etc/mosquitto/mosquitto.conf
ExecReload=/bin/kill -HUP $MAINPID
User=mosquitto
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Type:
```bash
sudo systemctl enable mosquitto.service
sudo systemctl start mosquitto.service
```

As you will remember from when we did this with homesasstinat, we have now set Mosquitto to start whenever the pi is booted, and then set it running in the background.