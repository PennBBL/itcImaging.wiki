NeuroEcPipeline.m is a pipeline for processing EPRIME .txt files and .csv files that contain behavioral ITC, RISK, and LOSS data. This function saves individual .csv files containing choice data for each subject in their respective directories, and it saves 'ITCData.csv', 'RISKData.csv', and 'LOSSData.csv', which contain the each subject's processed data in a user specified output directory.

'ITCData.csv', 'RISKData.csv', and 'LOSSData.csv' lists 4 different versions of data using the following key:
1. Out of scanner day2 FNDM
2. In scanner FNDM2 (NODRA)
3. GRMPY
4. NEFF
5. PNC

NeuroEcfilenames.txt is a file that lists files that contain data that will be processed in this pipeline.  There is code that is commented out in the function that can be used to search for subject data from specified folders and create the file NeuroEcfilenames.txt, which is loaded and processed by the pipeline.

The .csv files containing choice data that are saved in individual subjects folders. When .csv files containing choice data are processed (as is the case with PNC), subject choice data is saved in the directory dir that is specified as the input of the function.

Function directory:
* /import/monstrum/Users/finkelm/ITC/mack/

Example usage:
* NeuroEcPipeline(outputdir)

Loads:
* NeuroEcfilenames.txt (list of file names, can be created by function also)

Calls:
* eprimetxttomatlab.m (converts emprime .txt file to cell array containing variables)
* getIDs.m (gets scanid and bblid from eprime file)
* getEprimeDate (gets date of scan from eprime file)
* getcsvdata.m (retrieves numerical data 
* getcsvheader.m (retrieves variable names of a .csv file)
* getEprimeDate.m (retrieves date from eprime .txt file)
* ITCanalysis.m (processes ITC data)
* KableLab_RISK_EU (processes RISK data)
* LossAnalysis (processes LOSS data)
* logisticGLMFitAug16.m (processes all data)
* getStructVars.m (recursively retrieves variables contained within structures)
* strsplit.m (splits a string along a delimiter)

Outputs:
* Subject choice data in individual subject's folder (.csv)
* * .csv location for versions 1 and 2: same directory as eprime file
* * location for version NEFF data: /import/monstrum/neff/subjects/bblid_scanid/behavioral/
* * location for PNC data = (dir)/subjects/bblid_scanid/behavioral/
* All imported and processed data (.csv in directory dir)