The goal of the Data Science Incubator is to bring together data scientists and domain scientists to pursue short-term, collaborative, data-intensive and software-intensive projects with high potential for new discoveries.  Our team of data scientists provides expertise in state-of-the-art technology and methods in large-scale data manipulation and machine learning (e.g., [Hadoop](http://hadoop.apache.org),
[GraphLab](http://graphlab.org), [Myria](http://myria-web.appspot.com), [SciDB](http://www.scidb.org/)), visualization (e.g., [D3](http://d3js.org/), [Tableau](http://www.tableausoftware.com/)), and cloud computing (e.g., [Amazon Web Services](http://aws.amazon.com/), [Microsoft Azure](http://www.windowsazure.com/en-us/), and [Google Cloud Platform](https://cloud.google.com/)) to help researchers extract knowledge from large, complex, and noisy datasets.

The Data Science Incubator works on the principle of direct collaboration in a shared physical space. During the lifetime of the project (typically three weeks to three months), each accepted project will send one or more researchers to join our team for 2-3 days a week to pursue their project. With multiple concurrent projects, this physical co-location helps ensure "cross-pollination" between disciplines.  The pilot program will operate out of the eScience space in Sieg 326, moving to a new Data Science Studio planned to open Fall 2014.   Incubator projects are not "for-hire" software jobs -- each project will be led by a representative of the applicant's team working under the support and guidance of the data scientists and the broader eScience community.

## Example Incubator Projects

The members of the Data Science Incubator draw on a large body of expertise in
databases, machine learning, visualization, and other fields.  We specialize in
the following types of challenges:

* **Scalable Data Analytics**: As data sizes continue to explode, parallel methods have become critical at every step. Scripts in Python and R are not natively parallel and are difficult to apply to datasets larger than main memory.  Our team can help triage your problem and adapt it for use with parallel data manipulation and machine learning platforms such as Hadoop/MapReduce, parallel SQL databases, GraphLab, and advanced research systems such as UW's own Myria.  We also design and implement new parallel algorithms for large datasets.

* **Data Management and Automation**: Our collaborators report spending 90% of their time "handling" data as opposed to analyzing data: data discovery, acquisition, file format conversions, cleaning, restructuring, loading, sharing, etc. Through systems like [SqlShare](https://sqlshare.escience.washington.edu), we aim to simplify or eliminate these data manipulation tasks and let researchers focus on the science.  

* **Visualization**: We have experience building data-driven visualizations to
    help scientists make sense of data.  We focus on web-enabled, interactive visualizations
    using platforms like [D3](http://d3js.org).

## Principles

The Data Science Incubator treats every client as a unique case.  Nevertheless,
there are a set of principles that we strive to apply in most settings.

**Reproducibility** is a major point of emphasis for our work.  Broadly
  speaking, reproducibility means that other researchers should be able to
  understand how a result was produced, and (if so desired) recreate a result.
  We support reproducibility in several ways.  For example, we use
  [GitHub](http://www.github.com) repositories for managing shared code bases.
  Whenever possible, we publish datasets through platforms like
  [Myria](http://myria-web.appspot.com/editor) to allow other researchers to
  access data remotely.  We provide tools and training around these tools to
  help foster best practices throughout the community.

**Collaboration** is a major component of scientific research, and we strive to
  facilitate these interactions.  We place an emphasis on making all of our
  work available on the Web.

We structure our work according to **[agile
methodologies](http://agilemanifesto.org)**.  We favor short-term projects (three weeks to three months) with the potential for immediate impact.  

## Success Stories

Our team has a strong track record of building systems that get real use.  Below are listed some of our previous collaborations.

* Ginger's lab: Cruise telemetry dashboard for real-time analytics
* Steven Roberts: Experiment to re-express bioinformatics workflows in pure SQL
* Ginger's lab: Experiment to re-express flow cytometry workflows in pure SQL
* Parallelization of the [InfoMap algorithm](http://mapequation.org) for graph-based community detection.
* Barbara Mones and Stephen Spencer: Migrate animation rendering work to the cloud (this is an old one that I can talk about)
* Studying [protein/protein interactions](https://github.com/uwescience/sqlshare/wiki/Interolog-queries-in-sql) with SQL.

## How to Get Started

Do you have interesting data challenges?  A good first step is to setup an
initial consultation by [contacting us](mailto:info@escience.washington.edu).
Include the phrase "incubator" in the subject line.

After an initial meeting, you can submit a short proposal to the [eScience
institute](mailto:info@escience.washington.edu). A proposal should contain the
following information:

* Contact information.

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