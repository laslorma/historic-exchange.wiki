# Google Cloud Server
NOTA: Usar debian 8 ! ya que debian 9 trae maria db en lugar de mysql y es un mayen hacerlo funcionar con jhipster, y trae otros errores además de eso.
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

``` 
sudo apt-get install bzip2 
```

Test with sudo

```
sudo docker-compose -f src/main/docker/mysql.yml up -d

sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys C2518248EEA14886
```

## Java:
### Manage Java

```
sudo update-alternatives --config java
```
https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-debian-8

## Node
https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions

## Yarn:
`` sudo apt-get install bzip2 ``
luego:
https://yarnpkg.com/lang/en/docs/install/#linux-tab
luego 

``yarn install ``

## Git
https://www.digitalocean.com/community/tutorials/how-to-install-git-on-debian-8

## Mysql
https://www.linode.com/docs/databases/mysql/how-to-install-mysql-on-debian-8

Editar 

`sudo emacs /etc/mysql/my.cnf `

Agregar

```
[mysqld]
secure-file-priv = ""
```
Para permitir correr 
```
LOAD DATA INFILE '/home/ernesto/historic-exchange/DB/exchange_rate.mssql' INTO TABLE exchange_rate
  FIELDS TERMINATED BY ','
  LINES TERMINATED BY '\n'
  IGNORE 1 LINES;

```

## PhpMyAdmin
Agregar bases de datos remotas en
/Users/poolebu/Sites/phpmyadmin/config.inc.php



## Nginx

``
ernesto@instance-3:/etc/nginx/sites-available/$ sudo emacs bolivar-historico.com 
sudo ln -s ../sites-available/bolivar-historico.com .
``
``
server {
              listen          80;
              server_name     bolivar-historico.com;
              root             /home/ernesto/historic-exchange/target/bsrate-0.0.1-SNAPSHOT;
location / {
              proxy_set_header X-Forwarded-Host $host;
              proxy_set_header X-Forwarded-Server $host;
              proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
              proxy_pass http://127.0.0.1:8050/;
}
}
``