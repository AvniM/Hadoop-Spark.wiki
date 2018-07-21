## [Link to source code](https://github.com/AvniM/Hadoop-Spark/tree/master/ICP/ICP12/Source)

## Team Members:

Name: Avni Mehta, Class Id: 10

# Task Objective:

1. Spark Streaming using Log File Generator

2. Spark Streaming for Word Count using TCP Socket

3. (Bonus) Spark Streaming for Character Frequency using TCP Socket


# Task 1:

**Code**

Code that generates log files from lorem.txt 

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/code12.PNG)

Code that streams the generated log files to get the word count 

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/code11.PNG)

**Input**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/input1.PNG)

**Output**

Output from file.py

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/output11.PNG)

Output from streaming.py

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/output12.PNG)


# Task 2:

**Code**

Code that streams from tcp socket connection (every 1 second) to get word count  

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/code2.PNG)

**Input**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/input2.PNG)

**Output**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/output2.PNG)


# Task 3:

**Code**

Code that streams from tcp socket connection (every 3 second) to get character frequency

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/code3.PNG)

**Input**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/input3.PNG)

**Output**

![](https://github.com/AvniM/Hadoop-Spark/blob/master/ICP/ICP12/Documentation/output3.PNG)



# Demo Video

Detailed explanation is provided in the demo [video](https://youtu.be/oLjzI-wEgLE)


# References:
https://spark.apache.org/docs/latest/streaming-programming-guide.html#discretized-streams-dstreams
https://github.com/rsanchez-wsu/jfiles/wiki/Windows-10-Telnet-&-NetCat
https://joncraton.org/blog/46/netcat-for-windows/
