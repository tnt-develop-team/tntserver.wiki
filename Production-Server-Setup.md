This document describes how the production server is setup

## Install JDK8
refer the [Develop Environment Setup](https://github.com/tnt-develop-team/tntserver/wiki/Develop-Environment-Setup): section **JDK**
## Install docker
refer the [Develop Environment Setup](https://github.com/tnt-develop-team/tntserver/wiki/Develop-Environment-Setup): section **Install Docker**
## Install docker-compose
refer the [Develop Environment Setup](https://github.com/tnt-develop-team/tntserver/wiki/Develop-Environment-Setup): section **Install Docker-compose**
## Setup Jenkins
Jenkins is used to download release jar and restart tntserver to reload it.
Https is used for protection.
### * Install Jenkins refer [this](https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubunt) for details. Here is brief command:
```
wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
```
### * Prepare key store for https certificate
```
cd ~
keytool -genkey -keyalg RSA -alias selfsigned -keystore jenkins_keystore.jks -storepass ****** -keysize 4096
```
The last command will create a self signed key store file (jenkins_keystore.jks) in the home folder. ****** is the password.

### * Configure Jenkins with Https
```
sudo /etc/init.d/jenkins stop
sudo cp ~/jenkins_keystore.jks /var/lib/jenkins/
sudo chown jenkins /var/lib/jenkins/jenkins_keystore.jks
sudo chgrp jenkins /var/lib/jenkins/jenkins_keystore.jks
sudo nano /etc/default/jenkins
```
Change the file content, change the JENKINS_ARGS value:
```
JENKINS_ARGS="--webroot=/var/cache/$NAME/war --httpPort=-1 --httpsPort=8443 --httpsKeyStore=$JENKINS_HOME/jenkins_keystore.jks --httpsKeyStorePassword=******"
```
Here ****** is the key store password
Then start jenkins
```
sudo /etc/init.d/jenkins start
```
Then you can access jenkins using https://ip:8443/

## TnT Server setup
TnT Server files are put in the /home/tntuser/tntserver

* Create folder structure

`mkdir ~/tntserver`


* Create deploy script for jenkins

```
cd ~/tntserver
nano tntserver_deploy.sh
``` 
paste file content from git prod_scripts folder

* change file permission

`
chmod 755 tntserver_deploy.sh
`



 


