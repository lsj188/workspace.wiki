***

###### Mac information

* [玩转Mac](https://testerhome.com/topics/3045)
* [威锋网-mac软件](http://www.feng.com)

* scala语法高亮显示

```
mkdir -p ~/.vim/{ftdetect,indent,syntax} && for d in ftdetect indent syntax ; do curl -o ~/.vim/$d/scala.vim https://raw.githubusercontent.com/gchen/scala.vim/master/scala.vim; done
echo "syntax on" >>~/.vimrc 
```

* 卸载idk

```
命令行运行：sudo rm -rf /Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk
其中jdk1.8.0_40.jdk是我的jdk版本；要想查看jdk版本可用：ls /Library/Java/JavaVirtualMachines/
```

***