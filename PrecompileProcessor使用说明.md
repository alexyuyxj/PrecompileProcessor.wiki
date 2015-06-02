#概述

pcp是“PrecompileProcessor”的缩写，用于在代码被编译之前，对代码进行预处理。

为了实现预处理功能，pcp提供了类似于C/C++中的宏功能，这些宏命令包括：

* 用于定义操作的define、undefine
* 用于执行判断类分支的ifdef、ifndef、if、elif、else、endif
* 用于日志输出的logf、logi、loge
* 用于在源代码中获取由宏代码所定义的字段的 “def{}”

#宏命令讲解

下面是一个简单的例子，我们将从这个例子开始，对上述的宏命令进行解释:

``` java
//#ifdef osType
//#=public FileSystemManager(OsType type) {
//#=System.out.println("Target System: def{osType}");
//#=defaultBufferSize = 1024 * 1024; // 1MB buffer
//#if osType == Android
//#=defaultRoot = "/sdcard";
//#=defaultBufferSize = defaultBufferSize >> 3; // 128KB buffer
//#elif osType == Linux
//#=defaultRoot = "/home";
//#endif
//#=}
//#else
public FileSystemManager(OsType type) {
    defaultBufferSize = 1024 * 1024; // 1MB buffer
	switch (type) {
		case Linux: {
			defaultRoot = "/home";
		} break;
		case Android: {
			defaultRoot = "/sdcard";
			defaultBufferSize = defaultBufferSize >> 3; // 128KB buffer
		} break;
		default: {
			// include windows
		} break;
	}
}
//#endif
```

上面的代码定义了FileSystemManager的构造方法，分两大部分，即ifdef为true的代码和为false的代码。从例子中可以看到，pcp的宏代码都以“//”开始，而“//”在java语言中是行注释的标识符，因此pcp的宏代码用java的语法来看的话，都是注释语句。换句话说，上面的例子，如果在编译之前不使用pcp做预处理，只会执行最后一个else到endif之间的代码，和普通的java代码毫无区别。但是如果在编译之前使用pcp做预处理，那么可以得到其他的效果。让我们来看看这个例子的预处理流程：

##define、ifdef、ifndef、else和endif

所有的宏命令都是用“//#”作为起始的标识符，“//#”以后紧跟宏命令关键字，如define和ifdef。define在这个例子里面没有出现，但是其实它很重要，用于定义一些全局性的字段。格式为：

``` java
//#define <fieldName> <fieldValue>
```

或者：

``` java
//#define <fieldName> <exp>
```

其中fieldName是字段的名字，fieldValue是字段的值，exp是数学表达式。

ifdef用于判断某一个字段有没有被define过，如果有，就会执行它下面的代码，否则就不执行，与其对应的是ifndef。ifndef的判断结果和ifdef相反，它们的格式如下：

``` java
//#ifdef <fieldName> 

//#ifndef <fieldName>
```

其中的fieldName就是本例中的osType。

假设osType在执行这段代码之前没有被define，那么ifdef返回false，于是直接跳到与其对应的“//#else”。所有以“if”开头的宏命令都可以和else匹配，但是只有“if”可以和“elif”匹配，在“ifdef”和“ifndef”后面使用“elif”，pcp会抛出运行时错误。else后面没有参数，而且事实上else后面带上任何参数都会被直接忽略。任何以“if”开头的命令都应该使用“//#endif”结尾，否则可能会出现大面积（跨文件）的代码被pcp当作是无效代码注释掉。

##“//#=”标识符

pcp使用“//#=”作为候选代码的标识符。代码加了“//#=”后在普通的java ide里面会被认为是注释，但是在pcp的预处理中，他们可能会被去除标识符而成为正式代码，如本例中的“//#=public FileSystemManager(OsType type) {”。如果“//#ifdef osType”的返回值是true的话，那么“//#=public FileSystemManager(OsType type) {”、“//#= System.out.println("Target System: def{osType}");”和方法结束符“//#=}”，就会被去除“//#=”的前缀，成为正式的代码。并且由于此时“//#else”到“//#endif”之间的代码会失去作用，于是这些代码都会被加上“//#=”的前缀，成为注释。

##def{}

你可能已经注意到本例“//#= System.out.println("Target System: def{osType}");”中的一个特殊的标记“def{osType}”了。def{}是可以从pcp字段列表中获取指定名称字段的值的关键字。它的格式是：

``` java
def{fieldName}
```

如果pcp字段列表中已经存在这样名称的字段，那么def{}这个结构会被全部替换为指定字段的值。但是如果pcp找不到这个字段，那么这个结构就会完全不变地被保留下来了。

有一点需要特别提出来的是：pcp提供部分保留字段，允许通过def{}动态获取日期、时间等信息，可通过“pcp.date”、“pcp.time”这样的格式获取。下表中列出了pcp当前所有的保留字段：

 保留字段     | 解释
 ----------- | ----
 pcp.version | 获取PCP的版本号，如0.11
 pcp.author  | 获取PCP的作者，为：Alex Yu
 pcp.email   | 获取PCP作者的E-mail，为：alexyu.yxj@gmail.com
 pcp.date    | 获取当前的日期
 pcp.week    | 获取当前的星期
 pcp.time    | 获取当前的时间
 pcp.rnd     | 获取一个随机数，可能是整数或者浮点数
 pcp.rndb    | 获取一个随机byte
 pcp.rnds    | 获取一个随机short
 pcp.rndi    | 获取一个随机int
 pcp.rndl    | 获取一个随机long
 pcp.rndf    | 获取一个随机float
 pcp.rndd    | 获取一个随机double