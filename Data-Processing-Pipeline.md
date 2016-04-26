# Data Source
Oncoscape visualizes de-identified Clinical Data and matching Molecular Data from both Public Data Sets [TCGA](https://tcga-data.nci.nih.gov/tcga/) and Private Data Sets based on user's granted privilege. 
For information about user privilege, please send an email to contact@oncoscape.org.
 
# Clinical Data Curation and Processing
TCGA Data Sets & Private Data Sets

### Phase I - Data Cleaning

#### Goal 
* Parse in the TCGA clinical data. 
* Select the fields that will be utilized in the downstream process
* Cast the fields into the proper classes
  
#### Required Files
* JSONEnumerations.json
* colNames_Enumerations.json
* tcga.filename.manifest.txt
* tcga.import.R

#### Walk Through
cd to the root and run [tcga.import.R](https://github.com/FredHutch/Oncoscape/blob/TCGAPipelineRefactoring/dataPackages/scripts/tcga.import.R)
- Load all the libraries, functions and supporting documents
- Run os.data.batch() to process multiple TCGA files defined in [tcga.filename.manifest.txt](https://github.com/FredHutch/Oncoscape/blob/TCGAPipelineRefactoring/dataPackages/scripts/tcga.filename.manifest.txt)
            
os.data.batch() takes in two parameters: the [os.data.batch.inputFile](https://github.com/FredHutch/Oncoscape/blob/TCGAPipelineRefactoring/dataPackages/scripts/tcga.filename.manifest.txt), which is the 
meta data for the raw file structure and the output directory.
Within the **os.data.batch()** function:

*Step 1:* for each raw file type, run **os.data.load()** across the disease types

*Step 2:* **os.table.mappings** is an R list object, which carries the potential useful fields that will be utilized by downstream process for each raw file type. The intersect fields between the possible (from the raw data file) and the useful (hardcoded in this function) fields will be captured and parsed using function **os.data.load()**. During loading, the raw values of each field will be cast to the designated classes. Meanwhile, the field name will be updated too. Then function **os.data.save()** will be called to the Phase I product.

*[os.tcga.column.enumerations.json](https://github.com/FredHutch/Oncoscape/blob/TCGAPipelineRefactoring/dataPackages/scripts/os.tcga.column.enumerations.json)* records all the raw data field names, the updated names after Phase I process and the classes each fields are cast to.

*[os.tcga.field.enumerations.json](https://github.com/FredHutch/Oncoscape/blob/TCGAPipelineRefactoring/dataPackages/scripts/os.tcga.field.enumerations.json)* records all the raw values that could be mapped and the standardized values after mapping within each class. The Map() function in [tcga.import.R](https://github.com/FredHutch/Oncoscape/blob/TCGAPipelineRefactoring/dataPackages/scripts/tcga.import.R) script will automatically generate Oncoscape classes.
![Data Pipeline Phase I](https://cloud.githubusercontent.com/assets/1596638/14803570/8da3bbac-0b0f-11e6-8046-0782033379bc.png)    
### Phase II - Filter and Process
We abstract the information from TCGA clinical-related tables into 11 featured objects including:

   * **DOB** - Date of Birth includes DOB, race, gender, and ethnicity
   * **DIAGNOSIS** - Date of diagnosis and tissue source
   * **DRUG** - Chemotherapy drug agents, usage time span, dose, etc.
   * **RAD** - Radiation usage time span, dose, etc.
   * **STATUS** - The most recent known vital status of the patient and the tumor status
   * **ENCOUNTER** - The patient's functional performance information, etc.
   * **PROGRESSION** - Disease progression records
   * **PROCEDURE** - Procedures performed on the patient
   * **PATHOLOGY** - Staging information, histological diagnosis, grade, etc.
   * **ABSENT** - Absent status of Chemotherapy, Radiation on certain dates
   * **TESTS** - Including any possible tests such as MRI, CT Scan, PSA, Genetic Tests, etc.

# Molecular Data Curation and Processing
Molecular Data includes DNA mutation, Copy Number Variation (CNV), RNA Expression, Methylation, and Protein level.