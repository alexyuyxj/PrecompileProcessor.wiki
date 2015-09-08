pcp提供了一系列的task来实现基于Java代码的初级反射功能。分别包括：

 task        | 解释
 ----------- | ----
 newref      | 定义或修改一个引用
 getref      | 获取一个引用
 class       | 注册后续将要使用的一个类
 newinst     | 构造一个新实例
 smethod     | 调用一个静态方法
 imethod     | 调用一个实例方法
 sget        | 获取一个静态字段
 sset        | 设置一个静态字段
 iget        | 获取一个实例字段
 iset        | 设置一个实例字段

下面分组对这些task的语法和用法进行解释。

# newref和getref
ant的所有属性都是String，但是Java有各种数据类型。因此pcp在内部定义了一个对象池，将对象与其名称映射起来，使得ant脚本可以通过对象名称对对象进行各种操作。

newref用于在pcp对象池中添加或修改一个对象。它只能接受Java的基本数据类型和String，而不能接受其它类型的数据。具体语法如下：

``` xml
<newref name="对象名称" type="对象类型" value="对象的值"/>
```

其中type的取值是有限的：

 type        | 解释
 ----------- | ----
 byte        | 字节类型
 short       | 短整型
 int         | 整型
 long        | 长整型
 float       | 浮点类型
 double      | 双浮点类型
 boolean     | 布尔类型
 char        | 字符类型
 String      | 字符串类型

type和value是可选的，如果不设置value，则表示对象为null，如果不设置type，则type默认为String。

getref是通过对象名称获取其值，并赋值到一个ant的属性里面。语法为：

``` xml
<getref name="对象名称" property="属性名称"/>
```

此task会将任何对象都转成string再赋值给指定属性，但由于对象池中的对象并非都是基本类型或String，故如此转换并不一定可以得到对象的实际值，在使用时需要谨记。

# class

# newinst

# smethod和imethod

# sget、sset、iget和iset


