```
	CREATE TABLE IF NOT EXISTS `student` (
	  `ID` int(11) NOT NULL AUTO_INCREMENT,
	  `CLASS_ID` int(11) NOT NULL,
	  `STUDENT_AGE` int(11) NOT NULL,
	  `STUDENT_NAME` varchar(45) DEFAULT NULL,
	  PRIMARY KEY (`ID`),
	  KEY `FK_CLASS_ID` (`CLASS_ID`)
	) ENGINE=InnoDB  DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC;
```

```
INSERT INTO `student` (`ID`, `CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '1', '1', 'student1');
INSERT INTO `student` (`CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '1', 'student2');
INSERT INTO `student` (`CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '1', 'student3');
INSERT INTO `student` (`CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '2', 'student4');

```
```
mysql> select * from student;
+----+----------+-------------+--------------+
| ID | CLASS_ID | STUDENT_AGE | STUDENT_NAME |
+----+----------+-------------+--------------+
|  1 |        1 |           1 | student1     |
|  2 |        1 |           1 | student2     |
|  3 |        1 |           1 | student3     |
|  4 |        2 |           1 | student4     |
+----+----------+-------------+--------------+
4 rows in set (0.00 sec)
```
一个简单的例子建议下什么使用**case when end**

SQL1:
```
SELECT STUDENT_NAME,   
case
when CLASS_ID=1 then 'class1'
when CLASS_ID=2 then 'class2'
else 'otherClass'
end 
as className
FROM student;
```

```

+--------------+-----------+
| STUDENT_NAME | className |
+--------------+-----------+
| student1     | class1    |
| student2     | class1    |
| student3     | class1    |
| student4     | class2    |
+--------------+-----------+
4 rows in set (0.00 sec)
```