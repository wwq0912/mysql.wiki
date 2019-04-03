```
CREATE TABLE `student` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `CLASS_ID` int(11) NOT NULL,
  `STUDENT_AGE` int(11) NOT NULL,
  `STUDENT_NAME` varchar(45) DEFAULT NULL,
  PRIMARY KEY (`ID`),
  KEY `FK_CLASS_ID` (`CLASS_ID`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC;




INSERT INTO `student` (`ID`, `CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES (, '1', '1', 'student1');
INSERT INTO `student` (`CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '1', 'student2');
INSERT INTO `student` (`CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('1', '1', 'student3');
INSERT INTO `student` (`CLASS_ID`, `STUDENT_AGE`, `STUDENT_NAME`) VALUES ('2', '1', 'student4');



SET @student_name:="";
SET @class_id:='';

select * from (

    SELECT @student_name:= 
    
    CASE 
    
    WHEN @class_id=class_id 
    
    THEN concat(@student_name, ', ' ,student_name)
    
    ELSE student_name
    END 
    AS student_name, 
    
    @class_id:=class_id AS class_id
    FROM student 
order by CLASS_ID
) as temp
;
```

