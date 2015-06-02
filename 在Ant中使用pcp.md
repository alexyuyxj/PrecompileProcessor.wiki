在ant中使用pcp有两种办法，pcp 0.12之前，可以使用ant自带的<java> task来调用pcp.jar，并传递参数来运行，如下面的例子：

``` xml
<!-- 导入pcp.jar中的task -->
<taskdef 
    classpath="pcp.jar" 
    resource="m/pcp/ant/antlib.xml"/>

<!-- 执行pcp -->
<pcp basedir="${basedir}" 
    srcdir="<原始代码存放的相对路径>" 
    builddir="<预处理后代码存放的相对路径>">
    <define name="field-1" value="value-1"/>
    <define name="field-2" value="value-2"/>
</pcp>
```

在执行“javac”之前调用pcp，然后将javac的src参数指定为“builddir”（而不是“srcdir”）的值，那么预处理后的代码就能够被编译了。