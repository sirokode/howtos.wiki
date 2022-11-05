You can specify port binding to the container

### Nginx
Run nginx, name the contain, expose to host port (1st paramter)

```` shell
docker run --name mynginx1 -p 80:80 -d nginx
````
### Apache2

```` sh
docker run --name mynginx1 -p 80:80 -d ubuntu/apache2
````
### Manage webapp content
Nginx (or other app) container has content and config, how update this?

See latest for how to control content eg=/usr/share/nginx/html, readonly 