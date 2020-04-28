# Lab 2 - Part 1 (Finding Facebook common friends)
## Introduction

Apache Spark is a unified analytics engine for big data processing, with built-in modules for streaming, SQL, machine learning and graph processing. In this Lab, we find Facebook mutual friends using Spark. At first, I take the input, create key value pairs and use groupByKey to create a input group of 0>[1,2,3,4,5], 1>[0,2,3] etc. In the map phase, I find mutual friends of two people and group them based on the mutual pair key and eventually reduce them to get the mutual friends list.
* The overall Map-Reduce diagram
![](https://github.com/paul-gmz/BDP-Lab2/blob/master/Documentation/mapReduceDiagram.jpg) 

### Input
* At first, I read the input line by line and created key value pairs and executed groupedByKey to produce an input group that represents user and all his/her friends. Below is a snippet of the input, which I read line by line to get 0 > [1,2,3,4,5 ....], 1 >[0,2,3,.....] etc.
![](https://github.com/paul-gmz/BDP-Lab2/blob/master/Documentation/1.PNG)
* Mapper reads this input group and sets 1st element as user and the list as friends. Then keys are prepared by mapping [(base user - one friend), [list of rest of the friends]]. In this case, it will create keys [0-1, [2,3,4,5]], [0-2, [1,2,4,5]] etc.
*  After map phase there is shuffling which groups data item into group by key. For example, (0,1) > [2,3,4,5], (0,1) > [2,3]. Eventually in the reduce phase, it finds out the intersect of each collection and returns the mutual friends between two users. For example, (0,1) > [2,3]
![](https://github.com/paul-gmz/BDP-Lab2/blob/master/Documentation/2.PNG)
### Output
* This is the output of the Map-Reduce.
![](https://github.com/paul-gmz/BDP-Lab2/blob/master/Documentation/out1.PNG)
## Issues/Limitations
At first I was a little confused of how to get an input group of user and all his/her friends. After a little bit of thought and tries, I was able to read the input as key value pairs and grouped by key to produce the desired input group. 
## References 
https://evantamle.wordpress.com/2016/03/14/implement-finding-common-friend-with-map-reduce/