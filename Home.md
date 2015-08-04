## Getting Started

You can deploy Corolla by using the executable file located in the **/bin** folder of the **corolla-ui.tar** archive.

You can also deploy it by cloning this repository and using the _Gradle Wrapper_ from the command line with the following command : 
``
./gradlew bootRun
``

## Prerequisite

* **Java** 1.7 or higher
* a **MongoDB** database

## Configuration

Corolla's configuration is defined in the file **application.properties** located in _corolla-ui-microservice/src/main/resources/_.

From there, you can defined the configuration of your **MongoDB** database : 

```
mongo.host=localhost
mongo.port=27017
mongo.dbname=corolla
```

If you want to quickly try Corolla without installing a MongoDB database, you can use the _test_ profile as follow : 

```
spring.profiles.active=test
```

It is important to note that this profile enables Corolla to use an In-Memory MongoDB database which means that all data will be lost when stopping or restarting Corolla.

You can also set the port used by Corolla to access the application : 

```
management.port=8080
```

