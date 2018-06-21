Life of course
--------------

Course作为DSL的核心组件以及连接service和repository中间件，是具有状态的，course的大部分管理工作都由CourseProxy或者Action来完成，course分为模板和副本，分别用START和FORK产生，这两种course的区别是：

-   模板是共享的，不可销毁的。

-   副本是模板的扩展，消费后需要销毁。

下面展示了course的生命周期：

![](wiki-images/02ea71593c93382009e9d74318072a66.png)
