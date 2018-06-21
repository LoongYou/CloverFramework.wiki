也许此时你更加感兴趣的是如何构建各种DSL，but，我想此时还是先对CloverFramerwork的工作方式进行了解，这有助于你更快的确定它是否适用于你的情况，从而为你节省时间。

### A simple work
你可以按照经典三层架构的方式来实现一个业务过程，但你无须太多改变，并且节省更多代码。例如我们简单的实现一个用户注册的过程：

service方法实现：

```java
//如果用户已存在，则提示用户名重复，否则保存新的用户
//User_d是User实体的字典
@Test
	public void register() {
    User user = new User();
    		user.setUsername("jackson");
    		user.setEmail("wing@hao123.com");
    		user.setPassword("123456");

    		User result = null;
    		int result2 = 0;

    		Master("checkName").get(User_d.id,User_d.password).by(User_d.username).eq(user.getUsername());

    		if((result = execute($("checkName")))!=null) {
    			println("username is repeated");
    		}else {
    			result2 = Master("addUser").add(User_d.username,User_d.password,User_d.email)
    			.setValues(user.getUsername(),user.getPassword(),user.getEmail()).commit();
    		}
            println("result:"+result);
    		println("result2:"+result2);
    		println(toString());

	}
```

Dao的实现：
```java
public class UserDao implements CourseMode<User>{

	@Override
	public User query(Swaper<User> swaper) {
		String id = swaper.open().id();
		System.out.println("Dao got the course:"+id);
		//do something
		return new User();
	}

	@Override
	public int update(Swaper<User> swaper) {
		String id = swaper.open().id();
		System.out.println("Dao got the course:"+id);
        //do something
		return 0;
	}
```

用户重复的结果：
```
===================== register
Dao got the course:checkName
username is repeated
result:com.entity.User@735f7ae5
result2:0

root id:checkName
get User.id,User.password
by User.username eq  values:[jackson]
```

用户添加成功的结果：
```
===================== register
Dao got the course:checkName
Dao got the course:addUser
result:null
result2:1

root id:addUser
add User.username,User.password,User.email values:[jackson, 123456, wing@hao123.com]

root id:checkName
get User.id,User.password
by User.username eq  values:[jackson]
```

就这么简单，算一下我们节省了什么：
- 一个Dao接口方法：User getIdAndPasswordByUsername()；
- 一个Dao接口方法：int addUsernameAndPasswordAndEmail(String username,Sring password,String email);
- User getIdAndPasswordByUsername()方法的实现；
- int addUsernameAndPasswordAndEmail(String username,Sring password,String email)方法的实现；
- 这些方法里面的参数描述；
- 还有这些方法的注释说明；

我们所做的仅仅是用DSL的方式将这些Dao接口方法抄袭了一遍而已:)

接下来你要做的事情我想也是水到渠成了，你只需将DSL转为SQL或其他statement，然后提交数据库查询，最后返回结果，对了，尽量翻译成prepareStatement，相信这对于你而言不是什么难事。CloverFramerwork提供了一系列的DSL访问接口和迭代器，帮助你顺利的完成翻译。详见<kbd>API</kbd>。

同时，这并不意味着全盘放弃经典的DAO接口方式，你仍然可以利用经典Dao仓储按以前的方式操作：
```java
//for example use Mybatis sql mapper
public class ClassicalGeneralDaoImpl implements IClassicalMode{

	@Override
	public <E> E get(Class<E> Class,Integer key) {
		SqlSession session = factory.openSession();
		E e = session.selectOne(Tools.pre(namespace, Class)+"selectOne", key);
		session.close();
		return e;
	}
......
```

```java
ClassicalRepository repository = new ClassicalRepository();
repository.setMode(new ClassicalGeneralDaoImpl());//your daoimpl
blog = repository.get(Blog.class, id, this);
System.out.println(blog.getContent());

//or
UserDao userDao = new UserDaoImpl();
blog = userDao.getById(id);
```