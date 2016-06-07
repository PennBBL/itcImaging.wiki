**behavioral data**

*prep of data*

(/import/monstrum/fndm2_new/progs/behavioral/) All the behavioral data should be located in the [subject folder]/behavioral. Some folders might have all the neuroec data, so there is an 'itc' folder as well. I ran /import/monstrum/fndm2_new/progs/behavioral/combine_ITC_runs_fndm.sh, which concatenates all the text files into one combined file, so that matlab will be able to read this single file and extract the data. This data should be located in /import/monstrum/fndm2_new/subjects/[BBLID_SCANID]/behavioral/ITC_combined_[SCANID]--.txt.

*ITC analysis*

/import/monstrum/fndm2_new/progs/behavioral/neuroITC.m reads through all subject folders to extract the data from the combined files. This generates two files, analyzeddata.mat and neuroecentiredata.mat. analyzeddata.mat is a bit cleaner than the neuroecentiredata.mat. This script relies on ITCanalysis.m to actually run the logistic function.

Next I ran /import/monstrum/fndm2_new/progs/behavioral/deletedtrials.m to also calculate how many trials were missed and therefore removed. Finally, /import/monstrum/fndm2_new/progs/behavioral/eligibility_fndm2.m goes through the data and determines who is eligible and produces both eligible_fndm2.mat and eligible_fndm2.csv files, which lists the scanID, bblID, k-value, eligible runs, and total eligible runs for every eligible subject. It also generates a finalized summary of the behavioral data, completeddata.mat. This script relies on analyzeddata.mat, combined_epiQA10.xls (for the movement data), and Wolf_Satt_all_study_diagnosis_2015-11-17.xls (for group assignment). The .xls and .csv files are located in /import/monstrum/fndm2_new/subjectBehavioralData/

path to final eligible list:
/import/monstrum/fndm2_new/progs/behavioral/eligible_fndm2.mat

path to final behavioral analyses:
/import/monstrum/fndm2_new/progs/behavioral/completeddata.mat 