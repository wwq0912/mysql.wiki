在MySQL数据库中，用GROUP_CONCAT连接字符串是有长度限制的，默认是1024个字节。

select @@group_concat_max_len ;

How to edit? <br>
* SET GLOBAL group_concat_max_len = 102400;
* SET SESSION group_concat_max_len = 102400;

```
INSERT INTO `newton`.`student` (`ID`, `CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '1', '1', 'student1');
INSERT INTO `newton`.`student` (`CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '1', 'student2');
INSERT INTO `newton`.`student` (`CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '1', 'student3');
INSERT INTO `newton`.`student` (`CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '1', 'student4');
```