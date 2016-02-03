[would summarize your google doc here from how you got to final sample-- key things
1) all criteria regarding inclusion exclusion
2) documentation of any idiosyncratic cases
3) code for generating the final sample and applying the QA criteria-- should be in repo and would put full path on filesystem here in wiki
4) path to final subject list


**Behavioral Exclusion Criteria:**

R2<0.30

Participants chose >99% now/later, unless RT & difficulty correlation is greater than -.165 (one-tailed p value >.05) based on 100 trials 

for each run mean relative motion is <.30

for each run the participant answered 90% of trials (45 trials)

participants must have at least 2 eligible runs

**Excluded prior to behavioral processing:**

15428_5734 (squeezed the call bell every run but #2); 17797_8708 (didn't finish scan); 18161_8817 (didn't finish scan); 18271_9168 (didn't finish scan); 16661_6716 (pilot subject); 16668_5662 (malingering during interview);

**Excluded participant statistics:**

R2 was too low: 9

All now or later and low correlation between difficulty and RT: 8

Not enough eligible runs: 15

  - Missed too many trials: 10

  - Movement: 5

Did not complete study: 5

Total excluded: 37

Total included: 146 (NC=51; BPD=39; MDD=15; CR=9; PSY=32)

***

**behavioral**

(/import/monstrum/fndm2_new/progs/behavioral/) I moved all the itc text files into the [subject ID]/behavioral folder (in NODRA there is an 'itc' subfolder). I ran /import/monstrum/fndm2_new/progs/behavioral/combine_ITC_runs_fndm.sh, which concatenates all the text files into one combined file.

/import/monstrum/fndm2_new/progs/behavioral/neuroITC.m reads through all subject folders to extract the data from the combined files. This generates two files, analyzeddata.mat and neuroecentiredata.mat. analyzeddata.mat is a bit cleaner than the neuroecentiredata.mat. This script relies on ITCanalysis.m to actually run the logistic function.

Next I ran /import/monstrum/fndm2_new/progs/behavioral/deletedtrials.m to also calculate how many trials were missed and therefore removed. Finally, /import/monstrum/fndm2_new/progs/behavioral/eligibility_fndm2.m goes through the data and determines who is eligible and produces both eligible_fndm2.mat and eligible_fndm2.csv files, which lists the scanID, bblID, k-value, eligible runs, and total eligible runs for every eligible subject. It also generates a finalized summary of the behavioral data, completeddata.mat. This script relies on analyzeddata.mat, combined_epiQA10.xls (for the movement data), and Wolf_Satt_all_study_diagnosis_2015-11-17.xls (for group assignment). The .xls and .csv files are located in /import/monstrum/fndm2_new/subjectBehavioralData/

path to final eligible list:
/import/monstrum/fndm2_new/progs/behavioral/eligible_fndm2.mat

path to final behavioral analyses:
/import/monstrum/fndm2_new/progs/behavioral/completeddata.mat 