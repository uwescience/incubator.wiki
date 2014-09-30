## Project Summary:

Data is revolutionizing all fields of science including political science. Managing unstructured data (particularly text) is a non-trivial challenge for social scientists, especially at a large scale. An example is the .gov dataset curated by the Internet Archive (IA). The IA curates webcrawls from 1996 to the present, and has carved out a database of all .gov pages. These pages have been parsed so that it is possible to query (for example) just the .html text. The resulting 82 TB database (WARC format) is currently hosted pro bono by a private company (Altiscale), distributed across a dozen or so servers. Running a query via Hadoop takes about 2 days. Investigating research questions using Altiscale is a very time consuming process (and beyond the technical ability of nearly all political scientists). As well, we hope to identify and circumvent key challenges faced as a result of non-scientific research design that were used for webcrawls and the changing nature of content now posted on the web.

## Project Goals
* Minimum: 
    - Collect a subset of .gov data and parse it out from hadoop into relational database

* Expected:
    - Use statistical methods designed to measure "hard to study" populations (e.g. "link-tracing sampling") to make inferences about what's missing from the existing captures (what universe of websites do we have, how complete is it, how much is missing)
    - Understand how the web and web use has changed in the last 20 years to help with reliability and validity concerns 
    - Migrate other pre-existing CAPPP relational databases now on Amazon into Myria (or into SQL - combine with existing CAPPP data)

* Stretch:  
    - Create an interface for sharing data with other users (private and public)
    - Apply resources for text analytics and visualization to data (perhaps D3?)
    - Explore extending Myria to perform standard text mining including entity extraction and topic modeling

## Project Team:
* Project lead (who will spend time in the Data Science Studio): 
    - Emily Gade (ekgade@uw.edu) Ph.C., Center for American Politics and Public Policy (cappp.org); Department of Political Science

* Faculty (who are trying to start a long-term collaboration based on this project) : 
    - John D. Wilkerson (jwilker@uw.edu), Center for American Politics and Public Policy (cappp.org); Department of Political Science
    - Magdalena Balazinska (magda@cs.washington.edu), Dept. of Computer Science & Eng.