**behavioral data**

*data preparation*

(/import/monstrum/fndm2_new/progs/behavioral/) All the behavioral data should be located in the [subject folder]/behavioral. Some folders might have all the neuroec data, so there is an 'itc' folder as well. I ran /import/monstrum/fndm2_new/progs/behavioral/combine_ITC_runs_fndm.sh, which concatenates all the text files into one combined file, so that matlab will be able to read this single file and extract the data. This data should be located in /import/monstrum/fndm2_new/subjects/[BBLID_SCANID]/behavioral/ITC_combined_[SCANID]--.txt.

*ITC analysis*

/import/monstrum/fndm2_new/progs/behavioral/neuroITC.m is the wrapper which reads through all subject folders to extract the data from the combined files, and then analyze each subject using the script ITCanalysis.m and logisticGLMFit.m. This wrapper generates two files, analyzeddata.mat and neuroecentiredata.mat. analyzeddata.mat contains all the final analyzed data and is a bit cleaner than the neuroecentiredata.mat.

ITCanalysis.m does the actual logistic fit of the hyperbolic function, and calculates the k value, percent Now, and RT. There is some preparation for this that also happens in the neuroITC.m script. This script further calls on logisticGLMFitAug16.m, which applies a much simpler logistic function to get a measure of how engaged subjects were in the task. It applies a simpler function [B + B1*Amt(later) + B2*Delay(later) + B3*Amt(later)*Delay + B4*Amt(later)^2 + B4*Delay(later)^2] to get McFadden's r2 and Tjur's D; if Tjur's D<.2, then we assume that they are responding erratically/not engaged in the task. Amt now is left out because it is linear with the intercept (all options were $20 now). This is the same principle as the paper with Linda Yu and Arthur Lee. 


*QA of behavioral data*

Finally, /import/monstrum/fndm2_new/progs/behavioral/eligibility_fndm2.m goes through the data and determines who is eligible and produces both eligible_fndm2.mat and eligible_fndm2.csv files, which lists the scanID, bblID, k-value, eligible runs, and total eligible runs for every eligible subject. Eligibility requirements are summarized in the sample selection and QA procedures wiki page. It also generates a finalized summary of the behavioral data, in matlab form (completeddata.mat) and .csv form (fndm2_behavioral_data.csv). This script relies on analyzeddata.mat, and bk220_5-25-16-nophi_edit.xls (for group assignment and input for all factors we're interested in). The .xls and .csv files are located in /import/monstrum/fndm2_new/subjectBehavioralData/

bk220_5-25-16-nophi_edit.xls (for group assignment) - contains all of the various measures we want. I added a column (groups) which simplifies the group assignments across the two different studies. The primary diagnosis is also still there, if it needs to be adjusted.

path to final eligible list:
/import/monstrum/fndm2_new/progs/behavioral/eligible_fndm2.mat or import/monstrum/fndm2_new/subjectBehavioralData/eligible_fndm2.csv

path to final behavioral analyses:
/import/monstrum/fndm2_new/progs/behavioral/completeddata.mat or /import/monstrum/fndm2_new/subjectBehavioralData/fndm2_behavioral_data.csv (saved from the matlab script)

*behavioral analyses*

I also used R to do some simple analyses on the behavioral data. That script is called behavioral_analyses.R, and calls on /import/monstrum/fndm2_new/subjectBehavioralData/fndm2_behavioral_data.csv.