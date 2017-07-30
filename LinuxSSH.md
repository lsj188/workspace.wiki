***
1. [SSH无密码验证]()
2. [rsync]()


* SSH无密码验证原理

![dream](https://github.com/huayang0704/workspace/wiki/pic/linux_pic/linux_ssh_1.png)


```

 1，ssh-keygen -t rsa 一路回车，默认会在当前用户的家目录生成.ssh文件
 2，将公钥添加到认证文件中：cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys  
 3，设置authorized的访问权限：chmod 600 ~/.ssh/authorized_keys
 4，scp文件到所有datenode节点：scp ~/.ssh/authorized_keys dp@hadoop-01:~/.ssh/
 5，ssh ip 即可无密码登录到其他机器

```

* 问题

    有时候按步骤设置好了，ssh时仍然提示需要输入密码，此时可以用ssh ip -v 来跟踪，或者在文件/var/log/secure中查看对应的日志。

    权限必须一致，/home/dp的权限为775，/home/dp/.ssh权限为770，/home/dp/.shh/authorized_keys权限为600





