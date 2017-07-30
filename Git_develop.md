
#### 分支的意义与管理
```     
创建分支可以避免提交代码后对主分支的影响，同时也使你有了相对独立的开发环境。分支具有很重要的意义。
创建并切换分支，提交代码后才能在其它机器拉分支代码git checkout -b new_branch
查看当前分支git branch
切换到master分支git checkout master
合并分支到当前分支git merge new_branch，合并分支的操作是从new_branch合并到master分支，当前环境在master分支。
删除分支git branch -d new_branch
```

##### 主分支 Master
* 代码库中应该有且仅有一个主分支，所有提供给用户使用的正式版本都在这个分支上发布，版本库初始化以后，默认就是在主分支上进行开发。
![图1](https://github.com/huayang0704/workspace/wiki/pic/git_pic/1.png)

##### 开发分支 Develop
* 日常开发应该在开发分支上完成，我们叫做Develop。
```   
这个分支可以用来生成代码的最新隔夜版本(nightly)。如果想正式对外发布，就在Master分支上，对Develop分支进行合并(merge)。
Git创建Develop分支的命令：
git checkout -b develop master
将Develop分支发布到Master分支的命令：
git checkout master #切换到Master分支
git merge --no-f develop #对Develop分支发布到Master分支的命令
```  

![图2](https://github.com/huayang0704/workspace/wiki/pic/git_pic/2.png)

##### 临时性分支
##### 功能分支 feature
##### 预发布分支 release
##### 修补bug分支 fixbug
* 这三种分支属于临时性需要，使用完以后，应该删除，使得代码库的常设分支始终只有Master、Develop。

##### 功能分支：feature
```     
为了开发某种特定功能，从Develop分支分出来，开发完成后，再并入Develop。
功能分支的命名，feature-*的形式
创建一个功能分支：
git checkout -b feature-x develop
开发完成后，将功能分支合并到develop分支：
git checkout develop
git merge --no-ff feature-x
删除feature分支：
git branch -d feature-x
![图3](https://github.com/huayang0704/workspace/wiki/pic/git_pic/3.png)
```

##### 修复bug分支
```   
软件正式发布以后难免会出现bug，这时需要创建一个分支，进行bug修补，修补分支是从Master分支上面分下来的，修补结束以后，再合并进Master、Develop分支，命名方式fixbug-*的形式
创建一个修补bug分支：
git checkout -b fixbug-0.1 master
修补结束后合并到master分支
git checkout master
git merge --no-ff fixbug-0.1
git tag -a 0.1.1
在合并到develop分支
git checkout develop
git merge --no-ff fixbug-0.1
最后删除修补分支
git branch -d fixbug-0.1
```

![图4](https://github.com/huayang0704/workspace/wiki/pic/git_pic/4.png)

##### 预发布分支
```     
在发布正式版本之前(即合并到Master分支之前)，我们可能需要有一个预发布的版本进行测试。预发布分支是从Develop分支分出来的，预发布结束以后，必须合并进Develop和Master分支。命名方式release-*形式。
创建一个预发布分支：
git checkout -b release-1.2 develop
确认没有问题后合并到master分支
git checkout master
git merge --no-ff release-1.2
git tag -a 1.2 #对合并生产的新节点，做一个标签
在合并到develop分支
git checkout develop
git merge --no-ff release-1.2
删除分支
git branch -d release-1.2
```
        