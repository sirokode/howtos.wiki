There are two steps to create a image

author a Dockerfile

Build and Tag

The Docker file

```` shell
vi Dockerfile
````
Here is an example:
Enter the following info in the file

What we are doing is: 

* Pulling ubuntu image
* Installing nginx
* replace default nginx webpage with custom content
* start nginx
* expose app on port 80
````
Here is the script( lines of shell code)
```` shell
FROM ubuntu:18.04
RUN apt-get update
RUN apt-get install -y nginx vim
RUN rm /var/www/html/*

RUN echo "<H1> This is example home page </H1>" > /var/www/html/index.html
CMD /usr/sbin/nginx -g "daemon off;"

EXPOSE 80
````