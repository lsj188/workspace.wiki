***

值val:表示常量或不可改变的变量        
变量var:表示变量,不能改变类型       
方法中，不必为结果的产生做任何特别的声明，方法的最后一行就是结果     
导包：
import util.{Random, Properties}, 别名import util.{Random => Bob, Properties => James}      
import util._ 导入util所以类
scala有专门的测试框架：ScalaTest, import com.atomicsscala.AtomicTest._     
case类，用于保存数据，(是否类似于java枚举)     
匿名函数
map和reduce函数    
yield     
对于不带参数的方法，如果该方法的结果不会改变对象的任何状态，那么惯用是子啊该方法的定义中删除圆括号，以便告诉读者这个方法只是读取数据，
而不会修改该对象，反之则带上括号。为什么首先在不修改对象的方法删除圆括号，因为调用方法的程序员不关心该该方法是一个field还是一个def，
调用则只关心该方法会产生想要的值，而不是如何产生这个值(统一访问原则)
```
class Simple(val s:String){
    def getA() = s
    def getB = s
}
惯用getB
```

Object表示一个示例，调用用 var o = ObjectName即可   
Class示例，new ClassName, new ClassName(1,2)     

```
  不要假设一开始就可以做出正确的设计，这才是务实的态度。你应该编写一些代码，让他运行起来，然后看看运行的结果。正如你所学到的，要不断的
重构代码，直至设计方案看起来正确为止，不要满足代码可以工作即可这种低标准。
```





