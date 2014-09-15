# Building

Brief notes on the development checkout / build / deploy / run cycle

## Prerequisites

Get Java7, MySQL and elasticsearch. For ubuntu we use the webupd8 repos:

/etc/apt/apt.sources.d/webupd8team-java-raring.list

    deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main # disabled on upgrade to saucy
    deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main

And then 

    apt-get update
    apt-get install mysql-server-5.5 oracle-java7-installer

## Environment

### MySQL Database

This is the default config for out-of-the-box dev build. YMMV. Document shared stuff here!

    mysql -u root -p********
    create database GoKB default charset utf8 default collate utf8_bin;
    grant all on GoKB.* to 'k-int'@'localhost' identified by 'k-int';
    grant all on GoKB.* to 'k-int'@'localhost.localdomain' identified by 'k-int';
    grant all on GoKB.* to 'k-int'@'%' identified by 'k-int';

### Groovy/Grails 

Use gvm to manage your grails environment - it's all about having a quiet life

    curl -s get.gvmtool.net | bash
    gvm install grails 2.3.7

## Checkout

    git clone git@github.com:k-int/gokb-phase1.git
    
## Build

### Development

#### Config

GOKb stores local host specific config in ~/.grails/gokb-config.groovy. Here is a template for your dev box

    grails {
      mail {
        host = "localhost"
        port = 25
      }
    } 
    // kuali.analytics.code="xx"

    baseUploadDir="/home/<<user>>/gokb"
    gokb.es.cluster='<<localESClusterName>>'
    sysid='DevSystem'
    serverUrl='http://localhost:8080/gokb'


#### Running

If everything is set up right then the following will run the app for you on port 8080

    cd gokb-phase1/server/gokb
    grails run-app

### Refine



### Webapp

### Refine App

### Webapp

## Testing

### Continuous Integration via Hudson

Is via hudson.k-int.com with deployment on successful build to gokb.k-int.com/gokb. Build is triggered on commit to the dev integration branch.

# Deploy to Test/Live

Test builds are branched/proposed manually from working dev builds by merging onto the test branch. Once there, clean test wars are created in the standard environment but with the command

    grails prod war

Once accepted, test builds are promoted to release by merging the accepted test branch version onto the release branch and tagging appropriately.
