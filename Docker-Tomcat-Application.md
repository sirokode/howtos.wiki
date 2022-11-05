## Build tomcat app server based war file

Locate the war
```` shell
# clone or wget
wget https://github.com/sirokode/classdemos/blob/main/sampleapp.war
git clone https://github.com/sirokode/classdemos/
````

###  Dockerfile
Write docker file
```` shell
FROM tomcat
COPY sampleapp.war /usr/local/tomcat/webapps/
EXPOSE 8080
ENTRYPOINT ["catalina.sh", "run"]
#or 
````
### Build
```` shell
# assume war file in current directory

docker build -t tomcatapp:1 .
docker run -d --name mytomcatcontainer -p 8080:8080 tomcatapp:1

#test at browser or 
curl http://ip:8080
````