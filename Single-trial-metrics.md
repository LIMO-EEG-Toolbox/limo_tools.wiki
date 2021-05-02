# Basic trial metrics

`[DT,TP,AC] = limo_trialmetric(data, 'sampling_frequency', 250)` with data your EEG in 2D or 3D (channels * time * trials) returns 

DT is simply the standard deviation over time.  
TP is the total power - no need to known anything about sampling, use [Parseval's thorem](https://en.wikipedia.org/wiki/Parseval%27s_theorem) and integrate in the time domain.  
AC is the autocorrelation - knowing the sampling frequency helps by applying a median filter avoiding weird edge effects - indeed to know the smoothness in time it's faster to look, in the spectrum, at the distance between the maximum and it's closest peak ([Wiener-Khinchin theorem](https://en.wikipedia.org/wiki/Wiener%E2%80%93Khinchin_theorem)).  

# Trial weights and outliers

`[dist,out,rf,w1,w2] = limo_pcout(data)` with data in 2D (trials * frames) a returns  

dist, the distance of each trial to the centre of principal component space. The is what is use by [limo_WLS.m](https://github.com/LIMO-EEG-Toolbox/limo_tools/blob/master/limo_WLS.m) to weight trials.  
out, is a binary vector where False values are outlier trials.  
rf, tells you how many components were removed - since PCA is performed on data over time, and 99% of the variance is retained, because EEG is autocorrelated, this reduces a lot the dimentionality, making trials distances more visible (i.e. how many components were removed.  
w1 is a measure of location: the kurtosis weighted robust Euclidian distance.  
w2 is a measure of scstter: the robust Euclidian distance.  
w1 and w2 are used to compute the trial distance.  

 
