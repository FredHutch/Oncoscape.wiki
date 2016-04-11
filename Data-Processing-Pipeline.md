# Data Source
* Oncoscape visualizes de-identified Clinical Data and matching Molecular Data from both Public Data Sets [TCGA](https://tcga-data.nci.nih.gov/tcga/) and Private Data Sets based on user's granted privilege. 
For information about user privilege, please send an email to contact@oncoscape.org.
 
# Clinical Data Curation and Processing
TCGA Data Sets & Private Data Sets
### Phase I - to parse in the raw files
1. Create a local [Clinical File Reference Table](https://github.com/FredHutch/Oncoscape/blob/TCGAPipelineRefactoring/dataPackages/scripts/TCGA_Reference_Filenames_gh.txt)
2. Use our manually curated [Drug Reference Table](https://github.com/FredHutch/Oncoscape/blob/TCGAPipelineRefactoring/dataPackages/scripts/drug_names_10272015.txt) and [Radiation Name Reference Table](https://github.com/FredHutch/Oncoscape/blob/TCGAPipelineRefactoring/dataPackages/scripts/rad_ref_02232016.txt)
3. Define data types and factors as well as a list of values that will be re-defined as NA.
4. We abstract the information from TCGA clinical-related tables into 11 featured objects including:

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

### Phase II - Filter and Process
5. Load the objects, which are the previously parsed raw tables
6. Set date fields in relevant feature so they are relative to Jan 1st of the diagnosis year
7. Save the product of this phase as an R data object

# Molecular Data Curation and Processing
Molecular Data includes DNA mutation, Copy Number Variation (CNV), RNA Expression, Methylation, and Protein level.