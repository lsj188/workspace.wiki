***

* 安装ab
  * sudo yum install httpd-tools

* ab
  * ab是apache自带的压力测试工具，ab命令在apache安装目录的bin目录下，如果是yum安装，ab默认在/usr/bin下，which ab查看。
  * ab --help 可以帮助信息
  * -c 并行用户数
  * -n 请求总数

```
ab -c 50 -n 10000 http://localhost:8080/feed/personal_feed.json?source=134217728&uid=1068246700&ype=0&&feature=\{"user_freq_type":0,"user_is_new":0\}

```

 * 结果分析
   * Concurrency Level:      50   测试的并发数
   * Time taken for tests:   5.865 seconds 测试的时间
   * Complete requests:      10000 完成的请求数
   * Failed requests:        0  失败的请求数
   * Requests per second:    1704.95 [#/sec] (mean) <font color=#999999>每秒钟处理的请求数</font>             
   * Time per request:       29.326 [ms] (mean) <font color=red>每个请求平均耗时</font> 
   * Time per request:       0.587 [ms] (mean, across all concurrent requests) 每个链接请求实际运行时间的平均值
   * 50%     23     
     66%     25        
     75%     27      
     80%     28      
     90%     31       
     95%     34       
     98%     40      
     99%     46     
     100%   1188 (longest request)
      
    整个场景所有请求的相应情况，99%的请求在46ms完成，最长的请求为1188ms；对于并发请求，cpu实际上并不是同时处理的，而是按照每个
请求获得的时间片逐个轮转处理的，所以基本上第一个Time per request time = 第二个time per request * 并发数

* 总结
```
    建议使用内网的另一台机器或者多台服务器在内网进行测试，这样准确度会高很多。
```

* 吞吐量（Request per second）
  * 服务器并发处理的量化描述，单位request/s,指某个并发用户数下单位时间内处理的请求数，如结果中的1704。不同并发数下吞吐量一般不同。

***