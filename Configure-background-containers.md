## Configure MQTT

First we set up mosquitto to disallow anonymous logins and use a username and password...

```
cd mosquitto
nano mosquitto.conf
```

Copy the following...

```
persistence true
persistence_location /mosquitto/data/

allow_anonymous false
password_file /mosquitto/data/passwd

port 1883

log_dest stdout
```

Save&Exit


Create the empty files we will need...

```
touch mosquitto.db
touch passwd
```

Install mosquitto on the host so we can use it to generate the password hash, but disable it because we'll be using our docker container...

```
sudo apt-get install -y mosquitto
sudo systemctl stop mosquitto.service
sudo systemctl disable mosquitto.service
mosquitto_passwd -b passwd MQTT_USERNAME MQTT_PASSWORD
```

Finally, start the container...

```
docker-compose up -d mosquitto
```

## Configure database and TTS

MariaDB and MaryTTS require no specific configuration, so start them up...

```
docker-compose up -d mariadb
docker-compose up -d marytts
```

MaryTTS has a web interface, check it is reachable by visiting `http://DEVICE_IP:59125` from your **laptop**'s browser.