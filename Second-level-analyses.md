**SV GLM**

single subject script is here:
/import/monstrum/fndm2_new/progs/ITC/dramms_reg_apply_and_level2_fe_sv_20151120.sh

and here is the loop:
/import/monstrum/fndm2_new/progs/ITC/sv_level2_loop_20151120.sh

The loop reads in the list of eligible runs (/import/monstrum/fndm2_new/subjectBehavioralData/fndm2_eligible_runs.csv) so only the correct runs are included. Level 2 output goes into the subject's folder, for example: /import/monstrum/fndm2_new/subjects/[bblid_scanid]/level2_fe_sv_20151120

Each cope file is for one contrast. cope1 = event; cope2 = SV

coregistration and first level analyses need to be run before this step can be completed.

coregistration can be found here:
/import/monstrum/fndm2_new/progs/coregistration/bbr_coreg_fndm2_sv_20151202.sh	

with this loop (can be edited to loop through any of the lists):
/import/monstrum/fndm2_new/progs/coregistration/bbr_coreg_loop_fndm2_20140917.sh

**Mag + Delay GLM **

**SV GLM**

single subject script is here:
/import/monstrum/fndm2_new/progs/ITC/dramms_reg_apply_and_level2_fe_magdel_20160125.sh

and here is the loop:
/import/monstrum/fndm2_new/progs/ITC/magdel_level2_loop_20160125.sh

The loop reads in the list of eligible runs (/import/monstrum/fndm2_new/subjectBehavioralData/fndm2_eligible_runs.csv) so only the correct runs are included. Level 2 output goes into the subject's folder, for example: /import/monstrum/fndm2_new/subjects/[bblid_scanid]/level2_fe_magdel_20160125

Each cope file is for one contrast. cope1 = event; cope2 = mag; cope3 = delay

coregistration and first level analyses need to be run before this step can be completed.