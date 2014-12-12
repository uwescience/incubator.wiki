## Project Summary:

Data are revolutionizing all fields of science including political science. Managing unstructured data (particularly text) is a non-trivial challenge for social scientists, especially at a large scale. An example is the .gov dataset curated by the Internet Archive ([IA](https://archive.org/index.php)). The IA curates web crawls from 1996 to the present, and has carved out a database of all .gov pages. These pages have been parsed so that it is possible to query (for example) just the .html text. The resulting 82 TB database (WARC format) is currently hosted pro bono by a private company ([Altiscale](https://altiscale.zendesk.com/hc/en-us/categories/200065277-Altiscale-Cluster-Service)), distributed across a dozen or so servers. Running a query via Hadoop takes about 2 days. Investigating research questions using Altiscale is a very time consuming process (and beyond the technical ability of nearly all political scientists). As well, we hope to identify and circumvent key challenges faced as a result of non-scientific research design that were used for web crawls and the changing nature of content now posted on the web.

For most recent update, please see our [blog](http://ekgade.github.io/page13/).

For final project report, please see below.

For code, please see our [github repository](https://github.com/ekgade/.govDataAnalysis).

## Project Goals
* Minimum: 
    - Collect a subset of .gov data and parse it out from Hadoop into relational database (Provide data that can answer a set of diverse but concrete questions). Possible subsets include: climate change-related pages; history of the White House web domain; threat related terms.
    - Put data into an SQL database and use it to answer some of the proposed questions.

* Expected:
    - Construct reliability and validity measures (e.g. link-tracing sampling)
    - Develop and document a repeatable process for asking new questions over the data 

* Stretch:  
    - Create an interface for sharing data with other users (private and public)
    - Apply resources for text analytics and visualization to data (perhaps D3?)
    - Finish Threat Construction paper and submit for publication 

## Project Team:
* Project lead (who will spend time in the Data Science Studio): 
    - Emily Gade (ekgade@uw.edu) Ph.D Candidate, [Center for American Politics and Public Policy](http://cappp.org/); [Department of Political Science](http://www.polisci.washington.edu/)

* Faculty (who are trying to start a long-term collaboration based on this project) : 
    - John D. Wilkerson (jwilker@uw.edu), [Center for American Politics and Public Policy](http://cappp.org/); [Department of Political Science](http://www.polisci.washington.edu/)
    - Magdalena Balazinska (magda@cs.washington.edu), [Dept. of Computer Science & Eng.](https://www.cs.washington.edu/)

## Final Report 

Our aim was to investigate the 82 terrabytes of the .gov parsed test data and evaluate its potential for political science research, including extracting some smaller datasets that might be a useful starting place for investigating the wealth of data hosted in the cluster. We were able to extract two datasets of interest: a word frequency dataset and the full text of cites mentioning climate change related terms around the election cycles between 2004 - 2012. The word frequency dataset contains terms drawn from presidential decision directives from 1989 to present, which presidents have identified as "threats" to the union. They include drug and crime related terms, climate change related terms, financial crisis related terms, terrorism and weapons of mass destruction related terms, and also words pertaining to human rights violations. These data take the form of a panel dataset: year, month, and URL root (whitehouse.gov, senate.gov, any of the major government departments and all fifty states), term and count of terms, as well as an entry for "total words" across each year, month, and URL groups. The second dataset is the full text of any page that had at least one mention of any of the following climate change related terms: natural disaster, global warming, fresh water, forest conservation, food security, security of food, desertification, intergovernmental panel on climate change, climatic research unit, climategate, greenhouse gas, anthropogenic, anthropocene, ocean acidification, pollution, or climate change.

