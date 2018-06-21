当你的应用程序是多线程的时候，就存在共享使用的DSL的情况，在任何情况下，CloverFramerwork都保证对应每一个线程使用的value和result是本地线程中的，不存在线程安全问题。但是DSL的节点结构在多数情况下是共享的，也就是意味着存在修改扩散的问题。因此，你可以通过修改DSL的状态来维护DSL节点结构的可变状态：
```java
//给这条DSL上锁,也就是关闭共享，那么它将不能被修改和追加节点
Master("A").get(count(DEMO.f2),DEMO.f1,DEMO.f4,count(DEMO.f3)).by(DEMO.f10).eq(20).LOCK();

//A 已经上锁，因此这一条DSL是全新的，并且不会被缓存
Master("A").get(DEMO.f1,DEMO.f4).by(DEMO.f10).eq(20);

//UNLOCK是DSL的默认状态，可任意修改添加节点
$("A").UNLOCK();

//关闭这条DSL，那么在LOCK的基础上，它的value和result不可被修改，通常用于提交存储过程
$("A").END();

//加入工作区
$("A").READY();
```
如果你确定个DSL是用于共享的，那么应当确保在服务内它的创建语句只会出现一次，而非多处修改，否则无法保证共享安全性。对于上锁的DSL尽可能在初始化方法中，尽可能通过$操作方法来提取，然后你可以进行Branch或者执行之，避免无谓的重复新建。除了READY，其他修改DSL状态的操作都需要获得锁，所以你应当避免频繁的修改状态。

现在允许你可以通过lambda表达式的方式来构建DSL，尤其对于LOCK状态的DSL的构建语句，可以避免重复新建：
```java
//如果DSL已存在，则不会执行lambda
Master("A",(a)->{
			Master(a).get(count(DEMO.f2),DEMO.f1,DEMO.f4,count(DEMO.f3))
      .by(DEMO.f10,DEMO.f8).eq(k,b).and(demo.getF5()).eq(user.getId(),2);
			});
```