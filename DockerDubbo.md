***

* Dubbo是通过hostname来得到本机ip地址的，也就是通过通过读取/etc/hosts文件获取本机ip，注册服务到zk上

```
1，宿主机的/etc/hosts添加
   172.20.13.xxx  api_dubbo_service_provider
2, 启动docker命令
   docker run -d -p 8081:8080 -p 20880:20880 -v /etc/hosts:/etc/hosts --hostname dubbo-service-provider api:0.3

这样注册到zk的dubbo服务地址就是宿主机的172.20.13.xxx 端口为20880
```




***