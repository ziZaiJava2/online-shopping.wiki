#用SpringMVC + JPA + Spring 构建web-service
```
            MVC framework                                                 ORM framework       DB
                |                                                               |              |  
                |                                        DAO         DTO        |              |
                |   Model      Controller    Service   Repository   Entity      |              |
                |     |          |             |          |           |         |              |
      Spring----|-----|----------|-------------|----------|-----------|---------|---           |
                |     |          |             |          |           |         |              |
                |     |          |             |          |           |         |              |
                |     |          |             |          |           |         |              |
                |     |          |             |          |           |         |              |
                |     |          |             |          |           |         |              |
                |                                                               |              |
                |                                                               |              |
             spring mvc                                                    hibernateJPA      mysql
```
上边的图是一个比较基础的web-service架构。

一个基础的web-service一般用于处理用户的http request，然后做一些处理，把用户的数据存储在数据库中， 并且在http response返回处理结果。或者按照用户的要求从数据库中取出一些数据， 并封装在http response中返回给用户。

## 处理http请求
* 用户的http请求实际上是一串参照http协议规定格式的字符串。web容器(Tomcat,Jetty) 会负责接收用户的http请求，然后做解析验证等工作。然后会叫给我们的web-servce程序去处理。
* Java本身提供处理http请求的入口类是servlet， 但是用起来比较繁琐， 你可能需要自己判断http的方法(GET POST等)是什么，URL是什么。然后用if else等交给不同的方法去处理各种用户的请求。
* 所以我们通常会用到一些MVC框架。MVC框架底层是通过java servlet实现的。 MVC框架一般会根据我们定义的xml配置文件，或者代码里的Annotation 建立http请求和Java处理类的方法的关系，当用户提交http请求的时候会自动交给相关类的方法处理。
* 常见的JAVA MVC框架有 SpringMVC, Jersey, Struts 等. 我们现在用SpringMVC。我们代码controller包定义了一些处理Http请求的java类。类的上面已经方法上预先配置了一些annotation来配置 这个类以及它的方法来处理哪些http请求。 SpringMVC框架会根据这些配置，把对应的http请求交给对应的方法处理

## 操作数据库
* 用JDBC操作数据库同样是一个繁琐的过程所以我们一般会用一些ORM框架去操作数据库。

## Spring
* Spring本身对于实现web-service的功能不提供任何帮助， 它的作用就像胶水一样把各种框架(springMVC JPA)以及我们的代码整合在一起。

# 代码分层
* Model: model层一般是一些java bean 和Entity层类似。 不同的是entity层的类是数据表和java类的映射。 Model层里的类是对http请求的Request body 或者http 响应的Response body中的数据做映射。
* Controller: 我们的web-service代码处理各种用户http 请求的入口。 各种Controller类中的各种方法来处理不同http请求。 一般Controller类中的方法只是简单的选择对应的service类，并且调用service类的方法来处理请求。
* Service：一般service类会真正的做一些这个请求要做的代码逻辑， 比如做一些计算，调用其它服务的接口 调用DAO或者Repository层的方法来查询或者存储数据到数据库
* Repository：Repository类中的方法封装了对数据库的一些操作。
* Entity：数据库表到java对象的映射。

# 构建Web-service
## Eclipse中新建Web-service项目
* Eclipse--> File--> New--> Maven Project--> Next--> 选择 **maven-archetype-webapp**--> Next--> Group Id: java2, Artifact Id：web-service --> Finished

  这个时候，可以执行`mvn clean install`生成war包在target目录下。

  将war包拷贝到tomcat，启动项目

  同时也可以在maven中使用嵌入式的tomcat来运行程序

  ```xml
	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.tomcat.maven</groupId>
				<artifactId>tomcat7-maven-plugin</artifactId>
				<version>2.2</version>
				<configuration>
					<port>9090</port>
					<path>/</path>
				</configuration>
			</plugin>
		</plugins>
		...
	</build>
  ```

  `run configurations -> maven build -> new -> goal, workspace` 

