# Aim of the SAS Code

This code is used to pool multiple releases of EU-SILC UDB longitudinal data and process it to obtain a file where each line of data corresponds to a distinct person. A time–at–risk variable (named by the German word “Verweildauer”) and vital status information (survived or died) is calculated for every person. By default, the output file contains some variables required for differential mortality analyses, such as sex or age at baseline. Besides, you can specify analytical variables by which you want to analyse mortality differences, such as educational level or occupational class. The output file is ready to be used for differential mortality analyses. For example, Cox’s Proportional Hazards regression models (Kleinbaum & Klein, 2005) may be estimated.

# Preparation

Since this code is written in SAS there are two initial situations you can be in regarding the UDB input data: 

1. You have the raw longitudinal csv files per file type (D, H, R and P) per release year. 
2. You already have the sas7bdat files per file type (D, H, R and P) per release year. 

> Note that the files have to include all countries. If your files are split by country as well, then you have to merge them together first before applying this code successfully. 

***

## 1. csv files:
If you have the raw csv files, normally Eurostat will provide you with SAS codes to load those files correctly. An example is given in the Appendix. Normally, the first two lines of code are something like this data `WORK.DFILE; infile "C:\some\path\d12.csv"`. You have to change this to data `WORK.DFILE12; infile "C:\your\path\d12.csv"`. The digit(s) you have to append to the file name are [release year minus 2000]. So if you load the 2012 release of the D file, then the generated SAS file has to be named `DFILE12`, and if you load the 2006 release of the R file, then the generated SAS file has to be named `RFILE6`.

> Notes:
> * You have to change every SAS file name and path to the csv file!
> * SAS is case-insensitive, so RFILE6 is the same as rfile6, Rfile6, etc.
> * The specification of the WORK library (working directory) may be omitted, for this is the default library in SAS. 


## 2. sas7bdat files:
If you have the sas7bdat files already rename them like in option (1). The naming convention is [letter of the file type] + “file” + [release year minus 2000]. So if you have the D file of the 2012 release, then the file has to be named `DFILE12.sas7bdat` (again, uppercase or lowercase does not matter). Other examples would be: `rfile6.sas7bdat`, `PFILE9.sas7bdat`, `Hfile10.sas7bdat`, and so on. This has to be done for every file.


The folder structure is the same for the csv data loading codes (1) and the sas7bdat files (2). You have to have four different folders according to the file type. This means, one folder for all the D files, one for all the H files, one for all the R files and one for all the P files. Each folder contains either all the codes to load the csv files (1) or the sas7bdat files (2). 


When you have prepared the files accordingly, then you can run the `0_Load-Macros.sas` code, which requires no input from you. Next you can open the `1_Application.sas` code and edit it to your needs. After you altered the `1_Application.sas` code to you needs and ran it successfully, the final output file `SILC_full` is created. This file can then be used for analytical purposes. 
To give you some ideas on possible analytical models see the section on Exemplary Analysis Code (2_Analysis_in_ABC.xyz). The code for a simple Cox proportional hazards regression model in SAS, SPSS and R is provided in the `2_Analysis_in_ABC.xyz` files.
