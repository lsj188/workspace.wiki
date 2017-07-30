## Build Github Wiki
##### Github Wiki非常适合作为在线个人知识管理系统，同时结合gollum，可离线编辑查看wiki信息。
***
1.导读   
2.构建 Github Wiki   
3.Markdown语法介绍   
4.安装 gollum   
5.笔记本推荐   
***     
```
   工欲善其事，必先利其器。作为一名互联网从业者(码农)来说，不断学习是最基本的要求，在这个过程中选择一款合适的笔记本就显得尤为重要。为了
方便个人知识的管理，我选择了：Github Wiki + 印象笔记 + Git(开源中国) + 博客，这个组合可以满足跨平台、版本管理、多级分类、导航、插入
图片表格、字体设置、布局简单等要求。本篇文章主要介绍Github Wiki的构建、Markdown语法、gollum安装。
```           

    Git是一个分布式版本控制系统，Github的东西都是公开的，每个人都可以无偿获取，当然也可以付费创建私有项目,
下面就开始我们的Github wiki创建：     
* 注册 [Github](https://wwww.github.com) 账号、登录    
* 创建一个新的仓库(New Repository)      
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/1.png)
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/2.png)
* 点击wiki，new first page(每个项目都对应一个wiki，我们单独创建一个项目workspace作为wiki系统使用) 
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/3.png)  
* 在编辑框内填写信息，点击save page,（同理点击New Page就可以创建新页面，以后所有的页面都是这样的方式创建，页面存放在Pages下)  
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/4.png) 
* 点击 Add a custom sidebar（wiki的导航栏，快速定位到其他页面，非常重要) 
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/5.png)      
* 编辑sidebar文件，选择Markdown模式，Markdown语法在后面介绍，效果如图   
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/6.png)
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/7.png)
* 编辑footer (作用整个wiki)，效果如图
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/8.png)    
  
***   

#### Markdown语法介绍（可以参考[Markdown语法](https://help.github.com/articles/about-writing-and-formatting-on-github/) ）

```
   Markdown 是一种用来写作的轻量级「标记语言」,它用简洁的语法代替排版。( [Markdown源码](https://guides.github.com/features/mastering-markdown/) )

```

* 表示字体大小： # First size，## Second size
* 表示字体加粗：** 加粗 ** 或者 -- 加粗 --
* 表示字体斜体：* 斜体 * 或者 - 斜体 -
* 表示字体删除线：~~ 删除线 ~~
* 代码块：``` 代码 ```
* 添加链接：[链接名称](链接地址）
* 添加图片：![图片名称](链接地址）
* 字体列表：- 清单 或者 *
* 任务清单：- [ X ] 列表
* 示例      
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/9.png)    
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/10.png) 
   
***


##### gollum安装( [官网gollum安装教程](http://gollum.easycp.de/en/) )      
```
   Github的Wiki系统就是基于gollum的，简单实用，直接集成了git，不需要数据库，可以在本地编辑查看网页，也可以同步到远程github仓库。   
```

* 安装gollum( [gollum安装教程](http://www.jianshu.com/p/e63a2bd48f9b) )
* 根据自己的系统找到对应的安装教程，我的是OS X 10.11.3
* clone一个项目到本地 git clone "username@xxx.git"     
```   
brew install icu4c
gem install charlock_holmes -- --with-icu-dir=/usr/local/opt/icu4c
gem install gollum
如果出现错误：Errno::ECONNRESET: Connection reset by peer - SSL_connect (https://rubygems.org/specs.4.8.gz)  wiki 
解决方法( [参考解决方法](http://www.jianshu.com/p/e63a2bd48f9b) )：
sudo gem sources --remove 
sudo gem sources -a https://ruby.taobao.org/
sudo gem sources -l      
```     
cd 到clone的git项目目录，执行gollum,输入127.0.0.1:4567就可以在本地查看编辑wiki    
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/11.png)  
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/12.png)    

***   

##### 为什么选择 印象笔记 + 私有Git + Github Wiki + 博客？    
```    
        印象笔记和私有Git用来存放个人及工作相关的非公开内容，在工作中用到的技术组件，遇到的技术难题，总结的工作方法等经过梳理总结后发
布到公开的Github和博客上。所以我推荐github wiki + 印象笔记 + 私人git，图3是我的笔记目录：   
````  
![图1](https://github.com/huayang0704/workspace/wiki/pic/tutorial_github_wiki/13.png)  

