## Project Overview

###Repeating Earthquake Dectector (Python)
Project Lead: Alicia Hotovec-Ellis, Dept. of Earth & Space Sciences<br>
Data Specialist: Jake VanderPlas, eScience Institute

Monitoring earthquakes is a challenge because signals from hundreds of seismograms record up to several hundred samples a second. Automatic event detection is required, yet important signals are too buried in noise and variable in character to identify with simple schemes. We aim to systematically mine the numerous events that are near-repetitions.

If two or more earthquakes occur in the same location and the same source, they will have highly similar waveforms (Figure 1, below). These “repeating” earthquakes are a common occurrence in glacial, tectonic, and volcanic areas worldwide, and are a useful indicator of seismic activity. Repeating earthquakes can be used to track fluid movement (e.g., water, magma), slip on faults, volcanic activity, or subtle changes in structure, and therefore are a topic of active research in the seismological community. In practice, repeating earthquakes are occasionally noticed visually hours after they occur, but usually go undetected by routine seismic monitoring.

![Example of repeating earthquakes from the 2004 eruption of Mount St. Helens](https://raw.githubusercontent.com/ahotovec/Playpen/master/waves_t.png)

_Figure 1. Example of repeating earthquakes from the 2004 eruption of Mount St. Helens. Each trace represents the waveform of an earthquake recorded at the same station, aligned to a common time axis. Note the visual similarity between the events. Figure from Thelen et al., 2008._ 

We seek to develop an automated system for detecting and cataloging repeating earthquakes at any subset of seismic stations, which would be used in near real-time for monitoring or on archived data for research. As of the end of the Incubator, we are continuing to develop the code and have been successful in managing storage of data and initial scaling based on clustering.

## Project Links

* [Charter](Repeating-Earthquake-Detector-(REDPy)-Charter)
* [Midterm report](Repeating-Earthquake-Detection)
* [Final report](Repeating-Earthquake-Detection-final-report)
