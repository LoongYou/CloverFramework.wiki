
Summary
======

CloverFramework是一个领域驱动DSL框架（DDD-DSL），有关领域驱动设计的概念参见：<https://en.wikipedia.org/wiki/Domain-driven_design>。

Change
------

### Can you still put up with this?

在经典三层四层框架项目中，在service中使用冗长的dao接口，有着大量重复和冗余：

![](wiki-images/a20dc370274baa12a5e740ed9b52644b.png)

FinadByNameAndStatusCard

FinadByPhoneAndRoom

GetStatusAndDoctorBy……

……

-   需要管理大量的接口描述\\注释

-   需要管理大量的接口实现

-   需要维护接口跟调用者之间的关系

-   与业务的实现思维逆行

-   有限的接口与无限种业务需求是根本的冲突

-   接口的复用大颗粒度

### Problem

不管是传统的三层架构还是领域驱动模型，都无法回避这个问题，因为业务形式是变化的，而接口是固化的，为了同时满足两者，牵一发动全身，业务的复杂度提高以后，接口在某种程度上成为一种负担，一种局限，java8的默认接口正是对此问题的一种缓解。

传统的三层架构包括DAO层、service层、view层，而《领域驱动设计-软件核心复杂性应对之道》一书中将领域驱动架构定义为四层：仓储、领域、应用、UI。在这当中，领域层最为复杂，又细化为工厂、领域服务、聚合、值对象等一系列组件，目的是为解决三层架构无法应对诸如业务多边形的复杂度问题。

DDD架构大致如下图：

![](wiki-images/58942aee646e8553dee7d0405245d4bc.png)

针对上述的领域层，通过传统的bean方式组合实现，未必会带来实现的简化，更不用说应对业务的复杂，这种DDD实现方式的不足：

-   过程复杂，一些组件职责不明确，后期问题明显增多，纵向开发模式下不如经典三层。其本质仍是三层，形式大于作用。

-   接口规约会产生沟通和确认成本，灵活性欠缺，后期维护代价高。通过java8推出的函数接口可见接口的问题确实存在。

-   领域内部聚合并不能应对复杂性，反而提高了系统复杂度，因为聚合代表的并不是业务的变化，它仍旧是一种抽象。在这种模式下，更是为了迎合一些ORM框架多表查询的实体关系，如果把控不当，便是失去领域驱动而回到了数据模型驱动。

What’s change
-------------

永远不要拘泥于A方案，可以尝试另一种方式，我们应当保留的内容如下：

-   应用层

-   领域层（实体、工厂、服务）

-   仓储层

-   引入新的模式：依赖倒置、DSL（Domain-specific language领域专用语言）

构成一个简化的DDD模式：

![](wiki-images/b8135bce17e54eb4db2576ace9d5246f.png)

上图中，领域服务service、领域实体entity、factory这三大组件构成了运转的核心，其工作流程很简单：

Service通过DSL组织业务所需要的entity字段，而factory识别service和entity的关系后，只有合法的domainentity才可以被service匹配，然后转化为一种数据结构course，course封装了业务过程的一个或多个步骤，这些步骤以一种通用的方式提交至仓储，仓储则是一个接口层，它限定了跟数据层的交互方式：courseRepository通过course交互，classcialRepository则是经典三层方式。

最关键的一点是，业务需求的变化已经被封装在course内，Dao无须再根据service定义一个方法提供业务支持，如：getBookByIdOrTitle，因为它已经写入了course中，我们的业务层也无需针Dao层进行注入，只需要将方法和作用对应即可，如inStorage，delStorage，updateType等等。

下面的图展示了领域服务、实体、工厂的关系：

![](wiki-images/7d121b6bd3b6d9f544b08fc45432adb9.png)

下面的图展示了领域内服务的实现方式：

![](wiki-images/53edc74af71005b9e28c680df33ea7d4.png)

下面的图展示了course到仓储的关系：

![](wiki-images/ba8faf52a97e4f5581255d254bf4cc12.png)

What does CloverFramework do
----------------------------

-   将简化的DDD模式固化为一个核心，并提供DSL来组织业务需求语言，其所见即是业务逻辑本身，而非接口形成的断面。

