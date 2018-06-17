## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/ICP/ICP4/Source)

The source code contains all the commands used in this ICP.

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task Objective:
1. Table creation for all 5 use cases given in the ppt.
2. Use of all four hbase commands for any two use cases


## Installation:
I have installed cloudera using instructions provided by Mayanka. It contains HBase.

# Task 1 

**Use Case 1**: Table Locations with information containing country, state and city

**Solution**: Here I am creating two column families. One column family contains the country and the other column family contains state and the city. This could help in partitioning by country. 

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_11.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_12.PNG)


**Use Case 2**: Table containing courses enrolled by students

**Solution**: I am creating a single table containing student-course relationship with four column families viz. student, course1, course2, course3

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_21.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_22.PNG)


**Use Case 3**: Table containing user actions

**Solution**: I am creating a single table with two column families viz. user_details, event_details

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_31.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_32.PNG)


**Use Case 4**: Table containing friends of user. 

**Solution**: I am creating a single table with two column families viz. user_info and friend_info

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_41.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_42.PNG)


**Use Case 5**: Table for user logs containing details for http and user access

**Solution**: I am creating a table user_access containing two column families viz. http_details and user_details

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_51.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/1_52.PNG)


# Task 2


![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/2_11.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/2_12.PNG)


![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/2_2.PNG)


# Demo Video: 

Detailed explaination is provided in the demo [video](https://www.youtube.com/watch?v=ks1UVSd5m84)
