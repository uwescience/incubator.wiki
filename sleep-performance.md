>Project PI: Dr. Horacio de la Iglesia, professor, Department of Biology

>Project Lead: Ângela Katsuyama, postdoc, Department of Biology

##  Project summary/Objectives:

[[Sleep Performance Project: List of Goals]]

### 1) Research goals: 
>Investigate correlations between sleep patterns and student’s academic performance. Performance is
measured as grades (midterms, quizzes, assignments etc). Sleep patterns will consider: chronotype (preference to be an evening vs. a morning type), social jetlag (difference in sleep timing between workdays and weekends), variability in sleep onset and duration, along with other sleep parameters.

### 2) Teaching goals: 
>Results from the study are presented to students so they can:
>- Relate theory of sleep regulation with the reality of the college student population and associated sleep patterns (onset,duration, social jetlag, chronotype etc).
>- Interpret graphs, understand how they are generated and practice discussion and presentation skills based on results from their own data. Relate that to initial hypothesis, compare with what is seen in the general population etc.
>- Propose alternative explanations for results as well as possible future directions in terms of data acquisition.
>- Be able to compare their own individual data from activity waveforms, actogram, sleep onset/offset and sleep duration (amongst other possible parameters), with the data generated from the entire class.
The large dataset management and analysis would generate results from the entire class.

### 3) Public Health goals: 
>This research has the potential to raise awareness in students and the college community as a whole about the impact of sleep habits on academic performance. The results of the study can help change schools’policies regarding class schedules, start times, dorm schedules. Results have also the potential to change student advice as well as the student’s own decisions regarding schedules based on their own specific sleep phenotype.

## Datasets:
>Sleep recordings were generated from actiwatches worn by 68 students enrolled in BIO418 course, during the Spring
2014. Other sources of data collection were: sleep diaries (filled out in online forms, self-reported), chronotype
questionnaires to assess whether the student is a ‘late’ or ‘early’ type when it comes to sleep habits, grades (generated from Canvas after input of exams and quizzes scores). Details about file type and size are in the application form.

## Scientific questions:
>‐ Are there gender differences for any of the sleep patterns and parameters analyzed?

>‐ Are specific sleep patterns predictive of high or low academic performance?

>‐ How does light exposure interfere with sleep patterns and, therefore, performance?

>‐ Does day-to-day variability predict performance?

>‐ Does workday-to-weekend day variability predict performance?

>‐ The sleep parameters to be analyzed include but are not limited to: sleep duration, sleep onset, sleep variability throughout week, sleep latency, social jetlag (difference between workday and weekend sleep timing), chronotype (morning vs. evening activity preference), sleep efficiency, number of disturbances. These and other sleep parameters can be calculated from either the wrist actimeter or diary data, to assess their predictive value in terms of academic performance.

### Potential future questions:
>Does time of lab class influence performance? How does chronotype correlate with class time and performance? Are
there ethnic/sociocultural differences in sleep patterns and how do they correlate with performance? Does living on or off campus influence sleep patterns and performance?

## Technical challenges faced:
>1) Our project falls within ‘Data management and automation’ category. SQL would aid our analysis capabilities for processing large amounts of data. Currently, it takes too much time and effort just to organize data manually. We need to integrate data coming from multiple files so it can be analyzed in a fast, simple and reliable way. Some utility tools we envision are: Be able to get a discrete temporal window from the raw data. Compile data from wrist actimeters and diaries automatically and use this to calculate sleep latency. Be able to identify possible outliers by applying filters to the data (example: if it diary bedtime is later than actimeter sleep onset, discard this data point).

>2) As secondary goal, in the future, we also would be interested in developing simple algorithms that students can use to plot and visualize their own individual data. As opposed to the integration of large datasets, here we would be looking for an intuitive and easy educational tool to be used in the classroom and integrated as part of the coursework.

## Timeframe:
Pilot data is collected and ready for processing. We hope to have a good working database integration tool by the end of the fall quarter 2014/beginning of winter 2015 and hopefully implement it for the next Biol 418 class in the spring 2015.Eventually, we would implement the system for analysis of even larger datasets. 