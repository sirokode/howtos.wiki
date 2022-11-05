## Build tomcat app server based war file

###  Dockerfile
```` shell
FROM tomcat
COPY ROOT.war /usr/local/tomcat/webapps/
Build run
````
### Build
```` shell
# assume war file in current directory
docker build -t tomcatapp:1 .
docker run -d --name mytomcatcontainer -p 8080:8080 tomcatapp:1

#test at browser or 
curl http://ip:8080
````