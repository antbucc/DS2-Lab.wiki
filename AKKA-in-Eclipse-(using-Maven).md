
[Akka](https://akka.io/) is a toolkit for building highly concurrent, distributed, and resilient message-driven applications for Java and Scala.

Since Akka is published to Maven Central (for versions since 2.1-M2), it is enough to add the Akka dependencies to the POM. For example, here is the dependency for akka-actor:

````
<dependency>
  <groupId>com.typesafe.akka</groupId>
  <artifactId>akka-actor_@binVersion@</artifactId>
  <version>@version@</version>
</dependency>