We add docker to the jenkins pipeline for image building

We will uild an image with jenkins and push to image repo

To do so:

* Docker must be installed on the jenkisn VM

* Grant jenkins perms to docker stuff


#check that jenkins can do docker
```` sh
sudo su - jenkins
docker ps
````
If unable to do so, follow below to grant

### Grant jenkins user docker privileges

```` sh
sudo usermod -aG docker jenkins
echo -e 'jenkins ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/jenkins
service jenkins restart

#Create build directory, change ownership to jenkins

mkdir /opt/deploy
chown jenkins:jenkins /opt/deploy
````

### Update package job
Add post build step on the package job( or add another job)

Under configure, Build steps, add a build step, select shell job
Add these command for a shell script to build image 
Here we are:
* copying the application war to deploy dir
* create a docker file
* build an image and push to docker hub
```` sh
cd /opt/deploy
sudo cp /var/lib/jenkins/workspace/5_package/target/addressbook.war .
sudo rouch Dockerfile
sudo chmod 777 Dockerfile
cat<<EOT>Dockerfile
FROM tomcat:8
ADD addressbook.warc/usr/local/tomcat/webapps/
CMD "catalina.sh" "run"
EXPOSE 8080
EOT
sudo docker build -t mcowiti/sample2:$BUILD_NUMBER .
sudo docker login -u mcowiti -p *****
sudo docker push mcowiti/sample2:BUILD_NUMBER
````
