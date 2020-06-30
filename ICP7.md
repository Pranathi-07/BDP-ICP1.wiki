# ICP7

## Keyspace and table creation in cassandra

__To create KEYSPACE :__ CREATE KEYSPACE test WITH REPLICATION={'class':'SimpleStrategy','replication_factor':3}

__Connect to the created keyspace with the help the of the USE command:__ use test;

__Creating table for the employee data give:__ create table emp1(employee_id int primary key,department text,lastname text,years_with_company int,hiredate date,jobtitle text,salary int,managerid int);

__Check for the table schema:__ select * from emp1;

![](https://user-images.githubusercontent.com/60241219/86081249-8a663b00-ba5a-11ea-88b5-96c17e98f3f5.PNG)

__use DESC to know if the keyspace is created or not:__ desc test;

![](https://user-images.githubusercontent.com/60241219/86081252-8afed180-ba5a-11ea-964e-5345012d4401.PNG)

__load the data into table from csv file using copy keyword:__

copy emp1 (employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) from 'C:\Users\gudiy\Downloads\employee_entries.csv' with delimiter='|' and HEADER=true;

![](https://user-images.githubusercontent.com/60241219/86081253-8afed180-ba5a-11ea-9423-e4ee6e4da201.PNG)

__verify if the data is loaded properly:__ select * from emp1;

![](https://user-images.githubusercontent.com/60241219/86081254-8afed180-ba5a-11ea-97d3-26e405d9cd96.PNG)

__query1:List the empID,ename,jobtitle,and hiredate of employee from the employee table.__

select employee_id,lastname,jobtitle,hiredate from emp1;

__query2:List the name,salary of the employees who are clerks.__

select lastname,salary from emp1 where jobtitle='clerk' allow filtering;

__query3:List the name,job,salary of every employee joined on ‘february18,2000’__

select lastname,jobtitle,salary from emp1 where hiredate='2000-02-18' allow filtering;

![](https://user-images.githubusercontent.com/60241219/86081255-8b976800-ba5a-11ea-8bfa-01cbd632dc9f.PNG)

__query4:List name and annual salary of all the employees.__

we first create a user defined function that calculates annual salary from the given monthly salary using the below command
 
CREATE FUNCTION IF NOT EXISTS calculateAnnual (input int) CALLED ON NULL INPUT RETURNS int LANGUAGE java AS 'return Integer.valueOf(input.intValue() * 12)';

select lastname, calculateAnnual(salary) as AnnualSalary from emp1;

__query5:Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.__

select lastname,salary,managerid from emp1 where salary=45000 allow filtering;

![](https://user-images.githubusercontent.com/60241219/86081256-8b976800-ba5a-11ea-88e4-5a75f0edc6f9.PNG)

# Bonus

## 1. Write a query that displays last names with first letter capitalized and all other letters in lowercase and length of lastnames whose lastnames start with J, G or S.

CREATE CUSTOM INDEX lastname_test ON emp1 (lastname) USING 'org.apache.cassandra.index.sasi.SASIIndex' WITH OPTIONS = {'mode': 'PREFIX', 'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.StandardAnalyzer', 'case_sensitive': 'false'};

we create a user defined function to get the length of the input string using method length():

CREATE FUNCTION IF NOT EXISTS len (input text) CALLED ON NULL INPUT RETURNS int LANGUAGE java AS 'return input.length();';

we create a user defined function to convert the first letter of the lastname into uppercase by using the substring nad touppercase methods:

CREATE FUNCTION IF NOT EXISTS convertName (name text) called on null input returns text language java as 'return name.substring(0, 1).toUpperCase() + name.substring(1);';

select lastname, len(lastname) from emp1 where lastname like 'j%';

select lastname, len(lastname) from emp1 where lastname like 'G%';

select lastname, len(lastname) from emp1 where lastname like 's%';

![](https://user-images.githubusercontent.com/60241219/86081257-8b976800-ba5a-11ea-9429-86516d6f1f66.PNG)

In this we cannot change the actual data into uppercase but just visualize the data into uppercase.

## 2.    Import any data from the given data set and apply any commands like above.

__creation and data load of books data set:__

create table books(book_id int primary key,category text,title text,author text,publisher text,pub_date date,number_pages int);

copy books(book_id,category,title,author,publisher,pub_date,number_pages) from 'C:\Users\gudiy\Downloads\book_entries.csv' with delimiter='|' and HEADER=true;

select * from books;

![](https://user-images.githubusercontent.com/60241219/86081258-8c2ffe80-ba5a-11ea-9db2-fd9f25fd3a2f.PNG)

__query 1:details of books under mystery__

select book_id,number_pages,title from books where category='mystery' allow filtering;

__query2:Books more than 500 pages__

select * from books where number_pages>500 allow filtering;

__query3:authos whose names starts with D__

select title,category from books where author like 'D%' allow filtering;

![](https://user-images.githubusercontent.com/60241219/86081259-8c2ffe80-ba5a-11ea-9f2c-6232d2486939.PNG)
