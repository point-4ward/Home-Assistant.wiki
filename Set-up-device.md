SSH in from **Laptop** to **Device** using putty and follow these commands to install docker...

At login enter USER

enter USER_PASSWORD

```
curl -fsSL get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```
(enter USER_PASSWORD)

(wait a few moments for docker to install)

```
sudo usermod -aG docker USER
exit
```

We had to log out and log in to take advantage of adding USER to the docker group.  Unfortunately with Putty this has also closed our session, let's get back in...

SSH in via putty and login as USER with USER_PASSWORD

Install docker-compose...

```
sudo pip install docker-compose
```

(enter USER_PASSWORD)

(Wait a few moments for docker-compose and it's dependencies to install)

Give USER read/write access to the /opt folder where we will keep our configurations...

```
sudo chown -R USER:USER /opt
```

*******
If you have a backed up config unzip it to opt/

Set the correct permissions...

```
sudo chown USER:USER /opt/*
```

Skip to make the certificates.

******


Now we will create our /opt/docker folder where we will keep our docker configs...

```
mkdir /opt/docker
cd /opt/docker
mkdir .bin .circleci homeassistant mariadb mosquitto organizr portainer syncthing
```

The last command makes a folder for each of our docker containers to store their data in, a .bin folder for our host interface scripts and anything else we need to keep together with our docker data and a .circleci folder that we will use later to verify the integrity of our configurations that we push to github.

Now let's create our docker-compose file to manage our docker stack...

```
nano docker-compose.yaml
```

And copy in the following:

```
version: '3'

services:
  homeassistant:
    container_name: homeassistant
    image: homeassistant/home-assistant
    network_mode: host
    volumes:
      - /opt/docker/homeassistant:/config
      - /etc/localtime:/etc/localtime:ro
    restart: on-failure
    depends_on:
      - "mosquitto"
      - "marytts"
      - "mariadb"

  mosquitto:
    container_name: mosquitto
    image: eclipse-mosquitto
    ports:
      - "1883:1883"
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - /opt/docker/mosquitto:/mosquitto/config:ro
      - /opt/docker/mosquitto:/mosquitto/data
    restart: on-failure

  marytts:
    container_name: marytts
    image: sliversniper/marytts
    ports:
      - "59125:59125"
    volumes:
      - /etc/localtime:/etc/localtime:ro
    restart: on-failure

  mariadb:
    image: mariadb
    container_name: mariadb
    ports:
      - "3306:3306"
    volumes:
      - /opt/docker/mariadb:/var/lib/mysql
      - /etc/localtime:/etc/localtime:ro
    environment:
      - MYSQL_DATABASE=homeassistant
      - MYSQL_USER=homeassistant
      - MYSQL_PASSWORD=homeassistant
      - MYSQL_RANDOM_ROOT_PASSWORD=yes
    restart: on-failure

  portainer:
    container_name: portainer
    image: portainer/portainer
    ports:
      - "9000:9000"
    volumes:
      - /opt/docker/portainer:/data:rw
      - /var/run/docker.sock:/var/run/docker.sock
    restart: on-failure

  organizr:
    container_name: organizr
    image: lsiocommunity/organizr
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /opt/docker/organizr:/config:rw
      - /etc/letsencrypt:/etc/letsencrypt:ro
    environment:
      - PGID=1000
      - PUID=1000
    restart: on-failure

  syncthing:
    container_name: syncthing
    image: linuxserver/syncthing
    network_mode: host
    volumes:
      - /opt/docker/syncthing:/config
      - /opt:/config/Sync
      - /etc/localtime:/etc/localtime:ro
    environment:
      - PGID=1000
      - PUID=1000
    restart: unless-stopped
```

(note - if you need to pass through any devices from the host machine you will need to add a devices section under your homeassistant.  You can see the live version in my repo where I am passing through my bluetooth dongle for an example.  Also, if you want to track the beta releases of homeassistant you will need to add the :rc tag to the image, again see the live copy in my repo for an example.)

Save&Exit

Download the containers...

```
docker-compose pull
```

(wait a few moments whilst the docker containers are downloaded)