不用着急，DSL构建工作模式，了解一下。

由于CloverFramerwork提供了DSL的缓存，可以重复利用构建好的DSL，大大加快了工作效率。也因此，你所构建的DSL可能是共享的，也可能是线程独立的，对于并发性的web service，这都是必需面对的。

#### 创建模式

如上面的例子，你已经知道使用Master(...)方法可以创建一条DSL语句，而这仅仅是其中一种模式，现在你有多种模式来创建不同状态的DSL：

创建而不缓存,通常用于一次性执行：
```java
Master().get(DEMO.f1,DEMO.f2,DEMO.f3,DEMO.f4).execute();//查询
Master().get(DEMO.f1,DEMO.f2,DEMO.f3,DEMO.f4).commit();//提交修改
```

创建并缓存,key是A，那么你可以在需要的时候提取出来并执行之：
```java
Master("A").get(DEMO.f1,DEMO.f2,DEMO.f3,DEMO.f4);
$("A").execute();
$("A").commit();
```

创建分支,使用github的你一定对此不陌生吧,你可以通过分支来进行主副DSL的元素过滤、合并、交叉、互补、追加节点等操作，并且无须担心这些分支是否会对Master造成影响，因为创建分支是全新的DSL：
```java
//首个元素是模式标识，如 M
Branch("A").get(M).by(DEMO.f5).eq(100);//不缓存
BranchM("A").get(M).by(DEMO.f5).eq(100);//缓存
BranchM("A").get(CB,DEMO.f5,DEMO.f6,DEMO.f7,DEMO.f8,DEMO.f1,DEMO.f2);
BranchM("A").get(MA,DEMO.f5,DEMO.f6,DEMO.f7);

```
```
Master
root id:A
get Demo.f1,Demo.f2,Demo.f3,Demo.f4

M：
root id:A_FM_1528702643674
get Demo.f1,Demo.f2,Demo.f3,Demo.f4
by Demo.f5 eq  values:[100]

CB：
root id:A_FM_1528703365964
get Demo.f6,Demo.f5,Demo.f7,Demo.f8

MA：
root id:A_FM_1528703479785
get Demo.f1,Demo.f2,Demo.f3,Demo.f4,Demo.f5,Demo.f6,Demo.f7
```
- 并集：U
- 交集：I
- 补集：C
- 前置并集：UB
- 后置并集：UA
- 前置混合：MB
- 后置混合：MA
- 正交：M
- 反交：RM
- 左补：CB
- 右补：CA