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

 保留字段    | 解释
 ----------- | ----
 pcp.version | 获取PCP的版本号，如1.0.0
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
 
请注意，因为这些字段已经被pcp保留，所以如果你想自定义字段，字段的名称请不要使用这些保留字，否则你自定义的字段将会被pcp忽略。

因为pcp定义字段的时候是不需要加引号的，比方说我们定义osType为Windows，可以直接写成：

``` java
//#define osType Windows
```

因此，如果“def{osType}”的运行结果将会是“Windows”，而不会是“"Windows"”，因此如果你想定义printLog为true，并在代码里面对logEnable赋值，那么你可以这些写：

``` java
//#ifdef printLog
//#=public static final boolean logEnable = def{printLog};
//#else
public static final boolean logEnable = false;
//#endif
```

这段代码预处理之后会变成：

``` java
//#ifdef printLog
public static final boolean logEnable = true;
//#else
//#=public static final boolean logEnable = false;
//#endif
```

你可以不使用“Boolean.parseBoolean("def{printLog}")”来对logEnable赋值，而直接使用def{printLog}，但是如果你想把osType打印出来，那就要加上引号了。

##if和elif

if和elif格式类似，为：

``` java
//#if <exp>

//#elif <exp>
```

exp是表达式，返回结果只能是true或者false，如果是其它值，pcp会抛运行时错误。exp可以是任意的数学表达式，事实上pcp支持四则运算、关系运算和大部分的数学函数。

##undefine

undefine用于取消已经被define的字段，格式为：

``` java
//#undefine <fieldName>
```

由于字段都是全局的，因此一旦一个字段被undefine，则在重新define之前，使用这个字段都会抛运行时错误。

##.define文件

pcp预编译之前会遍历指定源码目录下的所有java源码，然后依照它自己排列源码文件的顺序处理文件。这就会导致一个问题——我们很可能不知道pcp处理源码时的执行顺序。那么由此会推导出另外更严重的问题——很可能我们在使用某一个宏字段的时候，这个字段还没有被define。那么为了让一些一定要先define的字段可以在所有代码被处理之前就已经保存到pcp的字段列表里面，pcp设置了一个叫做“.define”的文件。

pcp的执行方法如下：

* 启动控制台或终端
* “java -jar pcp.jar <base-dir> <src-dir-name> <build-dir-name> [predefine-fields]”

其中“base-dir”是即将被处理的项目的完整路径，“src-dir-name”是源码目录的名字，比方说“src”，“build-dir-name”是存放预处理后的文件的目录名称，如“build”。而后面的可选参数就是用来生成.define文件的了。这些参数的总量一定是2的整倍数，排列方式应该是“字段名1字段值1字段名2字段值2 ...”。pcp会读取所有的参数，并将“build-dir-name”后面的参数都保存到.define，然后移动.define到build-dir下。如：

```
java -jar pcp.jar c:\FileSharer src build osType Android
```

这行命令会启动pcp对目录为“c:\FileSharer”的项目“src”下的java代码进行预处理，并将预处理后的代码放到“c:\FileSharer\build”下，不过在执行预处理之前，pcp会先生成一个.define文件，往里面添加一行“//#define osType Android”。

因为pcp会最先执行.define文件，于是当本例的代码被执行的时候，osType其实已经定义了，因此如果以上述的命令行执行预处理，会得到的结果是：

``` java
//#ifdef osType
public FileSystemManager(OsType type) {
System.out.println("Target System: def{osType}");
defaultBufferSize = 1024 * 1024; // 1MB buffer
//#if osType == Android
defaultRoot = "/sdcard";
defaultBufferSize = defaultBufferSize >> 3; // 128KB buffer
//#elif osType == Linux
//#=defaultRoot = "/home";
//#endif
}
//#else
//#=public FileSystemManager(OsType type) {
//#=    defaultBufferSize = 1024 * 1024; // 1MB buffer
//#=	switch (type) {
//#=		case Linux: {
//#=			defaultRoot = "/home";
//#=		}
//#=		break;
//#=		case Android: {
//#=			defaultRoot = "/sdcard";
//#=			defaultBufferSize = defaultBufferSize >> 3; // 128KB buffer
//#=		}
//#=		break;
//#=		default: {
//#=			// include windows
//#=		}
//#=		break;
//#=	}
//#=}
//#endif
```

代码格式会有点乱掉了，但是结果是正确的。

##logf、logi和loge

日志输出类命令是0.14以后的版本才提供的功能，包括logf、logi和loge，分别用于王文件或控制台输出日志。它们的格式分别为：

``` java
//#logf <fileName> <message>

//#logi <infor>

//#loge <error>
```

其中fileName是日志文件的完整路径，message、infor和error都是输出的消息。对于不同的控制台，logi和loge可能不同，但也可能看不出差别。