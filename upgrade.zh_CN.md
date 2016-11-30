# 升级指南

[文档](document)>> 升级指南

1) 从下列渠道下载最新的安装包

* Jafka Releases [https://github.com/adyliu/jafka/releases](https://github.com/adyliu/jafka/releases)
* Google Drive [https://drive.google.com/drive/folders/0B4VObojKr49KeVNaTnc3bDlKNXM](https://drive.google.com/drive/folders/0B4VObojKr49KeVNaTnc3bDlKNXM)
* Baidu Pan [http://pan.baidu.com/s/1kU2LuwJ](http://pan.baidu.com/s/1kU2LuwJ)

解压缩安装包:

    tar xvzf jafka-x.x.x.tgz

2) 卸载和停止旧服务

    jafka/bin/run.sh stop
    jafka/bin/run.sh remove
    mv jafka jafka.bak

3) 复制和修改旧配置文件

    ln -s jafka-x.x.x jafka
    cp jafka.bak/conf/log4j.properties jafka.bak/conf/server.properties jafka/conf/

4) 安装新服务并运行

    jafka/bin/run.sh install
    jafka/bin/run.sh start

升级完成。

----
Language: [English](upgrade) | [Simple Chinese](upgrade.zh_CN)
