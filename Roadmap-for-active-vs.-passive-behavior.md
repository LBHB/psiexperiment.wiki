# Overview

Update psiexperiment to present passive stimuli needed for characterizing spectrotemporal features of auditory neurons. Updates also need to include a communication layer with OpenEphys. This communication layer must implement the OpenEPhys TCP protocol as well as any necessary timing signals (e.g., via digital outputs).

# General notes

## OpenEPhys

* Example of IO layer for Baphy (https://bitbucket.org/lbhb/baphy/src/master/Hardware/OpenEphys/IOConnectWithOpenEphys.m). 
* How are sync signals handled?

# Stimuli required

* Bandlimited noise
* Naturalistic stimuli
* Tone clouds

# Sequences required

# Plugins required

* OpenEphys TCP client
* OpenEphys timing (DIO)
* Passive presentation

