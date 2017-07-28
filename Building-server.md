# Google Cloud Server
## Docker
https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-docker


Docker compose
```
https://docs.docker.com/compose/install/

sudo -i

curl -L https://github.com/docker/compose/releases/download/1.14.0/docker-compose-`uname -s`-`un
ame -m` > /usr/local/bin/docker-compose

chmod +x /usr/local/bin/docker-compose

exit
```

`` sudo apt-get install bzip2 ``

Test with sudo

`` 
sudo docker-compose -f src/main/docker/mysql.yml up -d

sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys C2518248EEA14886
``

## Java:
https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-debian-8

## Node
https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions

## Yarn:
https://yarnpkg.com/lang/en/docs/install/#linux-tab
## Git
https://www.digitalocean.com/community/tutorials/how-to-install-git-on-debian-8