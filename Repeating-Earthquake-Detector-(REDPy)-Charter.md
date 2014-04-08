# Vision
Monitoring earthquakes is a challenge because signals from hundreds of seismograms record up to several hundred samples a second. Automatic event detection is required, yet important signals are too buried in noise and variable in character to identify with simple schemes. We aim to systematically mine the numerous events that are near-repetitions.

If two or more earthquakes occur in the same location and the same source, they will have highly similar waveforms. These “repeating” earthquakes are a common occurrence in glacial, tectonic, and volcanic areas worldwide, and are a useful indicator of seismic activity. Repeating earthquakes can be used to track fluid movement (e.g., water, magma), slip on faults, volcanic activity, or subtle changes in structure, and therefore are a topic of active research in the seismological community. In practice, repeating earthquakes are occasionally noticed visually hours after they occur, but usually go undetected by routine seismic monitoring.

We seek to develop an automated system for detecting and cataloging repeating earthquakes at any subset of seismic stations, which would be used in near real-time for monitoring or on archived data for research.

# Objectives
We have a functioning algorithm for detecting repeating glacier-quakes for three individual seismic stations at Mount Rainier, and similar codes have been developed for specific uses at other volcanoes. The cross-correlation-based algorithm itself is straightforward and parallelizable, and raw waveform data are easily accessible via the web or local server. This code is currently written in Matlab, but will need to be translated into Python for an open source release.

Over the course of the quarter, we will be translating and expanding the code for more generalized use and with the end user (e.g., the Pacific Northwest Seismic Network) in mind:

* Scale up the codes for use with multiple stations simultaneously. The code is currently written to scan one station at a time. In theory, using multiple stations would reduce the amount of false detections and may be more computationally efficient than running the code on each station individually. In practice, we have had problems with data gaps and other noise sources.

* Even with the single station code, we have problems in dealing with noisy data that may produce false-positives or missed detections. Currently, the output of the code must be quality controlled, and we seek to eliminate human interaction with the code beyond the input file as much as possible.

* The code will output a large amount of secondary data (e.g., times of repeating events, waveforms, cross-correlation coefficients). We need to devise a scheme to store and streamline the output with eventual visualization and alerts in mind.

We have already identified many swarms that can be used to test and gauge the performance of the software during its development. 

# Success Criteria
Ultimately, the success of this project is in the development of an open-source, functional prototype code written in Python that can be installed for use in near real-time on the PNSN systems.
This code should:

1. Be able to scan continuous data for a known signal of interest (e.g., a recently located earthquake)

2. Be able to scan continuous data for an unknown signal of interest given a small subset of stations (e.g., stations on a volcano in anticipation of a new swarm of earthquakes)

3. Automatically determine which detections should be "thrown away" as noise

4. Store and catalog repeating earthquakes for future research

A short paper in Seismological Research Letters - Electronic Seismologist is a possible avenue for advertising the code upon its completion and successful implementation, likely later this summer.

 
# Deliverable Schedule

2014.04.21 - Prototype of program translated from Matlab into Python with few alterations. Output storage management (database?) should also be prototyped. Core package to run in two modes: catalog matching (want to know repeats of a known template, probably from the PNSN catalog; very easy to implement) and scanning (automatically detect repeats of a previously unknown signal; more difficult to implement).

2014.05.12 - Scaled up prototype to include search over multiple stations simultaneously. See if adding stations reduces problems with false positives or compounds problems with missed detections.

2014.06.06 - Prototype ready for trial deployment on PNSN system? Last stretch should work out bugs and improve performance/scalability. Poster describing how the code works and how it performs on a known swarm of earthquakes.