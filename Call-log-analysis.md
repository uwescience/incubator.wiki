## Midterm Report for eScience Data Incubator:

# Overview
The Data Science Incubator has proven to be useful for focusing and pushing development in my Call Log Analysis project.  My project's goals during this time have been on achieving results that are both worthwhile in the short-term and also able to be leveraged as the basis for future research.  

The theoretical and hands-on expertise of the Data Scientists at the center has been a valuable resource during this time period.  Both in terms of developing practical solutions for the problems I am encountering in my project, and also as helpful "idea sounding boards" for new directions.

In addition, the incubator has been a valuable avenue to learn more about other application domains through its shared Data Science theme and workspace co-location.  This has been very useful for gaining insight into how other researchers are approaching similar problems and the challenges they are encountering. 

# Initial Results
Thus far, the project has been in-line with expectations.  The core work in the project focuses around finding the best-fit computational software and infrastructures for different types of analysis on large spatiotemporal data, with specific emphasis on analyzing call detail records (CDRs).

The following benchmarks and tests have been launched in the first half of the project.


| Algorithm          | MapReduce | Hive |
|----------          | ---------- | ----- |
| Tower On/Off Dates (GroupBY)   | 25m17s; 10m18s(w/Combiner)| 6m6s|
| Tower Use (GroupBY)   | 18m | 10m32s|
| Time Slots (GroupBY)   | pending | 17m44s|
| MSSIDN total frequency (GroupBY)    | 19m29s; 10m13s (w/Combiner) | 5m |

# Next steps
Whereas the first half of the project was primarily concerned with relatively simple queries and implementing data-base like functionality on top of our CDR dataset, the second half is focused on building on this basis to build more complex data manipulation pipelines.

So far, this has proved challenging, as some of the third-party software software infrastructure we are using for this task is proving problematic.  Although this stage is taking longer to complete than originally anticipated, it is very useful to have the support of the eScience researchers to help troubleshoot this task.

# Summary:
* I believe the project scoping was appropriate for this task.
* The expected Milestones and deliverables are still in-line with expectations

# Feedback:
* The process generally seems to work well, and is certainly useful for: (a) gaining external and expert help that is not available in my home department, and (b) being exposed to other research projects within other departments that are very similar in their data analysis/science goals
* It might be useful to have (a) a short introduction to each project from the project participants (5 minute overview presentation).  Then, throughout the quarter, short status meetings that everyone can attend if they want.  Not really technical meetings (which could last a long time), but rather, short, 10 minute per-project "what challenges have we encountered, and what solutions we have found" update.  This would enable others to learn the processes of the different participants, the challenges they are facing, and the solutions that are coming out of the Data Incubator process.  This might inspire more "ah ha" moments and collaboration between the different participants, or, at the least, give us all a very short and ongoing insight into the research methods and challenges of other disciplines.