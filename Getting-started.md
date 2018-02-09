On your Laptop you will need the following software:

 - Download Raspian Stretch Lite

 - - https://www.raspberrypi.org/downloads/raspbian/

 - Download and install Etcher

 - - https://etcher.io/

 - Download and install Notepad++

 - - https://notepad-plus-plus.org/download/v7.5.4.html

 - Download and install Putty

 - - https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Put your sd card in your computer and open Etcher.  Select the Raspian Stretch file you downloaded and flash it to your sd card.  Once finished, connect your pi to a network cable, keyboard and monitor, put the sd card in and switch the power on.  After the initial flurry of text you will be greeted with a login prompt.

Username is **pi**
Password is **raspberry**

Type the following command to update the OS:
```bash
sudo apt-get update && sudo apt-get upgrade -y
```

Then type the following to configure your Pi:
```bash
sudo raspi-config
```

Using the up/down/left/right/tab/enter keys, navigate the menu to change the following options:

 - Change user password

 - Network options
 - - Set hostname (this can be anything you like, suggest homeassistant)

 - Interfacing options
   - - SSH, enable the server 
 
 - Localization options
   - - Timezone, select yours from the list
   - - Keyboard layout, set to your local variation from the lists
   
Finish

It will ask "Would you like to reboot now" - select no

Type:
```bash
sudo nano /etc/dhcpcd.conf
```

 [ https://wiki.debian.org/NetworkConfiguration ]

Scroll to the bottom of this file and set up a static ip address for your homeassistant instance (it will make things much easier later on)  Add the following lines beneath all the gumph that's already there:
```bash
interface wlan0

static ip_address=192.168.0.200/24  
static routers=192.168.0.1      
static domain_name_servers=192.168.0.1
```

(The bottom two lines should be your router's ip address, the ip_address line should be on the same subnet (the first three numbers should match the router).

Press Ctrl-X , press Y to save, press enter to confirm.

reboot the pi:
```bash
sudo reboot
```

You can now disconnect the monitor and keyboard from the pi, we will connect using SSH in the future.  To connect, open Putty on your laptop and type in the static ip address you set above and hit enter.  Then log in with username pi, and the password you set earlier.

If you're going to be using a Razberry board for zwave, you need to do the following:
```bash
sudo nano /boot/config.txt
```
and add the lines
```bash
core_freq=250
dtoverlay=pi3-disable-bt
```
to the file, save and exit (Ctrl-X, Y, enter), then
```bash
sudo systemctl disable serial-getty@ttyAMA0.service
sudo apt-get install libudev-dev
sudo usermod -a -G dialout homeassistant
```

If using bluetooth for device tracking, also do the following:
```bash
sudo apt-get install bluetooth blueman bluez python-gobject python-gobject-2
```

Now we'll...
```bash
sudo reboot
```
...the pi one more time to ensure that everything is correctly loaded ready to install homeassistant.