***

* [Storm集群搭建](JStormCreate)
* 常用命令
```
1.启动 nimbus “nohup jstorm nimbus & “ 查看$JSTORM_HOME/logs/nimbus.log 检查错误日志
2.启动 supervisor “nohup jstorm supervisor &” 查看$JSTORM_HOME/logs/supervisor.log 检查有无错误
3.停止 “sh $JSTORM_HOME/bin/stop.sh”
4.启动topology，jstorm jar cst-stream-stat_Hour-1.5.9.jar cst.stream.launcher.Launch
5.停止topology,jstorm kill CSTStreamHourst_1_5_9

```