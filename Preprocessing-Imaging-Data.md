This  information is subject to change once the data is transferred over to a new system. As of 6/10/16, this is how the data has been processed.

*T1 processing*

The structural scan is processed first. The scripts are located in /import/monstrum/fndm2_new/progs/T1. If subjects have all dicoms present, t1_sequence2nifti_loop.sh (which calls on t1_sequence2nifti.sh) runs dicom2nifti to create the nifti structural image. Some of the upgrades to the system have already done this step using t03d, so this will not get to every subject and that's okay.

Second, struct_proc_loop_20150731.sh (and struct_proc_20150731.sh) should loop through all the subjects to apply bet (getting [scanid]_t1_brain.nii) and mico. This has a couple of steps to make sure it checks for the various folder naming conventions in the different studies. /import/monstrum/fndm2_new/subjects/[subject folder]/[mprage folder]/nifti/. 

*dico*

Dico applies the b0 maps to the functional images. The scripts are located in /import/monstrum/fndm2_new/progs/dico. b0_calc_loop_fndm2_20140819.sh creates the b0map subfolder in each subject's folder, and creates the various necessary files (rspmap, mag1brain, and b0mask) using Mark Elliot's script dico_b0calc_v3.sh. After that has been run, dicom_to_nifti_with_dico_loop_fndm2_20140819.sh (and dicom_to_nifti_with_dico_fndm2_20140819.sh) apply the b0 images to the functional images. This script should check the different naming conventions for the folders. It also now has an alternate step in which if the folder only has an example dicom (instead of all the dicoms) it will run apply dico that way on the functional nifti file instead. This script uses Mark Elliot's script dico_correct_v2.sh. Sometimes it seems to get bogged down running dico and quits, so you might need to run it a few times. The output ends up in /import/monstrum/fndm2_new/subjects/[subject folder]/[series folder]/nifti/. 

*Prestats*

Prestats needs to be run first so that we can get the motion stats to apply during QA of the scans. The scripts are located in /import/monstrum/fndm2_new/progs/prestats. This uses the [scanid]_[series]_dico.nii.gz file, so dico must be completed first. Prestats can be run using prestats_featbatch_fndm2_20140826.sh, which calls on prestats_design_fndm2_20140826.fsf. This creates a folder in each functional scan, located here: /import/monstrum/fndm2_new/subjects/[subject folder]/prestats.feat/.

*coregistration*

Coregistration can be run after prestats or after the first-level analyses for the GLMs. The scripts are located in /import/monstrum/fndm2_new/progs/coregistration. bbr_coreg_loop_fndm2_20140917.sh (and bbr_coreg_fndm2_20140917.sh) will look for whichever folder you want and apply coregistration for each run to get ep2struct.nii.gz to register each functional image to the structural image.  
 