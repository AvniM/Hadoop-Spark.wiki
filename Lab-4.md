## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/Lab/Lab4/Source)

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task 1 :

**Objective**

Spark Classification Task:

a.Use the following Classification Algorithms: Naïve Bayes, Decision Tree and Random Forest for the same attribute classification

b.Report the Confusion matrix, Accuracy based on FMeasure, Presion & Recall for all the algorithms

c.State the reasons on why one of algorithms out performs the rest.


**Dataset used**

Absentees dataset


**Input**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP13/Documentation/input.PNG)


**Code**:

Naive Bayes: Input (Season when absent, distance from work, children) and Output (Education)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/nb_code1.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/nb_code2.PNG)


Decision Tree : Input (Season when absent, distance from work, children) and Output (Education)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/dt_code1.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/dt_code2.PNG)


Random Forest: Input (Season when absent, distance from work, children) and Output (Education)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/rf_code1.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/rf_code2.PNG)


**Output:**

Naive Bayes:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/nb_output.PNG)


Decision Tree:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/dt_output.PNG)


Random Forest:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/rf_ouput.PNG)


**Reason Why One Algorithm Performs Better**
The case for given set of input and output parameters, 
Naive Bayes accuracy = ~41 %
Decision Tree accuracy = ~97 %
Random Forest accuracy = ~94 %

Decision trees and Random Forest performs better than Naive Bayes : in almost all the cases

Random Forest is an ensemble method that boots the performance of other models (like Decision Tree) when those other models don't perform well.

However Decision Tree already gave high accuracy of 97%. If not careful, Ensemble methods (random forest) easily suffer from overfitting. In this particular case, Random Forest suffered from overfitting and hence Decision Tree performed the best of all models.  

# Task 2 :

**Objective**

Perform Word-Count on Twitter Streaming Data using Spark.


**Code**:

Twitter Streaming code:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/t2c11.PNG)

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/t2c11.PNG)


Word-Count code on twitter streaming:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/t2c2.PNG)


**Output:**

Twitter streaming:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/t2_o1.PNG)

Word-Count:

![](https://github.com/AvniM/Hadoop-Spark/blob/master/Lab/Lab4/Documentation/t2_o2.PNG)


# Demo Video: 

Detailed explanation is provided in the demo [video](https://youtu.be/F-UGGMTqp_c)

# References:

http://www.awesomestats.in/spark-twitter-stream/

https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/