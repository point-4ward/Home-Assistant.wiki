If you already have a complete homeassistant configuration, copy it in to /opt/docker/homeasistant, and remove any configuration related to mqtt, database, tts, duckdns, letsencrypt and ssl.

**Config snippets to come here!!**

Start the container...

```
docker-compose up -d homeassistant
```

(wait a few minutes for homeassistant to start)

If you need to you can check it's running with..

```
docker logs -f homeassistant
```

(pressing Ctrl+C stops the running log and exits back to the terminal)

Check the Homeassistant interface is reachable by visiting `http://DEVICE_IP:8123` from your **laptop**'s browser.

Start the portainer container....

```
docker-compose up -d portainer
```

Check the Portainer interface is reachable by visiting `http://DEVICE_IP:9000` from your **laptop**'s browser.

On the Portainer interface:

 - Set PORTAINER_PASSWORD for admin user
 - Select local, tap connect
 - Tap containers. Interface should show 5 running containers
 - Tick the box next to homeassistant, click stop

Back in the SSH terminal delete the standard Homeassistant database as we will use MariaDB..

```
rm /opt/docker/homeassistant/*db*
```

edit configuration for marytts, mariadb and mqtt

**Config snippets here soon!!**

Restart Homeassistant from Portainer interface

(wait a few minutes - use `docker logs -f homeassistant` if needed)

Check reachable and no errors relating to changes made by visiting Homeassistant on `http://DEVICE_IP:8123`