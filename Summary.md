Summary
======

CloverFramework是一个领域驱动DSL框架（DDD-DSL），有关领域驱动设计的概念参见：<https://en.wikipedia.org/wiki/Domain-driven_design>。

Change
------

### Can you still put up with this?

在经典三层四层框架项目中，在service中使用冗长的dao接口，有着大量重复和冗余：

![](media/a20dc370274baa12a5e740ed9b52644b.png)![](https://github.com/LoongYou/CloverFramework/tree/master/media/a20dc370274baa12a5e740ed9b52644b.png)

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