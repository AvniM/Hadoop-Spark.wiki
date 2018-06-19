## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/Lab/Lab1/Source)

The source code contains code for Task 1 and all the commands used for Task 2.

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task 1 :

**Objective**

Create a map reduce program to find mutual friends for the following input

A -> B C D

B -> A C D E

C -> A B D E

D -> A B C E

E -> B C D

**Algorithm**: 

I am doing the following steps:

Mapper: 

1.	Split the input file line by line
2.	Split the line by ‘->’ format. The left side of the split gives the user name and the right side gives all the friends.
3.	The right split can be further split by space to get a list of friends.
4.	For each friend f, store the key as sorted (user, f)
5.	The mapper program will output (key, value) where value is the original list of friends from the right split.

Reducer:

1.	Store the value into lists.
2.	Compare the lists to find common elements
3.	Output (key, value) where value is the common friends

Main Program:
	The main program is very much like the word count program.
	
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/diag.jpg)


**Code**:
Comments are provided for each important step in the code. 

Mapper:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t1_code1.PNG)

Reducer:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t1_code2.PNG)


Main:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t1_code3.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t1_code4.PNG)
 

Input:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t1_input.PNG)


Output:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t1_output.PNG)


# Task 2 :

**Objective**

**a) Consider one of the use case and use a simple dataset. Describe the use case considered based on your assumptions, report the dataset, its fields, datatype etc.**

Use Case Considered = Coursera

Problem: 
Need a high performing and highly scalable database where new features can be easily added. 

Solution: 
They chose Cassandra. But in this task, we will compare both HBase and Cassandra 

Dataset:
The table should contain columns like user_id, user_name, course_id, course_name, course_completion_status, course_start_date etc.
The user_id and course_id columns would be numeric and the user_name, course_name and course_completion_status columns would be text. Column course_start_date is date type.


**b) Use HBase to implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important.**

**Commands and explaination provided in the report**

HBase table creation:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_hc.PNG)


HBase Queries: 

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_hq1.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_hq2.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_hq3.PNG)

**b) Use Cassandra to implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important.**

**Commands and explaination provided in the report**

Cassandra table creation:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_cc.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_ci.PNG)


Cassandra Queries: 

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_cq1.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_cq2.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_cq3.PNG)

**d. Compare Cassandraand HBase for your use case. Present a table with comparison of your use case being implemented in bothNO SQL Systems.**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/t2_compare.PNG)

Reference: https://www.linkedin.com/pulse/real-comparison-nosql-databases-hbase-cassandra-mongodb-sahu/



# Demo Video: 

Detailed explaination is provided in the demo [video](https://youtu.be/jPJVIpPsUOM)