#JPA 是什么？

* Java Persistence API, 是J2EE 5 引入的ORM规范，从而实现通过xml配置或者Java annotation(java 注解)来描述java对象和数据库表的映射关系。并且提供相应的类来简化数据库操作。 

* 特别强调**规范**， 规范是指JAVA本身并没有对这些功能做相应的实现，只是定义了相关的接口，以及功能的描述。真正的实现是市面上各种厂商，框架自己去实现。
https://docs.jboss.org/hibernate/orm/3.6/quickstart/en-US/html/hibernate-gsg-tutorial-jpa.html

* Hibernate JPA
```xml
         <dependency>
			<groupId>org.hibernate.javax.persistence</groupId>
			<artifactId>hibernate-jpa-2.1-api</artifactId>
			<version>1.0.0.Final</version>
		</dependency>
		<dependency>
			<groupId>org.hibernate</groupId>
			<artifactId>hibernate-entitymanager</artifactId>
			<version>5.1.0.Final</version>
		</dependency>
		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<version>5.1.39</version>
		</dependency>
```


# ORM示例
```sql
create table student(
    id int auto_increment not null,
    name varchar(40) not null,
    age int,
    sex varchar(10),
    major varchar(40),
    class varchar(40),
    primary key(id)
)
```
```java
public class StudentEntity {

	private int id;
	private String name;
	private int age;
	private String sex;
	private String major;
	private String classes;

    // 省略了getter setter
}
```

## 通过xml来建立ORM关系 比较原始。
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<entity-mappings xmlns="http://java.sun.com/xml/ns/persistence/orm"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://java.sun.com/xml/ns/persistence/orm    
    http://java.sun.com/xml/ns/persistence/orm_1_0.xsd"
    version="1.0">
    <description>User Entity mapping to users table</description>
    <package>com.zzty.demo.shopping.entity</package>
    <entity class="com.zizai.web.server.entity.StudentEntity" name="StudentEntity">
        <table name="student" />
        <attributes>
            <id name="id">
                <generated-value strategy="IDENTITY" />
            </id>
            <basic name="name">
                <column name="name" length="40" />
            </basic>
            <basic name="age">
                <column name="age" />
            </basic>
            <basic name="sex">
                <column name="sex" length="10" />
            </basic>
            <basic name="major">
                <column name="major" length="40" />
            </basic>
            <basic name="class">
                <column name="class" length="40" />
            </basic>
        </attributes>
    </entity>
</entity-mappings>
```

## 通过Java annotation 来建立ORM关系
```java
@Entity
@Table(name = "student")
public class StudentEntity implements Serializable {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	@Column(name = "name")
	private String name;
	private int age;
	private String sex;
	private String major;
	
	@Column(name = "class")
	private String classes;
```

## JPA 配置文件 persistence.xml
* 配置文件路径 src\main\resources\META-INF\persistence.xml
* 文件事例
```xml
<?xml version="1.0" encoding="UTF-8"?>

<persistence version="2.0" xmlns="http://java.sun.com/xml/ns/persistence"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
   xsi:schemaLocation="http://java.sun.com/xml/ns/persistence 
   http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">
   <persistence-unit name="hibernatePersistenceUnit" transaction-type="RESOURCE_LOCAL">
   	  <provider>org.hibernate.ejb.HibernatePersistence</provider>
      <class>com.zizai.web.server.entity.StudentEntity</class>
      <properties>
         <property name="javax.persistence.jdbc.url" value="jdbc:mysql://localhost:3306/javac2"/>
         <property name="javax.persistence.jdbc.user" value="root"/>
         <property name="javax.persistence.jdbc.password" value="root"/>
         <property name="javax.persistence.jdbc.driver" value="com.mysql.jdbc.Driver"/>
      </properties>
   </persistence-unit>
</persistence> 
```

## 用JPA操作数据库
### JPA 核心类
* Persistence：提供静态方法来创建一个EntityManagerFactory。 相当persistence.xml的实例类。
* EntityManagerFactory: EntityManager的工厂类，用来创建和管理一个或多个EntityManager。
* EntityManager：接口类，提供数据库操作的的方法来对数据库进行CRUD操作。
* Entity：持久化数据对象， 跟数据库表通过xml或者注解建立mapping关系
* EntityTransaction：提供持久化事物功能
* Query：构造查询条件的对象

###代码
```java
EntityManagerFactory entityManagerFactory  = Persistence.createEntityManagerFactory("hibernatePersistenceUnit");
EntityManager manager = entityManagerFactory.createEntityManager();
manager.getTransaction().begin();

manager.persist(stu);

manager.getTransaction().commit();
manager.close();
entityManagerFactory.close();

