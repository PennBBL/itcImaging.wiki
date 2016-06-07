**behavioral**

(/import/monstrum/fndm2_new/progs/behavioral/) I moved all the itc text files into the [subject ID]/behavioral folder (in NODRA there is an 'itc' subfolder). I ran /import/monstrum/fndm2_new/progs/behavioral/combine_ITC_runs_fndm.sh, which concatenates all the text files into one combined file.

/import/monstrum/fndm2_new/progs/behavioral/neuroITC.m reads through all subject folders to extract the data from the combined files. This generates two files, analyzeddata.mat and neuroecentiredata.mat. analyzeddata.mat is a bit cleaner than the neuroecentiredata.mat. This script relies on ITCanalysis.m to actually run the logistic function.

Next I ran /import/monstrum/fndm2_new/progs/behavioral/deletedtrials.m to also calculate how many trials were missed and therefore removed. Finally, /import/monstrum/fndm2_new/progs/behavioral/eligibility_fndm2.m goes through the data and determines who is eligible and produces both eligible_fndm2.mat and eligible_fndm2.csv files, which lists the scanID, bblID, k-value, eligible runs, and total eligible runs for every eligible subject. It also generates a finalized summary of the behavioral data, completeddata.mat. This script relies on analyzeddata.mat, combined_epiQA10.xls (for the movement data), and Wolf_Satt_all_study_diagnosis_2015-11-17.xls (for group assignment). The .xls and .csv files are located in /import/monstrum/fndm2_new/subjectBehavioralData/

path to final eligible list:
/import/monstrum/fndm2_new/progs/behavioral/eligible_fndm2.mat

path to final behavioral analyses:
/import/monstrum/fndm2_new/progs/behavioral/completeddata.mat 