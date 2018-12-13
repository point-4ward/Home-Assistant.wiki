### If I follow these guides, what will I get?

You will get a docker installation with containers for:

 - Homeassistant - Open source home automation that puts local control and privacy first. Powered by a worldwide community of tinkerers and DIY enthusiasts, which will be the centre of your Home Automation hub.
 - Mosquitto - An open source message broker that implements the MQ Telemetry Transport (MQTT) protocol. MQTT provides a lightweight method of carrying out messaging using a publish/subscribe model, which will be used to communicate with IOT devices.
 - MariaDB - An open source relational database management system (DBMS) that is a compatible drop-in replacement for the widely used MySQL database technology, which we will use to store the Homeassistant database.
 - MaryTTS - A locally hosted, open-source, multilingual Text-to-Speech Synthesis platform, which gives out Home Automation system a voice.
 - Portainer - An open-source lightweight management UI which allows you to easily manage your Docker hosts or Swarm clusters, which we will use to monitor our docker containers.
 - Syncthing - An open-source peer-to-peer file synchronisation application, which we will use to edit our configuration file remotely.
 - Organizr - A web-page that you run on your server to help put all your services into one website.  This comes with an integrated reverse-proxy that we will use to manage secure remote access to your system when you are away from home.

You will also get:

 - Some bash scripts that can be run on the host machine from Homeassistant for host management and backups.
 - A sanitised, integrity-verified share-able configuration pushed to GitHub.

The latter is advantageous because if you have a problem with your configuration people can see the whole thing and help you fix it.

You can then go on to add further docker containers and scripts/applications on the host to your heart's content to enhance your Home Automation system.


### Why not use Hassio?

Hassio is designed as a self contained unit.  Its add-ons are docker containers that only interface with hassio.  In my opinion this is restrictive and you cannot personalise it enough to your own requirements.  If you want to integrate something new with Hassio, you either have to write your own add-on, or wait for someone else to write one.  With this system you can simply find a 'normal' docker container with the service you require, or run the service on the host.

On top of that, if Hassio 'breaks' it can be very difficult to get in to the system and fix any problems.  With this system you can access every part of your system and fix things a lot easier.


### Why do it like this over the other methods?

This method gives you a lot of flexibility for managing your Home Automation system, but it is all personal choice.  The main advantage of docker containers is that you do not have to worry about dependencies which makes your system less likely to fail due to different services using different dependencies.

Also if you hose one of your systems, then because it is self contained you can just remove that container and re-initiate it without affecting the others.

Following this method if you are new to the platform will give you a well-structured home automation system that has a defined pattern that is easy to debug if you ask for help!!