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


# The %createdata Macro

This macro is the first one that you will execute. It pools all the longitudinal data of the release years that you specify and stores them into the eusilc library. It then creates four new permanent files containing a limited set of variables, thus decreasing the file sizes. Overall, this macro requires specification of five parameters from you (“Options”). Depending on your system and the parameters you specify, it can be quite memory and time intensive.
If you work with the raw .csv-files of the longitudinal UDB data and the codes to import them into SAS, then you have to choose `fileoption=1`. Be aware that the created SAS files have to follow the naming convention mentioned in the Preparation section (e.g., dfile9, rfile12, etc.). If you have the longitudinal UDB data already stored as .sas7bdat-files, then you have to choose fileoption=2. In this case the files also have to follow the naming convention mentioned in the Preparation section (e.g., dfile9, rfile12, etc.). Either option requires you to specify locations where this data is stored and a different location has to be specified for each of the four file types. 

Options:

`yr_from=` the release year (minus 2000) of the earliest longitudinal data you use. The default value is 6 (i.e., release year 2006)

`yr_to=` the release year (minus 2000) of the latest longitudinal data you use. The default value is 15.
fileoption= either 1 or 2. Default = 1.

`countries=` either (&clist) or all. The first one has to be in brackets! The default value is all.

`vars=` a list of analytical variables which you want to include in your data extraction. 
Several analytical variables have to be separated by a blank; the order of variables is not important. Variables which are extracted by default by the code, such as sex and year of birth, should not be specified in here. 

> Default variables are: **DB010 DB020 DB030 DB110 HB010 HB020 HB030 HB050 HB060 PB010 PB020 PB030 PB100 PB110 RB010 RB020 RB030 RB040 RB070 RB080 RB090 RB110 RB140 RB150 RX010**
> 
> Do **not** specify them as `vars=` !

Depends on: 

If fileoption=1 then:
```SAS
%let dincl = C:\path\to-your\D-file-codes;
%let hincl = C:\path\to-your\H-file-codes;
%let pincl = C:\path\to-your\P-file-codes;
%let rincl = C:\path\to-your\R-file-codes;
```

If fileoption=2 then:
```SAS
libname dfiles "C:\path\to-your\d-file-data";
libname hfiles "C:\path\to-your\h-file-data";
libname pfiles "C:\path\to-your\p-file-data";
libname rfiles "C:\path\to-your\r-file-data";
```

If `countries=(&clist)` then:
`%let clist='AT', 'BE';` (an exemplary specification for Austria and Belgium; be aware that you need two codes ‘EL’ and ‘GR’ for Greece, which are later merged into “GR”)

And the `%drive` macro.

Examples: 
`%createdata()` to use all default options.

`%createdata(yr_to=10, vars = HY020)` to use the longitudinal data from release year 2006 to 2010 and to include target variable HY020 in your data extraction.

`%createdata(yr_from=9, fileoption=2)` to use the longitudinal data from release year 2009 to 2015 for all countries and to use the already existing sas files.

`%createdata(yr_from=6, yr_to=10, fileoption=2, countries=(&clist))` to use the longitudinal data from release year 2009 to 2015, to use the already existing sas files, and to limit data extraction to a pre-specified list of countries.

