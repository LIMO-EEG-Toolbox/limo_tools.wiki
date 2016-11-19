Welcome to the limo_eeg wiki! this is still early days, but I'm writing down what to do as people ask me questions so that everybody can learn how to do things with LIMO EEG

Information on files and LIMO structure can be found on the '[information and dimensions about files on drive](https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/information-and-dimensions-about-files-on-drive)' and '[LIMO files] (https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/LIMO-files)' pages.

# Basic stats

The LIMO Random effect interface has a basic stats section allowing to compute summary statistics (mean, weighted mean, median, mid-decile Harell-Davis) with the associated 95% high density interval (equivalent to a 95% confidence interval but computed using a Bayesian Bootstrap, meaning it gives you the probability coverage of the summary statistics).
--> see https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/Plotting-conditions

In addition, whenever you observed an effect, at some point you will likely want to contrast 2 time course or spectra, and best is to also show that difference (with 95% high density interval)
--> see https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/Plotting-differences