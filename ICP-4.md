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

UseCase 1 :  Location

**General HBase shell commands**: 

--shows cluster status. Can be ‘summary’, ‘simple’, or ‘detailed’. Default is ‘summary'
status

--Output this HBase version
version

**Table Management commands**:

--Describe the named table
describe 'location'

--verifies Is named table exists
exists 'location'

**Data Manipulation commands**: 

--Get row or cell contents
get 'location', '1'

--Scan entire table
scan 'location'

**HBase surgery tools**: 

--Trigger the cluster balancer. Returns true if balancer ran and was able to tell the region servers to unassign all the regions to balance
balancer

--Enable/Disable balancer. Returns previous balancer state
balance_switch true

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/2_11.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/2_12.PNG)

UseCase 2: student_course:

**General HBase shell commands**: 

--Output this HBase version
whoami

--shows cluster status. Can be ‘summary’, ‘simple’, or ‘detailed’. Default is ‘summary'
status 'simple'

**Table Management commands**:

--List all tables in hbase. Optional regular expression parameter could be used to filter the output
list 'course.*' 

--verifies Is named table enabled
is_enabled 'course_student'

**Data Manipulation commands**: 

--Count the number of rows in a table
count 'location'

--insert value
put 'course_student', '5', 'student:name', 'John'

**HBase surgery tools**: 

--Disable balancer 
balance_switch false

--Check balancer
balancer

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP4/Documentation/2_2.PNG)


# Demo Video: 

Detailed explaination is provided in the demo [video](https://www.youtube.com/watch?v=AQmznHO2n_k)