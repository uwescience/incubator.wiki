## Overview

Several ongoing projects at the iSchool's DataLab involve the analysis of very large and sparse graphs with spatial and temporal attributes. In particular, a set of related projects analyze call detail records (CDR), which contain data passively collected through the daily use of mobile phone networks. These data can provide rich information that can be used for explorations ranging from population mobility to the adoption and use and new products and services.

However, due to the large size and quantity of the input files (i.e., millions of files representing several terabytes of data), it is difficult to efficiently manage the data storage and compute resources needed to effectively analyze these records. This project will explore computational paradigms for such spatiotemporal network data, looking into what form of infrastructure is a best-fit for the types of analysis that we have envisioned.

Our primary goal is to develop efficient methods and infrastructures for computing on these data and to benchmark these approaches against existing methods such as Hadoop, Hive, and Spark. Representative algorithms that we seek to develop include:

## Results

We ran a representative set of benchmarks across a five node cluster in the iSchool.  Each node has 132 GB of RAM and 32 virtual processors.  The input data was a year of call log data, containing several billion records, and 1-2 million unique phone numbers.  We evaluated the following benchmarks:

* Tower On/Off dates: compute the first and last appearance of a given cell phone tower in the dataset.
* Center of gravity: compute the "center of mass" for a given user.
* Tower use day: compute the number of calls handled by a given tower per day.
* Time slots: count of calls per user, day, hour.
* Pagerank of the caller/callee graph

We ran these benchmarks across three services:
* [Hadoop Map/Reduce](http://hadoop.apache.org).  We implemented Java-based map and reduce routines for several of the above mentioned benchmarks.
* [Spark](http://spark.apache.org).  We implemented Python-based Spark routines for several of the benchmarks.
* [Hive](https://hive.apache.org).  We implemented several of the benchmarks in the Hive dialect of SQL.

## Links

* [Final presentation](sp14-presentations/Kelley.pptx)