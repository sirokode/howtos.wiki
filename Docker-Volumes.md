To retain/exchange info with host machine, eg logs, from a contain, use volumes

### Add/inspect volume

```` sh
docker volume create vol2
docker volume inspect vol2
````
Now, when run image,  attach container logging to volume created. Locate the mount point and utilize:

```` sh
docker run -d -P -v vol2:/usr/local/tomcat/logs tomcat
#Removing container does not remove volume


docker volume rm vol2
````