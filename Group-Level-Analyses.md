**SV GLM analyses:**

files are located /import/monstrum/fndm2_new/progs/groupLevelAnalysis

Group Mean:


groupMean is the design file - it’s just 147 rows for each input. no other contrasts included.

groupAssignments.csv is the list of subjects that is read to merge the files

sv_20151120/mergeFiles.sh is the script to run fslmerge and great the input files

sv_20151120/flameo_sv_20151120.sh actually runs the group test

results are in /import/monstrum/fndm2_new/subjects/group_sv_20151120/cope*/GroupMean

Group Contrasts:

I also ran the same test, except comparing the groups using FSL's cell mean 4-factor anova. Will redo in ANTs-R.

groupContrasts is the design file. All other files are the same as above (with the featname changed)

results are in /import/monstrum/fndm2_new/subjects/group_sv_20151120/cope*/GroupContrasts

