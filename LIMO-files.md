# 1st level analysis using mass univariate approach

## At import

|                 |   |
|:----------------|:--|
|_LIMO.Level_     |= 1|  
|_LIMO.Analysis_  |= specifies the analysis domain: Time, Frequency, or Time-Frequency|  
|_LIMO.Type_      |= specifies the analysis space: Channels, Components, Sources|
|_LIMO.dir_       |= indicates the location of current LIMO.mat and associated files|

|_LIMO.data_                    |= information about the data|  
|:------------------------------|:---------------------------|
|_LIMO.data.data_               |= file name| 
|_LIMO.data.data_dir_           |= directory where to read data|    
|_LIMO.data.chanlocs_           |= import channel location information|  
|_LIMO.data.sampling_rate_      |= sampling rate of the data in Hz|
|_LIMO.data.start_              |= when to start the analysis in ms|  
|_LIMO.data.trim1_              |= where to start the analysis as matrix index| 
|_LIMO.data.end_                |= when to stop the analysis in ms|
|_LIMO.data.trim2_              |= where to stop the analysis as matrix index|     
|_LIMO.data.timevect_           |= vectors of time frames in ms - used when LIMO.Analysis = Time|
|_LIMO.data.tf_times_           |= vectors of time frames in ms - used when LIMO.Analysis = Time-Frequency|
|_LIMO.data.lowf_               |= which freq to start the analysis in Hz|  
|_LIMO.data.trim_lowf_          |= where to start the analysis as matrix index| 
|_LIMO.data.highf_              |= which freq to stop the analysis in Hz|
|_LIMO.data.trim_highf_         |= where to stop the analysis as matrix index|     
|_LIMO.data.freqvect_           |= vectors of frequency frames in Hz - used when LIMO.Analysis = Frequency|
|_LIMO.data.tf_freqs_           |= vectors of frequency frames in Hz - used when LIMO.Analysis = Time-Frequency|
|_LIMO.data.Cat_                |= Categorical variable(s)|  
|_LIMO.data.Cont_               |= Continuous variable(s)|  
|_LIMO.data.neighbouring_matrix_|= matrix describing which electrodes are neighbours - used if bootstrap is request|  
|_LIMO.data.size4D_             |= data dimension - used when LIMO.Analysis = Time-Frequency|  
|_LIMO.data.size3D_             |= data dimension repeating time frames at each frequency - used when LIMO.Analysis = Time-Frequency|  

Note about time/frequency vectors: the epochs can be for instance from -500ms to 1500ms and in LIMO tools choose to analyse shorter durations e.g. [-50 800] corresponding to LIMO.data.start and LIMO.data.end. If data are sampled at 250Hz this means there are 501 frames per epoch and LIMNO tools will trim the data to match the requested start and end time frames i.e. 113 (which would then actually be -52ms) and 326. The same logic applies to frequencies.

|_LIMO.design_                   |= information about the design|
|:-------------------------------|:-----------------------------|
|_LIMO.design.fullfactorial_     |= 0/1 specify if interaction should be included|  
|_LIMO.design.zscore_            |= 0/1 zscoring of continuous regressors|  
|_LIMO.design.method_            |= 'OLS',’WLS’ or ‘IRLS’|   
|_LIMO.design.type_of_analysis_  |= ‘Mass-univariate’| 
|_LIMO.design.bootstrap_         |= 0/1 indicates if bootstrap should be performed or not|  
|_LIMO.design.tfce_              |= 0/1 indicates to compute TFCE or not|  

by default, we use a weighted least squares approach but ordinary least squares are useful if you don't have enough frames relative to the total number of trials.

## creation of the design matrix (limo_design_matrix.m)

Once data are imported, the design matrix is created checking dimensions, regressors, etc.   

|                                |                              |
|:-------------------------------|:-----------------------------|
|_LIMO.design.X_                 |= 2 dimensional matrix that describes the experiments' events|  
|_LIMO.design.nb_conditions_     |= vector that returns the number of conditions per factor e.g. [2 2 2]|  
|_LIMO.design.nb_interactions_   |= vector that returns the number of conditions per interaction e.g. [4 4 4]|  
|_LIMO.design.nb_continuous_     |= scalar that returns the number of continuous variables e.g. [3]|  
|_LIMO.design.name_              |= name of the design|  
|_LIMO.design.status_            |= 'to do'|  

