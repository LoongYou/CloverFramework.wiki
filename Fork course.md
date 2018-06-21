Fork of your course
-------------------

正如你现在所使用的Github一样，Fork方法是用来创建course的副本的。很多时候，同一个领域内的操作都存在一些共同点，如共同的查询字段，或者条件等等，我们最好能够令其可以重复利用，而非每次都要重新构造DSL。FORK正是为此而生：

**public void** testFork() {

START("a").get(Demo_D.*f1*,Demo_D.*f2*).END();

FORK("a").get(Demo_D.*f3*,Demo_D.*f4*).END();

FORKM("a").get(Demo_D.*f5*,Demo_D.*f6*).by(Demo_D.*f7*,Demo_D.*f8*).END();

System.*out*.println(toString());

}

在上面的操作中，START产生的id为a的course是模板，FORK则是对a的一个副本，FORK也是一个副本并且会存入sharespace，而FORK则不会。缺省情况下，不会进行模板的复制，FORK如果没有匹配到模板course，则会创建一个新的course，这个跟START()是等效的。上面的执行结果如：

Root id:a

Get Demo.f1 , Demo.f2

Root id:a_FM_1522998949681

Get Demo.f5 , Demo.f6 by:

By Demo.f7 , Demo.f8

### FORK MODE

现在使用一个模板为：

START("a").get(Demo_D.*f1*,Demo_D.*f2*,Demo_D.*f3*,Demo_D.*f4*).END();

#### *U*

与模板对应的节点求并集并复制为副本，此模式等同于合并去重复：

FORKM("a").get(U,Demo_D.f5,Demo_D.f6,Demo_D.f7,Demo_D.f8,Demo_D.f1,Demo_D.f2).END();

RESULT:

Root id:a

Get Demo.f1 , Demo.f2 , Demo.f3 , Demo.f4

Root id:a_FM_1522999336315

Get Demo.f7 , Demo.f4 , Demo.f8 , Demo.f5 , Demo.f2 , Demo.f6 , Demo.f3 ,
Demo.f1

FORK

#### *I*

与模板对应的节点求交集并复制为副本，此模式等同于消除差异：

FORKM("a").get(I,Demo_D.f5,Demo_D.f6,Demo_D.f7,Demo_D.f8,Demo_D.f1,Demo_D.f2).END();

RESULT:

Root id:a

Get Demo.f1 , Demo.f2 , Demo.f3 , Demo.f4

Root id:a_FM_1522999886923

Get Demo.f2 , Demo.f1

#### *C*

与模板对应的节点求补集并复制为副本，此模式等同于保留差异：

FORKM("a").get(*C*,Demo_D.*f5*,Demo_D.*f6*,Demo_D.*f7*,Demo_D.*f8*,Demo_D.*f1*,Demo_D.*f2*).END();

RESULT：

Root id:a

Get Demo.f1 , Demo.f2 , Demo.f3 , Demo.f4

Root id:a_FM_1522999936093

Get Demo.f7 , Demo.f4 , Demo.f8 , Demo.f5 , Demo.f6 , Demo.f3

#### *CA*

与模板对应的节点求补集并复制为副本，此模式等同于保留模板差异：

Root id:a_FM_1523000118246

Get Demo.f4 , Demo.f3

#### *CB*

与模板对应的节点求补集并复制为副本，此模式等同于保留副本差异：

RESULT:

Root id:a_FM_1523000598793

Get Demo.f7 , Demo.f8 , Demo.f5 , Demo.f6

#### *M/ RM*

与模板对应的节点交叉并复制为副本：

RESULT:

Root id:a get:

Get Demo.f1 , Demo.f2 , Demo.f3 , Demo.f4

Course id:a_FM_1523000784459

Root Demo.f1 ,Demo.f5 ,Demo.f2 ,Demo.f6 ,Demo.f3 ,Demo.f7 ,Demo.f4 ,Demo.f8
,Demo.f1 ,Demo.f2

Course id:a_FM_1523001053223

Root Demo.f5 ,Demo.f1 ,Demo.f6 ,Demo.f2 ,Demo.f7 ,Demo.f3 ,Demo.f8 ,Demo.f4
,Demo.f1 ,Demo.f2

#### *MA/MB*

前置/后置混合：

FORKM("a").get(*MA*,Demo_D.*f5*,Demo_D.*f6*,Demo_D.*f7*).END();

FORKM("a").get(*MB*,Demo_D.*f5*,Demo_D.*f6*,Demo_D.*f7*).END();

RESULT:

Root id:a get:

Get Demo.f1 , Demo.f2 , Demo.f3 , Demo.f4

Root id:a_FM_1523001104940

Get Demo.f1 , Demo.f2 , Demo.f3 , Demo.f4 , Demo.f5 , Demo.f6 , Demo.f7

Root id:a_FM_1523001104941

Get Demo.f5 , Demo.f6 , Demo.f7 , Demo.f1 , Demo.f2 , Demo.f3 , Demo.f4
