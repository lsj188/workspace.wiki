***


* 下载redis3.2.3
  * [http://download.redis.io/releases/redis-3.2.3.tar.gz](http://download.redis.io/releases/redis-3.2.3.tar.gz)

* 解压
  * gunzip redis-3.2.3.tar.gz 
  * tar -xvf redis-3.2.3.tar

* 编译
  * make
  * 如果出现 "致命错误：jemalloc/jemalloc.h：没有那个文件或目录"错误，用make MALLOC=libc
  * make install 将命令放到/usr/local/bin/下面

* 创建多个实例目录，如
  * mkdir 6379
  * mkdir 6380

* 复制配置文件到实例目录
  * cp redis-3.2.3/redis.conf 6379/
  * cp redis-3.2.3/redis.conf 6380/

* 修改redis.conf文件
  * vim redis-3.2.3/redis.conf 6379/

```
port 7000
daemonize yes
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
append only yes
bind 127.0.0.1 注释掉#bind 127.0.0.1，允许远程连接，也可以指定固定ip连接
将protected-mode yes修改为protected-mode no(允许远程客户端连接)

```

  * 同理复制redis.conf到6380文件修改端口

* 启动reads实例
  * cd 6379
  * nohup redis-server redis.conf &
  * cd 6380
  * nohup redis-server redis.conf &
  * ps -ef | grep redis 查看进程是否存在

* 打包redis
  * tar cvf redis.tar redis/

* 分发到其他机器
  * scp redis.tar huayang@hadoop2:~
  * scp redis.tar huayang@hadoop1:~

* 到各个节点 解压，启动服务
  * tar -vxf redis.tar
  * nohup redis-server redis.conf &

* 创建集群
  * redis-3.2.3/src/redis-trib.rb create --replicas 1 172.20.13.187:6379 172.20.13.188:6379 172.20.13.189:6379 172.20.13.187:6380 172.20.13.188:6380 172.20.13.189:6380(--replicas 1表示一个从节点,表示187:6379-189:6379为主节点,其他为从节点)
  * 确认配置，输入yes



***

* 1.配置完所有主节点后,报" ERR Invalid node address specified"
由于redis-trib.rb 对域名或主机名支持不好,故在创建集群的时候要使用ip:port的方式
redis-trib.rb create ip1:port1 ip2:port2 ip3:port3

* 2. 创建集群时报某个err slot 0 is already busy (redis::commanderror)
这是由于之间创建集群没有成功,需要将nodes.conf和dir里面的文件全部删除(注意不要删除了redis.conf)

* 3. 创建集群时一直处于"Waiting for the cluster to join...................................."的状态
这个问题原因不知,但解决方法是在redis.conf文件中把bind 127.0.0.1本地环回口改为物理接口.

* 4. 安装ruby redis时长时间没响应
这是由于天朝网络,解决办法是改ruby源(请自行baidu)或手动安装

