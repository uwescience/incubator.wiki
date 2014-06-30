(still picking away; field work is kicking my ass...)

!["Helicorder" plot of raw seismic data](https://raw.githubusercontent.com/ahotovec/Playpen/master/helicorder_t.png)

_"Helicorder" plot of six hours of raw seismic data during the lead-up to a volcanic eruption. Each line is 15 minutes worth of data, and each blip is a potential repeating earthquake._

!["Wiggle" plot, ordered with OPTICS](https://raw.githubusercontent.com/ahotovec/Playpen/master/ordered_t.png)

_"Wiggle" plot of repeating earthquakes. Each row in the image corresponds to a single earthquake, white is zero and red/blue is negative/positive amplitude. The rows are ordered with OPTICS such that similar events are near each other in the ordering, and appear as vertical stripes where crests and troughs align._


A 1-2 paragraph description of your impact and approach that answers the following questions:

What are you trying to do? What problem are you trying to solve?
- provide an open-source tool for seismologists to cluster repeating earthquakes in continuous data, in real-time or on archived data
 
How is it done today, and what are the limits of current practice?
- not many real-time codes exist; archived data codes are usually highly specialized
- codes often rely on knowing what features in the data are of interest (e.g., matched filter)
- limitations on definition of cluster, how often earthquakes repeat

What's new in your approach and why do you think it will be successful?
- more flexible clustering scheme with OPTICS (small earthquakes, longer timescales)

Who cares? If you're successful, what difference will it make?
- offer a more standardized way of detecting and clustering repeating earthquakes
- facilitate research
- closer monitoring of active seismic areas (e.g., volcanoes)

* [Final report](sp14-presentations/hotovec-ellis.pptx)