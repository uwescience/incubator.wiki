== Analysis of Kenya’s Routine Health Information System Data ==

In low resource countries, national health authorities typically rely on electronic reporting from health units to routinely monitor and orient health services policies and resource allocation. These monthly reports are usually counts of symptomatic features, confirmed cases, quantity of different types of services delivered, recorded on paper at health facilities and aggregated into digital form at district administrative level.
This data is mainly analyzed with simple univariate graphs showing indicators evolution in time, and comparing differences between administrative units. However, these kinds of analytical methods seldom yield compelling insights outside of already known features. Also, they are very noisy, as variations may arise from varying epidemiological situations, differences in health services provision, or different quality of data from health facilities. Being able to differentiate between these sources of variation is key in order to orient health policies, and to evaluate the performance of health services.

Access, Bottlenecks, Costs and Equity (ABCE) is a project at the Institute for Health Metrics and Evaluation (IHME) that aims at generating evidence on access to care and performance of health systems in several low and middle income countries. ABCE encompasses diverse approaches to provide policymakers and stakeholders of health systems in these countries, using different data sources and analytical methods1. Our project aims at developing methods to analyze data from routine Health Information Systems in a non-targeted way. The aim is to provide decision makers with a better insight on the data from health systems, to allow better decision making. Patterns, outliers and trends can in a later stage be considered to understand what they tell about the health of populations and the performance of health systems.

== Data == 

The dataset we use consists in a set of monthly reports from Kenya Health Management Information System, from 2008 to 2011, for 176 districts out of 208 districts in Kenya, plus reports from specific health programs (HIV, Tuberculosis, Nutrition, Reproductive Health...). All this constitute 10 066 files, for 5.6 GB.
In each of these districts, standardized reports are used, aggregating results from every health facilities in the district. These reports consist in Inpatients and Outpatients statistics, services delivery summaries, immunization statistics and administrative and workload statistics. These reports are stored in Excel workbooks, one workbook recording one given year for a given standardized report. Depending on the type of report, months will be recorded in separate columns or separate sheets.

This is big variety data. Each different type of report contains around 45 indicators. Each indicator is reported on a monthly basis. The indicators are extremely varied, and address various diseases, symptoms, and inputs to the health system.
￼￼
Completeness of the data varies greatly between datasets, districts and year. There is also very likely a lot of duplication in the data. The only metadata available in the data is the timeliness and completeness of data collection for each report, each month, in each district. Some datasets include limited additional health facility level data.

== Key science questions ==

The project is mainly exploratory, and relies on the strong assumption that use of innovative data analysis technics on routine data will yield informative results. In this regard, three main questions of interest for the field of Global Health Metrics will be addressed:

* How much can routine Health Management Information Systems data be used for routine epidemiological surveillance? Limited data analysis routines currently used do not allow this data to play this role yet, but introduction of new techniques to make a better use of the vast amount of available data could provide new opportunities.
* How much can routine Health Management Information Systems data be used for evaluation of the outcome of health services?
* How much are the previous questions limited by the quality of available data? Data quality in routine Health Management Information Systems is frequently raised as an issue hampering management and evaluation of health services. It is to be seen if this pitfall can be surmounted with new data analysis techniques.

== Publications ==

The main focus of the project will be publications on the methods developed, with a discussion of their performance, and a discussion of their generalizability for routine use in Health Administrations.
In case interesting patterns and insights would be found during the project regarding epidemiological or health services evaluation questions, they will be addressed in separate publications.

== Key technical challenges ==
 The technical challenges we encounter in this project are of different kinds.
* High dimensionality of the data, with thousands of excel worksheets from different sources, hundreds of different indicators, making data management, processing and analysis difficult.
* Low data quality, with probable miscalculation in facilities, data entry mistakes, duplication of
workbooks, missing values, etc. Being able to detect data quality problems is key to the project.
* Multivariate analysis of multiple indicators that should share regular patterns, though these
patterns are not known a priori.
* Spatial and time correlation of data, which should be considered outside of the sole
administrative divisions in which the data is produced.
* Generalizability of the method developed, that should ideally be generic enough to be used with
data from other routine Heath Management Information Systems

== Timeframe ==
* Spring 2014: Data formatting and methods development. First description of the data and of the formatting issues could be made for publication at this point as the high dimensionality and scattered format is an issue in many HMIS. 
* Summer 2014: Tests and methods refinement.
* Autumn 2014: Finalization of methods and production of main article.
