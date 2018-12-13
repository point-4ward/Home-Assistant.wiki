MariaDB and MaryTTS require no specific configuration, so start them up...

```
docker-compose up -d mariadb
docker-compose up -d marytts
```

MaryTTS has a web interface, check it is reachable by visiting `http://DEVICE_IP:59125` from your **laptop**'s browser.