# Instructions for local setup

## Setup MongoDB
- Install [MongoDB](https://www.mongodb.org/)
 - Before starting the MongoDB server, create the data directory (create a db sub directory for the database)
 - Create a MongoDB config file (mongod.cfg) with the following information:

>     systemLog:
>      destination: file
>      path: <path-to-mongo.log>
>     storage:
>      dbPath: <path-to-data/db>

- Start the MongoDB server with the command, **make sure MongoDB/mongod.cfg points to the location of your mongod.cfg file** (however you set that up)

>    mongod.exe --config MongoDB/mongod.cfg

- Run mongo.exe to check that the database is running, you should see something like this:

> MongoDB shell version: 3.0.5
> connecting to:test

- Check that there are some collections by using **db.getCollectionNames()**, you should at least see system.indexes

## Setup Yummers-rest

    