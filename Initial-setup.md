# Initial setup
## ubuntu 22.04
### ssh error resolve

```sh
The default setting in Debian (and hence Ubuntu) for OpenSSH Server is to deny password-based login for root and allow only key-based login. Change this line in /etc/ssh/sshd_config:

PermitRootLogin without-password
# to
PermitRootLogin yes
# And restart the SSH server:

sudo service ssh restart
```
### change ssh key from client

```sh
ssh-keygen -R <host>
# For example
ssh-keygen -R ssh.survos.com 
# after that get ssh key auth
ssh-copy-id root@ssh.survos.com
passwod: xrcqKcpbFkXHfeCaJwjb
```
# DOKKU
## 1. Installing the latest stable version 
https://dokku.com/docs/getting-started/installation/#installing-the-latest-stable-version
To install the latest stable version of Dokku, you can run the following shell commands:

```sh
# for debian systems, installs Dokku via apt-get
wget -NP . https://dokku.com/install/v0.32.2/bootstrap.sh
sudo DOKKU_TAG=v0.32.2 bash bootstrap.sh
```
The installation process takes about 5-10 minutes, depending upon internet connection speed.

## 2. Setup SSH key and Virtualhost Settings
Once the installation is complete, you should configure an ssh key and set your global domain.

```sh
# usually your key is already available under the current user's `~/.ssh/authorized_keys` file
cat ~/.ssh/authorized_keys | dokku ssh-keys:add admin

# you can use any domain you already have access to
# this domain should have an A record or CNAME pointing at your server's IP
dokku domains:set-global survos.com
# you can also use the ip of your server
dokku domains:set-global 5.161.107.103 (optional)
# declare global env 
dokku config:set --global APP_ENV=PROD
# For buildpack deploys, Dokku will create a /app/.env file that can be used for legacy buildpacks. Note that this is not updated when 
# config:set or config:unset is called, and is only written during a deploy or ps:rebuild. Developers are encouraged to instead read from 
# the application environment directly, as the proper values will be available then.
```
## 3. Deploy your first application
```sh
# from your local machine
# the remote username *must* be dokku or pushes will fail
git clone https://github.com/survos-sites/64-demo
cd 64-demo
git remote add dokku dokku@ssh.survos.com:64-demo

```
### 3.1 PROJECT SETUP: create procfile and nginx.conf for 64-demo project

```sh
# Procfile
web:  vendor/bin/heroku-php-nginx -C heroku-nginx.conf  -F fpm_custom.conf public/

-------------------------------------
# heroku-nginx.conf
add_header X-Frame-Options "SAMEORIGIN";
add_header X-XSS-Protection "1; mode=block";
add_header X-Content-Type-Options "nosniff";

index  index.php index.html index.htm;

charset utf-8;

gzip on;
gzip_comp_level 5;
gzip_min_length 256;
gzip_proxied any;
gzip_vary on;
gzip_types
  application/atom+xml
  application/javascript
  application/json
  application/ld+json
  application/manifest+json
  application/rss+xml
  application/vnd.geo+json
  application/vnd.ms-fontobject
  application/x-font-ttf
  application/x-web-app-manifest+json
  application/xhtml+xml
  application/xml
  font/opentype
  image/bmp
  image/svg+xml
  image/x-icon
  text/cache-manifest
  text/css
  text/plain
  text/vcard
  text/vnd.rim.location.xloc
  text/vtt
  text/x-component
  text/x-cross-domain-policy;

#
#if ($http_x_forwarded_proto != "https") {
#  return 301 https://$host$request_uri;
#}

# see https://medium.freecodecamp.org/how-you-can-host-multiple-domain-names-and-projects-in-one-vps-7aed4f56e7a1
location / {
    try_files $uri $uri/ /index.php?$query_string;

    fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
    fastcgi_param DOCUMENT_ROOT $realpath_root;

    if ($request_uri ~* ".(ico|css|js|gif|jpe?g|png)$") {
                                            expires 3d;
                                            access_log off;
                                            add_header Pragma public;
                                            add_header Cache-Control "public";
                                            break;
                                    }

}

location = /icons/favicon.ico { access_log off; log_not_found off; }
location = /robots.txt  { access_log off; log_not_found off; }

error_page 404 /index.php;


location ~ /\.(?!well-known).* {
    deny all;
}
# fpm_custom.conf
php_value[memory_limit] = 256M
php_value[post_max_size] = 100M
php_value[upload_max_filesize] = 100M

-------------------------------------

```
### 3.2 GIT SETUP: commit & push
```sh
# commit changes
git add . && git commit -m "Procfile & nginx.conf with env change"
# push to dokku 
git push dokku main                                                       
```
## https://64-demo.survos.com is online