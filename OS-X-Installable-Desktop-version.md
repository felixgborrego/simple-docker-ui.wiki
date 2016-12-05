* Using Docker for Mac **(recommended version)**

SimpleDockerUI can connect to the Docker Remote API through the default socket `unix:///var/run/docker.sock`.

More info in the [Docker Faq](https://docs.docker.com/docker-for-windows/faqs/#/how-do-i-connect-to-the-remote-docker-engine-api).

* Using Docker-machine or Boot2Docker

You need to have DOCKER_CERT_PATH environment var exported before launching SimpleDockerUI and use the URL https://{DOCKER_HOST_IP}:2375 to connect. 

You can use `docker-machine env default to find out your docker host IP and DOCKER_CERT_PATH.