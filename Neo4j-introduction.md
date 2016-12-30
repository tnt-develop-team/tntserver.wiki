##Run Neo4J in docker

Please follow development environment setup document to run Neo4j in docker using docker-compose. 
Docker image is just like DVD/CD disk, it does not contains any user data.
When you use `docker run` or `docker-compose up` command, it will create a docker container based on the image.
docker container just like a running vm, which contains user data. you can start/stop docker container like a vm.
the user data will exists in the container until you remove the container using command.
In our project, we remove the container when all tests finishes to wipe out all user data avoid the impact of dirty user data.
Here is some basic command:
`docker images` - list all images on you machine.
`docker ps` - list all running containers on your machine.
`docker ps -a ` : to list all docker containers including stopped containers

##Research on the Neo4J management Web: http://localhost:7474/

##How Neo4J stores data? What is the counterpart of tables, relations.

![Graph Database vs. Relational Database](https://docs.google.com/uc?id=0B30rTy6MoHEBbmc5aV9HSGgyd1U)

![Graph Database vs. Relational Database](https://docs.google.com/uc?id=0B30rTy6MoHEBdHROaW5IeEhVckE)