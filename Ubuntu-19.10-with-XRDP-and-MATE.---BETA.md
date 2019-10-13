# Ubuntu 19.10 with XRDP and MATE. - BETA

- rattydave/docker-ubuntu-xrdp-mate-custom:19.10
- rattydave/docker-ubuntu-xrdp-mate-custom:19.10-tools

All features as 19.04 with the following new features.
 - Ability to run a script on container startup. This is useful for installing packages that are needed.
 - You are now able to set the time zone with the TZ variable
 
 
 ```
 docker run --name RattyDAVE19.10 \
           --privileged=true \
           -p 3389:3389 \
           -e TZ="Europe/London"
           -v %LOCAL_PATH_TO_CREATEUSERS.TXT_FILE%:/root/createusers.txt \
           -v %LOCAL_PATH_TO_STARTUP.SH_FILE%:/root/startup.sh \
           -v %LOCAL_PATH_TO_HOME_DIRECTORY%:/home \
           -dit --restart unless-stopped \
           rattydave/docker-ubuntu-xrdp-mate-custom:19.10
```

- Replace %LOCAL_PATH_TO_CREATEUSERS.TXT_FILE% with the local filename of the createusers file.
- Replace %LOCAL_PATH_TO_STARTUP.SH_FILE% with the local filename of the startup.sh script. This is run after the user creation and before the service start.
- Replace %LOCAL_PATH_TO_HOME_DIRECTORY% with the local directory of the /home directorys.
- You do not need to publish port 22 only use if needed.

Example startup.sh to change locale.
```
apt-get update
apt-get -y install language-pack-de language-pack-gnome-de
locale-gen de_DE.UTF-8
update-locale LANG=de_DE.UTF-8
```