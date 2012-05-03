Jafka mq is a fast distributed publish-subscribe messaging system.

# Overview
* https://github.com/adyliu/jafka
* 271KB single jar
* 3.5MB with all dependencies and configurations
* So simple, so fast

# Future
* A full kafka clone (http://incubator.apache.org/kafka)
* Persisten messaging with O(1)
* Constant time performance even with TB messages
* High-throughput (100k/s messages0
* Distributed messaging system (producers/brokers/consumers)
* Auto load balancing
* Simple message format 

# Install

## Maven usage

    <dependency>
      <groupId>com.sohu.jafka</groupId>
      <artifactId>jafka</artifactId>
      <version>1.0-rc7</version>
    </dependency>

## Other usage

### Client dependencies
*    jafka 1.0-rc7+
*    zkclient 1.0+ https://github.com/adyliu/zkclient
*    zookeeper 3.3.0+ http://zookeeper.apache.org
*    log4j 1.2+  http://logging.apache.org/log4j/
*    jackson 1.8.0+ http://jackson.codehaus.org/
*    mx4j-tools 3.0.1+ [Optional]

### Server dependencies
*    jafka
*    zkclient
*    log4j
*    mx4j-tools [Optional]
*    jopt-simple [Optional]    


# Guick start

The full quick start links at [here](wiki/quickstart).

# Full Configuration

Configuration [link](wiki/configuration).

# Design

[Design ](wiki/design)documents.

# FAQ

[FAQ](wiki/faq).


# History

[Full History](wiki/history)
