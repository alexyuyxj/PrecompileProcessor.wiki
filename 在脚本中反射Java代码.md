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

所有类都必须在注册后方能使用，class就是pcp用于注册一个类的task，其用法与Java的关键词import类似。为了编码方便，pcp默认会自己注册下列Java包中的类，因此在使用这些类之前，不需要调用class来注册：

* java.lang
* java.io
* java.net
* java.util
* com.mob.tools
* com.mob.tools.gui
* com.mob.tools.log
* com.mob.tools.network
* com.mob.tools.utils

class的语法如下：
``` xml
<calss name="自定义的类名" className="类的完整名称"/>
```

如：

``` xml
<calss name="MyTest" className="m.pcp.Test"/>
```

其中name是可选的，如果缺省，则name默认为类的名称，如上述例子若缺省，则name的实际值为“Test”。

# newinst

newinst用于构造一个新实例，具体语法为：

```xml
<newinst className="类名" result="新实例在对象池中的名称">
    <param reference="参数在对象池中的名称"/>
    …
</newinst>
```

如：

``` xml
<newinst className="HashMap" result="map" />
```

意为构造一个叫做“map”的HashMap对象。

# smethod和imethod

smethod和imethod分别用于调用一个静态方法和一个实例方法。其语法分别为：

``` xml
<smethod className="类名" methodName="方法名" result="方法返回值在对象池中的名称">
    <param reference="参数在对象池中的名称"/>
    …
</smethod>

<imethod receiver="执行方法的实例在对象池中的名称" methodName="方法名" result="方法返回值在对象池中的名称">
    <param reference="参数在对象池中的名称"/>
    …
</imethod>
```

其中的result不是必选，如果设置了，则会在在方法执行完毕后，在对象池中新建或者修改一个指定名称的对象。

# sget、sset、iget和iset

sget和iget分别用于获取一个静态字段和一个实例字段的值，sset和iset分别用于修改一个静态字段和一个实例字段的值。其语法分别为：

``` xml
<sget className="类名" fieldName="字段名" result="字段返回值在对象池中的名称"/>

<iget receiver="拥有字段的实例在对象池中的名称" fieldName="字段名" result="字段返回值在对象池中的名称"/>

<sset className="类名" fieldName="字段名" value="字段新值在对象池中的名称"/>

<iset receiver="拥有字段的实例在对象池中的名称" fieldName="字段名" value="字段新值在对象池中的名称"/>
```

对于set的两个task，value值的类型，必须与指定字段的一致，否则将出错。