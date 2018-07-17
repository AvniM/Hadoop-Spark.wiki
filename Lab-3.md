## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/Lab/Lab3/Source)

The source code contains code for Task 1 and all the commands used for Task 2.

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task 1 :

**Objective**

Using Spark, find mutual friends for the following input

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

Using Intersection function, find (key, value) where value is the common friends
	
![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab1/Documentation/diag.jpg)


**Code**:
Comments are provided for each important step in the code. 

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/t1code.PNG)


Input:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/t1input.PNG)


Output:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/t1output.PNG)


# Task 2 :

**Objective**

a. For one of the datasets, create  a Spark  dataFrame  

b.Perform  10  intuitive  questions  in  Dataset  

c.Perform 5 queries in Spark RDD’s 

Dataset Considered = Fifa World Cup

**Code**:
Comments are provided for each important step in the code. 

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/code1.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/code2.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/code4.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/code5.PNG)


**10 Queries using Dataframes**

Q1 - Total football world cups

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq1.PNG)

Q2 - Countries winning world cups in desc order

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq2.PNG)

Q3 - Year when hosting country won the world cup final

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq3.PNG)

Q4 - Average goals scored per match by year

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq4.PNG)

Q5 - Match with highest attendance

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq5.PNG)

Q6 - Match with most number of goals

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq6.PNG)

Q7 - Country with most final wins

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq7.PNG)

Q8 - All Participating countries in World cup

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq8.PNG)

Q9 - Top 5 cities with most number of matches played

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq9.PNG)

Q10 - Top 5 interesting final matches

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/dq10.PNG)


**5 Queries using RDDs**

Q1 - Count no. of world cups

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/sq1.PNG)

Q2 - Countries winning in world cup final

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/sq2.PNG)

Q3 - Countries played in world cup final but never won

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/sq3.PNG)

Q4 - Hosting cities

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/sq4.PNG)

Q5 - Number of times brazil won the world cup

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab3/Documentation/sq5.PNG)


# Demo Video: 

Detailed explaination is provided in the demo [video](https://youtu.be/kaC94PJWQ8I)