#更新历史

[文档](document.zh_CN)>> 更新历史

2012-05-27: v1.1.0
------
*完全兼容v1.0版本*

服务端：

* 增加 [Java Service Wrapper](http://wrapper.tanukisoftware.com/doc/english/download.jsp) 支持
* 默认的编码/解码调整为字节数组 [2dbc332](https://github.com/adyliu/jafka/commit/2dbc332139dc7a5385e5d7362b58188df7c29ec6)
* 增加服务端的mbean ServerInfo，描述版本信息，启动时间、运行时间等
* 增加getoffset-console.sh脚本，获取broker的偏移量
* 增加dumper工具，用于导出字符串消息
* 默认zookeeper 负载均衡重试时间调整为10s
* 将log4j.properties文件加入服务端CLASSPATH
* 增加简单安装文档 [INSTALL](https://github.com/adyliu/jafka/blob/master/INSTALL)
* 默认服务端配置不启用zookeeper
* 解决一些MBean重复注册问题
* 大部分IO关闭接口都继承自java.io.Closeable,并提供Closers工具类使用
* 大量的注释更新以及日志友好化
* 增加第三方依赖的[LICENSE](https://github.com/adyliu/jafka/blob/master/LICENSE)

客户端：


* 无消息消费时不更新offset [f7d344f3](https://github.com/adyliu/jafka/commit/f7d344f3637fbb912f2c918db1e4ac6d135d2afb)
* 修复发送者无法收到新增加的topic分片信息问题https://github.com/adyliu/jafka/issues/2
* 消费消息时打开TCP NODELAY特性 [a8b93d6b](https://github.com/adyliu/jafka/commit/a8b93d6b214e656556444d3c658c1652a65e54d7)
* 升级zookeeper客户端为3.3.5版本，修复zookeeper bug(961,1091)


2012-05-09: v1.0
------
* 內部逻辑重构
* 支持Python 3.x
* 修复一些bug

2012-04-27: v1.0-rc7
------
* 第一个发布版

----
Language: [English](history) | [Simple Chinese](history.zh_CN)