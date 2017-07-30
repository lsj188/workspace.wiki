***

* sed：是一个Stream Editor，也叫行编辑器（一行一行处理，另一种叫全屏编辑器：vi），默认情况下不编辑源文件，仅对模式空间的数据处理
* 模式空间：sed用于存储的一块内存空间
* 用法： sed [options]‘AddressCommand' file ...
* Address：地址，指定的方式：
  * StartLine，EndLine，如1,100从第一行到100行，$表示最后一行
  * /RegExp/：正则表达式，/^root/，找所有以root开头的行
  * /Pattern1/，/pattern2/，表示这个文件第一次被pattern1匹配到的行到第一次被pattern2匹配的行结束，中间所有的行
  * LineNumber：指定具体的行数
  * StartLine，+N：表示从StartLine开始到后面的n行