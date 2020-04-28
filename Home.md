# Lab 2 - Part 1 (Finding Facebook common friends)
## Introduction

Apache Spark is a unified analytics engine for big data processing, with built-in modules for streaming, SQL, machine learning and graph processing. In this Lab, we find Facebook mutual friends using Spark. At first, I take the input, create key value pairs and use groupByKey to create a input group of 0>[1,2,3,4,5], 1>[0,2,3] etc. In the map phase, I find mutual friends of two people and group them based on the mutual pair key and eventually reduce them to get the mutual friends list.
* The overall Map-Reduce diagram
![](https://github.com/paul-gmz/BDP-Lab2/blob/master/Documentation/mapReduceDiagram.jpg) 

### Input
### Output
## Issues/Limitations
## References 
https://evantamle.wordpress.com/2016/03/14/implement-finding-common-friend-with-map-reduce/