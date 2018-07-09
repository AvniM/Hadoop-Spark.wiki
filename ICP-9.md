## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/ICP/ICP9/Source)

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task Objective:

1. Matrix Multiplication in Map Reduce using Spark

2. Merge Sort Algorithm in Map Reduce using Spark


# Task 1:

# Code

I am using PyCharm and PySpark for this assignment. The same task in Module1 ICP looks very verbose as compared to Spark programming. We have many built-in data types and functions to make this task very simple. The pyspark.mllib.linalg library offers "multiply" function for matrix. We can create various types of matrices in pyspark (RowMatrix, IndexedRowMatrix, CoordinateMatrix and BlockMatrix). Here I am creating an IndexedRowMatrix for the input. Then converting to BlockMatrix as the multiply function takes block matrix as its parameters.

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP9/Documentation/t1code.PNG)

# Input

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP9/Documentation/t1input.PNG)

# Output

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP9/Documentation/t1output.PNG)


# Task 2:

# Code

The sorting is fast using Map Reduce for large scale of data. We have sorted() function in Python but this would not perform well for large amounts of data. In this task, first I am creating a tuple of (number, 1) using Map function. Then reducing it by the key. The sortByKey functions returns the result in desired sorted manner. Finally the collected RDD is converted into python list.

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP9/Documentation/t2code.PNG)

# Input

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP9/Documentation/t2input.PNG)

# Output

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP9/Documentation/t2output.PNG)


# Demo Video

Detailed explanation is provided in the demo [video](https://youtu.be/ygpsmleXfPs)


# References:
https://spark.apache.org/docs/latest/mllib-data-types.html#blockmatrix
https://stackoverflow.com/questions/33558755/matrix-multiplication-in-apache-spark
https://spark.apache.org/docs/latest/api/python/pyspark.mllib.html#pyspark.mllib.linalg.distributed.BlockMatrix
https://spark.apache.org/examples.html