## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/ICP/ICP1/Source)

The source code contains all the commands used in this ICP.


## Team Members:

Name: Avni Mehta, Class Id: 10

# Task Objective:
Create a TABLE employee in a new KEYSPACE. Write queries for the following:
1.	List the empno,ename,jobtitle,and hiredate of employee from the employee table.
2.	List the name,salary of the employees who are clerks.
3.	List the name,job,salary of every employee joined on ‘december 17,1980’,
4.	List name and annual salary of all the employees.
5.	List the department name & deptno for departments having deptno>=20
6.	Display employees’ names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement.
7.	Write a query that displays enames with first letter capitalized and all other letters in lowercase and length of enames whose enames start with J, A or N.


## Installation:
I have installed Cassandra on my Windows partition. For some reason, the CQL shell is not maximizing to the full length.

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/Installation%20CQL.PNG)


# Code

The following screenshots contains statements for table creation, insert and the queries.

**Create Keyspace**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/keyspace.PNG)


**Create Table**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/table.PNG)


**Insert into Table**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/insert.PNG)


**Query 1 - List the empno,ename,jobtitle,and hiredate of employee from the employee table**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/q1.PNG)


**Query 2 - List the name,salary of the employees who are clerks**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/q2.PNG)


**Query 3 - List the name,job,salary of every employee joined on ‘december 17,1980’**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/q3.PNG)


**Query 4 - List name and annual salary of all the employees**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/q4.PNG)


**Query 5 - List the department name & deptno for departments having deptno>=20**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/q5.PNG)


**Query 6 - Display employees’ names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/q6.PNG)


**Query 7 - Display enames with first letter capitalized and all other letters in lowercase and length of enames whose enames start with J, A or N**

Note: There is no CQL equivalent of SQL's LIKE & OR. Also there is no function to display the name in titlecase. Hence I have used the following method
 
![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP1/Documentation/q7.PNG)
