## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/Lab/Lab2/Source)

The source code contains code and the data files for both the tasks.

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task 1 :

**Objective**

For any of the given dataset, 
1. Create a Hive Table including Complex Data Types. 
2. Use built-in functions in your queries
3. Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). 

**Dataset**: 

I am using the zomato restaurant dataset. [Link to data file](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Source/zomatohive.txt)


**Solution**:
I have created hive table with complex data type (array) for cuisine column. Cuisines is a list of all the available cuisines. I am performing various unique queries on this dataset. The queries are explained in detail in the demo video. 

**Queries:**

**Create table**
**Load data**
**Describe table**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_create.PNG)


**Query 1**
Using Built-in function concat
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_q1.PNG)

**Query 2**
Using Built-in function count
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_q2.PNG)

**Query 3**
Pattern Matching
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_q3.PNG)

**Query 4**
Top n from every group: sub query
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_q41.PNG)
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_q42.PNG)

**Query 5**
Using Built-in functions for Complex data types
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_q5.PNG)

**Query 6**
complex data type condition
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_q7.PNG)

**Query 7**
Word count
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_q81.PNG)
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/h_q82.PNG)

**Query 8**
Using Built-in case function
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/q_9.PNG)

**Query 9**
Average rating
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/q_10.PNG)

**Query 10**
Avg length of Restaurant Names in India (using nested built in functions)
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/q_11.PNG)


# Task 2 :

**Objective**

For any of the given dataset, 
1. Create a Hive Table including Complex Data Types. 
2. Use built-in functions in your queries
3. Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). 

**Dataset**: 

I am using the zomato restaurant dataset. [Link to data file](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Source/zomatosolr.csv)


**Solution**:
I have created solr instancedir and collection. Edited the schema for the new data fields. And uploaded data to the collection. I am performing various unique queries on this dataset. The queries are explained in detail in the demo video. 


**Queries:**

**Generate instancedir**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_create.PNG)

**Edit schema**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_edit.PNG)

**Create instancedir and collection**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_create2.PNG)


**Query 1**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q1.PNG)

**Query 2**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q2.PNG)

**Query 3**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q3.PNG)

**Query 4**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q42.PNG)

**Query 5**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q5.PNG)

**Query 6**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q6.PNG)

**Query 7**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q7.PNG)

**Query 8**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q8.PNG)

**Query 9**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q9.PNG)

**Query 10**
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab2/Documentation/s_q10.PNG)


# Demo Video: 

Detailed explanation is provided in the demo [video](https://youtu.be/a-ihI9wjGDE)