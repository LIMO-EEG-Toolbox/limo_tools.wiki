# What is this?

To compute clusters in space, one needs to know the spatial relationship between channels. While in MRI it is obvious which voxels are neighbours with which, in MEEG it is less obvious which channels should be considered neighbours. With a dense array (say 256 electrodes), you may want to associate more channels together than with a sparse array (32 electrodes). 

LIMO EEG, therefore, is using a neighbourhood matrix (a binary matrix that state which channel go together) to sum/integrate values of declared neighbours - reusing here function made in [fieldtrip](http://www.fieldtriptoolbox.org/development/neighbourtemplates)  

# What names and variables?

expected_chanlocs (also called neighbours in fieldtrip and internally)

This file is created on your drive when using the EEGLAB study or building the neighbourhood matrix using the LIMO EEG interface ([limo eeg](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/limo_gui.m) --> [limo tools](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/limo_tools.m) --> create or edit an expected chanloc file).

When you load this file, it itself contains 2 variables: expected_chanlocs and channeighbstructmat. 

## expected_chanlocs 

This is a structure which lists each channel, and for each channel gives the name and location through the fields 'labels', 'X', 'Y' and 'Z'.
Example:
Fields | labels | X | Y | Z
--- | --- | --- | --- |---
1	|	'Fp1'	|	6,60688	|	6,3023	|	-2,94229
2	|	'AF7'	|	4,41106	|	8,71481	|	3,50199
3	|	'AF3'	|	3,2749	|	8,15713	|	5,6958
4	|	'F1'	|	0	|	4,34559	|	9,00826
5	|	'F3'	|	3,07692	|	10,1424	|	1,24235
6	|	'F5'	|	0	|	9,0897	|	5,75876
7	|	'F7'	|	-2,78065	|	3,71493	|	8,68573
8	|	'FT7'	|	0	|	10,3612	|	3,54499
9	|	'FC5'	|	-3,2749	|	8,15713	|	5,6958
10	|	'FC3'	|	-3,07692	|	10,1424	|	1,24235
11	|	'FC1'	|	-4,41106	|	8,71481	|	3,50199
12	|	'C1'	|	-5,09058	|	6,87341	|	4,9832
13	|	'C3'	|	-6,48687	|	6,22527	|	3,23806
14	|	'C5'	|	-6,33176	|	4,74636	|	5,28262
15	|	'T7'	|	-5,43625	|	3,07969	|	7,18905
16	|	'TP7'	|	-4,21856	|	1,09635	|	8,70749
17	|	'CP5'	|	-6,60688	|	6,3023	|	-2,94229
18	|	'CP3'	|	-7,30483	|	4,71143	|	-0,407362
19	|	'CP1'	|	-7,78984	|	3,38858	|	2,77404
20	|	'P1'	|	-6,25466	|	0,325281	|	7,28684
21	|	'P3'	|	-4,46332	|	-1,73406	|	8,86309
22	|	'P5'	|	-7,88241	|	-0,914323	|	5,25116
23	|	'P7'	|	-7,80897	|	1,45945	|	-4,05862
24	|	'P9'	|	-8,33854	|	-2,13039	|	-0,718238
25	|	'PO7'	|	-8,34755	|	-2,62392	|	2,72292
26	|	'PO3'	|	-7,69093	|	-3,43812	|	4,76981
27	|	'O1'	|	-7,48627	|	-5,32762	|	3,13923
28	|	'Iz'	|	-6,65661	|	-5,13103	|	5,65674
29	|	'Oz'	|	-7,51185	|	-4,26886	|	-3,41445
30	|	'POz'	|	-6,88892	|	-6,57047	|	0,059181
31	|	'Pz'	|	-4,69965	|	-6,91953	|	6,12524
32	|	'CPz'	|	-6,169	|	-6,7012	|	-3,30093
33	|	'Fpz'	|	-2,10574	|	-8,39538	|	5,96342
34	|	'Fp2'	|	0	|	-4,98271	|	9,28085
35	|	'AF8'	|	-3,1265	|	-9,82636	|	0,273249
36	|	'AF4'	|	0	|	-8,93816	|	5,35112
37	|	'AFz'	|	0	|	-10,2701	|	0,557018
38	|	'Fz'	|	2,10574	|	-8,39538	|	5,96342
39	|	'F2'	|	3,1265	|	-9,82636	|	0,273249
40	|	'F4'	|	4,69965	|	-6,91953	|	6,12524
41	|	'F6'	|	4,46332	|	-1,73406	|	8,86309
42	|	'F8'	|	6,65661	|	-5,13103	|	5,65674
43	|	'FT8'	|	6,169	|	-6,7012	|	-3,30093
44	|	'FC6'	|	6,88892	|	-6,57047	|	0,059181
45	|	'FC4'	|	7,48627	|	-5,32762	|	3,13923
46	|	'FC2'	|	7,69093	|	-3,43812	|	4,76981
47	|	'FCz'	|	7,51185	|	-4,26886	|	-3,41445
48	|	'Cz'	|	8,34755	|	-2,62392	|	2,72292
49	|	'C2'	|	7,88241	|	-0,914323	|	5,25116
50	|	'C4'	|	6,25466	|	0,325281	|	7,28684
51	|	'C6'	|	4,21856	|	1,09635	|	8,70749
52	|	'T8'	|	8,33854	|	-2,13039	|	-0,718238
53	|	'TP8'	|	5,43625	|	3,07969	|	7,18905
54	|	'CP6'	|	2,78065	|	3,71493	|	8,68573
55	|	'CP4'	|	7,80897	|	1,45945	|	-4,05862
56	|	'CP2'	|	7,78984	|	3,38858	|	2,77404
57	|	'P2'	|	6,33176	|	4,74636	|	5,28262
58	|	'P4'	|	7,30483	|	4,71143	|	-0,407362
59	|	'P6'	|	6,48687	|	6,22527	|	3,23806
60	|	'P8'	|	5,09058	|	6,87341	|	4,9832
61	|	'P10'	|	6,98448	|	5,16419	|	-5,03326
62	|	'PO8'	|	4,27337	|	7,59035	|	-7,45455
63	|	'PO4'	|	-4,27337	|	7,59035	|	-7,45455
64	|	'O2'	|	-6,98448	|	5,16419	|	-5,03326

## channeighbstructmat

This is the binary matrix (1 and 0) use for the clustering. For a 64 electrodes set-up, channeighbstructmat will be a 64x64 matrix with 1 if 2 electrodes are neighbours, 0 otherwise.
The default neighbours can be found in [fieldtrip](https://www.fieldtriptoolbox.org/template/neighbours/) and the conversion to channeighbstructmat can be done using the function template2neighbmat in [this github](https://github.com/LucaLaFisca/LIMO-for-FieldTrip).

# How do I make those?

There is a single function for both subject and group analyses: [limo_expected_chanlocs](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/limo_expected_chanlocs.m)

## For each subject

`[expected_chanlocs, channeighbstructmat] = limo_expected_chanlocs('my_merged_subject_data.set')`

If you want to perform single subject analyses, you will need to bootstrap the data and possibly using spatial-temporal clustering or TFCE. In those cases, you need to define the subject-specific neighbourhood matrix. This is specific to each subject because more often than not, some channels are 'bad'  and these differ for each subject. The result is (or should be) stored in the subject [LIMO.mat file](https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/LIMO-files).

_low level function_
`[neighbours,channeighbstructmat] = limo_get_channeighbstructmat(EEG,neighbourdist)`

### Usage: 
_cd(mysubject);  
load LIMO;  
[~,LIMO.data.neighbouring_matrix]=[limo_expected_chanlocs](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/limo_expected_chanlocs.m)('my_merged_subject_data.set');  
save LIMO LIMO;_

## For the group level analysis

`[expected_chanlocs, channeighbstructmat] = limo_expected_chanlocs('my_list_of_subjects_LIMO_files.txt')`

alternatively, EEGLAB STUDY to LIMO also generates such matrix using the following command line  
`[\~\,\~\,neighbors] = std_prepare_neighbors(STUDY, ALLEEG, 'force', 'on')`

For group-level analysis, we need to define a minimal dataset of electrodes. The [limo_expected_chanlocs](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/limo_expected_chanlocs.m) function allows creating this minimal cap (hardcoded with a minimum of 3 subjects line 35) by loading all LIMO.mat from all the subjects in a study. Note that the function itself only creates those variables that still need to be saved on the drive. You may also want to visualize and edit the channeighbstructmat. This is done using the [LIMO Tools](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/limo_tools.m) interface --> create or edit an expected chanloc file.

### Usage:
_[expected_chanlocs, channeighbstructmat] = [limo_expected_chanlocs](https://github.com/LIMO-EEG-Toolbox/limo_eeg/blob/master/limo_expected_chanlocs.m)('my_list_of_subjects_LIMO_files.txt')  
save('my_gp_level_chanlocs.mat','expected_chanlocs','channeighbstructmat')_  

### Templates:  
You can find some examples from [FieldTrip](http://www.fieldtriptoolbox.org/template/neighbours/)   

### Known issue with windows 8
Somehow win8 and Matlab interact in a strange way, and editing the neighbourhood matrix fails when clicking outside the window to finish to edit ?? 

# Edit the resulting matrix

you can edit this matrix using LIMO Tools see [Editing-group-level-neighbourhood-matrix](https://github.com/LIMO-EEG-Toolbox/limo_eeg/wiki/Editing-group-level-neighbourhood-matrix)