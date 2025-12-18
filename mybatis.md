## #{}和${}的区别
#{} 是占位符，预编译处理； ${} 是拼接符，字符串替换，没有预编译处理。
Mybatis在处理#{}时， #{}传入参数是以字符串传入，会将SQL中的 #{}替换为?号，调用PreparedStatement的set方法来赋值。
可以有效的防止SQL注入，提高系统安全性； ${} 不能防止SQL 注入的

## 模糊查询like语句该怎么写
CONCAT(’%’,#{question},’%’) 使用CONCAT()函数

## mybatis的三级缓存和问题

## 在mapper中如何传递多个参数

## mybatis中的实体嵌套

## mybatis中的延迟加载