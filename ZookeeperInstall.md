***

```
1. 官网:http://zookeeper.apache.org
2. 下载：wget http://mirrors.cnnic.cn/apache/zookeeper/zookeeper-3.4.6/zookeeper-3.4.6.tar.gz
3. 解压：tar zxf zookeeper-3.4.6.tar.gz
4. 进入：cd zookeeper-3.4.6/conf
5. cp zoo_sample.cfg zoo.cfg
6. 在zk目录下创建两个目录：mkdir data, mkdir logs
7. 进入data目录创建myid文件并写入一个序号：cd data, echo 0 >maid
8. 修改zoo.cfg:
   tickTime=2000
   initLimit=10
   syncLimit=5
   dataDir=/home/hadoop/zookeeper/zookeeper-3.4.6/data
   dataLogDir=/home/hadoop/zookeeper/zookeeper-3.4.6/logs
   clientPort=2181
   server.0=ip1:8880:7770 
   server.1=ip2:8880:7770 
   server.2=ip3:8880:7770

9.压缩zk：tar cvf zookeeper.tar zookeeper/
10.发送到另外两台机器：先在ip2机器启动 nc -l 4445 >zookeeper.tar,在ip1:nc ip2 4445 <zookeeper.tar
11.在ip2解压：tar xvd zookeeper.tar
12.在ip2修改:data目录下的myid文件，删除0写入1
13.ip3同ip2，修改myid为3
14.分别在三台机器的bin目录下启动服务：./zkServer.sh start,查看启动状态:./zkServer.sh status，其中一台为leader，另外两台为follower

```



***