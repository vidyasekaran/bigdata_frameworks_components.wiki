Got AFINN dictionary from below url
http://www2.imm.dtu.dk/pubdb/views/publication_details.php?id=6010

MapReduce on Avro Data Files
https://dzone.com/articles/mapreduce-avro-data-files
https://github.com/miguno/avro-cli-examples#avro-to-json
http://www.michael-noll.com/blog/2013/03/17/reading-and-writing-avro-files-from-the-command-line/
https://www.cloudera.com/documentation/enterprise/5-8-x/topics/cdh_ig_avro_usage.html

Refer Hadoop Real world solutions cookbook - second edition.
a.Writing the Map Reduce program in Java to analyze web log data
b.Performing Reduce side Joins using Map Reduce

has some examples
http://hadooptutorial.info/twitter-data-analysis-using-hadoop-flume/

How-to: Analyze Twitter Data with Apache Hadoop
http://blog.cloudera.com/blog/2012/09/analyzing-twitter-data-with-hadoop/

sentiment analysis using mapreduce..
https://acadgild.com/blog/mapreduce-use-case-sentiment-analysis-twitter-data/

sentiment analysis using hive..
https://acadgild.com/blog/sentiment-analysis-on-tweets-with-apache-hive-using-afinn-dictionary/

Hadoop Real-World Solutions Cookbook - Second Edition in Safari. (Good Book).
Twitter sentiment analysis using Hive

Refer Hive udf samples here
https://dzone.com/articles/writing-custom-hive-udf-andudaf

Mutiple Input Files In MapReduce: The Easy Way
http://dailyhadoopsoup.blogspot.in/2014/01/mutiple-input-files-in-mapreduce-easy.html

use map reduce for Movie_Lens_Project.url  
https://www.youtube.com/watch?v=DjdkYKNWDxI  (frank Kane) - conceptual 

https://www.youtube.com/watch?v=JG4PvCNmDyc  - map reduce code for movie lens.
====

Movie lens project analysis
----------------------------
Data present in each file 

(movies) : MovieID::Title::Genres                     ==> 1::Toy Story (1995)::Animation|Children's|Comedy
(ratings): UserID::MovieID::Rating::Timestamp         ==> 1::1193::5::978300760
(users)  : UserID::Gender::Age::Occupation::Zip-code  ==> 1::F::1::10::48067


troubleshoot
https://stackoverflow.com/questions/30198717/how-do-i-output-custom-classes-having-lists-etc-data-structure-from-a-map-progra
https://stackoverflow.com/questions/30228764/how-can-we-pass-listtext-as-mapper-output

Develop MapReduce programs to solve following KPIs:
***************************************************
1. Top ten most viewed movies with their movies Name (Ascending or Descending order)
2. Top twenty rated movies (Condition: The movie should be rated/viewed by at least 40 users)
3. We wish to know how have the genres ranked by Average Rating, for each profession and
age group. The age groups to be considered are: 18-35, 36-50 and 50+.

dataset joins
http://codingjunkie.net/mapside-joins/

Hadoop Map Reduce – Joining Data sets – JOINS
https://teqreference.wordpress.com/2015/02/26/hadoop-map-reduce-joining-data-sets-joins/


This url has the solution to join multiple files using map side join
http://www.javamakeuse.com/2016/03/mapreduce-map-side-join-example-hadoop.html (currently using this)
and combine this for top 10 most viewed : http://timepasstechies.com/mapreduce-topn/

Hadoop multiple inputs
https://stackoverflow.com/questions/27349743/hadoop-multiple-inputs

Mapreduce reduce side join and top n records pattern with real world example
http://timepasstechies.com/mapreduce-reduce-side-join-top-n-records-pattern-real-world-example/
and combine this for top 10 most viewed http://timepasstechies.com/mapreduce-topn/ 

Problem to solve : We wish to know how have the genres ranked by Average Rating, for each profession and age group. The age groups to be considered are: 18-35, 36-50 and 50+.

http://timepasstechies.com/mapreduce-replicatereduce-side-joinaverage-pattern-real-world-example/

