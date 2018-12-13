Set up your router to forward -
 - external port 443 -> DEVICE_IP port 443
 - external port 80 -> DEVICE_IP port 80

Go to duckdns.org and setup account with EMAIL

Create a domain, jot it down in the space you left for DUCKDNS_DOMAIN (including the .duckdns.org suffix)

From the page copy and paste your token in to the space you left for DUCKDNS_TOKEN

```
cd /opt/
mkdir duckdns
```

(If permission denied - 

```
	sudo chown -R user:user /opt
	mkdir duckdns
```

)

```
cd duckdns/
nano duck.sh
```

Paste the following:

```
echo url="https://www.duckdns.org/update?domains=DUCKDNS_DOMAIN&token=DUCKDNS_TOKEN&ip=" | curl -k -o /opt/duckdns/duck.log -K 
```

Save&Exit


*****************rejoin here if unzipped backup*****************

```
chmod 700 duck.sh
crontab -e
```

Press 1 (to select nano) - then paste..

```
*/5 * * * * /opt/duckdns/duck.sh >/dev/null 2>&1
```

Save&Exit

```
cat duck.log
```

(expect OK)

```
wget https://dl.eff.org/certbot-auto
chmod 755 certbot-auto
./certbot-auto certonly --standalone --preferred-challenges http-01 --email EMAIL -d DUCKDNS_DOMAIN
```

Enter USER_PASSWORD if prompted

Y to install the packages

(wait a few moments whilst the packages install)

A to agree to the terms and conditions

Decide whether to allow the EFF to contact you (Y/N)

Decide on, and jot down, a HOMEASSISTANT_SUBDOMAIN (such as 'ha' or 'hass') and a PORTAINER_SUBDOMAIN (such as 'portainer')

```
./certbot-auto certonly --standalone --preferred-challenges http-01 --email EMAIL -d HOMEASSISTANT_SUBDOMAIN.DUCKDNS_DOMAIN
./certbot-auto certonly --standalone --preferred-challenges http-01 --email EMAIL -d PORTAINER_SUBDOMAIN.DUCKDNS_DOMAIN
cd /opt/docker/
```



******************************************* if backed up from zip skip to configure backups....

```
docker-compose up -d organizr
```

Check the Orgainizr interface is reachable by visiting `http://DEVICE_IP`

On the Orgainizr interface:

 - Configure ORGANIZR_USERNAME and ORGANIZR_PASSWORD

```
cd organizr/nginx/site-confs/
nano default
```

Paste the following:

```
# Redirect all http traffic to https
server {
    listen 80;
    return 301 https://$host$request_uri;
}

# Portainer Upstream
upstream portainer {
    server DEVICE_IP:9000;
    keepalive 32;
}

# Home Assistant Upstream
upstream homeassistant {
    server DEVICE_IP:8123;
    keepalive 32;
}

# Organizr Upstream
upstream organizr {
    server DEVICE_IP:443;
    keepalive 32;
}

server {
        listen 443 ssl http2;

        root /config/www;
        index index.html index.htm index.php;

        server_name PORTAINER_SUBDOMAIN.DUCKDNS_DOMAIN;

        client_max_body_size 0;

        ssl_certificate /etc/letsencrypt/live/PORTAINER_SUBDOMAIN.DUCKDNS_DOMAIN/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/PORTAINER_SUBDOMAIN.DUCKDNS_DOMAIN/privkey.pem;
        ssl_protocols TLSv1.1 TLSv1.2;
        ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4";
        add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
        ssl_prefer_server_ciphers on;

        location / {
                proxy_pass http://portainer/;
                proxy_http_version 1.1;
                proxy_set_header Connection "";
        }

        location /api/websocket/ {
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
                proxy_http_version 1.1;
                proxy_pass http://portainer/api/websocket/;
        }
}

server {
        listen 443 ssl http2;

        root /config/www;
        index index.html index.htm index.php;

        server_name HOMEASSISTANT_SUBDOMAIN.DUCKDNS_DOMAIN;

        client_max_body_size 0;

        ssl_certificate /etc/letsencrypt/live/HOMEASSISTANT_SUBDOMAIN.DUCKDNS_DOMAIN/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/HOMEASSISTANT_SUBDOMAIN.DUCKDNS_DOMAIN/privkey.pem;
        ssl_protocols TLSv1.1 TLSv1.2;
        ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4";
        add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
        ssl_prefer_server_ciphers on;

        location / {
                proxy_pass http://homeassistant/;
                proxy_http_version 1.1;
                proxy_set_header Connection "";
        }

    location /api/websocket {
            proxy_pass http://homeassistant/api/websocket;
            proxy_set_header Host $host;

            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
    }
}

server {
    listen 443 ssl http2 default_server;
    server_name DUCKDNS_DOMAIN;
    root /config/www/Dashboard;
    index index.html index.htm index.php;

    client_max_body_size 0;

    #SSL settings
    ssl_certificate /etc/letsencrypt/live/DUCKDNS_DOMAIN/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/DUCKDNS_DOMAIN/privkey.pem;
    ssl_protocols TLSv1.1 TLSv1.2;
    ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4";
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
    ssl_prefer_server_ciphers on;

    location / {
        try_files $uri $uri/ /index.html /index.php?$args =404;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        # With php5-cgi alone:
        fastcgi_pass 127.0.0.1:9000;
        # With php5-fpm:
        #fastcgi_pass unix:/var/run/php5-fpm.sock;
        fastcgi_index index.php;
        include /etc/nginx/fastcgi_params;
    }

    # BLOCK ORGANIZR DASHBOARD FILES
    location ~ /loginLog.json|chat.db|users.db|org.log {
        return 404;
    }

    location /auth-admin {
        internal;
        proxy_pass http://organizr/auth.php?admin;
        proxy_set_header Content-Length "";
    }

    location /auth-user {
        internal;
        proxy_pass http://organizr/auth.php?user;
        proxy_set_header Content-Length "";
    }
}
```

Save&Exit

```
cd /opt/docker/
docker restart organizr
```

Check the following services are reachable:

 - DUCKDNS_DOMAIN = organizr
 - HOMEASSISTANT_SUBDOMAIN.DUCKDNS_DOMAIN = homeassistant
 - PORTAINER_SUBDOMAIN.DUCKDNS_DOMAIN = portainer

(Portainer should now show 6 containers running)
