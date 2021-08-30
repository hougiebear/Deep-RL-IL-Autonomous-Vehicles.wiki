# Realtime Healthcare Analytics

# About the Project
Here

## Screenshots
Here

# Getting Started

This project uses docker. Docker is a requirement 


## Docker Installation
 Docker and Docker-Compose steps for Ubuntu/Debian

Get Docker

Get Docker-Compose
```
$ sudo curl -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

$ sudo chmod +x /usr/local/bin/docker-compose

$ docker–compose -–version
```

## Clone the Project


Clone the git repo

```

git clone https://github.com/plotly/dash-sample-apps
cd dash-sample-apps/apps/dash-oil-and-gas

```

There are two ways to run this - Manual steps or with shell script

## Shell Script

Deploy the project
```

$ ./deploy.sh
```

Remove the deployed project 
```
$ ./destroy.sh
```

## Manual Steps - Deployment

### start main docker compose
$ docker network create healthcare_pipeline

$ docker-compose -f docker-compose-kafka.yaml up -d --remove-orphans

$ docker-compose -f docker-compose-kafka.yaml logs -f broker | grep "started"

$ docker-compose -f docker-compose-cassandra.yaml up -d --remove-orphans

$ docker-compose up --build


### View Stream in Topic
$ docker-compose -f docker-compose-kafka.yaml exec broker kafka-console-consumer --bootstrap-server localhost:9092 --topic queueing.healthcare --from-beginning

### View Data via Cassandra Shell

#### Connect to Cassandra Shell
$ docker exec -it cassandra cqlsh localhost 9042 


##### Cassandra shell commands
cqlsh> use healthcare_db;

cqlsh:healthcare_db> select * from healthcare_db.device_patient;

 id | content | type
----+---------+------

(0 rows)

cqlsh:healthcare_db> exit


## Manual Steps - Removal

### Stop the App
$ docker-compose down --remove-orphans

### Stop the Kafka cluster
$ docker-compose -f docker-compose-kafka.yaml stop

### Remove Contents of Topics and Kafka cluster
$ docker-compose -f docker-compose-kafka.yaml down

### Stop Cassandra DB
$ docker-compose -f docker-compose-cassandra.yaml down
$ docker rm container cassandra


### Remove Docker network
$ docker network rm healthcare_pipeline



## Technologies Used

* aiokafka - Asynchronous Kafka Streaming
* asyncio - Asynchronous Python Threading
* aiomysl 
* cassandra-driver - Cassandra Connector/Sink
* aiocassandra - Asynchronous Cassandra Writing


## Unit-Tests

## Known-Issues/Bugs!

### Kafka Consumer




