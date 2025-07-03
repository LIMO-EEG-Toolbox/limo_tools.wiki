General Structure

Root files: Most MATLAB analysis scripts live directly in the repository root. They implement key algorithms (e.g., GLM fitting, bootstrapping, plotting) and provide GUIs.

Directories:

help/ – HTML help pages and figures supporting GUI documentation.

limo_cluster_functions/ – Cluster-related routines and wrappers around FieldTrip functions; see comments in README.m for details.

external/ – Bundled dependencies such as color maps, apcluster.m, and the PSOM pipeline system (see PSOM’s own README).

deprecated/ – Older import GUIs retained for reference.

Key Components

Entry point: limo_eeg.m is the master function that manages GUIs, importing data, building the design matrix, and launching analyses. The start-up section prints licensing info and links to contributors and citation guidelines.

Design matrix creation: limo_design_matrix.m builds experiment design matrices and initializes data containers on disk. Its header explains input arguments such as categorical/continuous variables and z-scoring options.

Model fitting: limo_glm.m runs the univariate GLM, supporting OLS/WLS/IRLS methods over time, frequency, or both. Extensive comments describe inputs and outputs, highlighting weights and data reshaping steps for time–frequency analyses.

Multivariate analysis: limo_mglm.m handles MANOVA/MANCOVA and computes discriminability metrics across electrodes.

Bootstrapping: limo_glm_boot.m creates null distributions via resampling and handles WLS/IRLS weight schemes.
Additional helper limo_glm_null.m generates null-data matrices when breaking the link between design and observations.

Cluster tests and TFCE: limo_tfce.m implements threshold-free cluster enhancement for 1D–3D data with references to key papers.

Weights inspection: limo_check_weight.m investigates per-trial weights to assess bias and outliers in WLS/IRLS analyses.

Documentation and Help

The repository’s README provides installation guidance, recommending EEGLAB and adding key subfolders to MATLAB’s path and links to a wiki and tutorial for further documentation. It also references a tutorial dataset and describes how to contribute via pull requests to the HotFixes branch.

Citation information is summarized in CITATION.cff, which lists the toolbox version and primary author information.

The toolbox includes help files under help/, accessible from GUIs for interactive guidance.

Licensing

Source code in license_limo_meeg.txt confirms the toolbox is released under the MIT license. Some bundled functions (e.g., FieldTrip-based cluster routines) remain GPL, as noted in limo_cluster_functions/README.m.

Start-up messages in limo_eeg.m remind users that the program comes with no warranty and is free software under specified conditions.

Pointers for Further Learning

Workflow – Examine limo_batch.m for automated single-subject and group analysis pipelines using PSOM. Understanding PSOM’s configuration files will help when scaling analyses.

Data Structures – Review generated files listed in limo_design_matrix.m comments (e.g., Yr.mat, Betas.mat) to learn how results are stored and accessed during later steps.

Cluster Methods – Study limo_cluster_functions and TFCE implementations to grasp how spatial/temporal clusters are detected, particularly the integration with FieldTrip functions.

Examples and Tutorials – Work through the tutorial dataset referenced in the README to see a full analysis in practice, then explore advanced features such as robust weighting (limo_check_weight.m) and multivariate analyses (limo_mglm.m).