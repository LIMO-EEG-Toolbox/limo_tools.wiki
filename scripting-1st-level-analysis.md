# Scripting and batching many subjects (limo_batch)

This is the preferred option, as this calls limo_batch and the psom pipeline engine which captures error and thus avoid crashing even if one subject fails - and output a report.

## Define the model for as many subjects as needed

indicates files to load  
`model.set_files = {'D:\DataSets\Face_repetition\sub-02\eeg\sub-02_proc.set'}; % cell array of subjects`  
`model.cat_files = {'D:\DataSets\Face_repetition\sub-02\eeg\cat_factorial_fake.txt'};`  
`model.cont_files = []; % a cell array of continuous variable or variable files`  

indicates the model parameters  
`model.defaults.type = 'Channels';`  
`model.defaults.analysis = 'Time';`  
`model.defaults.method = 'WLS'; % 'IRLS' 'OLS'`  
`model.defaults.type_of_analysis = 'univariate';`  
`model.defaults.fullfactorial = 1;`  
`model.defaults.zscore = 0;`  
`model.defaults.start = -50; % starting time in ms`  
`model.defaults.end = 600; % ending time in ms`  
`model.defaults.bootstrap = 0;`  
`model.defaults.tfce = 0;`  
`neighbours = load('D:\DataSets\Face_repetition\derivatives\limo_gp_level_chanlocs.mat')`  
`model.defaults.neighbouring_matrix = neighbours.channeighbstructmat;`  

## Run limo_batch.m

`[LIMO_files, procstatus] = limo_batch('model specification',model,[])`

see [limo_batch](https://github.com/LIMO-EEG-Toolbox/limo_tools/blob/master/limo_batch.m) help for details of model parameter options 

# Scripting per subject (making LIMO.mat)

below is an example of code that will run the analysis for one subject, this does the same job as calling limo_batch above but gives you access to lower level functions and can thus be adapted for each subject if neeeded.

`% load EEGLAB data`  
`EEGLIMO                       =  pop_loadset('D:\DataSets\Face_repetition\sub-02\eeg\sub-02_proc.set');`  

`% set fields for data`  
`LIMO.data.data_dir            = 'D:\DataSets\Face_repetition\sub-02\eeg';`  
`LIMO.data.data                = 'sub-02_proc.set';`  
`LIMO.data.chanlocs            = EEGLIMO.chanlocs;`  
`LIMO.data.sampling_rate       = EEGLIMO.srate;`  
`LIMO.data.Cat                 = load('cat_factorial_fake.txt');`  
`LIMO.data.Cont                = [];`  
`LIMO.data.start               = -50;`  
`LIMO.data.trim1               = 476;`  
`LIMO.data.end                 = 600;`  
`LIMO.data.trim2               = 801;`  
`LIMO.data.timevect            = EEGLIMO.times(LIMO.data.trim1:LIMO.data.trim2);`  
    
`% set design`
`LIMO.design.fullfactorial     = 1;`  
`LIMO.design.zscore            = 0;`  
`LIMO.design.method            = 'WLS';`  
`LIMO.design.type_of_analysis  = 'Mass-univariate';`  
`LIMO.design.bootstrap         = 0;`  
`LIMO.design.tfce              = 0;`  
    
`% LIMO stuff `  
`LIMO.Type                     = 'Channels';`  
`LIMO.Level                    = 1;`  
`LIMO.Analysis                 = 'Time';`  
`LIMO.dir                      = 'D:\DataSets\Face_repetition\sub-02\eeg\WLS';`  

`mkdir('D:\DataSets\Face_repetition\sub-02\eeg\WLS')`  
`cd('D:\DataSets\Face_repetition\sub-02\eeg\WLS')`  
`save('D:\DataSets\Face_repetition\sub-02\eeg\WLS\LIMO.mat','LIMO')`  

`% evaluate the design`  
`[LIMO.design.X,LIMO.design.nb_conditions,LIMO.design.nb_interactions,LIMO.design.nb_continuous] = ...`  
    `limo_design_matrix(EEGLIMO.data(:,LIMO.data.trim1:LIMO.data.trim2,:),LIMO,1);`  
`LIMO.design.status = 'to do';`  
`save('D:\DataSets\Face_repetition\sub-02\eeg\WLS\LIMO.mat','LIMO')`  

`% run the GLM`  
`limo_eeg(4)`