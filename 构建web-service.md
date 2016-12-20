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
* Eclipse--> File--> New--> Maven Project--> Next--> 选择 **maven-archetype-webapp**--> Next--> Group Id: java2, Artifact Id：web-service --> Finishe
* 删掉 /src/main/webapp/下的index.jsp

## 配置SpringMVC
### 添加SpringMVC依赖到pom.xml
``` xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-webmvc</artifactId>
    <version>4.3.2.RELEASE</version>
</dependency>
```
### 配置将SpringMVC到web-service工程中
* 打开 /src/main/webapp/WEB-INF/web.xml
* 将下面的内容加入到 web.xml的<web-app> 标签里
``` xml
	<servlet>
		<servlet-name>spring-mvc</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>spring-mvc</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>
```
