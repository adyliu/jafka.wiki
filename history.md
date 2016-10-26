#Release Notes

[Document](document)>> History

2016-10-26: v1.6.2
----

* add a simple producer with string message base zookeeper
* add a simple consumer with string message base zookeeper
* upgrade java wrapper service to 3.5.30
* support macOS 10.12
* clean code


2016-05-13: v1.6.1
----

* fixed connect bug of consumer

2016-03-15: v1.6.0
----

* add http support (only producer)
* change install guide
* remove some unused files
* change port of jmx to 9094
* open jmx management default

2014-11-13: v1.4.0
------

* ignore jvm shutting down exception on jafka closing
* print log range for error offset
* logging the duplication broker that is running
* upgrade java wrapper to 3.5.22 and support os x
* retry consumer id with host address
* update zkclient to 2.1.1
* fixed consumerid on some machine with unresolved hostname
* support partial callbackHandler
* rebalance the new messages on new brokers
* fixed test bug on autocreated of broker

2013-11-28: v1.2.3
-----

* create all log files
* fixed IndexOutOfBoundsException without partition files
* fixed java.nio.channels.ClosedByInterruptException before rebalancing

2013-09-05: v1.2.2
------

* improved the tips while rebalancing failed
* support timeout for producer client
* remove auto-reconnecting at the client without error
* enforce brokerId to be a non-negative integer
* auto commit the offset before closed the client
* update log4j/zkclient
* fixed the broker name on IPv6 machine
* fixed port checking for test
* fixed client exception without brokers
* fixed comress message's offset error for auto commit
* fixed some spelling mistakes
* clean some codes and add some comments
* improved the default log4j formatter

2012-10-04: v1.2.1
------

* fixed bad data directory [Issues 23](https://github.com/adyliu/jafka/issues/23)
* add last commit time in python watcher script
* handle the topic name [Issues 24](https://github.com/adyliu/jafka/issues/24)
* expose jmx operations for log4j [Issues 25](https://github.com/adyliu/jafka/issues/25)
* check messages size at server side [Issues 26](https://github.com/adyliu/jafka/issues/26)
* fixed topic partition probleam [Issues 18](https://github.com/adyliu/jafka/issues/18)
* update zkclient to 2.0, both supported zookeeper 3.3/3.4 [Issues 27](https://github.com/adyliu/jafka/issues/27)
* update jackson to v1.9.9
* clean some code warnings

2012-06-25: v1.2.0
------

* Add Topic creator command [Issues 4](https://github.com/adyliu/jafka/issues/4)
* Add a watcher tool to show the consumer's status [Issues 5](https://github.com/adyliu/jafka/issues/5)
* Add Topic deleter command [Issues 7](https://github.com/adyliu/jafka/issues/7)
* Ignore IntelliJ IDEA project files [Issues 6](https://github.com/adyliu/jafka/issues/6)
* Add password checking for some operations [Issues 8](https://github.com/adyliu/jafka/issues/8)
* Support partitions number for each broker in config mode [Issues 9](https://github.com/adyliu/jafka/issues/9)
* Refactor a producer interface [Issues 10](https://github.com/adyliu/jafka/issues/10)
* Add a utf-8 string produer [Issues 11](https://github.com/adyliu/jafka/issues/11)
* Add packaging builder script [Issues 12](https://github.com/adyliu/jafka/issues/12)
* A simple message dumper script [Issues 13](https://github.com/adyliu/jafka/issues/13)
* Fixed Rebalance failed problem [Issues 14](https://github.com/adyliu/jafka/issues/14)


2012-05-29: v1.1.1
------

* Fixed rebalance failed while messages are overstocked.

2012-05-27: v1.1.0
------
*Full compatibility with v1.0*

Server/Broker：

* Add [Java Service Wrapper](http://wrapper.tanukisoftware.com/doc/english/download.jsp) supported
* Default Encode/Decode is byte array. [2dbc332](https://github.com/adyliu/jafka/commit/2dbc332139dc7a5385e5d7362b58188df7c29ec6)
* Add a mbean ServerInfo，descripting version and running information
* Add a script 'getoffset-console.sh'; fetching the offset of broker
* Add a dumper who can dump utf-8 string message
* Change default rebalance backoff time to 10 seconds
* Add log4j.properties to default CLASSPATH
* Add a simple [INSTALL](https://github.com/adyliu/jafka/blob/master/INSTALL) file
* Default server/broker runs without zookeeper
* fixed mbean registed duplicate
* most I/O interface is closeable, using Closers tools to close them
* many comments updated and more readable logs
* add third-part [LICENSE](https://github.com/adyliu/jafka/blob/master/LICENSE)

Client：


* Do not update offset while no message been consumed [f7d344f3](https://github.com/adyliu/jafka/commit/f7d344f3637fbb912f2c918db1e4ac6d135d2afb)
* Fixed producer cannot receive new topic partitions https://github.com/adyliu/jafka/issues/2
* Turning on TCP NODELAY in the Simple Consumer [a8b93d6b](https://github.com/adyliu/jafka/commit/a8b93d6b214e656556444d3c658c1652a65e54d7)
* upgrade zookeeper client to 3.3.5, fixed zookeeper bug(961,1091)


2012-05-09: release 1.0 available
------
* refactor some inner logic
* add python3.x support
* fixed some bugs

2012-04-27: release 1.0-rc7 available
------
* first released



----
Language: [English](history) | [Simple Chinese](history.zh_CN)
