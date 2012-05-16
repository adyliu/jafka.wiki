#配置指南

[文档](document.zh_CN)>>配置指南
----


##名词解释

## Zookeeper通用配置
处理zookeeper连接的配置参数，服务端、生产者、消费者都可以配置此参数。

* zk.connect 
  * :string,null 
  * zookeeper连接字符串，例如：localhost:2181或者192.168.1.1:2181,192.168.1.2:2181/jafka
* zk.sessiontimeout.ms
  * :int,6000
  * zookeeper会话超时，单位毫秒
* zk.connectiontimeout.ms
  * :int,6000
  * zookeeper的连接超时，单位毫秒
* zk.synctime.ms

## 服务端配置

* port
  * :int,9092
  * jafka 服务端默认端口
* hostname
  * :string,null
  * jafka绑定的主机名，默认为自动计算
* brokerid
  * :int
  * broker唯一标识
* max.connections
* socket.send.buffer
* socket.receive.buffer
* max.socket.request.bytes
* num.threads
* monitoring.period.secs
* num.partitions
  * :int,1
  * topic的默认分区数
* log.dir
  * string
  * 日志存放目录
* log.file.size
* log.flush.interval
* log.retention.hours
* log.retention.size
* topic.log.retention.hours
* log.cleanup.interval.mins
* enable.zookeeper
  * :boolean,false
  * 是否启动zookeeper配置
* topic.flush.intervals.ms
* log.default.flush.scheduler.interval.ms
* log.default.flush.interval.ms
* topic.partition.count.map
* log.rolling.strategy

##生产者配置

同步发送的配置

* buffer.size
* connect.timeout.ms
* socket.timeout.ms
* reconnect.interval
* reconnect.time.interval.ms
* max.message.size
* host
* port

异步发送的配置

* queue.time
* queue.size
* queue.enqueueTimeout.ms
* batch.size
* serializer.class
* callback.handler
* callback.handler.props
* event.handler
* event.handler.props

其它配置参数

* broker.list
  * :string,null
  * 发送消息的目的地，格式为： brokerid:host:port[,brokerid:host,port...]
* partitioner.class
* compression.codec
* compressed.topics
* producer.type
  * :string,sync
  * 消息发送的方式，同步(sync)或者异步(async)
* zk.read.num.retries
* num.retries

##消费者配置

* groupid
  * :string
  * 消费者分组信息
* consumerid
  * :string,null
  * 消费者唯一标识
* socket.timeout.ms
  * :int,30*1000
  * socket超时时间，默认30秒
* socket.buffersize
* fetchsize
* fetcher.backoff.ms
* fetcher.backoff.ms.max
* autocommit.enable
* autocommit.interval.ms
* queuedchunks.max
* rebalance.retries.max
* rebalance.backoff.ms
* autoofset.reset
* consumer.timeout.ms
* mirror.topics.whitelist
* mirror.topics.blacklist
* mirror.consumer.numthreads

----
Language: [English](configuration) | [Simple Chinese](configuration.zh_CN)