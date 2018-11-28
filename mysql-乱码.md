
cmd登录mysql cient查看乱码<br/>
需修改cmd编码，默认为gbk<br/>
修改为utf8,```chcp 65001```<br/>
还可以永久修改注册表[CSDN修改CMD编码](https://blog.csdn.net/qq_35038153/article/details/78430359)<br/>


```sql
1. show tables或show tables from database_name; -- 显示当前数据库中所有表的名称。 
2. show databases; -- 显示mysql中所有数据库的名称。 
3. show columns from table_name from database_name; 或show columns from database_name.table_name; -- 显示表中列名称。 
4. show grants for user_name; -- 显示一个用户的权限，显示结果类似于grant 命令。 
5. show index from table_name; -- 显示表的索引。 
6. show status; -- 显示一些系统特定资源的信息，例如，正在运行的线程数量。 
7. show variables; -- 显示系统变量的名称和值。 
8. show processlist; -- 显示系统中正在运行的所有进程，也就是当前正在执行的查询。大多数用户可以查看他们自己的进程，但是如果他们拥有process权限，就可以查看所有人的进程，包括密码。 
9. show table status; -- 显示当前使用或者指定的database中的每个表的信息。信息包括表类型和表的最新更新时间。 
10. show privileges; -- 显示服务器所支持的不同权限。 
11. show create database database_name; -- 显示create database 语句是否能够创建指定的数据库。 
12. show create table table_name; -- 显示create database 语句是否能够创建指定的数据库。 
13. show engines; -- 显示安装以后可用的存储引擎和默认引擎。 
14. show innodb status; -- 显示innoDB存储引擎的状态。 
15. show logs; -- 显示BDB存储引擎的日志。 
16. show warnings; -- 显示最后一个执行的语句所产生的错误、警告和通知。 
17. show errors; -- 只显示最后一个执行语句所产生的错误。 
18. show [storage] engines; --显示安装后的可用存储引擎和默认引擎。
```


修改mysql编码
修改%MYSQL_HOME%/my.ini文件<br/>
或者```set character_set_client=utf8,set character_set_database=utf8```<br/>
修改表编码 ```alter table table_name character set utf8```<br/>

**查看编码**
查看数据库编码。<br>
```show variables like '%char%';```<br/>
查看表编码
```show create table <表名>;```<br/>

例：```show create table user;```<br/>
查看字段编码
```show full columns from <表名>;```<br/>

例： ```show full column from user;```<br/>
**修改编码格式**
修改数据库编码格式
```alter database <数据库名> character set utf8mb4;```<br/>
例：```alter database db_user character set utf8mb4;```<br/>
修改表编码
```alter table <表名> character set utf8mb4;```<br/>
例：```alter table user character set utf8mb4;```<br/>
修改字段编码
```ALTER TABLE <表名> MODIFY COLUMN <字段名> <字段类型> CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;```<br/>
例：```ALTER TABLE comment MODIFY COLUMN content VARCHAR(512) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;```<br/>

连接MYSQL
```
spring.datasource.url=jdbc:mysql://localhost/spring_boot?useUnicode=true&characterEncoding=UTF-8
spring.datasource.username=root
spring.datasource.password=123456
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
```