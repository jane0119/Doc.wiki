SELECTE:  

1.1 SELECT column_name, column_name FROM table_name; 

SELECT * FROM table_name; 

Eg:SELECT name ,country FROM websites; 

1.2 SELECT DISTINCT column_name, column_name FROM table_name;//返回唯一不同的值 

Eg:SELECT DISTINCT country FROM websites; 

 

WHERE : 

SELECT column_name, column_name FROM table_name  WHERE colum FROM table_name  operator value ; 

Eg: SELECT * FROM Websites WHERE country='CN'; 

支持字段：=，>,<,<>,!=,>=,<=,BETWEEN,LIKE,IN 

逻辑优先级：（），not, and, or 

Eg:Select * from emp where sal > 2000 and sal < 3000; 

Select * from emp where sal > 2000 or comm > 500; 

select * from emp where not sal > 1500; 

Select * from emp where comm is null; 

Select * from emp where sal between 1500 and 3000;查询 emp 表中 SAL 列中大于 1500 的小于 3000 的值。 

注意：大于等于 1500 且小于等于 3000， 1500 为下限，3000 为上限，下限在前，上限在后，查询的范围包涵有上下限的值。 

Select * from emp where sal in (5000,3000,1500); 

Select * from emp where ename like 'M%'; 

查询 EMP 表中 Ename 列中有 M 的值，M 为要查询内容中的模糊信息。 

 % 表示多个字值，_ 下划线表示一个字符； 

 M% : 为能配符，正则表达式，表示的意思为模糊查询信息为 M 开头的。 

 %M% : 表示查询包含M的所有内容。 

 %M_ : 表示查询以M在倒数第二位的所有内容。 

SELECT studentNO FROM student WHERE 0； 

SELECT  studentNO  FROM student WHERE 1； 

ORDER BY: SELECT column_name, column_name FROM table_name ORDER BY column_name, column_name ASC|DESC; 

Eg:SELECT * FROM Websites ORDER BY alexa,country DESC; 

Delete 

DELETE FROM table_name 
WHERE some_column=some_value; 

Eg:DELETE FROM Websites WHERE name='Facebook' AND country='USA'; 

Update 

UPDATE table_name SET column1=value1,column2=value2,…  WHERE some_column=some_value; 

Eg:UPDATE Websites SET alexa='5000', country='USA' WHERE name='菜鸟教程'; 

Insert into 

INSERT INTO table_name VALUES (values1,values2,values3,...); 

INSERT INTO table_name (column1,column2,column3,...) VALUES  (values1,values2,values3,...); 

Eg:INSERT INTO Websites (name, url, alexa, country) VALUES ('百度','https://www.baidu.com/','4','CN'); 

Create database 

Alter database 

Create table 

Alter table 

Drop table 

Create index 

Drop index 

 

 

 

 不区分大小写， 