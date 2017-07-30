***

* docker服务
```
sudo systemctl start docker //启动
sudo systemctl stop docker //停止
```

* 镜像命令
```
docker build -t imageName .   //dockerfile创建镜像
docker images  //查看所有镜像
docker mi imageId //删除镜像

```

* 容器命令
```
docker run -d -p 8081:8080 repository:tag //启动容器
docker run -d -p 8081:8080 -v /etc/hosts:/etc/hosts 172.16.250.1/stream/api:0.2 //挂载目录的方式启动容器
docker stop containerId //停止容器
docker ps  //查看正在运行的容器
docker ps -a //查看所有停止的容器
docker ps -l //查看最近停止的容器
docker rm containerId  //删除停止的容器 
docker run -it containerId(imageId) /bin/bash //进入镜像环境
docker exec -it -v /home/hadoop:/data containerId /bin/bash 进入运行的容器环境
docker kill $(docker ps -a -q) //批量删除运行和停止的容器
docker rm $(docker ps -a -q) //删除启动失败的容器
docker logs containerId //查看容器日志
```

* 提交docker
```
sudo docker commit 641b8af48c92 slave
```

* 上传镜像
```
修改 /etc/sysconfig/docker文件 在OPTIONS中新增 --insecure-registry 172.16.250.1
docker login 172.16.250.1 //登录输入账号密码
docker tag api:0.8  172.16.250.1/stream/api:0.8 //已经打好镜像可以省略这一步
docker push 172.16.250.1/stream/api:0.8
```

* 拉取docker
```
docker pull centos
```

* 卸载docker
```
yum list installed | grep docker
yum -y remove something //something表示上一条命令显示的结果
```

***