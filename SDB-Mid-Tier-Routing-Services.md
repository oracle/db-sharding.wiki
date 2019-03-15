### Steps to install & access SDB Mid Tier Routing (MTR) services via Docker 


1. Install Docker if not already installed on the target machine using instructions at : https://docs.docker.com/install/

2. Make sure docker is running by issuing a `docker -v` at the terminal

3. Login to docker using your dockerhub creds by issuing a `docker login` at the terminal 


### SDB Mid-Tier Routing (MTR) Docker images

The Mid-Tier routing (MTR) docker image can be found at https://hub.docker.com/r/oraclesharding/oracle-sdb-mid-tier-routing-services

#### Pull the latest Mid-Tier routing image

***
`docker pull oraclesharding/oracle-sdb-mid-tier-routing-services:latest`
***

### What is contained in the MTR docker image

A tomcat container serving the following : 

1. REST APIs for retrieving swim lane details and shard info details given a sharding key. 
2. REST APIs for retrieving and administering the swim lane detail mappings on the swim lane cache.

###  Running SDB Mid-Tier Routing services in a Docker Container

## To pull & run SDB Mid-Tier routing docker image use the docker run command as follows 

    `docker run --name <container name> \
     -p <host port>:8080 
     -e CATALOG_USERNAME='<username>' \
     -e CATALOG_PASSWD='<password>' \
     -e CATALOG_URL='<jdbc:oracle:thin:@hostname:port:sid>' \ 
     -e CATALOG_SVC_NAME='<catalog-service-name> (default : '')' \
     -e SWIM_LANE_CACHE_HOST='<cache host> (default : '')' \
     -e SWIM_LANE_CACHE_PORT='<cache port> (default : '')' \
     -e SWIM_LANE_CACHE_TYPE='<local | redis>' \
     oraclesharding/oracle-sdb-mid-tier-routing-services:latest`

     Parameters:

     --name:                   The name of the container (default: auto generated)
     -p:                       The port mapping of the host port to the container port. One port is exposed: 8080
     -e CATALOG_USERNAME:      Catalog user's username
     -e CATALOG_PASSWD:        Catalog user's password 
     -e CATALOG_URL:           JDBC Connect String to the catalog database 
     -e CATALOG_SVC_NAME:      Service name of the catalog  
     -e SWIM_LANE_CACHE_HOST:  The swim lane cache hostname that MTR should use
     -e SWIM_LANE_CACHE_PORT:  The swim lane cache port that MTR should use                          
     -e SWIM_LANE_CACHE_TYPE:  Swim lane cache type. Value can either be local or redis. 
                               local refers to an in-built cache within the container. 
                               REDIS refers to an external REDIS server instance. 

* Local in-memory cache mode

In this mode, the cache is local and in-memory. So if the container goes down the swim lane details are lost. So the swim lane mappings needs to be established again. 

This mode is recommended if the number of shards or the swim lane mappings aren't too large.


Local mode example : 

    `docker run --rm --name oracle-sdb-mtr-latest \
    -p 8080:8080 \
    -e CATALOG_USERNAME='app_schema' \ 
    -e CATALOG_PASSWD='app_schema' \
    -e CATALOG_URL='jdbc:oracle:thin:@localhost:1521:composite' \
    -e CATALOG_SVC_NAME='' \ 
    -e SWIM_LANE_CACHE_HOST='' \
    -e SWIM_LANE_CACHE_PORT='' \
    -e SWIM_LANE_CACHE_TYPE='local' \
     oraclesharding/oracle-sdb-mid-tier-routing-services:latest`

* External REDIS cache mode  

In this mode,  the user is responsible here to start the REDIS instance and pass in the necessary parameters for the sdb mid-tier routing docker container. As the cache is external and running in its own container, even if the sdb-mtr container goes down, the swim lane mappings are not lost.

This mode is recommended if the number of shards or the swim lane mappings are large and you need or already using a distributed cache like REDIS.

REDIS mode example : 

    `docker run --rm --name oracle-sdb-mtr-latest \
    -p 8080:8080 \
    -e CATALOG_USERNAME='app_schema' \ 
    -e CATALOG_PASSWD='app_schema' \
    -e CATALOG_URL='jdbc:oracle:thin:@localhost:1521:composite' \
    -e CATALOG_SVC_NAME='' \ 
    -e SWIM_LANE_CACHE_HOST='192.168.0.2' \
    -e SWIM_LANE_CACHE_PORT='6379' \
    -e SWIM_LANE_CACHE_TYPE='redis' \
     oraclesharding/oracle-sdb-mid-tier-routing-services:latest`
