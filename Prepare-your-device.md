Attach USB stick, network cable, keyboard and monitor to your device

power it on and enter the BIOS, set it to boot from USB

Follow these steps page by page to install a minimum debian base:

 - Graphical install

 - select language

 - set location

 - set keyboard layout

 - set hostname

 - leave domain name blank

 - add ROOT_PASSWORD

 - add USER for your name

 - add USER again for your username

 - add USER_PASSWORD

 - guided - use entire disk

 - select correct disk

 - all files in one partition

 - finish and write the changes to disk - confirm yes

(wait a few moments whilst the base system installs)

 - select country

 - select nearest server for download

 - leave proxy blank

(wait a few moments whilst the package manager configures)

 - choose whether to participate in the package use survey

(wait a few more moments whilst the package manager finishes configuring)

 - select SSH server and standard system utilities (deselect evrything else)

(wait a few moments whilst the packages are installed)

Hitting finish rebbots the machine.  When you do this re-enter BIOS, setting it to boot from the Hard Drive, remove the USB stick and allow the system to boot.



Now we will configure the base packages that we need and setup the user account correctly...

At login enter 'root'

enter ROOT_PASSWORD

Now type in the following commands...

```
apt-get update && apt-get upgrade -y
apt-get install -y sudo curl python-pip python-gobject python-gobject-2 git zip bluetooth blueman bluez
```

(if you're not planning to use bluetooth you can take the last 3 off the end)

(wait a few moments whilst the packages install)

```
usermod -aG sudo USER
exit
```

You should now be back to the login screen.  From this point on we will use your 'priveleged user' (USER).  We will configure SSH and a static IP. ...


At login enter USER

enter USER_PASSWORD

```
sudo nano /etc/ssh/sshd_config
```

enter USER_PASSWORD

Scroll to the line "PermitRootLogin" 

remove the # from the start of the line and change it to `PermitRootLogin no`

Save&Exit

```
ip a
```

note name of interface (enp4s0 / eth0 / etc) and jot it down under NETWORK_DEVICE

```
sudo nano /etc/network/interfaces
```

find the line

```
iface NETWORK_DEVICE inet dhcp
```

change to...

```
iface NETWORK_DEVICE inet static
    address DEVICE_IP
    netmask 255.255.255.0
    gateway ROUTER_IP
```

Save&Exit

```
sudo reboot
```

At login enter USER

enter USER_PASSWORD

```
ip a
```

check that the ip address for NETWORK_DEVICE matches DEVICE_IP

```
exit
```

You can now disconnect monitor and keyboard.  You should now  rarely ever need to actually plug a keyboard in to the device as we will configure it from our laptop.