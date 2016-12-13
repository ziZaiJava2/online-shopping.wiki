#JPA 是什么？

* Java Persistence API, 是J2EE 5 引入的ORM规范，从而实现通过xml配置或者Java annotation(java 注解)来描述java对象和数据库表的映射关系。并且提供相应的类来简化数据库操作。 

* 特别强调**规范**， 规范是指JAVA本身并没有对这些功能做相应的实现，只是定义了相关的接口，以及功能的描述。真正的实现是市面上各种厂商，框架自己去实现。

# ORM示例
```sql
create table users(
    id int not null auto_increment,
    login_name varchar(40) unique not null,
    nick_name varchar(40) not null,
    email varchar(40) unique not null,
    password varchar(40),
    primary key(id)
);
```
```java
public class UserEntity {
	private int id;
	private String loginName;
	private String nickName;
	private String email;
	private String password;
        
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
    <entity class="com.zzty.demo.shopping.entity.UserEntity" name="UserEntity">
        <table name="users" />
        <attributes>
            <id name="id">
                <generated-value strategy="IDENTITY" />
            </id>
            <basic name="loginName">
                <column name="login_name " length="40" />
            </basic>
            <basic name="nickName">
                <column name="nick_name " length="40" />
            </basic>
            <basic name="email">
                <column name="email " length="40" />
            </basic>
            <basic name="password ">
                <column name="password" length="40" />
            </basic>
        </attributes>
    </entity>
</entity-mappings>
```

## 通过Java annotation 来建立ORM关系
```java
public class UserEntity {
	private int id;
	private String loginName;
	private String nickName;
	private String email;
	private String password;
        
        // 省略了getter setter
}
```