Code:
```SAS
%macro createdata(yr_from=5, yr_to=15, fileoption=1, countries=all, vars=);

%local n i;

%global dvars hvars pvars rvars;

%global luyr;
%let luyr = %eval(&yr_to - &yr_from + 4); 

%let n = %sysfunc(countw(&list));
%do i=1 %to &n;
	%let file = %scan(&list,&i);

filename zdat temp;
proc stream outfile=zdat prescol; begin
&vars
;;;;

data vars;
infile zdat;
input &vars;
run;

proc contents data=vars (keep=&file.:) out=&file.var (keep=name) noprint;
run;

	data &file.var;
	set &file.var;
	name=upcase(name);
	run;

	proc sql noprint;
	select distinct name into :&file.vars separated by ' ' from 	&file.var order by name;
	quit;

/* if files have to be created */
	%if &fileoption=1 %then %do;
		
		%drive(&&&file.incl,sas)

		data &file.full;
		set %do num=&yr_from %to &yr_to;
			&file.file&num (in=&file.&num.) 
			%end; ;
				%do num=&yr_from %to &yr_to;
				if &file.&num then &file._release = &num ; 
				%end; 
		%if &countries = all %then ; 
		%else where &file.b020 in &countries.; ;

		%if &file=d  %then %do;
	keep DB010 DB020 DB030 DB110 d_release &dvars;
		%end; 
		%else %if &file=h %then %do;
	keep HB010 HB020 HB030 HB050 HB060 h_release &hvars;
		%end;
		%else %if &file=p %then %do;	
	keep PB010 PB020 PB030 PB100 PB110 p_release &pvars;
		%end;
		%else %if &file=r %then %do;
keep RB010 RB020 RB030 RB040 RB070 RB080 RB090 RB110 RB140   RB150 RX010 r_release &rvars;
		%end;
		run;

		data &file.full_re;
		set &file.full;
		if &file.b020 = 'EL' then &file.b020 = 'GR';
		run;

		proc sql;
		create table &file.full_s as
		select *
		from &file.full_re
		group by &file.b020, &file.b030, &file.b010
		having &file._release = max(&file._release);
		quit;


		data eusilc.&file._base;
		set &file.full_s;

%if &file=d  %then %do;
		rename DB010=Year_Survey DB020=Country DB030=HH_ID ;
%end; 
	%else %if &file=h %then %do;
		rename HB010=Year_Survey HB020=Country HB030=HH_ID ;
	%end;
	%else %if &file=p %then %do;	
		rename PB010=Year_Survey PB020=Country PB030=PS_ID ;
	%end;
	%else %if &file=r %then %do;
		rename RB010=Year_Survey RB020=Country RB030=PS_ID RB040=HH_ID ;
	%end;
		run;

		proc datasets lib=work nolist kill; 
		quit; 
		run; 
	%end;

/*if files are already created */
	%else %if &fileoption=2 %then %do;

		data &file.full;
		set %do num=&yr_from %to &yr_to;
			&file.files.&file.file&num (in=&file.&num.)
			%end; ;
				%do num=&yr_from %to &yr_to;
				if &file.&num then &file._release = &num ; 
				%end;
		%if &countries = all %then ;
		%else where &file.b020 in &countries.; ;

	%if &file=d  %then %do;
		keep DB010 DB020 DB030 DB110 d_release &dvars;
	%end; 
	%else %if &file=h %then %do;
		keep HB010 HB020 HB030 HB050 HB060 h_release &hvars;
	%end;
	%else %if &file=p %then %do;	
		keep PB010 PB020 PB030 PB100 PB110 p_release &pvars;
	%end;
	%else %if &file=r %then %do;
keep RB010 RB020 RB030 RB040 RB070 RB080 RB090 RB110 RB140  RB150 RX010 r_release &rvars;
	%end;
		run;

		data &file.full_re;
		set &file.full;
		if &file.b020 = 'EL' then &file.b020 = 'GR';
		run;

		proc sql;
		create table &file.full_s as
		select *
		from &file.full_re
		group by &file.b020 &file.b030 &file.b010
		having &file._release = max(&file._release);
		quit;


		data eusilc.&file._base;
		set &file.full_s;

%if &file=d  %then %do;
		rename DB010=Year_Survey DB020=Country DB030=HH_ID ;
%end; 
	%else %if &file=h %then %do;
		rename HB010=Year_Survey HB020=Country HB030=HH_ID ;
	%end;
	%else %if &file=p %then %do;	
		rename PB010=Year_Survey PB020=Country PB030=PS_ID ;
	%end;
	%else %if &file=r %then %do;
		rename RB010=Year_Survey RB020=Country RB030=PS_ID RB040=HH_ID ;
	%end;
		run;

		proc datasets lib=work nolist kill; 
		quit; 
		run; 
	%end;

%end;

%mend createdata;
```

In the beginning you see the macro variable `&list` in use. From this macro variable the macro variable `&file` is created, which is in the first iteration `d`, then `h`, then `p`and finally `r`. This way all four file types are created one after the other. The SQL part makes sure that you use the most recent data release of every line.

**Important**: If you do not specify at least one analytical variable of each file type (d, h, p and r) in your `vars=` statement, then errors will be put in the log file when running the code. These errors are not fatal to the code. Read the “Remarks on the SAS Log” in the Code Execution Outline for more details.

Depending on which fileoption you chose either the top half or the lower half of the code is executed. Both codes end with a `proc datasets lib=work nolist kill; quit; run;` command, so you should close any other SAS session while running. 


# The %mergefiles Macro

This is the first macro that requires no input from you. It is a simple series of data and proc steps which creates the merged data file with information from all four file types. 

Options: none

Depends on: all previous macros and statements.

Example: `%mergefiles`

Code:

```SAS
%macro mergefiles();

proc sort data=eusilc.d_base;
by Country HH_ID Year_Survey;
run;

proc sort data=eusilc.h_base;
by Country HH_ID Year_Survey;
run;

data households;
merge eusilc.h_base eusilc.d_base (in=inD);
if inD;
run;

proc sort data=eusilc.r_base;
by Country PS_ID Year_Survey;
run;

proc sort data=eusilc.p_base;
by Country PS_ID Year_Survey;
run;

data persons;
merge eusilc.p_base eusilc.r_base (in=inR);
if inR;
run;

/* fix reassigned IDs */

proc sort data=persons out=persons_sort (rename=(PS_ID=old_PS_ID));
	by Country PS_ID rb090 rb080 rb070 HH_ID Year_Survey;
	run;

	data persons_newID ;
	set persons_sort;
	by Country old_PS_ID rb090 rb080 rb070 HH_ID Year_Survey;
	  	if first.rb070 then PS_ID+1;
	run;

/* end */

proc sort data=households;
by Country HH_ID Year_Survey;
run;

	data eusilc.household_deaths;
	set households;
	where db110 = 5;
	keep country hh_id year_survey;
	run;

proc sort data=persons_newID;
by Country HH_ID Year_Survey;
run;

data eusilc.merge_all_work;
merge households persons_newID;
by Country HH_ID Year_Survey;
run;

%mend mergefiles;
```

First it merges the household files h and d, and then it merges the person files p and r. Before it merges those two files, it creates a new variable that contains a sequence number for all persons. This has to be done for two reasons.
First, there are countries which reassign their personal IDs. Second, in the 2015 release of EU-SILC, there is a harmonization between the ID variables of the cross-sectional and the longitudinal component. The macro also creates a data file containing only the cases where the entire household died, which is used in the next macro. In the end it creates the fully merged file called merge_all_work in the eusilc library.