Map-side join example - Java code for joining two datasets - one large (tsv format), and one with lookup data (text), made available through DistributedCache
https://gist.github.com/airawat/6587341
http://rajkrrsingh.blogspot.in/2013/10/hadoop-joining-two-datasets-using-map.html

Hadoop Project on NCDC ( National Climate Data Center – NOAA ) Dataset

https://www.eduonix.com/blog/bigdata-and-hadoop/hadoop-project-on-ncdc-national-climate-data-center-noaa-dataset/

Useful MapReduce Tutorial
https://hadoop.apache.org/docs/r2.8.0/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html

Hadoop Project on NCDC ( National Climate Data Center – NOAA ) Dataset
https://wikis.nyu.edu/display/NYUHPC/Big+Data+Tutorial+1%3A+MapReduce

Project tips

Joining Two Files Using MultipleInput In Hadoop MapReduce - MapSide Join
http://unmeshasreeveni.blogspot.in/2014/12/joining-two-files-using-multipleinput.html

https://stackoverflow.com/questions/46313945/joining-of-multiple-files-using-map-reduce



============

Sentiment analysis is the analysis of people’s opinions, sentiments, evaluations, appraisals, attitudes and emotions in relation to entities like individuals, products, events, services, organizations and topics by classifying the expressions as negative / positive opinions.

http://blog.cloudera.com/blog/2012/09/analyzing-twitter-data-with-hadoop/

collect twitter data using twitter4j
https://acadgild.com/blog/streaming-twitter-data-using-flume/ (Continue from Step 9)
use mapreduce for sentiment analysis
https://acadgild.com/blog/mapreduce-use-case-sentiment-analysis-twitter-data/

Use below link to install flume
https://data-flair.training/blogs/apache-flume-installation-tutorial/

to install hive but hive installed from --You can install all softwares from here..
http://www.bogotobogo.com/Hadoop/BigData_hadoop_CDH5_Hive_Upgrade_2.php

download 
http://archive.cloudera.com/tarballs/

Twitter
-------
vidyan_sentiment

	Access Token	3038785524-tmffW4bba5cznrwm4p7DrOpT5n12oB2PTfFwvlQ
Access Token Secret	cIqT7Dqzav6VywaPUxAuQDYJ7uYvA4v36vXmRJ9Q0ldGU

	Consumer Key (API Key)	m3q61xnjSRa65eRhe5TzeB33N
Consumer Secret (API Secret)	xZIj4hmMHpfiQ8CmNiesZa3VJLgJ9mjfF9qqYwJqflGqJdD7l9

Good Hadoop book



chapter 5 - Twitter sentiment analysis using Hive
1.Hadoop Real-World Solutions Cookbook - setup hadoop in aws,setup balancer etc..with lots of real world example
2.Hadoop operations  - convers troubleshooting,security
3. Hadoop MapReduce v2 Cookbook - Second Edition - Explore the Hadoop MapReduce v2 ecosystem to gain insights from very large datasets  - Using Apache Whirr to deploy an Apache Hadoop cluster in a cloud environment
 -join 2 dataset in mapreduce - benchmark hdfs, mapreduce etc..
4.Deep Learning with Hadoop - this book is for software engineers who already have a knowledge of big data, deep learning, and statistical modeling, but want to rapidly gain knowledge of how deep learning can be used for big data and vice versa.
5. Hadoop blueprint - realworld It has very complete and useful real world use cases of using Hadoop and its ecosystem. Chapters explain Big Data technology trends like IOT , Data Lakes and how Hadoop fits with is ecosystem to solve those problems. Analyze Sensor Data Using Hadoop, Building a data lake, Building a Fraud Detection System, Churn Detection are my favorites chapters where the authors bring with examples the steps of using Hadoop ecosystem. In Summary, if you want to learn Hadoop with examples, this is the right book for you.

1. Learn benchmark hdfs, mapreduce etc,apache whirr to deploy mp to cloud.. from Hadoop MapReduce v2 Cookbook - Second Edition
2. setup aws hadoop cluster from Hadoop Real-World Solutions Cookbook

