近期开发中发现外连接简写符号（+）有一定的限制，某些情况下只能运用outer join/join进行外连接：
（+）不能和函数一起使用，举例如下：
 select count(*)
 from table1 A, table2 B
 where A.id= TO_CHAR(B.id)(+);
这种写法是错误的，运行报错：缺失表达式。
这种时候改用outer join/join就可以正常运行。
select count(*)
from table1 A LEFT JOIN  table2 B  ON A.id= TO_CHAR(B.id);
此时语句正常运行，但是效率比不需要用函数的情况下（+）的效率相对要低。
解决方案：表字段涉及的时候尽量保持一致，语句中过多的运用函数也会造成不便的影响。