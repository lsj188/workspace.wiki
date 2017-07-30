***

* [git install](GitInstall)      

* git配置      
  * git 设置颜色       
```
git config --global color.status auto
git config --global color.diff auto
git config --global color.branch auto
git config --global color.interactive auto
```     
  * git 设置日志格式        
```
设置别名:git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset'"
查看日志:git lg
普通日志：git log
```         

* 添加忽略文件的方式

  * 方式一，全局设置排除文件，对所有的项目所有coder有效    
```
1. 创建 .gitignore文件
2. 放到了Git默认的Home路径下
3. 使用命令方式可以配置全局排除文件 git config --global core.excludesfile ~/.gitignore
```

  * 方式二,对同一个项目的所有coder有效     
```
1. 创建 .gitignore文件
2. 放到项目的根目录(src同目录)
3. 提交推送到远程仓库
```

  * 方式三，对自己有效    
```
1. 将要排除的文件或者目录添加到 .git/info/exclude
```

* 修改用户名和密码及全局变量    
```    
git config --list
git config --global user.name "huayang"
git config user.email huayang0704@gmail.com
git config --global remote.origin.url "http://@git.intra.weibo.com/datastrategy/weistreamng.git"
git config --global remote.origin.url "http://git.intra.weibo.com/datastrategy/weistreamng.git"
git config --unset remote.origin.url
删除全局变量：git config --global --unset remote.origin.url

```   

* Git tag

```
1.作用是标记一个点为一个版本号，如0.1.3, v0.1.7, ver_0.1.3.在程序开发到一个阶段后，我们需要打个标签，发布一个版本，标记的作用显而易见。
1.打标签的操作发生在我们commit修改到本地仓库之后。完整的例子
        git add .
        git commit -m “fixed some bugs”
        git tag -a 0.1.3 -m “Release version 0.1.3″ (-a 0.1.3是增加 名为0.1.3的标签, -m 后面跟着的是标签的注释)
3.提交标签到远程服务器上
    git push origin tag_name,提交单个tag
    git push origin --tags, –tags参数表示提交所有tag至服务器端，普通的git push origin master操作不会推送标签到服务器端。
4.删除本地标签的命令
    git tag -d 0.1.3
4.1 删除远程tag
    git push origin --delete tag <tagname>
5.删除远端服务器的标签
    git push origin :refs/tags/0.1.3 
6.切换到指定的tag
    git checkout v0.1.0
切换到tag历史记录会处在分离头指针状态，这个是的修改是很危险的，在切换回主线时如果没有合并，之前的修改提交基本都会丢失，如果需要修改可以尝试git checkout -b branch tag创建一个基于指定tag的分支，例如：git checkout -b tset v0.1.0  这个时候就会在分支上进行开发，之后可以切换到主线合并

```   

***

* 解决冲突
  * [git rebase](http://blog.csdn.net/mad1989/article/details/16885569)

* [高级命令](http://www.kuqin.com/shuoit/20160201/350402.html)

***


