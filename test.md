```
mysql> select * from student;
+----+----------+-------------+--------------+
| ID | CLASS_ID | STUDENT_AGE | STUDENT_NAME |
+----+----------+-------------+--------------+
|  1 |        4 |           1 | student1     |
|  2 |        1 |           1 | student2     |
|  3 |        1 |           1 | student3     |
|  4 |        3 |           2 | student4     |
|  5 |        1 |           1 | student5     |
|  7 |        2 |           2 | student6     |
+----+----------+-------------+--------------+

```
1: 按降序排
```
select * from (

    SELECT @student_name:= 
    
    CASE 
    
    WHEN @class_id=class_id 
    
    THEN concat(@student_name, ', ' ,student_name, '=',  @class_id)
    
    ELSE concat(student_name, '!=',  @class_id)
    END 
    AS student_name, @class_id:=class_id AS class_id
    FROM student cross join (select @student_name:='', @class_id:='') init
	order by class_id desc
) as temp 
;
```
结果
```
+-------------------------------------+----------+
| student_name                        | class_id |
+-------------------------------------+----------+
| student1!=2                         |        4 |
| student4!=4                         |        3 |
| student6!=3                         |        2 |
| student2!=2                         |        1 |
| student2!=2, student3=1             |        1 |
| student2!=2, student3=1, student5=1 |        1 |
+-------------------------------------+----------+
```
2: 按升序排
```
select * from (

    SELECT @student_name:= 
    
    CASE 
    
    WHEN @class_id=class_id 
    
    THEN concat(@student_name, ', ' ,student_name, '=',  @class_id)
    
    ELSE concat(student_name, '!=',  @class_id)
    END 
    AS student_name, @class_id:=class_id AS class_id
    FROM student cross join (select @student_name:='', @class_id:='') init
	order by class_id 
) as temp 
;
```
结果
```
+-------------------------------------+----------+
| student_name                        | class_id |
+-------------------------------------+----------+
| student2!=2                         |        1 |
| student2!=2, student3=1             |        1 |
| student2!=2, student3=1, student5=1 |        1 |
| student6!=1                         |        2 |
| student4!=2                         |        3 |
| student1!=3                         |        4 |
+-------------------------------------+----------+
```
可以看到@class_id都是2 所以应该是student表的最后一条数据的class_id赋值给他了 所以可能@class_id:=class_id AS class_id执行了n次。。。 <br>
如果@class_id:=class_id AS class_id<br>
改成 @class_id:=class_id AS class_id_result<br>
就可以正常work了 不会有','   感觉应该是用了一样的变量名所以强制执行了赋值语句<br>