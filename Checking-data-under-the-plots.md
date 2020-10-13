# Image all

The full space results can be seen using the 'image all' option in limo results. Each time you do this, several results are returned.  

_In the command window_  
As the figure is plotted, a statistic summary is returned with onsets, offsets, and maxima. 
The figure is browsable, and each time you click not only it is updated, it also return the t/F value and associated p-value.

_In the workspace_  
The underlying data under the plot are returned: plotted_data = stat_values .* mask>0. The stat_values matrix contains the same as the file you loaded (e.g. condition_effect, covariate, con, etc) while the mask contains significant data point. If clustering is used, regions are labelled.

# Basic Stats

