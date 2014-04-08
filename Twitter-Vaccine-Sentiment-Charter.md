***
## Vision 
Theorized links between vaccination and autism have had a dramatic effect on parental likelihood of getting their children vaccinated, and subsequent outbreaks of vaccine-preventable disease has been observed. We hypothesize that social media data may provide some insight into the geographic distribution of anti-vaccine sentiment and thereby give a means of monitoring areas where outbreaks of vaccine-preventable disease might be expected.

## Success criteria
* Build infrastructure for storing and collecting tweets related to vaccination as well as information about users and their follow/follower relationships. Code needs to:

* Collect tweets using Twitter API.
* Store tweets into some sort of relational data.
* Machinery must be built in such a way that tweets will be continuously (i.e., on a machine with a continuous internet connection, resets when disconnected, avoids making too many requests, etc.)

* Create new/modify previously existing classifier to tag tweets as containing positive, negative, or neutral sentiment around vaccination. Code is functional when:

* We can take a training/test set (provided from previous study), generate the classifier, and assign a sentiment rating to a set of tweets.

* Produce means of "zooming in/out" on locales of Twitter users such that their information can be compared at varying levels of geographic detail to other datasets of interest (vaccination coverage by geography, vaccine-preventable outbreaks by geography, etc.)

* Examine clusters opinion within social network and see if those opinions can be correlated with specific geographies.

## Deliverable schedule
* 4/22: Put infrastructure in place to store and classify tweets.
* 5/13: Examine geographic information associated with each tweet/user; what level of granularity can we associate with each user?
* 6/3: Correlate with outside datasets (i.e., outbreak data, vaccination coverage data)