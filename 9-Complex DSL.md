欲构建复杂的DSL，首先确保你真的需要复杂的DSL来完成，否则尽可能拆分或者用简单的DSL来完成，因为当中的嵌套、子节点、类型判断将会变得复杂多变，对可读性有一定的影响，也可能增加犯错的几率。不过在CloverFramerwork中，构建复杂DSL并非难事。如果存在难处，那一般是这些复杂DSL对于翻译器可能有较大的考验吧。

首先来看一个纯方法字面值构造的DSL的粗暴方式，此方式用于应对那些比较变态的编码需求：
> $$() 清除无效字面值，你可以看到，在DSL节点构造以外执行的方法是不被当做元素加进去的。当然，如果你确定没有这些无效的方法，是无须$$()的。

```java
Demo demo= getStaple(Demo.class);
demo.getF10();//invalid
demo.getF9();//invalid

Master("a").get($$(),demo.getF1(),demo.getF2(),demo.getF3(),demo.getF4())
.by(demo.getF5(),demo.getF6()).and(demo.getF5());

Get get = Master("b").get($$(),demo.getF1(),demo.getF2(),demo.getF3(),demo.getF4());

demo.getF10();//invalid
demo.getF9();//invalid

get.by(demo.getF5(),demo.getF6()).LIMIT(0, 10);
```

```
root id:a
get Demo.f1,Demo.f2,Demo.f3,Demo.f4
by Demo.f5,Demo.f6
and Demo.f5

root id:b
get Demo.f1,Demo.f2,Demo.f3,Demo.f4
by Demo.f10,Demo.f9,Demo.f5,Demo.f6 Limit 0,10
```

现在来一个正常复杂的DSL：
> count 聚合函数，你可以自定义所需的聚合函数

> $$(DEMO.f5) 相当于增设一个字段，例如下面的语句中相当于 where DEMO.f10 = DEMO.f5，其实它们跟count等聚合函数一样，都是增加子节点的方式，只是名称不一样而已。你可以在字段部分或者value的部分插入子节点，前提是你的翻译器支持这种语法。

```java
Master("a")
.get(DEMO.f1,DEMO.f4,count(DEMO.f2),count(DEMO.f3))
.by(DEMO.f10).eq($$(DEMO.f5)).and(DEMO.f6).eq(1,2);
```

下面是对应的字符串表达，我想你一定在想象如何跟sql对应起来，然而并不太一样是吧？一般而言，DSL的语义模型限制要比具体的目标语言宽松，而非严格的映射，不然就无法满足通用化、扩展和灵活性的需要。但这并不意味着它跟具体语言之间存在必然的失联，仔细观察你会发现这只是一种宽松状态的sql，稍作加工就可以变为合法的sql，总而言之，目前所使用的DSL基本上都是基于结构化查询模式的，和mysqlsql hql等等都是相通的，翻译器只需要根据差别修正即可重用。
```
root id:a
get Demo.f1,Demo.f4,count Demo.f2,count Demo.f3
by Demo.f10 eq  values:[con Demo.f5]
and Demo.f6 eq  values:[1, 2]
```


当然，我并不推荐书写这样一种混搭风格的DSL，反正如果你喜欢就好:)
```java
Master("a")
		.get(demo.getF5(),count(DEMO.f2),DEMO.f1,DEMO.f4,count(DEMO.f3))
		.by(DEMO.f10,DEMO.f8).eq(40,$$(demo.getF5())).and(demo.getF5()).eq(1,2)
		.END();
```