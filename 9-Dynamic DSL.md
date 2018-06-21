动态是一个语言灵活性的灵魂，内部DSL结合宿主语言，就能够轻易实现动态构建，然而一些ORM框架，如mybatis，通过xml来构建动态的sql，编写体验可以说是相当拙劣的，不客观的讲，XML应该被用于数据交换，编写脚本不是它的擅长。又如mybatis以及hibernate等延迟加载功能，实际上就是业务IO和statement无法调和的补救措施，通过构建动态DSL，你会发现所谓的延迟加载在这里只是一个非常寻常的简单动态DSL而已。

CloverFramerwork内部DSL提供一种宿主语言风格的动态构建手段，无须记忆额外的关键词，与DSL语义没有冲突的方式来构建动态DSL。理论上来说，只要宿主语言能实现的算法逻辑，动态DSL都能实现。

> **if...**

```java
Master().get(BLOG).IS(
    blog.getTitle()!=null,
    (then)->{then.by(BLOG.title).eq(blog.getTitle());}
    );

// OR like this
Master().get(BLOG).IS(blog.getTitle(),null,
    (then)->{then.by(BLOG.title).eq(blog.getTitle());}
    );
```

如上面的if单分支例子，有两种条件书写方式，第一种直接提供一个boolean的判断结果，第二种省略了==判断符，而它门的顺序是没有影响的。如果你比较的是字符串，建议用第一种方式。同样的，后面的各种分支判定都具有这两种书写方式。

> **if...else...**

```java
Master().get(BLOG).IS(blog.getTitle(),null,
    (then)->{then.by(BLOG.title).eq(blog.getTitle());},
    (orthen)->{orthen.by(AUTHOR.name).eq(author.getName());}
    );
```

> **choose...** 相当于switch case break;只要有其中一条满足即结束，没有满足的case则执行default

```java
Master().get(BLOG).choose(
    Case(),
    Case(),
    Case()
);

//for example
Master().get(BLOG).choose(
    Case(blog.getTitle()!=null,(then)->{then.by(BLOG.title).eq(blog.getTitle());}),
    Case(author.getName()!=null,(then)->{then.by(AUTHOR.name).eq(author.getName());}),
    Case(blog.getState()!=null,(then)->{then.by(BLOG.state).eq(blog.getState());})
);

Master().get(BLOG).choose(
    (def)->{def.by(BLOG.featured).eq(1)},  //default optional
    Case(blog.getTitle()!=null,(then)->{then.by(BLOG.title).eq(blog.getTitle());}),
    Case(author.getName()!=null,(then)->{then.by(AUTHOR.name).eq(author.getName());}),
    Case(blog.getState()!=null,(then)->{then.by(BLOG.state).eq(blog.getState());})
);

```

> **Switch...** 相当于switch case  no break;不进行break直到语句结束，节点相同则会替换值，否则被后面的节点替换，如果所有case都为false，就会执行default

```java
//for example
Master().get(BLOG).Switch(
    (def)->{def.by(BLOG.featured).eq(1)},  //default optional
    Case(blog.getTitle(),null,(then)->{then.by(BLOG.title).eq("notitle");}),
    Case(blog.getTitle()!=null,(then)->{then.by(BLOG.title).eq(blog.getTitle());}),
    Case(blog.getState(),"",(then)->{then.by(BLOG.title).eq("temp");})
);

```

实际上，你还有更精确的手段来确定字段结构，例如三元运算:
```java
Master("b").get(
        demo.getF5()==null?DEMO.f4:DEMO.f5,
		demo.getF6()!=null?DEMO.F6:DEMO.F4);
```

或者：
```java
Master("b").get(
        te(demo.getF5()==null?demo.getF3():demo.getF4()),
		te(demo.getF5()!=null?demo.getF3():demo.getF4()));//方法字面值三元
```

你还会有更多种风格写法：
```java
Master("b").get($$(demo::getF5,demo::getF6,demo::getF9));//lambda方法引用

Master("b").get($$(blog!=null?blog::getTitle:user::getRemark));
```