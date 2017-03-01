# What is limo_eeg ?  

LIMO EEG is a free open source and open development toolbox for the statistical analysis of EEG data. It works under Matlab and seats on top of /is integrated with [EEGLAB](https://sccn.ucsd.edu/eeglab/)  

## quick overview  

LIMO EEG is based on a hierarchical linear model (a la [SPM](http://www.fil.ion.ucl.ac.uk/spm/)).   
![](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/help/HLM.jpg)

The 1st level, consist in modelling all trials for each subject. THis way we can derive parameter estimates for any effects. Not just the traditional categorical variables (e.g. 2*2 = 4 conditions) but also all sort of continuous variables - either controlled experimentally or measured as noise covariates.  
![](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/help/Level1.jpg)

The 2nd level analysis simply takes those parameter estimates and perform robust statistics of them. The point of [robust statistics](https://en.wikipedia.org/wiki/Robust_statistics) is that if data are normal, it's the same as the usual stats if not, it handles outliers and is more powerful.  
![](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/help/Level2.jpg)

## using the wiki  

this is still early days, but we are writing down what to do as people ask  questions so that everybody can learn how to do things with LIMO EEG  

1st level analyses (_to do next_)  

[Basic Stats](https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/Basic-Stats)  

Information on files and LIMO structure can be found on the '[information and dimensions about files on drive](https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/information-and-dimensions-about-files-on-drive)' and '[LIMO files] (https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/LIMO-files)' pages.  

