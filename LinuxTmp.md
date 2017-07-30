***

###### Linux

***

* [集群命令pdsh](http://ixdba.blog.51cto.com/2895551/1550184/)
* [ab test](LinuxAbTest)

* 恢复.swp文件
  * vim -r .xxx.swp 保存即可

* htop

* curl
  * get请求&指定编码
    * curl -H "Content-Type:text/html;charset=UTF-8" "http://test"
  * post 请求
    * curl -d "a=1&b=1" "http://test"
***

* 查看文件大小
  * 查看当前目录的文件夹及文件大小
    * du -sh *
  * 查看整个磁盘情况
    * df -h
***

* 查找
  * find / - name filename    //按照文件名查找  
  * find . -name "*.xml" //递归查找所有xml文件 
  * grep "string" */*.pb  //查找文件内容
  * grep -H 'spring' *.xml //查找所有包含spring的xml文件 

***

* 后台运行程序
  * nohup ping www.ibm.com &      

***
* nc 传输文件
  * 先启动接受文件的主机: nc -l 4444 >/path/filename.txt
  * 再传递文件的主机: nc hostname 4444 <filename.txt
***

* 修改属主
  * n hsudo chowadoop:hadoop huayang

* rsync
  * 将本地文件拷贝到远程rsync服务器
    * rsync -av test.txt username@10.77.16.104::data (::data可以在rsync配置文件查看具体路径) 
  * 从远程rsync服务器拷贝文件到本地
    * rsync -av  root@192.168.78.192::www  /databack
  * 无密码同步远程文件
    * 创建一个文件如rsync.secrets
    * 内容为：datasys(密码)
    * 命令： sudo rsync -avz --password-file=/etc/rsyncd.secrets /data1/huayang/top_tag/data/origin datasys@10.77.136.83::input_hotmblog -r （-r表示同步目录）

* [tmux](http://blog.csdn.net/hcx25909/article/details/7602935)

* 查看系统消息

```
* 查看操作系统
     * lsb_release -a
     * head -n 1 /etc/issue
     * cat /proc/version


* 查看多少位
     * uname -i  x86_64:64  否则为32

* 查看物理CPU个数
     * cat /proc/cpuinfo | grep "physical id" | sort | uniq | wc -l

* 查看逻辑CPU个数
     * cat /proc/cpuinfo | grep "processor" | wc -l

* 查看CPU核数
     * cat /proc/cpuinfo | grep "cores" | uniq 
```

*释放linux内存缓存

```
echo 1 > /proc/sys/vm/drop_caches
echo 2 > /proc/sys/vm/drop_caches
echo 3 > /proc/sys/vm/drop_caches

```


***