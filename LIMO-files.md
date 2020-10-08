# 1st level analysis using mass univariate approach

## At import

_LIMO.Level_ = 1  

|_LIMO.data_                    |= information about the data|  
|:------------------------------|:---------------------------|
|_LIMO.data.data_dir_           |= directory where to read them|    
|_LIMO.data.data_               |= file name| 
|_LIMO.data.chanlocs_           |= import channel location information|  
|_LIMO.data.start_              |= when to start the analysis|  
|_LIMO.data.end_                |= when to stop the analysis|  
|_LIMO.data.sampling_rate_      |= sampliong rate of the data|  
|_LIMO.data.Cat_                |= Categorical variable(s)|  
|_LIMO.data.Cont_               |= Continuous variable(s)|  
|_LIMO.data.neighbouring_matrix_|= matrix describing which electrodes are neighbours if bootstrap|  

_LIMO.design_                   = information about the design 
_LIMO.design.fullfactorial_     = 0/1 specify if interaction should be included  
_LIMO.design.zscore_            = 0/1 zscoring of continuous regressors  
_LIMO.design.method_            = 'OLS',’WLS’ or ‘IRLS’ by default we use a weighted least squares approach but ordinary least squares are useful if you don't have enough frames relative to the total number of trials. Iterative reweighted least squares (different weights per frames) can also be used  
_LIMO.design.type_of_analysis_  = ‘Mass-univariate’ 
_LIMO.design.bootstrap_         = 0/1 indicates if bootstrap should be performed or not (by default 0 for group studies)  
_LIMO.design.tfce_              = 0/1 indicates to compute TFCE or not  

_LIMO.Analysis_                 = Time / Frequency / Time-Frequency  

## creation of the design matrix (limo_design_matrix.m)

_LIMO.design.X_               = 2 dimensional matrix that describes the experiments' events  
_LIMO.design.nb_conditions_   = vector that returns the number of conditions per factor e.g. [2 2 2]  
_LIMO.design.nb_interactions_ = vector that returns the number of conditions per interaction e.g. [4 4 4]  
_LIMO.design.nb_continuous_   = scalar that returns the number of continuous variables e.g. [3]  
_LIMO.design.name_            = name of the design  
_LIMO.design.status_          = 'to do'  

## after estimation (limo_eeg(4) / limo_glm.m / limo_glm_boot.m)

_LIMO.design.weights_ = matrix of trial weights  

_LIMO.model_                 = information about the statistics  
_LIMO.model.conditions_df_   = df [effect, error]  
_LIMO.model.interactions_df_ = df [effect, error]  
_LIMO.model.continuous_df_   = df [effect, error]  
_LIMO.design.status_         = 'done'  

# 2nd level analysis using mass univariate approach

## One sample t-test (limo_trimci.m)

Computes a one-sample t-test using 20% trimmed mean and winsorized variance. Once the data are selected the LIMO.mat contains the following information is created  

_LIMO.dir_ = where data are stored  

_LIMO.Level_ = 2  

_LIMO.data.chanlocs_            = channel locations for the cap  
_LIMO.data.neighbouring_matrix_ = neighbourhood matrix  
_LIMO.data.data_                = names of the files to read  
_LIMO.data.data_dir_            = directories of the files to read   
_LIMO.data.sampling_rate_       = taken across all subjects  
_LIMO.data.trim1_               = starting frame (the latest across subjects)  
_LIMO.data.start_               = starting time  
_LIMO.data.trim2_               = ending frame (the earliest across subjects)  
_LIMO.data.end_                 = ending time   

## Two samples t-test (limo_yuen_ttest.m): 

Computes a two-samples t-test based on 20% trimmed mean and winsorized variances across samples. Once the data are selected the LIMO.mat contains the following information is created

_LIMO.dir_ = where is the LIMO.mat and Yr  

_LIMO.Level_ = 2  

_LIMO.data.chanlocs_            = chanel locations from the expected electrode file  
_LIMO.data.neighbouring_matrix_ =  binary matrix of neighbourhood  
_LIMO.data.data_                =  2 sets of cells e.g. {{1x10 cell}  {1x8 cell}} with the full name of the Betas or con files  
_LIMO.data.data_dir_            =  cells with directories of the Betas or con files  
_LIMO.data.sampling_rate_       =  should be the same across subjects  
_LIMO.data.trim1_               =  1st data point to analyze  
_LIMO.data.start_               =  1st data point to analyze in sec  
_LIMO.data.trim2_               =  last data point to analyze  
_LIMO.data.end_                 =  last data point to analyze in sec  

_LIMO.design.bootstrap_ =  nb of bootstrap to perform (0 if none)  
_LIMO.design.tfce_      =  0 or 1  
_LIMO.design.name_      =  'one 'two samples t-test all electrodes'  
_LIMO.design.electrode_ =  [] (or 1value or set of values for optimized electrode analysis)  
_LIMO.design.X_         = []  

## Paired t-test (limo_yuend_ttest.m): 

Computes a paired-samples t-test using 20% trimmed mean and winsorized variance. Once the data are selected the LIMO.mat contains the following information is created

_LIMO.dir_ = where is the LIMO.mat and Yr  

_LIMO.Level_ = 2  

_LIMO.data.chanlocs_            =  chanel locations from the expected electrode file  
_LIMO.data.neighbouring_matrix_ =  binary matrix of neighbourhood  
_LIMO.data.data_                =  cells with the full name of the Betas or con files  
_LIMO.data.data_dir_            =  cells with directories of the Betas or con files  
_LIMO.data.sampling_rate_       =  should be the same across subjects  
_LIMO.data.trim1_               =  1st data point to analyze  
_LIMO.data.start_               =  1st data point to analyze in sec  
_LIMO.data.trim2_               =  last data point to analyze  
_LIMO.data.end_                 =  last data point to analyze in sec  

_LIMO.design.bootstrap_ =  nb of bootstrap to perform (0 if none)  
_LIMO.design.tfce_      =  0 or 1  
_LIMO.design.name_      =  'paired t-test all electrodes'  
_LIMO.design.electrode_ =  [] (or 1value or set of values for optimized electrode analysis)  
_LIMO.design.X_         =  []  

## Regression, ANOVA and ANCOVA analyzes (limo_glm.m): 

This is the same information as for 1st level analysis except that:  
_LIMO.Level_ = 2    

## Repeated measure ANOVA (limo_rep_anova.m): 

Once the selection is done a LIMO.mat file is created with the following information

_LIMO.dir_: where is the LIMO.mat and Yr  

_LIMO.Level_ = 2  

_LIMO.data.chanlocs_            =  chanel locations from the expected electrode file  
_LIMO.data.neighbouring_matrix_ =  binary matrix of neighbourhood  
_LIMO.data.data_                =  cells with the full name of the Betas or con files  
_LIMO.data.data_dir_            =  cells with directories of the Betas or con files  
_LIMO.data.sampling_rate_       =  should be the same across subjects  
_LIMO.data.trim1_               =  1st data point to analyze  
_LIMO.data.start_               =  1st data point to analyze in sec  
_LIMO.data.trim2_               =  last data point to analyze  
_LIMO.data.end_                 =  last data point to analyze in sec  

_LIMO.design.bootstrap_ =  nb of bootstrap to perform (0 if none)  
_LIMO.design.tfce_      =  0 or 1  
_LIMO.design.name_      =  ' Repeated measures ANOVA all electrodes'  
_LIMO.design.electrode_ =  [] (or 1value or set of values for optimized electrode analysis)  
_LIMO.design.X_         =  []  

