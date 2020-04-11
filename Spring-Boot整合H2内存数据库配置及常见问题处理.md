在Spring Boot项目中使用H2数据库，可以不需要安装独立的数据库程序，仅需要导入一个.jar 文件。数据库的数据可以保存在文件中，也可以通过的创建表和插入数据的SQL语句直接存放在内存中，这对于演示或是示例程序是非常便捷的。

## H2 数据库简介
H2是一个开源的数据库，其使用Java语言开发，可以像MySQL、Oracle那样独立运行，也可以嵌入项目中使用。
所谓嵌入使用，就是不需要单独安装，只需要导入一个jar文件就可以。
使用H2数据库， 数据库的记录可以保存在文件中，也可以直接保存在内存中。对于演示或是教学项目使用内存数据库很方便，不需要独立安装数据库，只需要提供创建表和插入数据的.sql文件就可以。
Spring Boot对H2提供了很好的支持，类似MySQL、Oracle，H2也可以作为数据源的数据库之一， 而且Spring Boot应用可以很容易从H2数据源切换到其他类型数据库数据源。

## 内存数据库配置与控制台连接
这里创建一个新的项目进行Spring Boot与H2整合的示例，通过Spring官方的项目初始化在线工具生成项目，使用Eclipse IDE开发。
1. 初始项目。
这里选择四个模块：
- Spring Boot DevTools , 非必须，开发工具包， 代码或配置改动可以不需要重启应用也即时生效。
- Spring Web， 非必须，这里创建的是Web类型的项目，创建桌面类型的项目可以不需要这个依赖包。
- Spring Data JPA，必须，统一的数据处理。使用这个包才可以使用到Spring共用的数据处理功能，也才有可能无痛的转换数据源。
- H2 Database, 必须， 包括数据库本身的代码、驱动以及前端的控制台页面。
项目初始化页面如下：
![在这里插入图片描述](https://img-blog.csdnimg.cn/2020040921583810.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
这里使用的项目名称是：h2springboot
2. 解压产生的h2springboot.zip文件， 并导入IDE中。导入后的项目结构如下：

![在这里插入图片描述](https://img-blog.csdnimg.cn/202004092207527.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)

3. 在配置文件application.properties中添加H2相关配置。
配置数据源平台、数据源的驱动类和数据源地址。
这里使用的地址是： jdbc:h2:mem:myh2 。mem代表使用过的是内存数据库。
```go
##H2 Database
#1.数据源的平台
spring.datasource.platform=h2  
#2.数据源驱动类
spring.datasource.driver-class-name=org.h2.Driver
#3.数据源地址。mem代表Memory，内存数据库。myh2是数据库的名字，可以任取。
spring.datasource.url=jdbc:h2:mem:myh2 
```

4. 启动应用
如果控制台出现 H2相关的日志，说明配置成功，如下图：
![在这里插入图片描述](https://img-blog.csdnimg.cn/2020040922142269.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
5. 通过网页控制台访问数据库。
在浏览器输入： http://localhost:8080/h2-console/， 则会进入一个熟悉的页面。

![在这里插入图片描述](https://img-blog.csdnimg.cn/20200409221758442.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
这个页面是不是和MySQL的WorkBench、以及Oracle的Oracle SQL Developer很类似?
其他选项都保持默认值,注意要将 JDBC URL修改成配置文件中的配置的地址: `jdbc:h2:mem:myh2` 。修改完成点击“Connect”按钮连接进数据库。
6.  控制台页面如下：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200409222144565.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
 - INFORMATION_SCHEMA下面是系统表
 - Users是用户表，初始只有一个用户SA。


## 在内存中创建表以及插入数据
通过Web的控制台，在工作区就可以像一般的关系数据库执行DDL（创建表、视图等）或是DML（查询、更新、删除）语句。
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200410220525619.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
这些数据在应用关闭之后会自动清除，下次重启应用需要重新执行。如果要在应用启动的时候自动初始化表和数据要怎么处理呢？也很简单，在项目的src/main/resources目录下放置两个文件：
 - schema-h2.sql  ， 创建数据库的CREATE　TABEL语句
 - data-h2.sql       ， 插入数据的INSERT语句。

这里以创建一个USR的表为例， 该表包含ID和NAME两个字段。
（用户表尽量不使用USER命名，避免和数据库本身的关键字冲突，不过使用USER也可以）。
两个文件的位置及内容如下:
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200410221652122.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
进入控制台，正确的效果如下：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200410225435859.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
如果没有产生表， 参考下面的问题2是否可以解决。

## SpringBoot整合H2内存数据查询
接下来定义一个实体类Usr， 并定义对应的Service层以及Controller层的类， 在浏览器使用 http://localhost:8080/users 流出所有的用户信息。最终页面的效果是：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200410231611775.png) 

1. 定义实体类Usr 

```go
@Entity
public class Usr {

	@Id
	private Integer id;

	private String name;

     //Setter、Getter方法略
}

```
2. 定义服务接口（UsrService）和类（UsrServiceImpl）
基于接口编程是比较好的编程风格

```go
public interface UsrService {

	public List<Usr> list();
}

```

```go
@Service
public class UsrServiceImpl implements UsrService {

	@PersistenceContext
	protected EntityManager em;
	
	@Override
	public List<Usr> list() {
		return em.createQuery("from Usr",Usr.class).getResultList();
	}

}
```

3. 定义控制器类 UsrController

```go
@RestController
public class UsrController {

	@Autowired
	private UsrService service;
	
	@GetMapping("/users")
	public List<Usr> list(){
		return service.list();
	}
}
```

4. 修改配置文件 application.properties
新增

```go
spring.jpa.hibernate.ddl-auto=update
```
这个作用是配置Hibernate的自动DDL的配置， 默认的值是create, 也就会把原来的表删除、重新创建表。这样会导致表中的数据丢失。可以配置成update或none。
完成，启动应用即可测试。


## 常见问题及解决
#### 问题1： Database "mem:XXX" not found, either pre-create it or allow remote database creation (not recommended in secure environments) [90149-200] 90149/90149
**发生场景**：
     启动应用后，在控制台点击连接，无法连接。错误提示页面如下：
    ![在这里插入图片描述](https://img-blog.csdnimg.cn/2020040921332078.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
**原因及解析**：
从错误信息看，是没有成功创建配置的内存数据库。应用的启动控制台输出如下：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200409213542702.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
在控制台日志上，的确没有H2启动的相关日志。可能的原因有：
没有导入JPA的依赖包。

**解决方法**：

在pom.xml加入 jpa依赖模块，并重启应用。
```go
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
		</dependency>
```

#### 问题2:  初始化的表没有建立
**发生场景**：
正确的添加了 schema-h2.sql和data-h2.sql 文件, 但是进入控制台之后找不到对应的表。


**原因及解析**：
导致该问题原因之一可能是配置文件中spring.datasource.platform的配置，schema-h2中的h2用的就是这里配置的值，如果前后有空格的话，就会找不对应的sql文件，进而也就不会执行文件了。
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200410224717269.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)


**解决方法**：
删除多余的空格。

#### 问题3:  添加实体类后，内存表中的记录没有了
**发生场景**：
使用@Entity注解实体类后，进入H2控制台，初始化的表数据没有了。
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200410232229350.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L29zY2FyOTk5,size_16,color_FFFFFF,t_70)
**原因及解析**：
SpringBoot默认使用Hibernate作为ORM框架，在此状况下， Hibernate会根据实体类创建表，如果已经存在表的话，则会先删除，可以通过spring.jpa.hibernate.ddl-auto的属性进行设置，默认值是create, 设置为update/none都可。

**解决方法**：
在application.properties增加如下配置：

```go
spring.jpa.hibernate.ddl-auto=update
```


