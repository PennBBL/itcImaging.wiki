***PAGE IS NOT FINISHED***

NeuroEcPipeline.m is a pipeline for processing EPRIME .txt files and .csv files that contain behavioral ITC, RISK, and LOSS data. This function saves individual .csv files containing choice data for each subject in their respective directories, and it saves 'ITCData.csv', 'RISKData.csv', and 'LOSSData.csv', which contain the entirety of the data processed, in a user specified output directory.

'ITCData.csv', 'RISKData.csv', and 'LOSSData.csv' lists 4 different versions of data:
1. Out of scanner day2 FNDM
2. In scanner FNDM2 (NODRA)
3. GRMPY
4. NEFF
5. PNC

NeuroEcfilenames.txt is a file that lists files that contain data that will be processed in this pipeline. 

There is code that is commented out in the function that can be used to search for specified subject data and save a different version of NeuroEcfilenames.txt before it is loaded, if different data needs to be processed.

Currently, NeuroEcFilenames.txt contains data called from the following directories: /import/monstrum/????/subjects/*/*_*/data/econ/ITC/ITC*.txt , /import/monstrum/fndm2_new/subjects/*_*/behavioral/ITC_combined*.txt , /import/monstrum2/Users/finkelm/ITC/mack/*.csv .

The .csv files containing choice data that are saved in individual subjects folders contain columns of the following data: 'ChooseDelayed, Amt1, Delay1, Amt2, Delay2, RT', where Amt1 and Delay1 always denote immediate values, and Amt2, Delay2, denote delayed values. ChooseDelayed indicates which amount was chosen, 0 for immediate and 1 for delayed. RT is reaction time.

Function directory:
* /import/monstrum/Users/finkelm/ITC/mack/

Example usage:
* ITCDataImporter(dir)

Loads:
* ITCfilenames.txt (list of file names, can be created by function also)

Calls:
* eprimetxttomatlab.m (converts emprime .txt file to cell array containing variables)
* getcsvdata.m (retrieves numerical data 
* getcsvheader.m (retrieves variable names of a .csv file)
* getEprimeDate.m (retrieves date from eprime .txt file)
* ITCanalysis.m (processes data)
* logisticGLMFit.m (processes data)
* getStructVars.m (recursively retrieves variables contained within structures)
* strsplit.m (splits a string along a delimiter)

Outputs:
* Subject choice data in individual subject's folder (.csv)
* * .csv location for versions 1 and 2: same directory as eprime file
* * location for version 4: /import/monstrum/neff/subjects/bblid_scanid/behavioral/itc/
* All imported and processed data (.csv)