In this section all macros that are loaded when running `0_Load-Macros.sas` are explained in detail and their code is given. This may help you to understand the process of data extraction and editing. For advanced users this allows for altering the macros, if needed. 

# The %drive Macro


This macro is based on [http://support.sas.com/kb/45/805.html](http://support.sas.com/kb/45/805.html) and was slightly modified so that it runs an `%include` statement. It is used in the `%createbase` macro and runs all existing code in a folder that is specified earlier through a `%let` statement.

Depends on: 
```SAS
%let dincl = C:\path\to-your\D-file-codes;
%let hincl = C:\path\to-your\H-file-codes;
%let pincl = C:\path\to-your\P-file-codes;
%let rincl = C:\path\to-your\R-file-codes;
```

Used in:  `%createbase` (automatically)

Call with: `%drive(dir,ext)` where dir = directory and ext = file extension

Examples: `%drive(&hincl,sas)` as used in %createbase
`%drive("C:\path\to-a-folder\with-codes",sas)` normal use


Code:

```SAS
%macro drive(dir,ext);
  %local filrf rc did memcnt name f;

  %let rc=%sysfunc(filename(filrf,&dir));
  %let did=%sysfunc(dopen(&filrf));

  %if &did eq 0 %then %do;
   %put Directory &dir cannot be open or does not exist;
   %return;
  %end;

   %do f = 1 %to %sysfunc(dnum(&did));

     %let name=%qsysfunc(dread(&did,&f));
      %if %qupcase(%qscan(&name,-1,.)) = %upcase(&ext) %then %do;
/*changed here*/  %include "&dir\&name";
      %end;
      %else %if %qscan(&name,2,.) = %then %do;
        %drive(&dir\%unquote(&name),&ext)
      %end;

   %end; 

  %let rc=%sysfunc(dclose(&did));
  %let rc=%sysfunc(filename(filrf)); 

%mend drive; 
```

In the commented line (`/*changed here*/`) the original code was changed from a `%put` statement to an `%include`statement. The details of this code are explained by the comments in the original code. 
