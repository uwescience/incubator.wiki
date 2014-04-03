# Vision

Data collection and analysis is a key aspect of work in public Health Systems. In low resource countries, low resources devoted to data systems results in poor quality of collected, and use of non optimal techniques to collect and store this data. Both these issues are getting in the way of proper data analysis and use for health policy.

IHME is working on data from the Kenyan Health System, among which a collection of Excel files grouping reports from health districts. This type of collection is typical of health systems, and we want to find ways to use this data to explore health questions in Kenya. In the meantime, we want this work to be generalisable to other settings, and to come out with methods that will be used in other settings.

This implies finding ways to easily parse and cluster messy data from different reports and find methods to assess data quality and identify patterns in the whole data.

# Objectives

We essentially want to get a proof of concept for the possibility to use the kind of data that is produced in health systems to inform public health questions, and get a clear understanding of further development and research that should be made.

In the duration of the incubator, we want to be able to :
* Parse and import the data from Kenya HMIS excel files into a SQLShare format, and make all reports usable in a single framework. This implies working on ways to do spreasheet clustering and easily reports extraction scripts, getting hold of metadata from files, and defining proper database structures to store this data.

* Establish data quality assessment routines for the curated data. Ideas to explore for this are : getting completeness assessment, checking for sanity and expected correlations, exploring metadata for indicators of good quality, detect copy pasted files that have not been properly amended, and check for some fabrication patterns, using Benford Law.

* Provide a first analysis on a given question that could not be answered with the data in untractable format. This question will be specified during the course of the quarter, and will include pattern detection, data visualization and statistical analysis of the data.

* Define a roadmap of further developments and refinements that should be envisaged to improve the data usage. The breadth of the questions we want to address will not be addressed in a single quarter, and we want to come out with a clear roadmap for further work on these questions.


# Success criteria

* We are able to upload data from multiple reports in a single database 

* We know data quality checks and tests that allow us to assess HMIS data quality

* We have a clear understanding of data quality in Kenya HMIS, and its variation in time and space

* We are able to provide an answer to a science question on the content of the HMIS data _will be updated_

* We have a clear vision of the next steps for Kenya HMIS data valorization

* We have a roadmap for generalization of the methods and tools developped

# Deliverable Schedule

April 21th : Data importation codes are available, and data is in SQLShare

May 12th : A document describing data quality assessment and their performance methods is available, and some description it result of Kenya data is produced

June 2th : Roadmap for next questions is defined in document

June 6th : Poster with the results of data question is made