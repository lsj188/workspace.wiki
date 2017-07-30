***
* [Shell数组操作](Shell_array)
* shell参数中有空格
  * shell参数传递时，默认按照空格分隔，如果某个参数中包含空格，可以用双引号解决
```
function test()
{
  echo $1
}
STR="I am a software engineer"
test "$STR"
```

* shell脚本调用shell脚本
  * cd path ./test.sh

***