***

* 无密码切换到root用户
```
查看/etc/sudoers 的目录权限，赋予可写权限，chmod u+w /etc/sudoers
在文件中添加一行：huayang ALL=(ALL)NOPASSWD:ALL 注意括号和NOPASSWD之间不要有空格
无密码切换的root账号：sudo su
```


* 添加用户
```
useradd username
passed password
```

* 删除用户
```
userdel username
```

* 添加组
```
groupd greoupname
```

* 删除组
```
groupdel groupante
```

* 修改文件属主
```
chown [-R] user:group dir 
```

* 修改文件权限
```
chmod 777 file.txt
chmod u+x file.txt
```


