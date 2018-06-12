## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/ICP/ICP2/Source)

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task Objective:
Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm.

## Installation:
I have installed Hadoop on my Ubuntu partition. 

# Input File 
The input file contains only digits. I have assumed that the file has only one number per line.

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP2/Documentation/input1.PNG)

# Code

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP2/Documentation/code.PNG)

To achieve the objective, I have used most of the wordcount program and have modified only the mapper function. The following logic is added to the mapper function.

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP2/Documentation/code2.PNG)

Reducer and Main function is similar to WordCount program 

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP2/Documentation/code3.PNG)


# Output

**Console**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP2/Documentation/console.PNG)

**Input file 1**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP2/Documentation/input1.PNG)

**Output for input file 1**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP2/Documentation/output1.PNG)

**Input file 2**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP2/Documentation/input2.PNG)

**Output for input file 2**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP2/Documentation/output2.PNG)