## after estimation (limo_eeg(4) / limo_glm.m / limo_glm_boot.m)

Once the design is created, parameters (and effects) are estimated.  

|                                |                              |
|:-------------------------------|:-----------------------------|
|_LIMO.design.weights_           |= matrix of trial weights|  
|_LIMO.design.status_            |= 'to do'| 

|_LIMO.model_                    |= information about the statistics|
|:-------------------------------|:---------------------------------|
|_LIMO.model.model_df_           |= df [effect, error]|  
|_LIMO.model.conditions_df_      |= df [effect, error]|  
|_LIMO.model.interactions_df_    |= df [effect, error]|  
|_LIMO.model.continuous_df_      |= df [effect, error]|  
 

# 2nd level analysis using mass univariate approach

|                 |   |
|:----------------|:--|
|_LIMO.Level_     |= 2|  
|_LIMO.Analysis_  |= specifies the analysis domain: Time, Frequency, or Time-Frequency|  
|_LIMO.Type_      |= specifies the analysis space: Channels, Components, Sources|
|_LIMO.dir_       |= indicates the location of current LIMO.mat and associated files|

|_LIMO.data_                    |= information about the data|  
|:------------------------------|:---------------------------|
|_LIMO.data.chanlocs_           |= channel locations for the cap across all subjects|  
|_LIMO.data.neighbouring_matrix_|= neighbourhood matrix|  

 All other fields are the same as 1st level - except those specified below.  

## One sample t-test (limo_trimci.m)

Computes a one-sample t-test using 20% trimmed mean and winsorized variance. Once the data are selected the LIMO.mat contains the following information is created  

|                               |                            |  
|:------------------------------|:---------------------------|  
|_LIMO.data.data_               |= 1*N cell array of file namess to read|  
  
|_LIMO.design_                  |= information of the design |     
|:------------------------------|:---------------------------|  
|_LIMO.design.bootstrap_        |= how many bootstrap performed|  
|_LIMO.design.tfce_             |= 0/1 to compute TFCE|  
|_LIMO.design.electrode_        |= vector of channels for 'virtual electrode' analysis'|  
|_LIMO.design.component_        |= vector of components to pull for analysis'|  
|_LIMO.design.parameters_       |= indicates which 1st level parameter was used|  
|_LIMO.design.name_             |= test name with analysis space|  
|_LIMO.design.X_                |= fake design matrix|  
|_LIMO.design.method_           |= 'Trimmed mean' is the default|  
 
## Two samples t-test (limo_yuen_ttest.m) and Paired t-test (limo_yuend_ttest.m): 

Compute t-tests based on 20% trimmed mean and winsorized variances across samples. Once the data are selected the LIMO.mat contains the following information is created

|                               |                            |  
|:------------------------------|:---------------------------|  
|_LIMO.data.data_               |= 2*1 cell array of file namess to read|  
  
|_LIMO.design_                  |= information of the design |     
|:------------------------------|:---------------------------|  
|_LIMO.design.bootstrap_        |= how many bootstrap performed|  
|_LIMO.design.tfce_             |= 0/1 to compute TFCE|  
|_LIMO.design.electrode_        |= vector of channels for 'virtual electrode' analysis'|  
|_LIMO.design.component_        |= vector of components to pull for analysis'|  
|_LIMO.design.parameters_       |= indicates which 1st level parameters were used|  
|_LIMO.design.name_             |= test name with analysis space|  
|_LIMO.design.X_                |= []|  
|_LIMO.design.method_           |= 'Yuen t-test (Trimmed means)' is the default|  

## Regression analysis (limo_glm.m): 

Computes a regression using a standard GLM.

|                               |                            |  
|:------------------------------|:---------------------------|  
|_LIMO.data.data_               |= 1*N cell array of file namess to read|  

