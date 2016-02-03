**SV GLM:**

This model looks at the subjective value of each trial. This is a full analysis (prestats and stats), with the event regressor, sv regressor, and missed trial regressor. 

preprocessing must be completed beforehand, and the regressors need to be made. 

scripts should all be labeled with *_sv_20151120

template for the first level feat: /import/monstrum/fndm2_new/progs/ITC/fsf_templates/level1_stats_fndm2_sv_template_20151120.fsf

script to run first level feat: /import/monstrum/fndm2_new/progs/ITC/first_level_featbatch_sv_20151120.sh

each subject output file is: /import/monstrum/fndm2_new/subjects/bblID_scanID/[itc run folder]/stats/sv_level1_20151120.feat



***

**Magnitude and Delay**

This model looks at the magnitude (amount) and delay of the later option as two regressors. The model is set up as event + mag + delay + missedtrials.

preprocessing must be completed beforehand, and the regressors need to be made. 

scripts should all be labeled with *_magdel_20160125

template for the first level feat: /import/monstrum/fndm2_new/progs/ITC/fsf_templates/level1_stats_fndm2_magdel_template_20160125.fsf

script to run first level feat: /import/monstrum/fndm2_new/progs/ITC/first_level_featbatch_magdel_20160125.sh

each subject output file is: /import/monstrum/fndm2_new/subjects/bblID_scanID/[itc run folder]/stats/magdel_level1_20160125.feat

