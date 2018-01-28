**Ignore this page, it's my TODO list for what to inclde in the wiki!**



GitHub
organisation
secrets
push / pull
Dropbox
Music player
Google music
gmusicapi


ZWAVE

cat /dev/urandom | tr -dc '0-9A-F' | fold -w 32 | head -n 1 | sed -e 's/\(..\)/0x\1, /g' -e 's/, $//'



SUDO

sudo visudo

*****************************************************************

setup secrets!

setup private!

*****************************************************************
GIT

sudo su -s /bin/bash homeassistant

cd ~/.homeassistant

git init
git config --global user.email "you@example.com"
git config --global user.name "Your Name"


.gitignore
.gitattributes

ssh-keygen -t rsa -b 4096 -C "EMAIL"

eval $(ssh-agent -s)

ssh-add ~/.ssh/id_rsa

cat ../.ssh/id_rsa.pub

(Go to github > settings > ssh > add the key)

(Go to repo, get SSH url)

git remote add origin <url>

<add / commit / push>