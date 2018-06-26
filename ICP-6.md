## Source Code

All the commands are present in the lesson ppt.

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task Objective:

1. Use Sqoop to import and export mySQL Tables to HDFS.

2. Create Hive Tables, Use Sqoop to import and export tables to Relational Databases

3.Perform three queries from databases


# Task 1 

1. Connect to mysql

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step1.PNG)

2. Existing tables

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step2.PNG)

3. Create table in mysql and insert data

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step3.PNG)

4. Use sqoop import to import data to HDFS

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step41.PNG)
![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step42.PNG)

5. Check if imported to hdfs

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step5.PNG)

6. Use sqoop export to export data from HDFS to mysql (table needs to be created in mysql)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step61.PNG)
![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step62.PNG)
![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step63.PNG)

7. Check if exported to hdfs

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t1_step7.PNG)


# Task 2

1. Connect to hive and create table employees

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t2_step1.PNG)

2. Describe the table. It has complex data types

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t2_step2.PNG)

3. Create a simple table in hive because complex datatypes are not supported by relational databases

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t2_step3.PNG)

4. Load data into new hive table - emp

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t2_step4.PNG)

5. In order to export data to mysql, create a new table in mysql. Then use sqoop export command.

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t2_step61.PNG)
![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t2_step62.PNG)
![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t2_step63.PNG)

7. Import data to hive from mysql

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t2_step71.PNG)
![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t2_step72.PNG)


# Task 3

Query 1

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t3_q1.PNG)

Query 2

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t3_q2.PNG)

Query 3

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP6/Documentation/t3_q3.PNG)


# Demo Video: 

Detailed explaination is provided in the demo [video](https://youtu.be/T5S4yOHXm80)