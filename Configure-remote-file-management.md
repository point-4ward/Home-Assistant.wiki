*****************pick up from here if backup from zip


```
cd /opt/
nano .stignore
```

Paste the following:

```
*mariadb*
*.db*
```

Save&Exit

```
cd docker/
docker-compose up -d syncthing
```
************** not syncthing if backed up from zip

(Portainer should now show 7 running containers)

Check the Syncthing interface is reachable at `http://DEVICE_IP:8384`

On the Syncthing interface:
 - Choose whether to allow stats
 - Tap Actions > Settings > GUI
 - Set GUI Authentication user to SYNCTHING_USERNAME and GUI Authentication passowrd to SYNCTHING_PASSWORD, tick the box for 'Use HTTPS for GUI', click save.
 - Tap Add remote device
 - Select your **laptop** (should be found, if not get the device ID's from Actions > Show ID and enter them manually)
 - Select sharing tab and tick the Default folder box and click save
 - Accept the share on your **laptop**, and as above tick the default folder box in the sharing tab before saving.

Watch to make sure they're syncing - may take a while, leave it running in the background but don't modify any files in /opt until Sync is completed to ensure there are no orphans.  After they have fully synced once, the files will always sync the latest versions so you can edit files on your laptop and it will update on Device and vice versa.  You can even update files on your laptop when you're offline and it will sync when you're online again.  In the event that you make some changes to a file on your laptop offline, and before the instances reconnect you make conflicting changes to the same file on your device, SyncTrazor will notify you and provide options to resolve the conflicts.

If you desperately want to you can set a GUI username and password for your **Laptop**'s Syncthing interface, but generally this is protected by your **laptop** login so in most cases it is unnecessary.


****** if backup from zip, check all containers are reachable (end, or double check the rest is working)