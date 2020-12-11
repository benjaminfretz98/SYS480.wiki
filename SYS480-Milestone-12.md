---
# **`Milestone 12`**
---
### `Overview`
---
This milestone we learned how to use docker containers and networking. We first manually created docker containers with environmental variables, then pushed those into a docker-compose.yml file. After this we learned how to use bind mounts in docker so we can control contents within a container from a remote machine. There are options to make them read-only (for security purposes) but this time we did not do this. Once bind mounts were understood, I wrote a simple docker-compose.yml file that utilizes a bind-mount to grab contents for the nginx index.html.

---
### `Useful Docker Commands`
---
* `docker container run -it -d --name <new container name> --network <network name> <image>`
* `docker container ls` or `docker ps` shows all docker containers
* `docker container exec -it <container name> <CLI shell>` connects to that container and specifies the shell
* `docker container rm -f <container name>` deletes a docker container
* `docker network create --driver bridge <new-network-name>` This creates a bridged virtual network
* `docker network ls` displays current docker networks
* `docker network inspect <network name>` displays information about the chosen docker network
* `docker network disconnect <network name> <container name>` disconnects a docker container from a given network
* `docker network connect <network name> <container name>` connects a docker container to a given network
* `docker volume ls` displays current docker volumes
* `docker system prune -a` cleans all unused files from the system
---
### `Docker Networking`
---
By default, docker creates a virtual network for the containers to use. You can create containers that will default to this network and they can access each other by IP address. We want to be able to access these containers by name, so we need to create a non-default virtual docker network.
* `docker network create --driver bridge 480-bridge` creates a bridged virtual network named 480-fretz
* `docker container run -it -d --name nginx1 --network 480-bridge nginx:alpine` creates new docker container on the newly created network
* `docker container run -it -d --name nginx2 nginx:alpine` creates second docker container on a default network
* `docker network disconnect bridge nginx2` disconnects the default network from the second docker instance
* `docker network connect 480-bridge nginx2` connects the docker container to the newly created network
The two docker containers should now be able to ping each other by hostname due to docker's internal DNS for user-created networks.
* `docker container exec -it nginx1 ash` connects to the new box using the hostname and "ash" as the shell type \
Once pings by hostname work successfully, remove all the containers and prune the system
* `docker container rm -f nginx1 nginx2` removes both containers
* `docker system prune -a` 

---
### `Exposing a port`
---
To expose a port of a docker container, you must specify the port to open from both the outside and from the container (example below). This command will run nginx within a docker container and open its port 80 as well as the host computer's external port 80. The --publish flag syntex is <external port:container port>.
* `docker container run -it -d --name nginx-exposed --publish 80:80 --network 480-bridge nginx:alpine` \ 
With this command run, it is now possible to access the containerized nginx instance from an external box which can access the docker host (in our case xubuntu can browse to nginx using super4's address)

To further understand exactly how the networking works, use netstat to see which ports are listening and where.
* `sudo netstat -tupan | grep :::80` will show that the current connection is running through the docker-proxy (meaning a bridged docker network)

Delete the instance then relaunch it but specify the host network instead of the custom 480-bridge.
* `docker container rm -f nginx-exposed`
* `docker container run -it -d --name nginx-exposed --network host nginx:alpine` \
* `sudo netstat -tupan | grep :::80` will now show that the connection is running directly on the host and not through docker proxy.
* `docker container stop nginx-exposed` to shutdown the container
* `sudo netstat -tupan | grep :::80` ensure that it is no longer listening.

---
### `Docker Wordpress and MYSQL`
---
The first step to this part of the milestone is to clean the system completely.
* `docker container rm -f nginx-exposed` to delete the last existing container
* `docker ps` to check no containers exist
* `docker system prune -a` to clean the system

Now we create a new virtual network and run two docker containers (one wordpress and one mysql), establishing some necessary variables in the process.
* `docker network create --driver bridge 480-wordpress` creates the 480-wordpress virtual bridged network
* `docker container run --detach --tty --interactive --name mysql1 --network 480-wordpress --env MYSQL_ROOT_PASSWORD=password --env MYSQL_DATABASE=wordpress --env MYSQL_USER=wordpress --env MYSQL_PASSWORD=password mysql:5.7`
* `docker container run --detach --tty --interactive --name wp1 --network 480-wordpress --publish 80:80 --env WORDPRESS_DB_HOST=mysql1:3306 --env WORDPRESS_DB_NAME=wordpress --env WORDPRESS_DB_USER=wordpress --env WORDPRESS_DB_PASSWORD=password wordpress:latest`

---
### `Docker-Compose`
---
Once the above wordpress/mysql step worked properly, delete both instances and convert those two commands into a docker-compose.yml file. The file I used can be found here
