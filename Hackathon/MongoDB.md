_Please note: MongoDB Notes still in progress_
***

## MongoDB Overview
- [Tutorial](https://www.tutorialspoint.com/mongodb/mongodb_overview.htm)
- MongoDB is a NoSQL database program

### *mongod*
Mongod is the MongoDb daemon. If you want to talk to a Mongo database, you need to connect to the mongod instance on that database.
- handles data requests
- manages data operations
- performs background ops

### *mongo-express*
Web based Mongo interface

## MongoDB and Docker
- [official MongoDB Docker Image](https://hub.docker.com/_/mongo/)
- [official Mongo-Express Docker Image](https://hub.docker.com/_/mongo-express)

To use mongo express to connect to a container running mongoDB:
`docker run --link hackathon-starter_mongo_1:mongo --net hackathon-starter_default -p 8081:8081 mongo-express`

