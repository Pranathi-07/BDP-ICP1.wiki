## PART-1

**1.Create table in MySQL and Import into HDFS through Sqoop**

_Start the MySQL service with the below command:_
sudo service mysqld start

_Enter MySQL shell using the below command:_
mysql-u root -pcloudera

![](https://user-images.githubusercontent.com/60241219/85357056-2bdb1300-b4d6-11ea-904f-73cdca98ef78.png)

_Command to create a new database:_  create database db1;

_Command for using the database:_ use db1;

_creating table, inserting values inside table is done using the following syntax:_

create  table comp(emp_id INT NOT NULL AUTO_INCREMENT,emp_name VARCHAR(100),emp_sal INT,PRIMARY KEY(emp_id));

insert into comp values(1,"pranathi",10000),(2,"supriya",15000),(3,"Harshini",12000);

![](https://user-images.githubusercontent.com/60241219/85357058-2c73a980-b4d6-11ea-8f88-515c90efea12.png)

_command to view table data:_ select * from comp;

_command for Importing a Table into hdfs from sql:_
sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table comp --m 1

![](https://user-images.githubusercontent.com/60241219/85357060-2c73a980-b4d6-11ea-9736-62107cc23923.png)

_command to route and see result :_
hadoop fs -ls comp/

hadoop fs -cat comp/part-m-00000

_command for Importing a Table into hdfs from sql with target directory:_
sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table comp --m 1 --target-dir queryresult

![](https://user-images.githubusercontent.com/60241219/85357062-2c73a980-b4d6-11ea-9bd7-0a03468022d9.png)

_command to route and see result :_hadoop fs -cat queryresult/part-m-00000

![](https://user-images.githubusercontent.com/60241219/85357063-2d0c4000-b4d6-11ea-8d06-d9fd041da1c1.png)

**2.Export table from HDFS to MySQL**

_command to export a Table from hdfs to sql with target directory:_ 
sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table employees --export-dir queryresult/part-m-00000

![](https://user-images.githubusercontent.com/60241219/85357064-2d0c4000-b4d6-11ea-869f-1848ef5b9e6a.png)

_command to view data table in sql:_ select * from employees;

![](https://user-images.githubusercontent.com/60241219/85357065-2d0c4000-b4d6-11ea-859c-0939a7ff8869.png)

# Part -2

**1.Create Hive Tables Using HQL**

![](https://user-images.githubusercontent.com/60241219/85359466-f20d0b00-b4db-11ea-87b0-79c85198f0f2.png)

_Table and Schema Creation through HQL Script:_ hive –f tables-schemas.hql

![](https://user-images.githubusercontent.com/60241219/85357088-3695a800-b4d6-11ea-976c-deb1e50b3635.png)

_creating sql table:_ create table empNew(id INT,name VARCHAR);

_Exporting Table to MySQL empNewthrough sqoop:_ sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table empNew --export-dir /user/hive/warehouse/employees -m 1

![](https://user-images.githubusercontent.com/60241219/85357090-3695a800-b4d6-11ea-9b04-d8cb6a7a9127.png)

_The Data from Hive Table has been transferred to the MySQL Table_ 

![](https://user-images.githubusercontent.com/60241219/85357091-372e3e80-b4d6-11ea-8df0-91fd0c97f9c6.png)

_importing table to hive from sql:_ sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table comp --m 1 --target-dir /user/hive/warehouse/imp

![](https://user-images.githubusercontent.com/60241219/85357093-372e3e80-b4d6-11ea-94ab-92e8d58a258c.png)

#  Part -3

choose dividends dataset.

**1.Create Hive Table and export to MySQL**

_commands for creating and loading data into table:_

![](https://user-images.githubusercontent.com/60241219/85357107-3dbcb600-b4d6-11ea-89e8-bec2e1d4d9a1.png)

_create a sql table to load data:_ create table IBM(date DATE,divident INT);

![](https://user-images.githubusercontent.com/60241219/85357105-3dbcb600-b4d6-11ea-82dc-e7407bc82f51.png)

_Command to export data:_ sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table IBM --export-dir /user/hive/warehouse/ibm -m 1

**Statistics**

_To get the statistics of the table IBM:_ 
analyze table IBM compute statistics;

![](https://user-images.githubusercontent.com/60241219/85357113-3eede300-b4d6-11ea-8fc5-8842859eeffb.png)

**WordCount**

_finding word count for the months in the data:_
select date_format(date,'MMM') as month,count(*) from IBM group by date_format(date,'MMM');

![](https://user-images.githubusercontent.com/60241219/85357114-3eede300-b4d6-11ea-84d8-c13b0743c1c2.png)

**Identifying pattern**

_To get the months in which the dividend has been less than or equal to 0.5:_ select date_format(date,'MMM') as month,count(*) from IBM where divident>=0.5 group by date_format(date,'MMM');

![](https://user-images.githubusercontent.com/60241219/85357112-3eede300-b4d6-11ea-9a78-0e252d3c75a6.png)
