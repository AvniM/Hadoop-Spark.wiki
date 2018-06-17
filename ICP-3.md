## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/ICP/ICP3/Source)

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task Objective:
Choose one out of the following:
1. Matrix multiplication using map reduce
2. BFS using map reduce

I have chosen matrix multiplication.

## Installation:
I have installed cloudera using instructions provided by Mayanka. It contains Hadoop.

# Input File 
The input directory contains two files viz M and N. They contain the matrices to be multiplied.

**M matrix**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP3/Documentation/input1.PNG)

**N matrix**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP3/Documentation/input2.PNG)

**Simplified version** (does not get passed to the program)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP3/Documentation/input3.PNG)


# Explaination: 

Detailed explaination is provided in the demo [video](https://www.youtube.com/watch?v=ks1UVSd5m84)

I have referenced this [link](https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/) for some parts. 

# Code

The code is modularized into main program, map program and reduce program.

**Main program**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP3/Documentation/code1.PNG)

**Mapper program**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP3/Documentation/code2.PNG)

**Reducer program**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP3/Documentation/code3.PNG)


# Output

**Output directory created**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP3/Documentation/project.PNG)

**Output file**

Output contains values for rows and columns. Resultant matrix should contain 2 rows and 2 columns.

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP3/Documentation/output.PNG)