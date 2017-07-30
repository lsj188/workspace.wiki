***

* 基本命令

```

查看文件状态：svn status
导出项目: svn checkout path（path是服务器上的目录）、例如：svn checkout svn://192.168.1.1/pro/domain
更新项目: svn update
提交文件: svn add file.txt，svn commit -m "注释" file.txt
删除文件: svn delete file.txt，svn commit -m "注释"
查看日志: svn　log　文件名
查看文件详细信息:svn　info　文件名
创建被svn管理的目录:svn　mkdir　目录名，svn　mkdir　-m　"新增目录备注文本"　http://目录全路径
解决冲突:
svn update
如果你在更新时得到冲突，你的工作拷贝会产生三个新的文件：
当你解决了foo.c的冲突，并且准备提交，运行svn resolved让你的工作拷贝知道你已经完成了所有事情。
你可以仅仅删除冲突的文件并且提交，但是svn resolved除了删除冲突文件，还修正了一些记录在工作拷贝管理区域的记录数据，所以我们推荐你使用这个命令。


```



***