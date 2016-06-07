**behavioral data**

*data preparation*

(/import/monstrum/fndm2_new/progs/behavioral/) All the behavioral data should be located in the [subject folder]/behavioral. Some folders might have all the neuroec data, so there is an 'itc' folder as well. I ran /import/monstrum/fndm2_new/progs/behavioral/combine_ITC_runs_fndm.sh, which concatenates all the text files into one combined file, so that matlab will be able to read this single file and extract the data. This data should be located in /import/monstrum/fndm2_new/subjects/[BBLID_SCANID]/behavioral/ITC_combined_[SCANID]--.txt.

*ITC analysis*

/import/monstrum/fndm2_new/progs/behavioral/neuroITC.m is the wrapper which reads through all subject folders to extract the data from the combined files, and then analyze each subject using the script ITCanalysis.m and logisticGLMFit.m. This wrapper generates two files, analyzeddata.mat and neuroecentiredata.mat. analyzeddata.mat contains all the final analyzed data and is a bit cleaner than the neuroecentiredata.mat.

ITCanalysis.m does the actual logistic fit of the hyperbolic function, and calculates the k value, percent Now, and RT. There is some preparation for this that also happens in the neuroITC.m script. This script further calls on logisticGLMFit.m, which applies a much simpler logistic function to get a measure of how engaged subjects were in the task. It applies a simpler function [B + B1*Amt(now) + B2*Amt(later) + B3*Delay(later) + B4*Amt(now)^2 + B5*Amt(later)^2 + B6*Delay(later)^2] to get r2; if r2<.3, then we assume that they are responding erratically/not engaged in the task. This is the same principle as the paper with Linda Yu and Arthur Lee. 


*QA of behavioral data*

I plan to simplify this so that there are fewer scripts to run.

Next I ran /import/monstrum/fndm2_new/progs/behavioral/deletedtrials.m to also calculate how many trials were missed and therefore removed.  Finally, /import/monstrum/fndm2_new/progs/behavioral/eligibility_fndm2.m goes through the data and determines who is eligible and produces both eligible_fndm2.mat and eligible_fndm2.csv files, which lists the scanID, bblID, k-value, eligible runs, and total eligible runs for every eligible subject. It also generates a finalized summary of the behavioral data, completeddata.mat. This script relies on analyzeddata.mat, combined_epiQA10.xls (for the movement data), and Wolf_Satt_all_study_diagnosis_2015-11-17.xls (for group assignment). The .xls and .csv files are located in /import/monstrum/fndm2_new/subjectBehavioralData/

path to final eligible list:
/import/monstrum/fndm2_new/progs/behavioral/eligible_fndm2.mat

path to final behavioral analyses:
/import/monstrum/fndm2_new/progs/behavioral/completeddata.mat 