* 删掉 /src/main/webapp/下的index.jsp

## 配置SpringMVC
### 添加SpringMVC依赖到pom.xml
``` xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-webmvc</artifactId>
    <version>4.2.6.RELEASE</version>
</dependency>
```

### 配置Spring
* 在/src/main/webapp/WEB-INF/ 下创建 applicationContext.xml(名字不能有错误)
* 将如下内容加入到 applicationContext.xml中
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:p="http://www.springframework.org/schema/p"
	xmlns:context="http://www.springframework.org/schema/context"
	xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd">
	<context:annotation-config />
	<context:component-scan base-package="com.java2.web" />
</beans>
```

### 配置将SpringMVC到web-service工程中
* 打开 /src/main/webapp/WEB-INF/web.xml
* 将下面的内容替换掉web.xml的内容
``` xml
<web-app id="WebApp_ID" version="2.4"
	xmlns="http://java.sun.com/xml/ns/j2ee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee 
    http://java.sun.com/xml/ns/j2ee/web-app_2_4.xsd">
<!-- 	<context-param> -->
<!-- 		<param-name>contextConfigLocation</param-name> -->
<!-- 		<param-value>/WEB-INF/applicationContext.xml</param-value> -->
<!-- 	</context-param> -->
	<servlet>
		<servlet-name>dispatcher</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value>/WEB-INF/applicationContext.xml</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>dispatcher</servlet-name>
		<url-pattern>/*</url-pattern>
	</servlet-mapping>
	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>
</web-app>
```

* 配置JsonMessageConvert: 添加如下内容到applicationContext.xml 的<beans>标签中
``` xml
	<mvc:annotation-driven/>
	<bean
		class="org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter">
		<property name="messageConverters">
			<list>
				<ref bean="jsonHttpMessageConverter" />
			</list>
		</property>
	</bean>

	<bean id="jsonHttpMessageConverter"
		class="org.springframework.http.converter.json.MappingJackson2HttpMessageConverter">
	</bean>
```

配置好以后完整的applicationContext.xml 应该如下
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:p="http://www.springframework.org/schema/p"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
	xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd
        http://www.springframework.org/schema/mvc
        http://www.springframework.org/schema/mvc/spring-mvc-4.2.xsd">
	<context:annotation-config />
	<context:component-scan base-package="com.java2.web" />
	<mvc:annotation-driven/>
	<bean
		class="org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter">
		<property name="messageConverters">
			<list>
				<ref bean="jsonHttpMessageConverter" />
			</list>
		</property>
	</bean>

	<bean id="jsonHttpMessageConverter"
		class="org.springframework.http.converter.json.MappingJackson2HttpMessageConverter">
	</bean>
</beans>
```

* 添加jsonMessageConvertor依赖到pom.xml
``` xml
		<dependency>
			<groupId>com.fasterxml.jackson.core</groupId>
			<artifactId>jackson-core</artifactId>
			<version>2.7.3</version>
		</dependency>
		<dependency>
			<groupId>com.fasterxml.jackson.core</groupId>
			<artifactId>jackson-databind</artifactId>
			<version>2.7.3</version>
		</dependency>
```

到此为止 以springMVC作为MVC框架的web-service 就已经建立起来了，可以在自己工程里建相应的Controller类 和Model类来简单的实现一个addUser Rest接口， 用postman 调一下试试

______________________


# 集成JPA到项目中

## 添加JPA  spring-orm 依赖到工程中
在pom.xml中加入如下依赖
``` xml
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
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-tx</artifactId>
			<version>4.2.6.RELEASE</version>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-orm</artifactId>
			<version>4.2.6.RELEASE</version>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-jdbc</artifactId>
			<version>4.2.6.RELEASE</version>
		</dependency>
```
## 在src/main/resources/META-INF下创建JPA配置文件 persistence.xml
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="2.0" xmlns="http://java.sun.com/xml/ns/persistence"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
   xsi:schemaLocation="http://java.sun.com/xml/ns/persistence 
   http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">
   <persistence-unit name="hibernatePersistenceUnit" transaction-type="RESOURCE_LOCAL">
   	  <provider>org.hibernate.ejb.HibernatePersistence</provider>
   </persistence-unit>
</persistence>  
```

### 说明
对比之前讲jpa的时候 你会发现现在的配置文件少了很多内容， 主要包括两方面。 Spring是一个简化开发的框架， 缺少的这两个配置我们实际上是通过Spring的配置去管理， 这样Spring就可以自动生成， 注入我们需要的jpa相关的类。 后面会讲到
* 所有Entity类的路径
``` xml
<class>com.zizai.web.server.entity.StudentEntity</class>
<class>com.zizai.web.server.entity.UserEntity</class>
```
* dataSource的配置信息
``` xml
      <properties>
         <property name="javax.persistence.jdbc.url" value="jdbc:mysql://localhost:3306/javac2"/>
         <property name="javax.persistence.jdbc.user" value="root"/>
         <property name="javax.persistence.jdbc.password" value="root"/>
         <property name="javax.persistence.jdbc.driver" value="com.mysql.jdbc.Driver"/>
      </properties>
```

## 为了简化开发工作， 我们会用spring来管理数据库数据源(dataSource)， jpa 的entityManager相关类的注入和 事物的开启 提交。
配置Spring， 用Spring 容器来管理JPA 在applicationContext.xml添加如下内容
``` xml
	<bean id="dataSource"
		class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="com.mysql.jdbc.Driver" />
		<property name="url" value="jdbc:mysql://localhost:3306/mydb" />
		<property name="username" value="root" />
		<property name="password" value="root" />
	</bean>
	<bean id="entityManagerFactory"
		class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
		<property name="dataSource" ref="dataSource" />
		<property name="persistenceUnitName" value="hibernatePersistenceUnit" />
		<property name="persistenceXmlLocation" value="classpath:META-INF/persistence.xml" />
		<property name="packagesToScan" value="com.java2.web" />
	</bean>
	<bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager">
		<property name="entityManagerFactory" ref="entityManagerFactory" />
	</bean>
	<tx:annotation-driven />
```
最终applicationContext.xml的内容如下
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:p="http://www.springframework.org/schema/p"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:mvc="http://www.springframework.org/schema/mvc" xmlns:tx="http://www.springframework.org/schema/tx"
	xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd
        http://www.springframework.org/schema/mvc
        http://www.springframework.org/schema/mvc/spring-mvc-4.2.xsd
        http://www.springframework.org/schema/tx
        http://www.springframework.org/schema/tx/spring-tx-4.2.xsd">
	<context:annotation-config />
	<context:component-scan base-package="com.java2.web" />

	<mvc:annotation-driven />
	<bean
		class="org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter">
		<property name="messageConverters">
			<list>
				<ref bean="jsonHttpMessageConverter" />
			</list>
		</property>
	</bean>
	<bean id="jsonHttpMessageConverter"
		class="org.springframework.http.converter.json.MappingJackson2HttpMessageConverter">
	</bean>

	<bean id="dataSource"
		class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="com.mysql.jdbc.Driver" />
		<property name="url" value="jdbc:mysql://localhost:3306/mydb" />
		<property name="username" value="root" />
		<property name="password" value="root" />
	</bean>
	<bean id="entityManagerFactory"
		class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
		<property name="dataSource" ref="dataSource" />
		<property name="persistenceUnitName" value="hibernatePersistenceUnit" />
		<property name="persistenceXmlLocation" value="classpath:META-INF/persistence.xml" />
		<property name="packagesToScan" value="com.java2.web" />
	</bean>
	<bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager">
		<property name="entityManagerFactory" ref="entityManagerFactory" />
	</bean>
	<tx:annotation-driven />
</beans>
```