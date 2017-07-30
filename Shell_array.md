***
* 数组初始化的方式
  * 直接赋值,空格分开
```
ARRAYNAME=(1 2 3 4)
ARRAYNAME2=(I am a software engineer)
```
  * 下标法初始化
```
arr[0]="I"
arr[1]="am"
arr[2]="a"
arr[3]="software"
arr[4]="engineer"
```
  * 分割字符串(如',')
```
STR="I,am,a,software,engineer"
STRARR=(${STR//,/ })
```

* 获取数组的长度
```
LEN=${#STRARR[@]}
```

* 数组遍历

  * 下标法遍历数组(可以通过下标来获取多个数组的值)
```
for((i=0;i<$LEN;i++))
do
  echo ${STRARR[i]}
done;
```

  * 迭代遍历
```
for var in ${STRARR[@]}
do
    echo $var
done
```
