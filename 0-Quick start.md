如果你已经有了大致的了解，那么现在可以搞点事情，先尝试使用CloverFramerwork的DSL构建statement如何？方法很简单，按照如下几步实现即可：

实体类，我们最好称之为领域实体：
```java
public class Demo {
	private String f1;
	private String f2;
	private String f3;
	private String f4;
	private String f5;
	private String f6;
	private String f7;
	private String f8;
	private String f9;
	private String f10;
	public String getF1() {
		return f1;
	}
	public void setF1(String f1) {
		this.f1 = f1;
	}
  ......setter and getter
}
```

对应于实体的字典：
```java
public enum DEMO{
	Demo,f1,f2,f3,f4,f5,f6,f7,f8,f9,f10
}
```

对应于实体的领域服务：
```java
public class ActionTest extends DomainAction<Demo>
```

下面可以开始构建你所需的DSL了，例如，构建一个对应于`select demo.f1,demo.f2 from demo where demo.f3 = 'hello'`的DSL：
```java
public void test(){
    Master().get(DEMO.f1,DEMO.f2).by(DEMO.f3).eq("hello");
    System.out.println(getCurrCourse());
    println(getCurrCourse().getJsonString());
}
```

或者，用这种更加简单粗暴的方式去做，它不需要上面的字典：
```java
Demo demo = getStaple(Demo.class);
Master().get(demo.getF1(),demo.getF2()).by(demo.getF3()).eq("hello");
```

对应于刚刚构建的DSL字符表达形式输出：
```
root id:
get Demo.f1,Demo.f2
by Demo.f3 eq  values:[hello]
```

以及json格式的输出，根据如下结构，你很容易就可以推导出这个DSL的数据结构：
```json
{
  "type" : "root",
  "types" : [ ],
  "fields" : [ ],
  "optype" : null,
  "values" : null,
  "son" : null,
  "next" : {
    "type" : "get",
    "types" : [ "Demo" ],
    "fields" : [ "Demo.f1", "Demo.f2" ],
    "optype" : null,
    "values" : null,
    "son" : null,
    "next" : {
      "type" : "by",
      "types" : [ "Demo" ],
      "fields" : [ "Demo.f3" ],
      "optype" : "eq",
      "values" : "[hello]",
      "son" : null,
      "next" : null
    }
  }
}
```

接下来要做的事情就是将这个DSL翻译为DAO层statement，尽管已经不是什么难事了，但CloverFramerwork还是提供了一系列的配套组件，可以将这个过程固化，并通过一种规范去维护系统不同层面的架构，在后面的介绍中将会对其进行解析。
