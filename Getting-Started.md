# Code Execution Outline

## Required Input
1. the raw csv files of EU-SILC UDB longitudinal data plus the respective SAS codes to  import them into SAS. 

**OR**

2. the sas7bdat files of EU-SILC UDB longitudinal data.

## Steps
1. Run `0_Load-Macros.sas`

2. Open `1_Application.sas` 

3. Edit the line `%let silcpath = C:\path\to-your\library-folder;` to your desired directory.

4. If you want your output file to contain only specific countries, edit the line `%let clist='AT', 'BE',..., 'UK';` to only include your desired countries.

5. Option (1): 
If you have the raw csv files of EU-SILC UDB longitudinal data and codes that import them into SAS, edit the following lines which point to your import SAS codes:

`%let dincl = C:\path\to-your\D-file-codes;`

`%let hincl = C:\path\to-your\H-file-codes;`

`%let pincl = C:\path\to-your\P-file-codes;`

`%let rincl = C:\path\to-your\R-file-codes;`

> Note that the import codes must be split according to the four EU-SILC file types (D, H, P and R). An example of a typical import code provided by Eurostat is found in the Appendix. Make sure that the codes themselves produce the correctly named datasets (e.g. dfile7, rfile10, pfile13, etc.) and point to the appropriate file directory.

**OR**

5. Option (2): 
If you have existing SAS files of the EU-SILC UDB longitudinal data, edit the following lines which point to your files:

`libname dfiles "C:\path\to-your\d-file-data";`

`libname hfiles "C:\path\to-your\h-file-data";`

`libname pfiles "C:\path\to-your\p-file-data";`

`libname rfiles "C:\path\to-your\r-file-data";`

Make sure that the files are named correctly (e.g. hfile6, dfile10, rfile11, etc.). You have to use different folders for the four different file types.

> Note: You have to decide on one of the two options (1) or (2). You can either delete the other option or comment it out using `/* code */`.

6. Choose your desired parameters for the %createdata macro. The parameters are:

`yr_from=` type in the release year (minus 2000) of the earliest longitudinal data you want to use. The default value is `6`. (Note: The release year is the final survey year of longitudinal data, so 6 means that observations are available from 2003, 2004, 2005 and 2006).

`yr_to=` type in the release year (minus 2000) of the latest longitudinal data you want to use. The default value is `15`. If you do not want to pool data over several longitudinal data releases, but use just one release, then yr_from and yr_to are the same.

`fileoption=` is either `1` or `2`. Default = `1`. Depends if you have the raw csv files or sas7bdat files (see Option (1) or (2) in the previous point).

`countries=` is either `(&clist)` or `all`. The first one has to be in brackets. The default value is `all`.

`vars=` is a list of analytical variables you want to be included in the output file. Simply type in all the variables separated by a space. If you do not specify analytical variables, the code will still execute, but the output file cannot be used for differential mortality analyses.

For information on EU-SILC variables and UDB restrictions, see Klotz & Göllner (2017).

Example: A typical macro call could be: `%createdata(yr_from=6, yr_to=15, fileoption=1, countries=(&clist), vars=HY020 PH010)`

7. Declare the point of measurement of your analytical variables (the ones specified by the `%createdata` macro in the `vars=`  parameter) in the `%infos` macro. 
You can choose either measurement at the first interview (the baseline) or the last interview. Since some variables are not available when the respondent dies, one usually specifies the first interview. 
Example: A typical macro call would be: `%infos(firstvars=PH010 HY020)`

8. Save your modified code under a new name.

9. Run the modified code.
 
## Remarks on the SAS Log

The error message `ERROR: The variable r: in the DROP, KEEP or RENAME list has never been referenced.` is given when your specified analytical variables do not contain any variable from the R file. The same applies for the other file types. Usually analytical variables are from the H and/or P file, so error messages for D and R are normal and do not affect the output in a negative way.

Other messages you might encounter are:

`NOTE: Invalid data for PE040 in line 82357 83-85.`

This can happen when importing the data from the raw csv files. Mostly this happens because an invalid or missing value is being imported. These data entries will be filled with missing values.

`NOTE: Invalid argument to function YRDIF(-12008,.,'act/act') at line 17 column 138.`

This happens in the calculation of time at risk (variable “Verweildauer”) if one of the input date values is missing. There is no fix for this, since the data is simply missing. The cases will be deleted later.

# Output File Structure
In the output file, each line corresponds to a distinct person who was between 16 and 79 years old at the time of the first interview. It contains the following variables:

* **PS_ID** = Personal ID, a newly constructed personal identifying variable
* **Country** = The ISO 3166 code, meaning two letter abbreviation of a country
* **Year_Survey** = the year of the first interview
* **Sex** = the sex of the person
* **Dat_Survey** = the date of the first interview 
* **Dat_birth** = the date of birth 
* **Dat_Death** = the date of death, mostly missing
* **Dat_Cens** = the date of censoring, leaving the sample without dying
* **dt_exit** = date of exit, either Dat_Cens or Dat_Death
* **age** = the age at the time of first survey
* **Verweildauer**= the time at risk or follow-up time in years (i.e., the time span between Dat_Survey and dt_exit)
* **Died**= the vital status of a person (event indicator): 0 = alive, 1 = died
* Plus the analytical variables which were specified in the `%createdata` macro.

> Note: In your output file, the order of variables may be different. All date variables and their derivations have the midpoints of quarters assumed, since precise day and month information is usually not included in the UDB.

The output file is a sas7bdat file plus a csv file generated by the proc export command at the end of the code. If you want to save the output file in another format, you may either apply proc export in SAS or import the SAS or the csv file in your desired software.

# Output File Screenshot

Four exemplary lines of a typical output file are given below. The analytical variable specified here was HY020, the total disposable household income in euros.

// screenshot will follow soon //

> Note: In your output file, the order of variables may be different. Depending on your SAS specifications, it may also happen that variables are labelled differently, or use a different decimal sign (eg. comma instead of a point).

Such an output file can then be used for differential mortality analyses. A popular model class for such analyses is Proportional Hazards Regression. The files labelled `2_Analysis_in_ABC.xyz` contain exemplary codes to run a Cox regression in SAS, SPSS and R. 
