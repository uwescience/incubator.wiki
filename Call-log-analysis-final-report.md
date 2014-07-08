| Algorithm | Map Reduce | Spark| Hive | Perl |
|---------- | ---------- | ----- | ----- | ---- |
| Tower On/Off Dates   | 4min31sec; (10min10sec w/o combiner) |  5min11sec | 4min3sec |4hrs10min (1 core) |
| Modal Tower + Center of Gravity  | (15min48sec w/o combiner) |34min (1/12) | 4min35sec (no COG, no pivot) ||
| Tower Use by Day  |(8min28sec w/o combiner) | 4min23sec ||
| Time Slots   |  8min54sec |  |  8min30sec ||
| MSSIDN total frequency   | 4min59sec || 1min40sec ||

## Overview

Several ongoing projects at the iSchool's DataLab involve the analysis of very large and sparse graphs with spatial and temporal attributes. In particular, a set of related projects analyze call detail records (CDR), which contain data passively collected through the daily use of mobile phone networks. These data can provide rich information that can be used for explorations ranging from population mobility to the adoption and use and new products and services.

However, due to the large size and quantity of the input files (i.e., millions of files representing several terabytes of data), it is difficult to efficiently manage the data storage and compute resources needed to effectively analyze these records. This project explores computational paradigms for such spatiotemporal network data, looking into what form of infrastructure is a best-fit for the types of analysis that we have envisioned.

Our primary goal is to develop efficient methods and infrastructures for computing on these data and to benchmark these approaches against existing methods such as Hadoop, Hive, and Spark. 

## Results

A set of benchmarks were run across a five node cluster in the iSchool.  Each node had 132 GB of RAM and 32 virtual processors.  The input data was a year of call log data, containing several billion records, and 1-2 million unique phone numbers.  

The following benchmarks were run to evaluate both the ease of using the different software systems (MapReduce, Spark, Hive, stand-alone-program), and their speed:

* **Tower On/Off dates**: compute the first and last appearance of a given cell phone tower in the dataset.
* **Center of gravity**: compute the "center of mass" for a given user.
![](images/COG1.png)
* **Tower use day**: compute the number of calls handled by a given tower per day.
* **Time slots**: count of calls per user, day, hour.
![](images/Sparse1.png)
![](images/Sparse2.png)
* **PageRank** of the caller/callee graph

### The benchmarks were run across three primary services:
* [Hadoop Map/Reduce](http://hadoop.apache.org).  We implemented Java-based map and reduce routines for several of the above mentioned benchmarks.
* [Spark](http://spark.apache.org).  We implemented Python-based Spark routines for several of the benchmarks.
* [Hive](https://hive.apache.org).  We implemented several of the benchmarks in the Hive dialect of SQL.

The results are summarized in the table at the top of this page.


## Links

* [Final presentation](sp14-presentations/Kelley.pptx)