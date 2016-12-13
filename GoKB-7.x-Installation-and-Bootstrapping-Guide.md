This document explains how to set up a local clean gokb server and synchronise the data with the live GoKB server. 

# Base Server

These instructions are based upon an AWS t2.large EC2 instance running (Ubuntu Server 16.04 LTS (HVM), SSD Volume Type - ami-0d77397e). 

## Background

Always worth checking base packages are up to date

    sudo su - root
    apt-get update
    apt-get dist-upgrade

## Required Dependencies

### Java

gokb needs java 8. The Webupd8 team provide  a ppa: https://launchpad.net/~webupd8team/+archive/ubuntu/java

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    apt-get install oracle-java8-installer
    ## Accept the license agreement screen

### Tomcat

The app needs a java container - tomcat is the default deployment choice. See the info at 
https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-ubuntu-16-04 for more details. Tomcat can be installed as a user space process, this document sets out a systemd approach.

    apt-get install tomcat8

This will also create a tomcat user with a home directory of /usr/share/tomcat8. This is important as the app will need a ~/.grails/gokb-config.groovy file.

### PostgreSQL

GOKb 7 has migrated to PostgreSQL. PostgreSQL can be installed directly or via docker. This document uses a local install.

    apt-get install postgresql

The default app config insulates installers from postgres location by using a domain name of pghost in the config. If you're using a local install, add pghost to /etc/localhost as follows

    127.0.0.1 localhost pghost
