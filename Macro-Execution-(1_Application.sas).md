In this section all the commands of the `1_Application.sas` code are explained. After you ran the `0_Load Macros.sas` code you can open the `1_Application.sas` code and start making changes where they are needed. Following is a step by step explanation of each statement. 

```SAS
option compress=yes;
```

This option should be enabled to reduce computational time. It does not change the data itself in any way. 

```SAS
%let silcpath = C:\path\to-your\library-folder;
libname eusilc "&silcpath";
```

Here you need to specify the folder of your library. Do not change anything except the value of silcpath (written in italics). The library called eusilc is referred in all the macro codes when permanent saves are being made. The saves are usually at the end of a macro, this way you stay flexible in using the code. Be aware that the macros always save the files with the same name. If multiple runs of the macros are needed (for experimental purposes or else), different folders (eg. values of silcpath) are necessary. Alternatively, if only one macro will be re-run differently, one can simply rename this specific output file to prevent overwriting. 

```SAS
%let clist='AT', 'BE', 'BG', 'CY', 'CZ', 'EE', 'EL', 'ES', 'FI', 'FR', 'GR', 'HR', 'HU', 'IT', 'LT', 'LU', 'LV', 'MT', 'NL', 'NO', 'PL', 'PT', 'RO', 'SE', 'SI', 'SK', 'UK';
```

This macro variable contains the country list of all the countries part of EU-SILC UDB (at the time of writing this manual). If only a subset of those countries is needed, this list has to be changed accordingly. Note, if you are interested in Greece, be sure to have both “GR” and “EL” in your list! (After all macros ran, Greece will be labelled “GR”.)

```SAS
%let list=d h p r;
```

This is an essential macro variable which is needed to loop over all four file types. No change needed.
The next statements refer to the options of the first macro.

For fileoption=1 use this:

```SAS
%let dincl = C:\path\to-your\D-file-codes;
%let hincl = C:\path\to-your\H-file-codes;
%let pincl = C:\path\to-your\P-file-codes;
%let rincl = C:\path\to-your\R-file-codes;
```

If you have stored a code which will create the UDB files for you, you have to specify the folders here. You have to have a different folder for every file type, otherwise the code will fail! 

For fileoption=2 use this:

```SAS
libname dfiles "C:\path\to-your\d-file-data";
libname hfiles "C:\path\to-your\h-file-data";
libname pfiles "C:\path\to-your\p-file-data";
libname rfiles "C:\path\to-your\r-file-data";
```

If you have the UDB data already ready to use in SAS, specify the paths to the files here. Again, you have to have different folders for different file types. The names of the files have to be in line with the following naming convention: [file type letter] + “file” + [year of the release – 2000]. This means files are named dfile8, hfile9, pfile10 or rfile11 for instance. No subfolders can be present!

Following are the macro executions with exemplary parameters.

```SAS
%createdata(yr_from=6, yr_to=15, fileoption=1, countries=(&clist), vars=hy020 PH020)
```

Here you have an example where all options are present. You would not need to specify the first three, since they are their default value. The options set the starting year (yr_from), the last year (yr_to), if your files are created from a code or already present as sas7bdat files (fileoption), which countries you want to include (countries) and which analytical variables you want to include (vars). The years are given by subtracting 2000 from their release year, e.g. yr_from=8, yr_to=12 for the releases 2008, 2009, 2010, 2011, 2012. This in turn means your observed years will be from 2005 to 2012. The file option is either 1 or 2, nothing else. The countries should be selected either via the country list specified prior (&clist) or by using all. The analytical variables are simply separated by a blank delimiter and do not have to follow any specific order. Of course they must be real EU-SILC variables, found in the document “Methodological Guidelines and Description of EUSILC Target Variables. DocSILC065” (on CIRCABC).

```SAS
%mergefiles
```

Requires no input and simply will merge the files from the previous macro. First it merges the household files h and d into households, then it merges the person files p and r into persons. It creates a new ID variable for all persons. Creates an intermediate dataset for the %hhdeathfix macro, and then merges the households and persons files into the eusilc.merge_all_work file.

```SAS
%hhdeathfix
```

Requires no input and will correctly fix the issues if a whole household dies where multiple persons lived.

```SAS
%dataproc 
``` 

Requires no input and will calculate the various date variables that you need to calculate the time at risk variable later on. Furthermore, it does some housekeeping on the data.

```SAS
%infos(firstvars=PH020 HY020)
```

All of the analytical variables which you specified in the %createdata macro as vars= need to be referenced here. Usually, you simply copy all of them into the firstvars= variable. You can also use the lastvars= variable if you want them extracted at the end of the observational period, but be aware that some variables are not filled for deceased persons (eg. HY020, the household income).

```SAS
%dataproc2
```

Requires no input. Creates the time at risk variable (“Verweildauer”) and calculates the age of the respondent where it was not filled prior. Furthermore, housekeeping is done to arrive at our final dataset. 
The final dataset is called “SILC_full.sas7bdat” and is a SAS data file. The last command will save a csv file of this dataset. 

```SAS
proc export data=eusilc.silc_full
  dbms=csv 
  outfile="&silcpath.\silc_full.csv" 
  replace;
run;
```

> Note that the date variables will be saved exactly as they are displayed, e.g.: 22/02/1980. Keep this in mind when importing the csv file into a statistical program. 

# Results
Your final output contains information on the following variables:
o	PS_ID = Personal ID, a newly constructed identifying variable
o	Country = The ISO 3166 code, meaning two letter abbreviation of a country
o	Year_Survey = the year of the first interview
o	Sex = the sex of the person
All following date variables have the midpoints of quarters assumed, since precise day and month information is (usually) not included in the UDB.
o	Dat_Survey = the date of the first interview 
o	Dat_birth = the date of birth 
o	Dat_Death = the date of death, mostly missing
o	Dat_Cens = the date of censoring, leaving the sample without dying
o	dt_exit = date of exit, either the Dat_Cens or Dat_Death value
o	age = the age at the time of first survey
o	Verweildauer = the “time at risk” or time inside the sample (German term for it)
o	Died = the death status of a person (event indicator), 0 = alive / 1 = died
o	Plus the analytical variables of your choosing.
The output file will be a sas7bdat file plus a csv file generated by the proc export command at the end of the code. Of course you can save the file in any other desired output format. The SAS commands to do this are quite straight forward. Simply read up on the proc export command in the SAS Help and Documentation or any online resource.
