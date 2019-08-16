# scripting for LIMO.mat

below is an example of code that will run the analysis for a subject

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