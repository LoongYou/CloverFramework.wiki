DSL的执行分为query和commit两种类型，query返回的是查询结果，commit返回的是修改行数。
```java
T execute(C c);

int commit(C c);
```

你可以在DSL节点上调用执行方法，也可以在service方法中提取并执行，如果DSL的类型和执行类型不一致，会抛出异常，例如：
```java
Master("A").get(DEMO.f1,DEMO.f2,DEMO.f3,DEMO.f4).commit();//会导致异常
```

在service中提供了几种重载的执行方法和提取DSL的方法：
```java

//从缓存中获取key对应的course，优先从共享区中获取
$("A");

//根据给定的范围从范围内获取key对应的course
//service范围
$("A",domain);

//本地线程范围
$("A",local);

//执行最后操作的course语句
execute();

//执行一个DSL
execute($("A"));

//提取并执行DSL
execute("A");

//自动根据DSL类型执行或提交操作
executeOrCommit($("A"));
```

对于上述的提取和执行方法，你还可以用类似的方式进行异步执行,你不必阻塞的等待DAO返回result，此时你可以干别的事情，当你调用getResult(...)的时候，如果异步结果已经返回，则直接返回result，否则根据给定的等待超时、是否取消任务来工作：
```java
$("A").resultAsync();

$("A").getResult(4000,true).getString();
//等待超时4秒，如果没有完成，则取消异步的任务，如果输入0，那么会一直阻塞直到返回，
//如果你没有提供这些数值，那么默认会一直阻塞
```