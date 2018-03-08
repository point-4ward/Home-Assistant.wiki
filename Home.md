This WIKI contains instructions and advice for setting up Homeassistant on any computer that can run a Linux OS.

This guide is intended for users who want a more flexible 'advanced' installation, using more powerful hardware than the Raspberry Pi.  I have written it as best I can so that you can effectively copy and paste commands, so even if you consider yourself a 'Basic' user you should be able to get up and running.

**Users with Raspberry Pi's can still use a lot of the configurations from this guide with their Homeassistant installations, as Raspian is a version of Debian**

This guide will work on more-or-less any modern computer.  I personally use a Dell Wyse thin-client, but you could use a laptop, a desktop, or whatever you like.  A popular choice is an Intel NUC.  Raspberry Pi users should skip the 'Preparing your device' section, but ensure that the dependencies for zwave/bluetooth/python are installed as per the Homeassistant documentation.

This guide is for Homeassistant **NOT** Hass.io . 

The guide will help you to:

 - Prepare your computer to use Homeassistant
 - Install and set-up homeassistant
 - Install and set-up Mosquitto for MQTT
 - Install and set-up Samba for easy remote configuration
 - Install and set-up git for backups and sharing your configuration
 - Organise your configuration with packages, includes and secrets
 - Back up your configuration in case of system failure