This document describes how the production server is setup

## Install JDK8
refer the [Develop Environment Setup](https://github.com/tnt-develop-team/tntserver/wiki/Develop-Environment-Setup): section **JDK**
## Install docker
refer the [Develop Environment Setup](https://github.com/tnt-develop-team/tntserver/wiki/Develop-Environment-Setup): section **Install Docker**
## Install docker-compose
refer the [Develop Environment Setup](https://github.com/tnt-develop-team/tntserver/wiki/Develop-Environment-Setup): section **Install Docker-compose**
## Setup Jenkins
Install Jenkins refer [this](https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubunt) for details. Here is brief command:
```
wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
```
Jenkins is used to download release jar and restart tntserver to reload it.
Jenkins is hosted in docker container and https is used for protection.
To setup the jenkins server:
* Prepare key store for https certificate
```
cd ~
mkdir jenkins_home
cd jenkins_home
keytool -genkey -keyalg RSA -alias selfsigned -keystore jenkins_keystore.jks -storepass $JENKINS_KEY_PASS -keysize 4096
```
The last command will create a self signed key store file in the jenkins_home folder. Password is set by the environment variable.

* Create Jenkins container
```
docker run --name prod_jenkins -v /home/tntuser/jenkins_home:/var/jenkins_home -p 8443:8443 jenkins --httpPort=-1 --httpsPort=8443 --httpsKeyStore=/var/jenkins_home/jenkins_keystore.jks --httpsKeyStorePassword=$JENKINS_KEY_PASS
```
The command created a docker container named prod_jenkins which runs jenkins server.
* Create linux daemon(service) to start/stop container with OS
```
sudo nano /lib/systemd/system/jenkins.service
```
Here is the file content:
```
[Unit]
Description=Start Jenkins dockers for production delployment
Documentation=see wiki 
After=docker.service
Requires=docker.service

[Service]
ExecStart=/usr/bin/docker start prod_jenkins
ExecStop=/usr/bin/docker stop prod_jenkins
RemainAfterExit=yes 

[Install]
WantedBy=multi-user.target
```
Enable the service and restart it
```
sudo systemctl enable jenkins.service
sudo systemctl daemon-reload && sudo service jenkins restart
```
Then you can access jenkins using https://ip:8443/


 


