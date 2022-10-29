There are two steps to create a image:

* Author a Dockerfile
* Build and Tag

## The Docker file

```` shell
vi Dockerfile
````
### Example 1
Here is an example:
Enter the following info in the file

What we are doing is: 

* Pulling ubuntu image
* Installing nginx
* replace default nginx webpage with custom content
* start nginx
* expose app on port 80

Here is the script( lines of shell code):
```` shell
FROM ubuntu:18.04
RUN apt-get update
RUN apt-get install -y nginx vim
RUN rm /var/www/html/*

RUN echo "<H1> This is example home page </H1>" > /var/www/html/index.html
CMD /usr/sbin/nginx -g "daemon off;"

EXPOSE 80
````

Normally, when running the container, you want to map the container ports to host via -p switch

This enables access to app from the host server. To run the image from Docker file:
```` shell
docker run -p 8180:8180 -p 8280:8280
````
## Build and Tag image
You normally want to build and tag( i.e. version) the image, especially when pushing it into a repository such as dockerhub
```` shell

docker build -t apollo:v1 .

# Now check it and run it like any other images
docker images
docker run -d -P apollo:v1
````
## Build from a yaml file ( not a Dockerfile)
Many times, the application is located in some place, and you have a custom yaml file with docker instructions. To buuld an image from that application, follow these steps
* Locate the application folder
* locate the yaml file
* use the command docker build -t the-app:v1 -f the-dockerfile-yaml-file /location/where/application/is/located

```` shell
Step 1: locate stuff
git clone https://github.com/sirokode/DevOpsClassCodes

Step 2: Locate docker file
The docker file, dockerfile_sampleapp is located in /images folder (update this if needed)

Step 3: locate application
cd  /home/ubuntu/doca/DevOpsClassCodes/src/test/resources/

Step 4: build
Go back to /image folder and run the build commands
#docker build -t simplexapp:v1 -f dockerfile_sampleapp /root/DevOpsClassCodes/src/test/resources 

Step 5: run
#docker run -d -P sampleapp:v1

Step 6:  access the application
````
My example: 
```` shell
docker build -t app3:1 -f dockerfile_sampleapp /home/ubuntu/doca2/DevOpsClassCodes/src/test/resources
````
