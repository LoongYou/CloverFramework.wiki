CloverFramerwork实现的DSL是具有参数映射效果，或者说，支持某种参数映射规则，你可以自行实现这个规则，而在默认情况下，所采用的是目前通用的参数映射形式，多数情况下你无须改变，CloverFramerwork的DSL只会检查参数个数，但是对于参数类型和顺序以及合法性不会检查，你可以利用ORM框架增强合法性校验，同时可能付出一些性能代价，你也可以自己实现以取得均衡效果：

当且仅当节点字段大于一个时，value的个数必需和字段个数一致：
```java
Master("A").add(User_d.username,User_d.password,User_d.email).setValues("jackson","888888","168@dd.com");
```

如果你的字段数量较多，使用值对象方式，不过在翻译器或者DAO中你需要自行处理映射：
```java
Master("A").add(User_d.username,User_d.password,User_d.email).setObject(user);
```

当节点字段仅有一个时，value的个数满足1个或1个以上即可，翻译的时候你可以对应为in(,,,)：
```java
Master("getUser").get(User_d.username,User_d.password,User_d.email).by(User_d.username).eq("jackson","Tomcat");
```

如果使用基本数据类型，可以通过基本类型来设置value而无需隐含的转换：
```java
Master("A").get(count(DEMO.f2),DEMO.f1,DEMO.f4,count(DEMO.f3))
.by(DEMO.f10).eq(20).setInt(30).setString("hello");//最后的值覆盖新的值
```