-   实现领域内业务过程可编排、可重用、可重组。

-   根据领域树实现对过程和领域的关联和过滤。

-   依赖倒置，提供API与数据层和UI对接。

所有的这些，归纳为即是一个通用领域DSL框架所做的事情。以前我们为了解耦，将业务和Dao分离，接口是有副作用的，在进行横向开发的时候，修订和沟通成本是不断增加的，如果我们尽可能将这些工作（耦合）交给程序，而不是接口的设计，从而更专注于业务和数据访问优化，也许能够开辟更多的空间。

如果初始阶段有一个合理的领域树建模，将会更大的发挥其优势。

从另一点来看，类似的DSL还有spring data jpa
queryDSL，前者跟JPA紧密结合，属于DAO层，后者（CloverFramework）属于业务层，跟DAO无关。CloverFramework最初的设想是为了摆脱DAO接口的束缚，获得更高内聚的领域核心，而业务处理过程的本身是没有改变的，换而言之，原先的工作没变，只不过让程序更多的完成它力所能及的事情。


VO parameter and VO result
--------------------------

以往我们的领域聚合以及传递业务的参数，通常会用到值对象VO，VO的划分往往饱受争议，如果业务多变，VO会有很多，实现的粒度不易于控制，其拷贝和表达会造成不必要的浪费和开销。而使用course的值类型参数和值类型结果就不存在这个问题，因为这些对象所谓的划分通过DSL来描述可以有无限中可能，并且可以动态的改变，这种原始的优势在经典三层或四层架构模式中被舍弃。

参数和结果以构造对象的方式创建，即是对传入的值的拷贝，具有基本的不变性。

### set parameter


Do more
=======

快速了解了之前的介绍后，我们知道course是一个工作在service中的DSL核心，现在可以对其进一步的发掘，做更多的事情了。

Course Cache
------------

例如创建多条DSL组建业务过程，这里有一个用户注册的简单用例，先检查用户名，然后注册用户，最后再次检查用户名：


使用CourseProxy的START(“id”)不仅可以创建一个course，该course会被缓存，再次使用START(“id”)可以调出缓存的course，并且再次对该course所做的节点修改都是无效的。START(“arg”)如果匹配不到course，则会创建新的course。每次使用START(“id”)，都会将当前Course引用指向最后调取的course。上面的执行结果如下：



共享区是用于存放START(“id”)产生的course的区域，共享区对于一个所属的泛型CourseProxy实例都是可见的，你可以将常用的course贮存以复用它们。若希望一个course被放入共享区，这个course必需执行END()或者execute()：

如这些周期性的统计操作，我们可以随时从共享区中调取并执行。


如上面的实例，使用匿名类可以更加方便DSL的构造，看上去也更加简洁。这些领域内通用的DSL，将它们放在一起方便复用，例如作为接口常量，或者静态类常量，前提是你必须确定这些courose是普适的而非特例，通常如业务所需的基数、轮询、全集等，而非获取某个用户的信息。

使用sharespace的course是线程不同步的，通常情况下你应当使用常量或基本类型参数来构造存入其中的course和其中的value，而不是引用类型或有状态的值。

ActionDomain
------------

ActionDomain是真正能够提供领域级别的DSL的service。前面所使用的CourseProxy提供了面向用户的course操作和管理方法，该类只适合创建普适的course，因为是线程不安全的。

Action是线程安全的，它是CourseProxy的一个子类，为了最大程度的利用DSL构造需求，ActionDomain是一个实现了DomainService接口的Action，你的service只需要继承ActionDomain就可以当做一个Action来直接操作DSL。例如上面的注册DSL可以这样：



Action的sharespace跟CourseProxy的sharespace相同，都是共享使用的，不同的是Action具有一个线程独立的workspace。建议在服务程序中泛化Action或ActionDomain来创建业务过程而非使用CourseProxy，Action还提供了批量提交并执行业务过程的特性。原则上不建议方法中创建action对象，因为那样会消耗大量内存，而是让业务组件继承action并使用单例。例如：UserService
extends Action。
