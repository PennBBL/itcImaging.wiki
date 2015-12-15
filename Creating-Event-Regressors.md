[Would describe briefly how you did this-- code should be in repo and paths to code used on filesystem]

This is done through a matlab script, /import/monstrum/fndm2_new/progs/ITC
matlabvaneregressor.m, which reads the /import/monstrum/fndm2_new/progs/behavioral/
eligible_fndm2.mat list and only creates regressors for eligible runs. This calls on the file /import/monstrum/fndm2_new/progs/ITC/fndm2_createregressor.m to generate each set of regressors.

Currently, it creates 7 regressors for each run for each subject (in their behavioral folder - /import/monstrum/fndm2_new/subjects/[bblid_scanid]/behavioral). Each deletes the first 6 volumes/2 trials/18 seconds. Additionally, if a subject missed a trial it was deleted from all regressors except the 'missed' regressor:

SUBID_itc_RUN_reg_event.txt - list of when each trial began

SUBID_itc_RUN_reg_amt.txt - varies by the amount of the later option

SUBID_itc_RUN_reg_del.txt - varies by the delay of the later option

SUBID_itc_RUN_reg_sv.txt - varies by the subjective value of the later option (subject-specific and based on k)

SUBID_itc_RUN_reg_choice.txt - 1 if they chose the later option, 0 if they chose the now option

SUBID_itc_RUN_reg_chosenval.txt - varies by the subjective value of which ever option they selected (subject-specific and based on k)

SUBID_itc_RUN_reg_defsvdiff.txt- varies by the difference of subjective values between options (subject-specific and based on k)

SUBID_itc_RUN_reg_missed.txt - 1 if they missed the trial

