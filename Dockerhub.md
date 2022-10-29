## Dockerhub
dockerhub is a repo of images

For experience, create a free [dockerhub.com](http://dockerhub.com/) account

## Login/Logout 
To login/logout of dockerhub on cli
```` shell
docker login
docker logout
````

## Tag and push
Say you need to push the image myapp to your repo on dockerhub

```` shell
docker tag myapp:version mcowiti/myapp:version
docker push mcowiti/myapp:version

# push the sampleapp:v1 image created ealier
docker tag apollo:v1 mcowiti/apollo:v1
docker push mcowiti/apollo:v1
````

## common problems 
On push, not tagging

## Docker Trusted Registry

NB: Companies use Docker Trusted Registry (DTR) this are customized registry for organizations

## Deploy custom app to docker, push dockerhub 
* note location of war file to deploy
* author docker file, add dependencies
* build, tag, push
* deploy from repo

```` shell
#docker build -t app:v -f docker-file /location of files to depoy or copy/
docker build -t sampleapp:1.0 -f dockerfile_sampleapp /home/ubuntu/sampleapp/DevOpsClassCodes/src/test/resources
````