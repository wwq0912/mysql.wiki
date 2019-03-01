Transaction isolation Sector<br>

|  事务隔离级别  |   脏读	|  不可重复读|  幻读 |
|--------|--------|--------|-------|
|   读未提交（read-uncommitted）   |   是 |  是     |    是  |
|不可重复读（read-committed）|	否|	是|	是|
|可重复读（repeatable-read）|	否|	否	|是|
|串行化（serializable）	|否	|否|	否|

1、脏读：一个事务可以读取另一个尚未提交事务的修改数据。<br>
2、不可重复读：在同一个事务中,不同时间查询到的数据不一样. 数据可能被update/delete <br>
3、幻读：在同一事务中，同一查询多次进行时候，由于其他插入操作（insert）的事务提交，导致每次返回不同的结果集。<br>
小结：不可重复读的和幻读很容易混淆，不可重复读侧重于修改，幻读侧重于新增





















<br><br><br><br><br><br>

读操作可以分成两类：快照读 (snapshot read)与当前读 (current read)
* 快照读：普通的select语句
* 当前读：
select * from table where ? lock in share mode; <br>
select * from table where ? for update; <br>
insert into table values (…); <br>
update table set ? where ?; <br>
delete from table where ?; <br>
对于当前读，只有第一条是加共享锁 其他都是排他锁。

 update/delete/insert 自动加排他锁<br> select不加锁 除非<br>
 SELECT * FROM table_name WHERE ... for update 是意向排他锁<br> check下有了这个还可以select出来嘛
SELECT * FROM table_name WHERE  lock in share mode 是意向共享锁<br>