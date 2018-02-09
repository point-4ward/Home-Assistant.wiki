Having logged in as pi, enter the following lines one by one in to the command prompt (being careful to include the full stop at the end of the line with he word venv in it).  These commands download the dependencies we need, set up a virtual environment on an unprivileged user so that we can run homeassistant safely, and then install homeassistant itself.  If you want to copy/paste the commands you can, 'paste' in the Putty window is a right-click on the mouse:

[Python 3.6...]
sudo apt-get install build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev

wget https://www.python.org/ftp/python/3.6.0/Python-3.6.0.tgz
tar xzvf Python-3.6.0.tgz
cd Python-3.6.0/
./configure
make
sudo make install

[...]

```bash
sudo apt-get install python3 python3-venv python3-pip samba git
sudo useradd -rm homeassistant
cd /srv
sudo mkdir homeassistant
sudo chown homeassistant:homeassistant homeassistant
sudo su -s /bin/bash homeassistant
cd /srv/homeassistant
python3.6 -m venv .
source bin/activate
pip3 install homeassistant
hass
```

The last command runs homeassistant for the first time which sets up the instance.  This takes a few minutes.  Periodically try to connect to the web interface from the browser on your laptop by typing in the ip address of your pi with `:8123` after, for example `192.168.0.200:8123`

Once you get the web interface, we're going to stop homeassistant so we can set up other things.  Back in your Putty terminal window press Ctrl-C to stop the program, and type `exit` to return to the pi user.

Set up Samba so we can easily edit the configuration files from the laptop:
```bash
sudo apt-get install samba
sudo nano /etc/samba/smb.conf 
```

then copy this in to the editor (remember that paste is a right-click):
```bash
[global]
netbios name = homeassistant
server string = The Pi File Center
workgroup = WORKGROUP
hosts allow =
socket options = TCP_NODELAY IPTOS_LOWDELAY SO_RCVBUF=65536 SO_SNDBUF=65536
remote announce =
remote browse sync =

[HOME ASSISTANT]
path = /home/homeassistant/.homeassistant
comment = No comment
browsable = yes
read only = no
valid users =
writable = yes
guest ok = yes
public = yes
create mask = 0777
directory mask = 0777
force user = root
force create mode = 0777
force directory mode = 0777
hosts allow =
```

In 'getting started' we named our pi.  I suggested homeassistant,but if you used something else change it to match on the second line'netbios name'.

Now type:
```bash
sudo smbpasswd -a pi
```
type a password the one you use for the pi user is fine, then type:
```
sudo service smbd restart
```
No we'll set up auto-starting homeassistant when the pi boots, type:
```bash
sudo nano -w /etc/systemd/system/home-assistant@homeassistant.service
```
copy the following in to the file:
```bash
[Unit]
Description=Home Assistant
After=network-online.target

[Service]
Type=simple
User=%i
ExecStart=/srv/homeassistant/bin/hass -c "/home/homeassistant/.homeassistant"

[Install]
WantedBy=multi-user.target
```
now type:
```bash
sudo systemctl enable home-assistant@homeassistant.service
sudo systemctl start home-assistant@homeassistant.service
```

The homeassistant service is now running in the background.  After a few moments the web interface should come back online.

You're now ready to configure the system.  You can edit the configuration files on a samba share by lookin in Windows Explorer for your network share.