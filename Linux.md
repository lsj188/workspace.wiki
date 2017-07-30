***

#### Linux

* [Linux常用命令](LinuxTmp)
  * [ssh无密码验证](LinuxSSH)
  * [压缩&解压](LinuxCompress)
  * [sed](LinuxSed)
  * [目录](LinuxDirectory)
  * [权限](LinuxPermission)

* [Linux安装](LinuxInstall)
* [Linux Shell]()
  * [Shell脚本编程基础]()
  * [高级Shell脚本编程]()
  * [高级Shell脚本编程主题]()

* [awk](awk)

* 添加用户&root权限

```
useradd huayang
passed huayang
1.运行visudo（或者vi /etc/sudoers）命令
2.在 root    ALL=(ALL)       ALL下面添加一行
     huayang ALL=(ALL)       NOPASSWD: ALL （注意空格）

```