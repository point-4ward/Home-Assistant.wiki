On your Laptop you will need the following software:

 - Download Debian NetInstall ISO

 - - https://www.debian.org/distrib/

 - Download and install Etcher

 - - https://etcher.io/

 - Download and install Atom

 - - https://atom.io/

 - Download and install Putty

 - - https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Put your USB stick in your Laptop and open Etcher.  Select the Debian ISO file you downloaded and flash it to your USB stick.  Once finished, connect your device to a network cable, keyboard and monitor, put the USB stick in and switch the power on.  Go in to your Boot options and boot from the USB stick.

Using the up/down/left/right/tab/enter keys, navigate the menu and install  a minimal Debian (you can do this 'headless', but a desktop environment can make things easier later and gives us options of using the device for other things):

 - - Set hostname (this can be anything you like, suggest homeassistant)

 - - Guided Partitioning, All files in one partition

 - - At software selection, select Debian Desktop Environment, XFCE, SSH server and Standard System Utilities.
      (if running headless, just the latter 2)

After installing you will have a root account and a named account that you set up.  Log in as your named account.  In a terminal set up Sudo and your SSH access:

Type:
```bash
su root

apt-get install sudo

usermod -aG sudo [user]

exit

sudo nano /etc/ssh/sshd_config
```

Scroll to the line "PermitRootLogin" - change the option to "No" and uncomment the line

Now we can set a static IP address.  If you installed a desktop environment select "Network Settings" from the menu and set them up.

[ONLY IF RUNNING HEADLESS - edit /etc/dhcpcd.conf and set up the file according to these instructions -[ https://wiki.debian.org/NetworkConfiguration ] ]

Install Python 3.6.4, samba and git:
```
sudo apt-get install build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev samba git

wget https://www.python.org/ftp/python/3.6.4/Python-3.6.4.tgz
tar xzvf Python-3.6.4.tgz
cd Python-3.6.4/
./configure
make
sudo make install
```


If you're going to be using a Zwave adapter, you also need to do the following:
```bash
sudo apt-get install libudev-dev
```

If using bluetooth for device tracking, also need to do the following:
```bash
sudo apt-get install bluetooth blueman bluez python-gobject python-gobject-2
```

reboot the device:
```bash
sudo reboot
```

You can now disconnect the monitor and keyboard from the device, we will connect using SSH in the future.  To connect, open Putty on your laptop and type in the static ip address you set above and hit enter.  Then log in with the username and password you set earlier.

Your base system is now ready to install Homeassistant.
