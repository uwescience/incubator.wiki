The goal of the Data Science Incubator is to enable new science by bringing together data scientists and domain scientists to work on short, intensive, collaborative, software-oriented projects.  Our team of data scientists provides expertise in state-of-the-art technology and methods in large-scale analytics (e.g., [Hadoop](http://hadoop.apache.org),
[GraphLab](http://graphlab.org), [Myria](http://myria-web.appspot.com), [SciDB](http://www.scidb.org/)), visualization (e.g., [D3](http://d3js.org/), [Tableau](http://www.tableausoftware.com/)), and cloud computing (e.g., [Amazon Web Services](http://aws.amazon.com/), [Microsoft Azure](http://www.windowsazure.com/en-us/), and [Google Cloud Platform](https://cloud.google.com/)) to help researchers extract knowledge from large, complex, and noisy datasets.

### Overview
To apply to the program, any faculty, research staff, or student (typically, but not exclusively, at UW) can submit a short project proposal (details [below](The-Data-Science-Incubator#how-to-get-started)) describing the science goals, the relevant datasets, and the expected technical challenges.  Each project will also identify one or more researchers willing to physically co-locate with our team for 2-3 days a week for the duration of the project (typically three weeks to three months).  We find that collaboration in a shared space is important for deeper technical engagement and provides opportunities for "cross-pollination" among multiple concurrent projects.  The pilot program will operate out of the eScience space in [Sieg 326](http://uw.edu/maps/?sig), moving to a new Data Science Studio planned to open Fall 2014.   Incubator projects are not "for-hire" software jobs &ndash; each project will be led by the representatives of the applicant's team working in collaboration with the data scientists and the broader eScience community.

### Project Scope and Desiderata

Each project will be different, but we emphasize projects in the following categories:

* **Scalable Analytics**: As data sizes continue to explode, parallel methods have become critical at every step. Scripts in Python and R are not natively parallel and are difficult to apply to datasets larger than main memory.  Our team can help triage your problem and adapt it for use with parallel data manipulation and machine learning platforms such as Hadoop/MapReduce, parallel SQL databases, GraphLab, and advanced research systems such as UW's own Myria.  We also design and implement new parallel algorithms for large datasets independent of existing platforms.

* **Data Management and Automation**: Our collaborators report spending 90% of their time "handling" data as opposed to analyzing data: data discovery, acquisition, file format conversions, cleaning, restructuring, loading, sharing, etc. Leveraging technology from cloud providers and   [SQLShare](https://sqlshare.escience.washington.edu), we aim to simplify or eliminate these data manipulation tasks and let researchers focus on the science.  

* **Visualization**: We have experience building data-driven visualizations to
    help scientists make sense of data.  We focus on web-enabled, interactive visualizations
    using platforms like [D3](http://d3js.org).

* **Reproducibility and Open Science**: We can help you share your code, data, and results with collaborators and with the general public. We favor projects that emphasize open data and open source, allowing other researchers to recreate your results with minimal effort.  We advocate [alternative metrics](http://altmetrics.org/manifesto/) and can help you maximize recognition and credit for ensuring reproducibility and open access.  Suitable incubator projects may include organizing and uploading data into suitable public repositories, reviewing and publishing your code on [GitHub](http://www.github.com), identifying venues for publishing papers describing your data or code (they exist!), or migrating your application to a commercial cloud to improve access.

We structure our work according to **[agile
methodologies](http://agilemanifesto.org)**.  We favor short-term projects (three weeks to three months) with the potential for significant science impact.  

## Success Stories

Our team has a strong track record of building systems that get real use.  Below are listed some of our previous collaborations.

* Cruise telemetry dashboard for real-time analytics ([Armbrust Lab](http://armbrustlab.ocean.washington.edu/)). View the [website](http://uwescience.github.io/seaflow-viz/km1314/)
* Experiment to re-express bioinformatics workflows in pure SQL ([Roberts Lab](http://faculty.washington.edu/sr320/))
* Migration of R scripts to database queries ([Armbrust Lab](http://armbrustlab.ocean.washington.edu/)). Read the [CiSE journal article](http://homes.cs.washington.edu/~dhalperi/pubs/CS_CiSESI-2012-10-0093.R1_Howe.pdf).
* Interdisciplinary environmental data integration ([Armbrust Lab](http://armbrustlab.ocean.washington.edu/)). Read the [SSDBM conference paper](http://homes.cs.washington.edu/~dhalperi/pubs/halperin_2013_ssdbm_geomics_case_study.pdf).
* Parallelization of the [InfoMap algorithm](http://mapequation.org) for graph-based community detection. (with Martin Rosvall and Jevin West)
* Migration of computationally intensive animation rendering tasks to the cloud (with Barbara Mones and Stephen Spencer in CSE)
* Studying [protein/protein interactions](https://github.com/uwescience/sqlshare/wiki/Interolog-queries-in-sql) with SQL (Kimmen Sj&ouml;lander and Cyrus Afrasiabi at Berkeley).

## How to Get Started

Do you have interesting data challenges?  A good first step is to set up an
initial consultation by [contacting us](mailto:info@escience.washington.edu?subject=Data+Science+Incubator).
Include the phrase "incubator" in the subject line.

After an initial meeting, you can submit a short proposal to the [eScience
Institute](mailto:info@escience.washington.edu). A proposal should contain the
following information:

* Your contact information.

* Project summary / objective (1 page).

* A description of your data.  At least the size, formats, where the data currently
  resides, and any privacy and access restrictions.  We strongly favor projects that have already collected the relevant data rather than "preparatory" projects that involve building software in the anticipation of future data collection activities.   

* A list of the key science questions the data will help answer.   

* A list of key technical challenges you face in answering these questions: Do you need new methods?  Do you need to scale up existing methods? Do you need to integrate data so it can be analyzed?  Do you need to publish data and/or code to improve collaborative opportunities and reproducibility?

* The timeframe for your work.

* The names of those researchers who will be physically joining the team to lead the project.

A sample proposal is available [here](sample.html).

The proposal undergoes a review process from the [eScience steering
committee](http://escience.washington.edu/who-we-are/steering-committee).  The
ideal proposal has both scientific merit and technical (data science) merit.

Note that seed grants are available for short-term projects.  Contact us for
more details.