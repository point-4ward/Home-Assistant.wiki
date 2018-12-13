On **Laptop** - 

 - Download and install Putty... https://www.putty.org/

 - Download, install and start SyncTrayzor... https://github.com/canton7/SyncTrayzor/releases

 - Download and install Atom... https://atom.io/

 - Download and install Etcher...  https://www.techspot.com/downloads/6931-etcher.html

 - Download the latest Debian netinstall image... https://www.debian.org/distrib/netinst

Use Etcher to flash Debian image to USB stick

Open a new file in Atom and jot down what you want to use for the following things:

EMAIL (your email address)

ROOT_PASSWORD (the superuser password for your device)

USER (the username you want to use to login to your device)

USER_PASSWORD (the password you want to use to login to your device)

MQTT_USERNAME (the username you want to use to login to your MQTT service)

MQTT_PASSWORD (the password you want to use to login to your MQTT service)

DEVICE_IP (the IP address you want to set to reach your device on)

PORTAINER_PASSWORD (the password you want to use for the portainer web interface)

ORGANIZR_USERNAME (the username you want to use to login to your organizr)

ORGANIZR_PASSWORD (the password you want to use to login to your organizr)

SYNCTHING_USERNAME (the username you want to use to login to the syncthing interface on your device)

SYNCTHING_PASSWORD (the password you want to use to login to the syncthing interface on your device)


Also jot down your ROUTER_IP and leave a space for your NETWORK_DEVICE, DUCKDNS_DOMAIN and DUCKDNS_TOKEN

Substitute whatever you have written down for these values when you see these entries in the guide.

Login to your router and delete ALL port forwards that you currently have for ports 80, 443 and 8123.  This prevents external access to your system whilst we are setting it up (before we have secured it).  We will set up the correct port forwards later.