## #{}和${}的区别
#{} 是占位符，预编译处理； ${} 是拼接符，字符串替换，没有预编译处理。
Mybatis在处理#{}时， #{}传入参数是以字符串传入，会将SQL中的 #{}替换为?号，调用PreparedStatement的set方法来赋值。
可以有效的防止SQL注入，提高系统安全性； ${} 不能防止SQL 注入的

## 模糊查询like语句该怎么写
CONCAT(’%’,#{question},’%’) 使用CONCAT()函数

## mybatis的缓存机制
MyBatis 缓存分为一级和二级。 
一级缓存是 SqlSession 级别的，默认开启，当你在同一个 SqlSession 中执行相同的 SQL 语句时，MyBatis 会首先尝试从缓存中获取结果，而不是再次查询数据库。
多次查询共用一个sqlSession一般是因为在同一个事务里查询对相同数据查了两次。如果不在同一个事务里，是不会用到同一个sqlSession的。

二级缓存是 Mapper 级别的，是跨会话共享，但需要手动开启。MyBatis 的查找顺序是 先查二级，再查一级，最后查数据库。一般二级缓存不推荐使用，在多表关联情况下课可能会导致脏数据。
- 假设 OrderMapper 关联查询了 User 表的数据。
- 后来 UserMapper 更新了用户信息，清空了 UserMapper 的缓存。
- 但 OrderMapper 对此一无所知，它的缓存里依然存着旧的 User 数据。
- 用户看到了过期的脏数据。

## 怎么算一次会话
从数据库连接池申请一个连接，然后用这个连接执行一系列sql，提交或者回滚事务，最后连接返回连接池。这算一次会话。

## 一级缓存，什么时候失效
一级缓存在执行commit，close，增删改等操作后，即使没有提交事务，也会清空当前的一级缓存；

## 怎么关闭一级缓存
1. 全局关闭，把localCacheScope设置为STATEMENT，每次执行SQL后会清空一级缓存
2. 局部关闭：通过注解的方式在方法上开启flushCache
3. 手动调用SqlSession.clearCache()方法立即清空当前SqlSession的一级缓存

## 在mapper中如何传递多个参数
1. 参数较少时（比如 3 个以内）：我首选 @Param 注解，明确指定 SQL 中的变量名
2. 参数较多时，封装成一个 DTO 传递，直接在 SQL 中使用属性名，这样代码更整洁。
3. Map传参，一般不用这种方式，因为Map做不了做不到强校验。

## mybatis plus的主键策略
1. AUTO: 跟随数据库表的主键递增策略，前提是数据库表的主键要设置为自增。如果手动设置了主键值，就以手动设置的为主。
2. INPUT:必须由我们手动的插入id,否则无法添加数据
3. ASSIGN_ID:雪花算法
4. ASSIGN_UUID：UUID
5. NONE：默认策略，默认采用的是雪花算法

## mybatis plus 的雪花算法是怎么解决的时钟回调
计算回拨了多少毫秒
1. mp默认允许5毫秒的时间偏差。如果回拨时间在5ms以内，会让线程等待。线程醒来以后，再去确认时间是不是还落后，如果还落后，就抛出异常。
2. 如果回拨时间大于5毫秒，直接抛出异常。

## 批量插入和更新需要在URL配置的参数
1. rewriteBatchedStatements=true：比如批量更新100条数据，即使我们调用了batch的api，不加这个参数，客户端也会和数据库发送100条独立的sql。加上这个参数后，会把100条数据合并成一条sql发送。
2. allowMultiQueries=true：默认情况下 MySQL 为了安全，不允许一次执行带分号的多条 SQL。必须开启这个参数才行。但是要注意这种拼接的sql不支持sql预编译，有注入风险。

## @Mapper注解的作用
1. @Mapper 的作用是把一个普通的 Java 接口变成一个 Spring 容器管理的 Bean，让 MyBatis 为它生成代理对象，从而可以在 Service 层直接注入使用。
2. 通常情况下，@Mapper 和 @MapperScan 用一个就行。当然，两个都写了也不会报错。

## 如果不写MapperScan，只写Mapper的话，mybatis怎么知道去哪里扫描呢
当你在 Spring Boot 项目中引入 mybatis-spring-boot-starter 依赖后，项目启动时会发生以下步骤：
1. 加载自动配置：Spring Boot 启动时，会自动加载 MybatisAutoConfiguration 这个类。
2. 检查 @MapperScan：它首先会检查你有没有手动加 @MapperScan。如果加了：会按指定的路径去扫描
3. 如果没加，它会激活一个默认的注册器，它会去找 标注了 @SpringBootApplication 的那个主启动类。它会把 启动类所在的包（Package）及其所有的子包 作为扫描路径。
在这个路径下，它会扫描所有的接口，看谁在类上加了 @Mapper 注解。如果有，就把它注册成 Bean；如果没有，就忽略。