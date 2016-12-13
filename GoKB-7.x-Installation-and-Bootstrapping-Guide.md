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

### PostgreSQL

# Database

