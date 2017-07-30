***

* install
```
(centos最好7.0以上)
sudo yum update
yum install docker

sudo tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF

sudo yum install docker
```

* [基本命令](dockerCommand)

* [编写Dockerfile](Dockerfile)

* [整合dubbo](DockerDubbo)


***