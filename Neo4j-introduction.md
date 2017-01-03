##Run Neo4J in docker

Please follow development environment setup document to run Neo4j in docker using docker-compose. 
Docker image is just like DVD/CD disk, it does not contains any user data.

When you use `docker run` or `docker-compose up` command, it will create a docker container based on the image.
docker container just like a running vm, which contains user data. you can start/stop docker container like a vm.

the user data will exists in the container until you remove the container using command.
In our project, we remove the container when all tests finishes to wipe out all user data avoid the impact of dirty user data.

Here is some basic command:

* `docker images` - list all images on you machine.
* `docker ps` - list all running containers on your machine.
* `docker ps -a ` : to list all docker containers including stopped containers

##Research on the Neo4J management Web: http://localhost:7474/

##How Neo4J stores data? What is the counterpart of tables, relations.

![Graph Database vs. Relational Database](https://docs.google.com/uc?id=0B30rTy6MoHEBbmc5aV9HSGgyd1U)

![Graph Database vs. Document Database](https://docs.google.com/uc?id=0B30rTy6MoHEBdHROaW5IeEhVckE)

![Partner and Vukotic's Experiment](https://docs.google.com/uc?id=0B30rTy6MoHEBbGhwX0M1ZW0ycWM)

![Building Block 1: node](https://docs.google.com/uc?id=0B30rTy6MoHEBcS1SYjZPZzhWMHM)

![What is Cypher](https://docs.google.com/uc?id=0B30rTy6MoHEBZFpxdjJEaFA2ZTg)

![A Document](https://docs.google.com/uc?id=0B30rTy6MoHEBeUY0aWdqVzFHcWs)

![Documents](https://docs.google.com/uc?id=0B30rTy6MoHEBZGttelNIT0VSRm8)

![Document database](https://docs.google.com/uc?id=0B30rTy6MoHEBaVlKN2RfWHdPaUU)

![A Social Graph](https://docs.google.com/uc?id=0B30rTy6MoHEBcGRCQXhnX2dCZ0k)

![A Social Graph](https://docs.google.com/uc?id=0B30rTy6MoHEBaEtGTUdhMTR1ek0)

![Security](https://docs.google.com/uc?id=0B30rTy6MoHEBak5Gb0RUNHVZUkU)

![Security](https://docs.google.com/uc?id=0B30rTy6MoHEBak5Gb0RUNHVZUkU)

![Logistics](https://docs.google.com/uc?id=0B30rTy6MoHEBU3YtYVRiRUJpYW8)

http://www.google.com/url?q=http%3A%2F%2Fwww.slideshare.net%2FMDavidAllen1%2Ffamily-tree-of-data-provenance-and-neo4j-46405323&sa=D&sntz=1&usg=AFQjCNGOwzPAqQu_Rz8Fo540AX8y1YnhEA