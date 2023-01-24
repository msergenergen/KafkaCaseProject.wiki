# Kafka Project wiki!
This Project covers how to use Spring Boot with Spring Kafka to Publish JSON/String message to a Kafka topic.

Firstly, you can easily create Maven project from [Spring Initializer](https://start.spring.io/) easliy. This site creates all the essential files needed.

## Versions and Project Properties
* Project: Maven
* Language: Java
* Spring Boot: 2.5.0
* Java: 11
* JDK Version: [Java 11](https://openjdk.java.net/)
* Packaging: JAR

You can add _Dependencies_ on this site.

## Dependencies
* Spring Boot
* Spring Kafka

You can generate the project with above choices.

## Project Schema

You will use Apache Kafka between applications. Apache Kafka is a framework implementation of a software bus using stream-processing. It is an open-source software platform developed by the Apache Software Foundation written in Scala and Java. The project aims to provide a unified, high-throughput, low-latency platform for handling real-time data feeds. Kafka can connect to external systems (for data import/export) via Kafka Connect and provides Kafka Streams, a Java stream processing library. Kafka uses a binary TCP-based protocol that is optimized for efficiency and relies on a "message set" abstraction that naturally groups messages together to reduce the overhead of the network roundtrip. This "leads to larger network packets, larger sequential disk operations, contiguous memory blocks [...] which allows Kafka to turn a bursty stream of random message writes into linear writes." 

![Kafka](https://blog.scottlogic.com/dnicholas/assets/messaging-kafka-architecture.jpeg)

You can produce messages from Producer and you can consume messages from Consumer.

## Kafka Installation

You can download from [Kafka Download](https://kafka.apache.org/downloads).

* [Windows 10](https://youtu.be/EUzH9khPYgs)
* [Linux](https://youtu.be/Pty5BWJUwMU)

_NOTE:_ If you want to use Kafka on Windows 10, you must configure from
C:\kafka\config\server.properties and C:\kafka\config\zookeeper.properties files.

* In server file: `log.dirs=c:/kafka/kafka-logs`
* In zookeeper file: `dataDir=c:/kafka/zookeeper-data`

## Compile and Run

You can pull this repo with Git and you can use file. 

IntelliJ IDEA
1. Open IntelliJ IDEA and select File > Open....
2. Choose one of the Consumer and Producer project directories (not the category folder) and click OK.
3. Select File > Project Structure... and ensure that the Project SDK and language level are set to use Java 11
4. Run/debug configration > Build And Run > Choose Application
5. double-click the run task under Tasks > application to run the app.

_NOTE:_ You should use IntelliJ IDEA IDE for usability and latency.
_NOTE:_ You should review [Build And Run Java Project With Maven](https://www.dev2qa.com/build-and-run-java-project-with-maven/)

### Producer Messages
* Sensor1 X1,X1, BearingAngles1 according to (targetX,targetY)
* Sensor1 X2,X2, BearingAngles2 according to (targetX,targetY)

These coordinates will get value between (-x,+x)->(-500,+500), (-y,+y)->(-500,+500)  randomly, because one of requirements equals to 1000x1000.

According to random coordinates this producer will calculate Bearing Angles.


![Schema](https://i.ibb.co/gRq7hVk/Drawio-1-1.png)

## Console Commands 

If you want to test Consumer or Producer from terminal, you can use below commands.

_NOTE: _ You must be attention for BOOTSTRAP_SERVERS_CONFIG, "127.0.0.1:9092", PORT NUMBERS and TOPIC names.

###  Start Zookeeper
- `bin/zookeeper-server-start.sh config/zookeeper.properties`

###  Start Kafka Server
- `bin/kafka-server-start.sh config/server.properties`

###  List Topics
- `bin/kafka-topics.sh --list --zookeeper localhost:2181`

###  Create Kafka Topic
- `bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic Location_json`

###  Consume from the Kafka Topic via Console
- `bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic Location_json --from-beginning`

### Produce from the Kafka Topic via Console
- `bin/kafka-console-producer.sh --broker-list localhost:9092 --topic Location_json`

_NOTE:_ If you want to use Kafka on Windows 10, you must use like below command.

`.\bin\windows\kafka-topics.bat` instead of `bin/kafka-topics.sh`
## Topics
1. Location (String Message)
2. Location_json (Sensor sensor)

## Example JSON

`{"name1":"1","positionX1":5,"positionY1":-1,"bearingAngle1":315,"name2":"2","positionX2":-5,"positionY2":1,"bearingAngle2":45}`

_Expectation Result: (-1,5)_

## Calculation Algorithm for Bearing Angles
The program will generate 3 points randomly in producer. 
* Sensor 1 Location
* Sensor 2 Coordinates
* Target Coordinates

You can calculate bearing angle between these coordinates with this equation.
 
![Find the latitude and longitude](https://www.programmersought.com/images/640/862d1fde90d8f461a8de88a123ab46b8.png)

## Calculation Algorithm for Target Point Coordinates
If you give 2 points coordinates and bearing angles according to (targetX,targetY), you can calculate (targetX,targetY) according to below equation. We know m = tan(90-ß). ß is Bearing Angle. As a result of equations, we have got two unknown and two equation. If you solve these equations, you can get targetX and targetY easily. The program will process this code.
![Slope](https://quizizz.com/media/resource/gs/quizizz-media/quizzes/99e87d0b-6c47-41a2-ba1b-b2a594b8f645)

## Troubleshooting
1. * org.apache.kafka.common.errors.SerializationException: Error deserializing key/value for partition. You must add default constractor in model/Sensor.java

## Sources
1. [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
2. [Apache Kafka Repository](https://github.com/apache/kafka)
3. [Consumer Example ](https://github.com/TechPrimers/spring-boot-kafka-consumer-example)
4. [Producer Example](https://github.com/TechPrimers/spring-boot-kafka-producer-example)
5. [Apache Kafka Nedir?](https://www.youtube.com/watch?v=ZphPT3r6fnU)
6. [Bearing from one coordinate to another](https://stackoverflow.com/questions/9457988/bearing-from-one-coordinate-to-another)
7. [Apache Kafka Nedir?](https://youtu.be/ccmb4uZOSp4)
8. [Simple Way to Implement Kafka with Java ](https://www.opencodez.com/java/using-apache-kafka-java.htm)

## Example Output

![Result](https://i.ibb.co/HCSbbpc/1-1.png)
