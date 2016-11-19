# 1st level analysis using mass univariate approach

In the subject analysis folder, the data, parameters and results are saved

### LIMO.mat
The structure that contains all the information related to the data and the model
see https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/LIMO-files

### Yr.mat
the EEG single trial data reorganized to fit X, that is grouped by conditions if Cat ~=0
dimension [channels x frames x trials]

### Yhat.mat
the predicted data
dimension [channels x frames x trials]

### Beta.mat
the beta values (parameter estimates)
dimension [channels x frames x number of parameters in the model (columns of X)]

### Res.mat
the residuals (non modelled) data
dimension [channels x frames x trials]

### R2.mat
the model fit statistic, i.e. percentage of variance explained
dimension [channels x frames x R2/F/p values]

### Condition_effect_X
refers to a factor effect in categorical designs
dimension [channels x frames x F/p values)

### Interaction_effect_X
refers to an interaction between factors
dimension [channels x frames x F/p values)

### Covariate_effect_X
refers to the effect of a continuous regressor
dimension [channels x frames x F/p values).

### semi_partial_coef_X.mat
refers to the semi-partial coefficient of a factor (defined by LIMO.design.nb_conditions) or a covariate (defined in LIMO.design.nb_continuous)
dimension [channels x frames x R2/F/p values]. 

### con_X.mat
refers to a t contrast
dimension [channels x frames x cB/standard error/df/t/p values]

### ess_X.mat
refers to a F contrast
dimension [channels x frames x cB/standard error/df/t/p values].

---------------------------------------------------------------------------------------------------------------------------
_if bootstrap is selected at import, in the newly created H0 subfolder we have similar files computed under H0 with n bootstrap (by default 800):_

### boot_table
the resampling table used
dimension [number of trials x number of bootstraps]

### H0_Betas
dimension [channels x frames x number of parameters in the model (columns of X) x number of bootstraps]

### H0_R2
dimension: [channels x frames x R2/F/p values x number of bootstraps]

### H0_Condition_effect_X
dimension [channels x frames x F/p values x number of bootstraps]

### H0_Interaction_effect_X
dimension [channels x frames x F/p values x number of bootstraps]

### H0_Covariate_effect_X
dimension [channels x frames x F/p values x number of bootstraps]

### H0_semi_partial_coef_X.mat
dimension [channels x frames x R2/F/p values x number of bootstraps]. 

### H0_con_X.mat
dimension [channels x frames x cB/t/p values x number of bootstraps].  

### H0_ess_X.mat
dimension [channels x frames x cB/F/p values x number of bootstraps]. 

---------------------------------------------------------------------------------------------------------------------------
_if tfce is selected at import, we have similar files as above but computed with tfce:_

### tfce_R2
dimension: [channels x frames]

### tfce_Condition_effect_X
dimension [channels x frames]

### tfce_Interaction_effect_X
dimension [channels x frames]

### tfce_Covariate_effect_X
dimension [channels x frames]

### tfce_semi_partial_coef_X.mat
dimension [channels x frames]. 

### tfce_con_X.mat
dimension [channels x frames].  

### tfce_ess_X.mat
dimension [channels x frames]. 

In the H0 subfolder, the tfce score maps under H0 

### tfce_H0_R2
dimension [channels x frames x number of bootstraps]

### tfce_H0_Condition_effect_X
dimension [channels x frames x number of bootstraps]

### tfce_H0_Interaction_effect_X
dimension [channels x frames x number of bootstraps]

### tfce_H0_Covariate_effect_X
dimension [channels x frames x number of bootstraps]

### tfce_H0_semi_partial_coef_X.mat
dimension [channels x frames x number of bootstraps]. 

### tfce_H0_con_X.mat
dimension [channels x frames x number of bootstraps].  

### tfce_H0_ess_X.mat
dimension [channels x frames x number of bootstraps]. 

# 2nd level analysis using mass univariate approach

### LIMO.mat
The structure that contains all the information related to the data and the model
see https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/LIMO-files

## One sample t-test 
### one_sample_ttest_parameter_X.mat
returns the trimmed mean parameter values and associated statistics (dimensions electrodes x frames x 5). The last dimension codes mean values, standard error, degrees of freedom, t and p.  

### H0_one_sample_ttest_parameter_X.mat
this file constrains the T and p values obtained under H0 for each bootstrap (dimensions electrodes x frames x 2 x nboot)  

### tfce_one_sample_ttest_parameter_X.mat
tfce scores of the t-test (dimensions electrodes x frames)

###H0_tfce_one_sample_ttest_parameter_X.mat
tfce scores of the –test under H0 (dimensions electrodes x frames x nboot)

## Paired t-test 

## Two samples t-test 

## Regression analysis 

## ANOVA/ANCOVA

## repeated measure ANOVA


