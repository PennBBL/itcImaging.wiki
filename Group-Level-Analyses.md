scripts are located in /import/monstrum/fndm2_new/progs/groupLevelAnalysis

output is located in /import/monstrum/fndm2_new/groupAnalyses

all analyses include age+sex+motion as covariates.

You will need to make sure a few files exist before you can run any of these (which should hopefully exist but you may need to remake them). These are located in /import/monstrum/fndm2_new/subjectBehavioralData:
- fnmd2_behavioral_data.csv -- I copied and pasted from the matlab output completeddata.mat from the eligibility script.
- fndm2_data_measures.rds -- this is the behavioral data turned into rds format from R. This can be done in the script behavioral_analyses.R
- fndm2_img_list.csv -- this is just a list of the location of all the copes and varcopes for each GLM variable of interest

**ROI**

This analysis gets the general response to the variables of interest (subjective value, magnitude, delay, and the event regressor). The only input is the cope file, without any additional variables in the model. 

this analysis script is located here: /import/monstrum/fndm2_new/progs/groupLevelAnalysis/Group_ROI_analyses.R

this script loops through the four main variables (SV, magnitude, delay, and event). 

output is located here: /import/monstrum/fndm2_new/groupAnalyses/voxelwiseResults/n177_cope.[model]_eligible/[model]_mean/

thresholdingROI.sh applies easy_thresh as a loop to each of the images. These limits are on the the zstat, not the pvalue, as a way to get a more concentrated image of the important regions of interest to get overall dimensional response in these areas.

The labels in the visreg file (clsVis_fndm2_fxn_ROI.R) may need to be updated to the newer analysis - the limit has been changed to zstat=8 for sv and delay. 

**Dimensional**

Dimensional analyses refer to any of the continuous variables we are interested in. These include MAP (anhedonia - higher is more anhedonia); BDI (depression - higher is more depressed); BAI (anxiety - higher is more anxiety?); BSS (sensation-seeking - higher is more sensation-seeking?); log K (discounting - higher is more impatient). This script also replaces any missing variable data with the vector mean.

each model is organized as (intercept) + variable + age + sex + motion

this analysis script is located here: /import/monstrum/fndm2_new/progs/groupLevelAnalysis/Group_analyses_dimension.R

this script loops through the three main variables (SV, magnitude, and delay) and each of the dimensional variables. 

output is located here: /import/monstrum/fndm2_new/groupAnalyses/voxelwiseResults/n177_cope.[model]_eligible/[variable]_age_sex_motion

thresholdingDimension.sh applies easy_thresh as a loop

**Dimensional with Group**

This includes the same variables for the dimensional model, but now includes covariates for each group.

each model is organized as (intercept) + BPD + MDD + CR + PSY + variable + age + sex + motion
 (normal control is left out to avoid rank-deficiency) 

this analysis script is located here: /import/monstrum/fndm2_new/progs/groupLevelAnalysis/Group_analyses.R

this script loops through the three main variables (SV, magnitude, and delay) and each of the dimensional variables. 

output is located here: "/import/monstrum/fndm2_new/groupAnalyses/voxelwiseResults/n177_cope.[model]_ eligible/group_ [variable]_age_sex_motion"

thresholdingGroup.sh applies easy_thresh as a loop

**Group**

I also ran the  group model as an ANOVA at each voxel using ANTsR. 
The analysis script is located here: /import/monstrum/fndm2_new/progs/groupLevelAnalysis/groupANOVA.R

outupt is located here: "/import/monstrum/fndm2_new/groupAnalyses/voxelwiseResults/n177_cope.[model]_ eligible/ANOVA/group_age_sex_motion"

and thresholdingANOVA.sh first uses fslmaths "ptoz" to transform the p-value to a zstat file, then applies easy_thresh to get significant clusters. 

**Analysis** 

clsVis_fndm2.R uses visreg to get specific statistics on each of the above results for each resulting significant cluster, and outputs a PDF plot of the group means. clsVis_fndm2_SV_roi.R was an attempt to apply the bartra ROI masks to the data, although I did not get very far, so it will need some editing. clsVis_example.R was just what I based these scripts off of. 

'behavioral_analyses.R' also does the behavioral comparisons of the groups and generates the graphs of interest.