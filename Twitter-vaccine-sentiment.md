# Preliminary Results

## Building blocks:

* Using a dataset collected in late 2009, we have parsed the location information of over 100,000 Twitter users who published tweets containing a vaccination-related keyword into geographic locations down to the city level.
* We have built infrastructure to collect tweets relating to vaccination continuously using the Twitter API. 
* We have experimented with several methods for classifying tweets as containing negative sentiments towards vaccination.

## Results:

We used a basic form of sentiment analysis where we assigned a score to certain keywords seen repeatedly in tweets expressing negative sentiment and used those scores to generate an average sentiment score by user. We combined this information with geographic features of each user at the city, state, and county level to determine whether there are differences in sentiment between geographic areas. We found 417 counties in the US with at least 20 users discussing vaccination; a simple ANOVA test to evaluate whether there are any statistically significant differences between any counties produces a p-value of less than 0.0001.

We also are in the process of producing a web tool to visualize results at the county level on a map (see “mapping” folder for an example). 

# +/-

**+ **Working with incubator staff (Andrew in particular) has been invaluable; there is no way I could have gotten this far in such a short amount of time without his expertise. Having a professional “data scientist” to consult with regularly is an amazing resource that I’m sure many projects across campus would benefit from.

**+ **The exposure I have gotten to professional software engineering practices is unlike other experiences I have had writing code in graduate school, where code is stored locally, passed around via e-mail, etc. The basic principles of reproducibility that I’ve learned through the incubator (using GitHub, etc.) will remain with me through future software engineering endeavors.

**- **There hasn’t been as much collaboration across projects as I would have expected (and I believe is one of the goals of the incubator). I think this is just a product of there not being much overlap between projects in this iteration of the incubator; perhaps in future sessions projects will be selected along some common thread (not necessarily content-wise, but in the skills/expertise required for success), which I think will facilitate more collaboration.

**- **I have let other priorities get in the way of attending incubator sessions at times, which I think was expected, but the “cross-pollination” that the incubator hopes to create seems like will only work if you can get everyone in the same room at regular intervals. I think the loose “come when you can” on Tuesdays and Thursdays is fine for figuring things out between project advisers and participants, but the collaborative aspect between groups might need to be forced a little bit (maybe having half a day per week where everyone is required to be there?)
