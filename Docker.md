## Install
```` shell
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
````

## Check that all is well

```` shell
/var/lib/docker
docker version
services docker status
````
## Images Repo
Images are available in the appropriate repo, default dockerhub.com

## Pull images
```` shell
docker images
docker pull ubuntu/apache2
````
The image is now is now available locally.

if there is an error, check on dockerhub.com what the actual name is. EG apache2 may give an error

## Remove an image
```` shell
docker images
docker rmi httpd
#or supply the image id, which is preffered in most cases
````

## Containers: Run an image
```` shell
docker run -d -P httpd
docker ps -a
````
 