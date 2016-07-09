　　前两天业务端微信推送了 log4j自定义日志文件和动态配置路径 的文章，在项目中还是经常用到的，今天咱们就一起扒一扒log4j的1.2.17版本是如何实现变量动态配置，如何和我们用的wf或者scf集成；
####1，log4j变量配置的源码实现
　　如果你去百度或者Google搜一下log4j配置了${log_path}这样的变量之后，我们如何设置logPath变量的值，基本上有两种方式：
> 1.JVM添加自定义参数，例如:-Dlog_path=<value>

> 2.程序里调用System.setProperty("log_path","xxx");

　　如果看过log4j的Java Doc或者源码，其实还有另外一种方式比较适合目前项目使用；

　　先看看代码中是如何进行变量替换的，log4j的加载properties配置文件的入口类：
```java
// 方法调用顺序
PropertyConfigurator.configure(Properties properties)-->
doConfigure                         --> 
parseCatsAndRenderers               -->
parseCategory                       -->
parseAppender                       --> 
PropertySetter.setProperties        --> 
OptionConverter.findAndSubst(key, properties)  -->
OptionConverter.substVars  
```
解析properties的配置value的主要方法是：OptionConverter.substVars方法，关键代码片段如下：
```java
String key = val.substring(j, k);
// 1,先调用System.getProperty根据key获取value
String replacement = getSystemProperty(key, null);
// 2.如果为null，再从编写的log4j配置的properties文件中获取变量
if(replacement == null && props != null) {
    replacement =  props.getProperty(key);
}
// 3.如果value不为null，递归处理变量依赖
if(replacement != null) {
    String recursiveReplacement = substVars(replacement, props);
    sbuf.append(recursiveReplacement);
}
```
　　可以看到代码中做了两次获取变量值的获取：先从JVM系统配置的自定义参数中获取，如果为null，再从配置的log4j
的properties文件中获取是否有该变量值的配置。
    看了代码之后还有意外发现，设置变量的值，还可以在properties配置文件还可以这样写：
```java
log_path=/Users/pc/home
log_work_path=/work

log4j.appender.file.File=${log_path}${log_work_path}/logs/log4j.log
```
####2,wf框架集成
　　前边我们知道了log4j是在什么时候和如何对我们配置的变量进行替换的，所以结合wf狂嗨聊聊应该如何搞:
#####2.1 代码中动态指定变量的值
　　在代码中动态指定log4j配置中变量的值，那么就在加载log4j配置文件之前直接调用System.setProperty设置变量值即可。

　　那么问题就来了，wf框架是在什么地方加载log4j配置文件的？

　　wf框架是在com.bj58.wf.core.WF类的static代码块中调用initConfigFile方法，加载log4j的配置文件。
所以我们设置变量有几种解决方案：
> 1，在tomcat启动脚本中添加JVM自定义参数；

> 2，自定义一个Servlet的ServletContextListener，在listener中设置变量的值；

> 3，在设置变量的代码之后，再次调用log4j的PropertyConfigurator方法

　　不建议采用第3中方法，因为wf本身设置了一些properties属性，有兴趣可以看一下wf的源码；对于第1中方案，有他的好处，
但是不灵活，所以一般情况下建议采用第2中方案；（因wf框架入口类是Filter，所以在Filter之前执行代码可以是ServletContextListener中的代码）

#####2.2 对于自定义输出文件的日志，路径应该如何写会更好
　　项目中我们基本上是对日志路径进行一次配置，就不会改变了，谁也不会闲着没事天天改日志的路径，但是在配置日志路径的时候
其实是需要一些规范。比如：我们要把日志放到自己项目的tomcat目录下，不要出现A项目的日志放到B项目下了，或者A项目放到了公共目录下了，
所以可以这样写：

    log4j.appender.web.File=${catalina.base}/wf/logs/xxx.log
    catalina.base路径在tomcat启动的时候已经指定了路径：-Dcatalina.base=/opt/web/xxx (如：jingzhun_yingxiao)
或者

    root_log_path=/opt/web/xxxx
    log4j.appender.web.File=${root_log_path}/wf/logs/xxx.log

　　如果项目中的日志文件没有限制root log filePath，写的输出到哪里都有，比如：

    log4j.appender.xxx.File = /opt/wf/logs/xxx/xxx.log
　　如果每个人都输出到自己想输出的路径，这不叫灵活，这叫乱，所以项目中一定要规范定义好root file path，在这个目录下，
就灵活配置了。这样还有一个好处是，我们在定时删除日志的时候，脚本也很好写，不用到处找目录乱跑了，日志输出也就很清晰很有条理。

####3,总结
　　我们了解了log4j源码中到底是如何进行变量替换的，明白了配置的变量是如何进行取值赋值的，结合我们实际的应用对日志文件进行合理的规划，到此完，欢迎交流和拍砖；