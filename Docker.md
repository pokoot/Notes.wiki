### Toolbox

    docker-machine start
    docker-machine restart

### Docker

    $ docker images

    $ docker pull mysql
    $ docker pull mysql:5.7

### Show a running docker containers
    $ docker ps
    $ docker ps -a

### Shows non running docker containers
    docker ps -f "status=exited"

### Remove image
    $ docker rmi mysql:5.7
    $ docker rmi 718a6da099d8 

### Removing a container
    $ docker st op random_name
    $ docker rm random_name

    or 

    $ docker rm -f random_name

### Run an image and become containers, -d is (daemon) meaning running on background
    $ docker run -d mysql

### Port forwarding from my host port (9090) and my container port (80)
    $ docker run -d -p 9090:80 nginx:alpine
    $ docker run -d -p 80:80 nginx:alpine        
    
### Running on docker toolbox
    $ docker-machine ip default
    192.168.99.101

    // Creating images from a dockerfile (./)
    $ docker build --tag centos_apache:v1 ./
    $ docker build --tag centos_apache:v2 -f Dockerfile_v2 ./    
    $ docker run -d -p 80:80 --name centos_v1 centos_apache:v1
    $ docker run -d -p 443:443 --name app app:v1

### Going inside a container (ti = terminal interactive)
    $ docker exec -ti app bash

### Remove unused containers
    $ docker system prune
    $ docker rmi $(dock docker images -f dangling=true -q)

    // See log files
    $ docker logs app

### Copy files to container
    $ docker cp test.html container_name:/var/www/html/test.html
  
### Copy files from the container to local host
    $ docker cp app:/etc/php.ini ./

### Make a container to an image
    $ docker commit app app:latest   

### Volumes
    $ docker volume create mysql_volume
    $ docker volume ls 
    $ docker volume prune

### Volume location
    $ docker info | grep -i root
    /mnt/sda1/var/lib/docker

### Network
    $ docker network ls
    $ docker network inspect bridge
    $ docker network prune  
  


