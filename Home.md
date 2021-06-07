# Kafka Project wiki!

Firstly, you can generate Maven project from [Spring Initializr](https://start.spring.io/) easliy. 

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


## Kafka Installition

You can download from [Kafka Download](https://kafka.apache.org/downloads).

* [Windows 10](https://youtu.be/EUzH9khPYgs)
* [Linux](https://youtu.be/Pty5BWJUwMU)

_NOTE:_ If you want to use Kafka on Windows 10, you must configure from
C:\kafka\config\server.properties and C:\kafka\config\zookeeper.properties files.

* In server file: `log.dirs=c:/kafka/kafka-logs`
* In zookeeper file: `dataDir=c:/kafka/zookeeper-data`
## Calculation Algorithm for Bearing Angles
## Calculation Algorithm for Target Point Coordinates
If you give 2 points coordinates and bearing angles according to (targetX,targetY), you can calculate (targetX,targetY) according to below equation. We know m = tan(90-ß). ß is on of Bearing Angle. As a result of equations, we have two unknown two equation. If you solve this equation, you can get targetX and targetY easily.   
![Slope](https://quizizz.com/media/resource/gs/quizizz-media/quizzes/99e87d0b-6c47-41a2-ba1b-b2a594b8f645)

## Troubleshooting
1. * org.apache.kafka.common.errors.SerializationException: Error deserializing key/value for partition. You must add default constractor in model/Sensor.java



