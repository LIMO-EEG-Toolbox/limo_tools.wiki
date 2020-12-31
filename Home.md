# What are limo tools for?  

LIMO MEEG is a free open source and open development toolbox for the statistical analysis of MEEG data. It works under Matlab and reuses / is integrated with [EEGLAB](https://sccn.ucsd.edu/eeglab/). Together, this allows creating fully reproducible workflows, as explained in this [short YouTube video from the NeuroMatch conference](https://www.youtube.com/watch?v=fx6KIOh-jk0).

[![BIDS-EEGLAB-LIMO-Workflow](https://github.com/LIMO-EEG-Toolbox/limo_meeg/blob/master/resources/images/nm.jpg)](https://youtu.be/fx6KIOh-jk0 "BIDS-EEGLAB-LIMO-Workflow")

The old version 1.5, is more or less what was described in the toolbox article. It is now archived and can be cited using the DOI as: LIMO Team; Pernet, Cyril; Rousselet, Guillaume; Gaspar, Carl; Chauveau, Nicolas. (2016). LIMO EEG v1.5, University of Edinburgh, Centre for Clinical Brain Sciences.http://dx.doi.org/10.7488/ds/1557
 
## What is expected from your data

Data per subject must be in subject-specific folders - LIMO will then create local copies/analyses per subject (1st level) and you can then run a group level analysis. The best option is to follow the [Brain Imaging Data Structure](https://bids.neuroimaging.io/) making working with EEGLAB/FieldTrip/LIMO easier.

## Tutorial

There is a [walkthrough tutorial](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki) to explore with real data (almost) all options available.

## Using the wiki  

There is plenty of documentation in the help folder but ideally, everything should be in the [wiki](https://github.com/LIMO-EEG-Toolbox/limo_tools/wiki) for easy updating. Feel free to let us know what you want to see here. If you are a user and found the tool useful for your research, we would be grateful for your contribution to the wiki. You can also check our [open contribution page](https://github.com/LIMO-EEG-Toolbox/Open-Contributions) if you want to get involved in programming. 

## Overview  

LIMO EEG is based on a hierarchical linear model (a la [SPM](http://www.fil.ion.ucl.ac.uk/spm/)).   
![](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/help/HLM.jpg)

The 1st level consists of modelling all trials for each subject. This way we can derive parameter estimates for any effects. Not just the traditional categorical variables (e.g. 2*2 = 4 conditions) but also all sort of continuous variables - either controlled experimentally or measured as noise covariates.  
![](https://github.com/LIMO-EEG-Toolbox/limo_tools/blob/master/help/Level1.jpg)

The 2nd level analysis simply takes those parameter estimates and perform robust statistics of them. The point of [robust statistics](https://en.wikipedia.org/wiki/Robust_statistics) is that if data are normal, it's the same as the usual stats if not, it handles outliers and is more powerful.  
![](https://github.com/LIMO-EEG-Toolbox/limo_tools/blob/master/help/Level2.jpg)

Information on files and LIMO structure can be found on the '[information and dimensions about files on drive](https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/information-and-dimensions-about-files-on-drive)' and '[LIMO files](https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/LIMO-files)' pages.  





