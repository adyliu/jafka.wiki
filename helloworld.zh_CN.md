#Hello world
[文档](document.zh_CN)>>Hello World
----

启动服务端(Broker)参考[安装指南](install.zh_CN).

## Python 客户端入门

###发送消息

    import jafka

    producer = jafka.Producer('127.0.0.1',9092)
    producer.send(topic='demo',messages='Hello jafka')
    producer.send('demo',('Try it','Jafka is simple'))
    producer.send('demo',('Try it','Jafka is simple'),2)

    producer.close()

###消费消息

    import jafka
    import time

    consumer = jafka.Consumer('127.0.0.1',9092)
    offset = 0
    while True:
        messages = consumer.fetch('demo',0,offset)
        if not messages:
            time.sleep(1)
            continue
        for offsetmessage in messages:
            offset,message = offsetmessage
            print(offset,' => ',message.decode())

----
Language: [English](helloworld) | [Simple Chinese](helloworld.zh_CN)