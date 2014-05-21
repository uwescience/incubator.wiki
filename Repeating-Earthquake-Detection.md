**Lead:** Alicia Hotovec-Ellis, Earth and Space Sciences

### Current Progress

At this point, I have a set of scripts that:
* Download seismic data from the IRIS data repository
* Trigger that stream of data using a STA/LTA algorithm, identifying possible earthquakes
* Cross-correlates (compares similarity) and realigns the triggers to a common time axis
* Clusters and reorders the triggers using OPTICS (see below)

The downloading, handling, and triggering of seismic data is done using [ObsPy](https://github.com/obspy/obspy/wiki), a rather extensive open-source package. Cross-correlation is done in the frequency domain, and currently every trigger is cross-correlated with every other trigger, and returns the maximum coefficient (ranges from 0 to 1, where 1 is exactly similar) and the lag time required to shift the traces to align them. This function does not scale well (~N^2 operations), and we spent a decent amount of time trying to figure out if there was a better way to define the similarity/distance between triggers. Unfortunately, distance between two time-series really is best described by cross-correlation. We thought about trying to build a KD-tree (or similar structure) to help it scale, but cross-correlation isn't a true metric since it does not obey the triangle equality. We have also discussed dimensionality reduction using principal component analysis, but thus far have not implemented it yet.

We are experimenting with a clustering algorithm called [OPTICS](http://en.wikipedia.org/wiki/OPTICS_algorithm) (Ordering Points To Identify the Clustering Structure). In practice, seismologists in my field use hierarchical agglomerative clustering to group like earthquakes. OPTICS can be used with a special case to produce the same result to single-link hierarchical agglomerative clustering, but has the advantage of being easily updated in an online fashion. That is, since the earthquakes are in an ordered list, you only need to update the ordering around where you're inserting a new earthquake and not completely reorder everything. We haven't implemented the online updating yet, but it looks promising. It also produces very pretty-looking plots that will make looking for trends within clusters much easier.

At the moment, my scripts are still very preliminary. I'm working on building classes to handle all the data, trying to make things more modular, and documenting as I go. Initially, I hoped to translate scripts that Kate (et al.) had written, but I think our approach is different enough that it'll probably just be pieces of script rather than a direct translation. One of the biggest differences is that I'd like to take advantage of the object-oriented nature of Python, and that is not currently a part of the original MATLAB code. Given the preliminary nature of the code as it stands, it does not scale... yet! I plan to continue working on this project through the summer and into next year, until it's done.

Short term goals:
* Continue organizing backbone of code with classes and methods that are fully documented
* Begin implementing algorithm that works with more than one day's worth of data

Long term goals:
* Noise detection (triggers often on noise, which takes up unnecessary computing time)
* Scaling of cross-correlation
* Online updating of OPTICS clustering
* Multi-station implementation
* Integration with network data (streaming data from seismometers, as well as access to cataloged events)
  

### Incubator Thoughts

I've really learned a lot from this experience! I'm a bit of an introvert by nature, so I probably haven't taken as much advantage of the group experience as I could have. I think that's also been partially a function of schedule (Wednesday/Thursday), travel, and other commitments. I do have a few suggestions for things I wish I had done before doing this:

* Brushing up on my Python, probably in a class setting. I know the language, but I'm much rustier than I thought I was! I've spent the last 5 years coding in MATLAB, and there are a lot of things I've taken for granted about the way I code. For example, I use object-oriented programming, but it's been far too long since I've written my own object with methods, etc. I'm fine with the big picture scripting/logic of what I need to do, but the nitty-gritty details are taking more time than I'd like. Also, getting into good habits of coding, and getting out of my bad ones.

* Being more familiar with the packages I'm building off of. In MATLAB, I use a package called GISMO, and while it is similar to ObsPy, there are a lot of things it can do that ObsPy can't and vice versa. Having some experience with ObsPy before starting would have been good, but so far it's been manageable. The codes I'm building off of from the MATLAB version of RED have been relatively easy to translate, but there are a lot of little functions I haven't used.

* I don't think I expected how much I was going to change the core of the code. I think if I had taken the easy route to just translate the codes as they were, I'd probably be a bit further along. That said, I think restructuring things is probably better in the long run. I think they will stand up better as an open-source package when I'm done.

* GitHub is great, but since I haven't really worked version control into my normal workflow it's been a hard change for me.