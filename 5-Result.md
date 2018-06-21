Result是DSL语句执行后返回数据的封装，规定了返回的数据格式，你可以通过各种getter来得到相关数据，包括如下几种类型：
```java
//T 是领域实体泛型变量
List<T> getList();
List<Object> getObjectList();
Map<String, Object> getMap();
byte getByte();
short getShort();
int getInt();
float getFloat();
long getLong();
double getDouble();
boolean getBoolean();
String getString();
```

关键一点，你和DAO层需要约定一个规则，例如查询必需返回一个List<T>到结果中如果成功，或者如果仅有一个字段有值，则优先返回到对应的value中，否则认为失败等等。

在DAO实现中，通过swaper交换接口将查询的数据转换为result，你只需要将返回的数据根据List、Map、或者某个值组织好传入交换接口即可：
```java
public User query(Swaper<User> swaper) {
		String id = swaper.open().id();
		System.out.println("Dao got the course:"+id);
		//do something
		swaper.setResult(list<T>, list<Object>, map<String,Object>, "hello");
		return new User();
	}
```

或者实现DataSet接口的对象，传给swaper，这样以把各种查询结果用通用的形式将结果转换为额定的格式：
```java
public interface Swaper<T> extends Iterable<Wrapper>{
	Wrapper open();
	void setResult(DataSet<T> data);
	void setResult(List<T> list, List<Object> objectList, Map<String, Object> map, Object value);
	void setResult(Result<T> result);
	void close();
}

public interface DataSet<T> {
	/**返回领域类型List*/
	List<T> toList();
	/**返回对象类型List*/
	List<Object> toObjectList();
	/**返回一个对象类型map*/
	Map<String, Object> toMap();
	/**返回一个值*/
	Object value();
}
```