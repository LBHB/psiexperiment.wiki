# Overview

Update psiexperiment to present passive stimuli needed for characterizing spectrotemporal features of auditory neurons. Updates also need to include a communication layer with OpenEphys. This communication layer must implement the OpenEPhys TCP protocol as well as any necessary timing signals (e.g., via digital outputs).

# Next steps

* Baphy (use TTL to go high on beginning of trial and low on end of trial). How do we define start/stop of a trial as defined in the active behavior experiment? We can define trial start as the point at which we make a decision about beginning the target and then trial end is less important. Be sure to log end for good measure.

* New naturalistic sound stimuli are already normalized so that we just need to figure out the scaling factor (in V RMS, not V peak to peak) to get a X dB SPL tone and then apply that scaling factor to all stimuli. Stephen can provide code from Baphy (which require a log compression to handle click-like transients that may saturate the output of the system). Do we want to have the average overall level (across all stimuli) matched to the tone.

* Have two sets of stimuli. Validation stimuli are 00 (we play on every experiment). For the non-validation stimuli, slowly work your way through the stimuli (each time you start a new experiment, even if it's in a new ferret, start at the next non-validation stimuli. We already have a strategy for how this is done in celldb for baphy. (sounds are in /auto/data/sounds/BigNat/v2). Six validation stimuli. normal stim are named "seqNNNN.wav", validation stim are "00seqXXX.wav". See, `Ref_FitRange` and `Ref_TestRange` and `Ref_TestRepeats`. Currently have to look back in the database to find out the next set of stimuli. Set up so we can specify subsequences and ranges. Add update from database button.

* How does the runclass map to paradigms? Remove ability to select from multiple options for the stimuli so we have a better mapping of paradigmdescription -> runclass. Big caveat is that we need to toggle between active and passive presentation of stimuli.  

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

