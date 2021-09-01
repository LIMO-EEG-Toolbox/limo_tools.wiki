The example taken is from [Wakeman and Henson (2015)](https://www.nature.com/articles/sdata20151) - these are the data we process during the EEGLAB workshop and in the [tutorial](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki). In short, it's a 3*3 design for famous, unfamiliar, scrambled faces (factor 1) seen the 1st time, or repeated immediately or later (2nd factor). 

# 1st level analysis

For each subject, always go for a factorial design with all your conditions - that is here 9 conditions for 3*3 design. This is conceptually the same as computing 9 averages from which, across subjects, we compute the repeated measure ANOVA.

# 2nd level analysis

## One repeated factor 

Let's do a simple 1-factor design, comparing famous, unfamiliar, and scrambled faces. At the 1st level, we created contrasts pooling repetition levels (either via the LIMOEEG batch or EEGLAB study design). 

### Making the design

the GUI asks a series of questions
_How many independent groups?_: here 1 (we have 1 group)
_Enter repeated factors_: here 3 (we indicate 1 factor of 3 levels)
_con or beta_: for this data we use con

### Results

Rep_ANOVA_Factor_1.mat contains all the F and p values. This can be seen using the image all result button.

## Two factors

For this dataset, the true design is 2 factors: familiarity and repetition

### Making the design

the GUI asks a series of questions
_How many independent groups?_: here 1 (we have 1 group)
_Enter repeated factors_: here [3 3] (we indicate 2 factors, each with 3 levels)
_con or betas_: for this data we use betas

when selecting Betas, it will ask which one to use, making reference to the 1st level design matrix (ie which condition is which and in which order, you got to know that - EEGLAB study design also have this info on display).

### Results

Rep_ANOVA_Factor_1.mat is the familiarity effect, Rep_ANOVA_Factor_2.mat is the repetition effect and Rep_ANOVA_Factor_3.mat is the interaction. This information is availbale in LIMO.design.effects.

## More factors

The only limit to the number of factors is your number of subjects, as long as you have more subjects than the total number of cells (product of factor levels) then LIMOEEG can compute it.

# A note on computations and the design matrix

## The statistical test
The ANOVA uses a Hotelling T procedure. This is inherently a multivariate procedure since we have multiple observations (Y). The advantage of this procedure is that it accounts for the covariance between measures and thus does not need adjustment for sphericity.

## Computations
When there are more than 2 measures, there is no need to test all combinations. For instance, a factor with 3 levels A, B, C can be tested with a contrast F [1 -1 0; 1 0 -1]. This means that while this is useful to do an 'image all' in the results to see where there is an effect, the plots are pretty useless (you can still do it though). The best is to use LIMOEEG to use the 'basic stats': make a central tendency (e.g. mean of betas/con) per condition and visualize them to show the results, along with the data (e.g. mean of data).

## The design matrix
The design matrix shows only the total number of cells, ie a design with 6 measures or the 2*3 look exactly the same. This is because the data are organized in cells and pooled according to the factors.

# Group * repeated measures

If you have more than one group, all of the above applies. LIMO MEEG will also compute the group effect and all the interaction group by factors.

