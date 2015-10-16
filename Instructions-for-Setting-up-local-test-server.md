# Instructions for local setup

## Setup MongoDB
- Install [MongoDB](https://www.mongodb.org/)
 - On windows, this link is useful: http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/
 - Before starting the MongoDB server, create the data directory (create a db sub directory for the database)
 - Create a MongoDB config file (mongod.cfg) with the following information:

>     systemLog:
>      destination: file
>      path: <path-to-mongo.log>
>     storage:
>      dbPath: <path-to-data/db>


- **Sample File** 

>     systemLog:
>      destination: file
>      path: j:\data\log\mongod.log
>     storage:
>      dbPath: j:\data\db

- Start the MongoDB server with the command, **make sure MongoDB/mongod.cfg points to the location of your mongod.cfg file** (however you set that up)

>    mongod.exe --config MongoDB/mongod.cfg

- Run mongo.exe to check that the database is running, you should see something like this:

> MongoDB shell version: 3.0.5
> connecting to:test

- Check that there are some collections by using **db.getCollectionNames()**, you should at least see system.indexes

## Setup Yummers-rest
- Checkout the most-stable version from master or any of the other tag branches (currently only Master at 0.9)
- Run mvn package
 - this will create a yummers-rest jar within your target folder
- navigate to that folder in the command line
- run the application using java -jar <jar generated> and give it the following arguments:
 - **yummers.prod.super.user** the username you want to setup as the super user for production
 - **yummers.prod.super.password** the password for the super user to setup for production
  - **NOTE:** the setup for the super user and password is important if you want to run the simulation or generate any data through the rest API as you need a valid username and password. Alternatively you could create the account directly on the mongo database.
- if you wish to configure the port, you can do it with **server.port**
- Sample ran command:

> java -jar yummers-service-0.9.0-SNAPSHOT.jar --yummers.prod.super.user="baman" --yummers.prod.super.password="baman" --server.port="4242"

- You should see something like this in your console:

> 2015-09-05 11:54:40.674  INFO 7144 --- [           main] com.anemortalkid.yummers.Application     : Started Application in 10.665 seconds (JVM running for 11.241)

### Setting up fake test data
**Note:** this step requires you to change the source a bit
- Navigate to Simulation.java
 - navigate to the runSimulation method within that class
- Note there is a @Scheduled commented out

> // @Scheduled(fixedRate = 2000)

- Uncomment this annotation and make sure you import the org.springframework.scheduling.annotation.Scheduled annotation
 - The fixedRate setup will make the simulation run every 2 seconds, you can change this if you'd like
- Save Simulation.java and repackage
- Run the service the same way you would prior to changing the source
- You should see output like the following

>    Simulation$1      : Unauthenticating < user=baman >
>    2015-09-05 12:00:26.106  INFO 7632 --- [pool-5-thread-1] c.a.yummers.ex
>    Simulation$1      : Authenticating < user=baman >
>    2015-09-05 12:00:26.107  INFO 7632 --- [pool-5-thread-1] c.a.yummers.ex
>    Simulation        : Checking simulation state
>    2015-09-05 12:00:26.107  INFO 7632 --- [pool-5-thread-1] c.a.yummers.ex
>    Simulation        : Current Date is 10/09/2015
>    2015-09-05 12:00:26.114  INFO 7632 --- [pool-5-thread-1] c.a.yummers.ex
>    Simulation$1      : Unauthenticating < user=baman >
>    2015-09-05 12:00:28.106  INFO 7632 --- [pool-5-thread-1] c.a.yummers.ex
>    Simulation$1      : Authenticating < user=baman >
>    2015-09-05 12:00:28.106  INFO 7632 --- [pool-5-thread-1] c.a.yummers.ex
>    Simulation        : Checking simulation state
>    2015-09-05 12:00:28.107  INFO 7632 --- [pool-5-thread-1] c.a.yummers.ex
>    Simulation        : Current Date is 11/09/2015
>    2015-09-05 12:00:28.108  INFO 7632 --- [pool-5-thread-1] c.a.yummers.ex
>    Simulation        : It is FRIDAY
>    Scheduled event with breakfast=[1, 2], and snack=[9, 10]

- The simulation performs the following operations:
 - **NOTE:** the simulation clears out all the data
 - It adds the following dates as banned dates:
  - 18/9/2015, 24/12/2015, 25/12/2015, 30/12/2015, 31/12/2015, 01/01/2016
 - It creates 16 associates with the form id=#, firstName=#-fn, lastName=#-ln
 - It adds preferences for those associates 8 for breakfast and 8 for snack
 - It starts the simulation on 20/08/2015
 - Every X time, the simulation ticks, adding an extra day to the current date

- As the simulation runs:
 - Rotations are generated
 - Food events are scheduled and checked
 - Food Events are deactivated if they are no longer valid (the simulation reaches a saturday)

    