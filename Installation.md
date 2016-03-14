> [Wiki](Home) ▸ **Installation**

*The library isn't published to Maven Central (yet).  Please look at the [[Building]] instructions on how to build and install the library to your local Maven repository, for use with other projects.*

## Linking (Core)
The Java library provides core functionality including the HTM operations on Flink data streams.  **Java 8 required**.

#### Maven
To build with [Apache Maven](http://maven.apache.org/), add the dependencies listed below to your pom.xml file.
```
<dependencies>
  <dependency>
    <groupId>org.numenta</groupId>
    <artifactId>flink-htm-java</artifactId>
    <version>0.1-SNAPSHOT</version>
  </dependency>
</dependencies>
```

#### Gradle
To build with [Gradle](https://docs.gradle.org/), add the dependencies listed below to your build.gradle file.
```
dependencies {
  compile group: 'org.numenta', name: 'flink-htm-java', version: '0.1-SNAPSHOT'
}
```

## Linking (Connectors & DSL)
The Scala library provides expanded functionality including the River View connector and a domain-specific language (DSL) for easy construction of HTM networks.

#### SBT
To build with [sbt](http://www.scala-sbt.org/), add the dependencies listed below to your build.sbt file.
```
libraryDependencies += "org.numenta" % "flink-htm-scala_2.11" % "0.1-SNAPSHOT"
```