|_LIMO.design_                  |= information of the design |     
|:------------------------------|:---------------------------|  
|_LIMO.design.bootstrap_        |= how many bootstrap performed|  
|_LIMO.design.tfce_             |= 0/1 to compute TFCE|  
|_LIMO.electrode_               |= vector of channels for 'virtual electrode' analysis'|  
|_LIMO.design.component_        |= vector of components to pull for analysis'|  
|_LIMO.design.parameters_       |= indicates which 1st level parameters were used|  
|_LIMO.design.name_             |= test name with analysis space|  
|_LIMO.design.X_                |= design matrix|  
|_LIMO.design.method_           |= 'OLS' default or 'IRLS'|    
|_LIMO.design.type_of_analysis_ |= 'Mass-univariate'|
|_LIMO.design.fullfactorial_    |= always 0|
|_LIMO.design.status_           |= 'to do' or 'done'|
|_LIMO.design.zscore_           |= 0/1|
|_LIMO.design.nb_conditions_    |= always 0|
|_LIMO.design.nb_interactions_  |= always 0|
|_LIMO.design.nb_continuous_    |= specifies how many regressors|
|_LIMO.design.weights_          |= weights used in the GLM|  

## ANOVA (limo_robust_1way_anova.m): 

Computes if group differences exist based on trimmed means.

|                               |                            |  
|:------------------------------|:---------------------------|  
|_LIMO.data.data_               |= N*1 cell array of file namess to read|  

|_LIMO.design_                  |= information of the design |     
|:------------------------------|:---------------------------|  
|_LIMO.design.bootstrap_        |= how many bootstrap performed|  
|_LIMO.design.tfce_             |= 0/1 to compute TFCE|  
|_LIMO.design.electrode_        |= vector of channels for 'virtual electrode' analysis'|  
|_LIMO.design.component_        |= vector of components to pull for analysis'|  
|_LIMO.design.parameters_       |= indicates which 1st level parameters were used in each group|  
|_LIMO.design.name_             |= test name with analysis space|  
|_LIMO.design.X_                |= design matrix|  
|_LIMO.design.method_           |= Generalized Welch's method|    
|_LIMO.design.type_of_analysis_ |= 'Mass-univariate'|
|_LIMO.design.fullfactorial_    |= always 0|
|_LIMO.design.status_           |= 'to do' or 'done'|
|_LIMO.design.zscore_           |= 0/1|
|_LIMO.design.nb_conditions_    |= indicates the number of groups|
|_LIMO.design.nb_interactions_  |= always 0|
|_LIMO.design.nb_continuous_    |= always 0|  

## Repeated measure ANOVA (limo_rep_anova.m): 

Computes repeated effects, group and interactions using a Hotteling t^2 approach, i.e. accounting for specificity.

|                               |                            |  
|:------------------------------|:---------------------------|  
|_LIMO.data.data_               |= group*repeated measures cell array of file namess to read|  

|_LIMO.design_                  |= information of the design |     
|:------------------------------|:---------------------------|  
|_LIMO.design.bootstrap_        |= how many bootstrap performed|  
|_LIMO.design.tfce_             |= 0/1 to compute TFCE|  
|_LIMO.design.electrode_        |= vector of channels for 'virtual electrode' analysis'|  
|_LIMO.design.component_        |= vector of components to pull for analysis'|  
|_LIMO.design.parameters_       |= indicates which 1st level parameters were used in each group|  
|_LIMO.design.name_             |= test name with analysis space|  
|_LIMO.design.X_                |= design matrix|  
|_LIMO.design.method_           |= 'Mean'|    
|_LIMO.design.type_of_analysis_ |= 'Mass-univariate'|
|_LIMO.design.fullfactorial_    |= always 0|
|_LIMO.design.status_           |= 'to do' or 'done'|
|_LIMO.design.zscore_           |= always 0|
|_LIMO.design.nb_conditions_    |= indicates the number of factors|
|_LIMO.design.nb_interactions_  |= if group|
|_LIMO.design.nb_continuous_    |= always 0|  
|_LIMO.design.factor_names_     |= names of each factor|  
|_LIMO.design.effects_          |= which effects are computed|
|_LIMO.design.C_                |= contrasts used to compute each effect|  
 

