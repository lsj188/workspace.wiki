***

* [kafka install](KafkaInstall)

* 启动kafka
```
./kafka-server-start.sh -daemon ../config/server.properties 
```

* 客户端消费数据
```
./kafka-console-consumer.sh --topic stream.gatherdata.daily --zookeeper 172.16.1.140:2181/kafka --from-beginning

0.9版本之后:
./kafka-console-consumer.sh --bootstrap-server localhost:9093 --topic test --new-consumer --from-beginning (--consumer.config client-ssl.properties)
```

* 生产数据
```
./kafka-console-producer.sh --broker-list 172.16.1.182:9092 --topic open.sys.home
```

***