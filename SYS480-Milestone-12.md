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
Once the above wordpress/mysql step worked properly, delete both instances and convert those two commands into a docker-compose.yml file. The file I used can be found [here](https://github.com/benjaminfretz98/SYS480/blob/master/480/docker/docker-compose.mysql-wp.yml).
* `docker container rm -f mysql1 wp1` to delete both containers
* `docker system prune -a` to clean the system
* `docker version` to find the version of docker-compose you should use
* `docker-compose up -d` should utilize the docker compose file (so long you are in the same directory as it) to recreate both boxes automatically
* `docker network ls` then `docker network inspect docker_default` will show both containers and their IPs among other information.

Now you can configure wordpress again and write your first blogpost. Save the blogpost. Test how the "volume" stores this information for you.
* `docker volume ls` then `docker volume inspect docker_mysql-data` will show you information about the data stored in your mysql server.
* `sudo ls -l /var/lib/docker/volumes/docker_mysql-data/_data` is the filepath of where my data was being stored. Test this storage by shutting down then recreating the docker containers and make sure your blogpost is still there. 
* `docker-compose down` to shut down the docker containers
* `docker system prune -a` to clear the system
* `docker volume ls` to see that your docker_mysql-data volume is still there
* `docker-compose up -d` to recreate the docker containers

The previously created blog post should still be on your wordpress server when it comes back up.

---
### `Bind Mounts`
---
First we will test how a bind mount works, then we will implement it into a docker-compose.yml file to create a containerized nginx session with a root html directory that is bound to a local directory on the docker master computer.
* `cd ~` change directory to home directory of docker controller account on docker master box
* `mkdir bind-mount` to create the directory we will bind to our containers
* `cd bind-mount` to move within the directory
* `echo $(hostname) - $(whoami) > index.html` to create a test index.html inside the directory

Once the test index.html is within the bind-mount directory on the docker controller, run an instance and bind it's root html directory to this bind-mount directory.
* `docker container run --detach --name apache1 --publish 80:80 -v $(pwd)/bind-mount:/usr/local/apache2/htdocs/ httpd` to create container
* `docker container exec -it apache1 bash` to connect to the instance
* `cd /usr/local/apache2/htdocs/` to move to the root html directory for the apache instance
* `cat index.html` should show the information that was pushed to the file inside the bind-mount directory on the docker controller

You can test how this works by going back to the bind-mount directory on the docker controller and running something like
* `echo testing-bind-mount >> index.html` This should live update the index.html page being utilized by the containerized apache session.

Once this works, I created this [docker-compose.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/docker/docker-compose.yml) file to launch a docker nginx container and utilize a bind-mount for its root html directory. This compose file mounts nginx to port 8080 externally, so that is how we will be able to reach it.

Test by browsing to http://super4:8080 then ensure the bind-mount will live update the nginx homepage and the previously created apache with a simple echo on the docker controller to the file
* `echo test-nginx-and-apache >> index.html`

This is the end of Milestone 12. 