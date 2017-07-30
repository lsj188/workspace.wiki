***

* 下载解压
```
wget https://github.com/git/git/archive/master.zip
unzip v2.10.0.zip
cd git-2.10.0
```
* 编译
```   
make
---
如果出现错误：
1. cc:command is not fund
 -- yum install gcc
2."git-compat-util.h:280:25: 致命错误：openssl/ssl.h：没有那个文件或目录"
-- 执行：yum install curl-devel expat-devel gettext-devel openssl-devel zlib-devel 或者
    apt-get install libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev
make
make install

```

***