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
by Country HH_ID Year_Survey;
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
by Country PS_ID Year_Survey;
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
First, there are countries which reassign their personal IDs. Second, in the 2015 release of EU-SILC, there is a harmonization between the ID variables of the cross-sectional and the longitudinal component. The macro also creates a data file containing only the cases where the entire household died, which is used in the next macro. In the end it creates the fully merged file called `merge_all_work` in the eusilc library.

# The %hhdeathfix Macro

This macro is needed to correctly assign the vital status to a person when the entire household died. It requires no input from the user.

Options: none

Depends on: all previous macros and statements.

Example: `%hhdeathfix`

Code:

```SAS
%macro hhdeathfix();

/* first fix the deaths where an entire household dies */
	data household_deaths_IDs;
set eusilc.household_deaths (rename = (year_survey = year_died));
	by country hh_id;
	year_survey = year_died - 1;
	if first.hh_id;	
	run;

/* create a dataset for re-merging */
proc sort data = eusilc.merge_all_work out = household_deaths_info;
	by country hh_id year_survey ps_id;
	run;

/* merge the two datasets */
/* adds the information of the year before */
	data hh_to_replace;
	merge	household_deaths_info
		household_deaths_IDs (in = inD);
	by country hh_id year_survey;
	if inD;
	run;

/* select persons with ID and that are current household members */
/* this is from the year before the household dies */
	data hh_to_replace;
	set hh_to_replace;
	where ps_id ne . and rb110 in (1 2 3 4);
	year_survey + 1;
	db110 = 5;
	run;

/* sort */
	proc sort data = hh_to_replace;
	by Country HH_ID PS_ID Year_Survey;
	run;

	proc sort data = eusilc.merge_all_work;
	by Country HH_ID PS_ID Year_Survey;
	run;


/* now use the created data to replace the cases where the entire household dies */
	data eusilc.merge_all_work_mod;
	merge	eusilc.merge_all_work (where = (db110 ne 5))
		hh_to_replace;
	by Country HH_ID PS_ID Year_Survey;
	run;

%mend hhdeathfix;
```

This macro creates an intermediate dataset containing information from the year before the household died, and adds this information to the persons residing in the household. 

# The %dataproc Macro

This macro also requires no input from the user. This macro deals with the various restriction of the EU-SILC UDB (compared to the original data), creates date variables and assigns a conclusive vital status indicator (`Died`) by merging the information of `DB110` and `RB110`.

Options: none

Depends on: all previous macros and statements.

Example: `%dataproc`

Code:

```SAS
%macro dataproc();

	/*Add Perso_ID variable and create date Variables */ 
	data merge_all_work_mod1;	
	set eusilc.merge_all_work_mod;
	if Country ne 'BE' then do;
		
		/*survey month*/
		if pb100 = 1 then M_survey = 2;
			else if pb100 = 2 then M_survey = 5;
			else if pb100 = 3 then M_survey = 8;
			else if pb100 = 4 then M_survey = 11;
			else M_survey=.;

		/*deathORmove month*/
		if rb140 = 1 then M_deadORmove = 2;
			else if rb140 = 2 then M_deadORmove = 5;
			else if rb140 = 3 then M_deadORmove = 8;
			else if rb140 = 4 then M_deadORmove = 11;
			else M_deadORmove=.;

/*add half a year to death or move. we assume the date of death or move is half a year after last interview */
		if db110 in (3 4 5) then do;
			if hb050 = 1 then M_deadORmove=8;
			else if hb050 = 2 then M_deadORmove=11;
			else if hb050 = 3 then M_deadORmove=2;
			else if hb050 = 4 then M_deadORmove=5;
			else M_deadORmove=.;
			end;

		/*birth month*/
		if rb070 = 1 then M_birth = 2;
			else if rb070 = 2 then M_birth = 5;
			else if rb070 = 3 then M_birth = 8;
			else if rb070 = 4 then M_birth = 11;
			else M_birth=.;

	end; /*BE only*/

	else if Country eq 'BE' then do;

		/*survey month*/
		if pb100 = 1 then M_survey = 2;
			else if pb100 = 2 then M_survey = 5;
			else if pb100 = 3 then M_survey = 8;
			else if pb100 = 4 then M_survey = 11;
			else M_survey=.;

		/*BE has full month data*/
		M_deadORmove=rb140;

		if db110 in (3 4 5) then do;
			if hb050 = 1 then M_deadORmove=8;
			else if hb050 = 2 then M_deadORmove=11;
			else if hb050 = 3 then M_deadORmove=2;
			else if hb050 = 4 then M_deadORmove=5;
			else M_deadORmove=.;
			end;

		/*birth month*/
		if rb070 = 1 then M_birth = 2;
			else if rb070 = 2 then M_birth = 5;
			else if rb070 = 3 then M_birth = 8;
			else if rb070 = 4 then M_birth = 11;
			else M_birth=.;
	end;
	run;



	/*Create Variables*/ 
	data merge_all_work_mod2;
	set merge_all_work_mod1;

	/*assume middle of quarter for survey date and birth date*/
	Dat_Survey = mdy(M_survey, 15, pb110);
	Dat_birth = mdy(M_birth, 15, rb080);

/*assume middle of quarter for date of death or move; date between last interview and would be next interview*/
	if rb110 in (5 6) then Dat_deadORmove = mdy(M_deadORmove, 15, rb150);
			else if db110 in (3 4 5) AND hb050 in (3 4) then Dat_deadORmove = mdy(M_deadORmove, 15, hb060+1);
			else if db110 in (3 4 5) then Dat_deadORmove = mdy(M_deadORmove, 15, hb060);
			else Dat_deadORmove=.;
		RUN; 


	/*Rename Variables*/ 
/*IE, MT, NL, SI and UK all do no provide the Month of Birth (RB070) at all. */ 
/*We fix this by assuming the person lived half a year before the interview */ 
/*Some other countries also have this problem but for far less cases. These get fixed with this as well */ 
	data merge_all_work_mod3;
	set merge_all_work_mod2 (rename=(rb090=Sex rx010=Age_Survey));

	if Dat_birth=. then do;

		if month(Dat_Survey) = 8 then do
			Dat_birth=mdy(2 ,15, (year(Dat_Survey)-Age_Survey));
			end;
		else if month(Dat_Survey) = 11 then do;
			Dat_birth=mdy(5, 15, (year(Dat_Survey)-Age_Survey));
			end;
		else if month(Dat_Survey) = 2 then do;
Dat_birth=mdy(8, 15, (year(Dat_Survey)-Age_Survey-1));
			end;
		else if month(Dat_Survey) = 5 then do;
Dat_birth=mdy(11, 15, (year(Dat_Survey)-Age_Survey-1));
			end;

	end;
	else do;
		calc_age = yrdif(Dat_birth, Dat_Survey, 'act/act');
	end;

	run;

	/*Sort*/ 
	proc sort data=merge_all_work_mod3 out=merge_all_work_mod4;
	by PS_ID Year_Survey;
	run;

	/*Create Variables*/ 
	data merge_all_work_mod5;
	set merge_all_work_mod4;
	by PS_ID;
	Died=.;

	if rb110=6 then Died = 1; 	/* died */
	if rb110=5 then Died = -1; /* moved out or last interview if not contacted previous wave */
if rb110=1 then Died = 0; 	/* current household member, was in HH prev wave */
if rb110=2 then Died = 0; 	/* moved into this HH from other sample HH */
if rb110=3 then Died = 0; 	/* moved into this HH from outside sample */
	if rb110=4 then Died = 0; 	/* newly born into HH */
	if rb110=7 then Died = 0; 	/* lived in HH for at least 3 months (inc ref per) not recorded in the register of this HH */

	if last.PS_ID then do;
		if db110=5 then Died=1;
		else if db110 in (3 4) then Died=-1;
		end;
	RUN;

	/*Create Variables*/ 
	data merge_all_work_mod6;
	set merge_all_work_mod5;
	by PS_ID;
	Dat_Death=.;
	Dat_Cens=.;

	if last.PS_ID then do;
		if Died=1 then Dat_Death = Dat_deadORmove;
		if Died=0 then Dat_Cens = Dat_Survey;
		if Died=-1 then Dat_Cens = Dat_deadORmove;
		end;
	RUN;

	/* Sort & save file */
proc sort data=merge_all_work_mod6  out=eusilc.mortality_SILC_0;
	by PS_ID Year_Survey;
	Run;

%mend dataproc;
```

If you are having memory trouble with your computer a work library deletion `proc datasets lib=work nolist kill; quit; run;` is probably needed before or after this step. 


# The %infos Macro

This macro requires parameter specification from you. In detail, you have to partition all your analytical variables (which you specified in the `%createdata` macro in the `vars=` statement) according to the point of measurement: 
`firstvars=` for variables where the values should be measured at the beginning of the follow-up period (the first interview) and `lastvars=` for variables where the values should be measured at the end of the follow-up period (the last interview). Usually, one wants to measure covariates at the beginning of the follow-up period, but there may be reasons to measure (some) covariates at a later point. 
> Note that some measurements may not be available at the last interview, for instance there is no household income when the entire household died.

Options: 
`firstvars=` the analytical variables which should be measured at the first interview, delimited by blanks.

`lastvars=` the analytical variables which should be measured at the last interview, delimited by blanks.

Depends on: all previous macros and statements.

Examples: 
`%infos(firstvars=PH020, lastvars=HY020)`

`%infos(firstvars=PH020 HY020)`

Code:

```SAS
%macro infos(firstvars=, lastvars=);
		
	/*create first entry for every person*/
	data first (keep=PS_ID old_PS_ID calc_age Age_Survey Sex Dat_Survey Dat_birth Year_Survey Country &firstvars);
	set eusilc.mortality_SILC_0;
	by PS_ID;
	if first.PS_ID;
	RUN;

	/*create last entry for every person*/
	data last (keep= PS_ID Died Dat_Death Dat_Cens rb110 db110 &lastvars);
	set eusilc.mortality_SILC_0;
	by PS_ID;
	if last.PS_ID;
	Run;

	/* merge first and last */
	data eusilc.mortality_SILC_1;
	merge first last;
	by PS_ID;
	RUN;

%mend infos;
```

# The %dataproc2 Macro

This is the last macro and requires no input from the user. It creates an output file which contains a time at risk variable (German = “`Verweildauer`”), which is essential for differential mortality analyses based on sample survey data. The file structure is given in the Output File Structure section.

Options: none

Examples: `%dataproc2`

Code:

```SAS
%macro dataproc2();

	/*add variable Verweildauer */
	data mortality_SILC_2;
	set eusilc.mortality_SILC_1;
if Died=1 then Verweildauer = yrdif(Dat_Survey, Dat_Death, 'act/act');
	else Verweildauer = yrdif(Dat_Survey, Dat_Cens, 'act/act');
	if Verweildauer >0;
	RUN;

	/*compute new age variable*/
	data mortality_SILC_agefix;
	set mortality_SILC_2;
	age=.;

		if Age_Survey=. then age=int(calc_age);
		else if Age_Survey=-1 then age=int(calc_age);
		else if Age_Survey=-2 then age=int(calc_age);
		else if Age_Survey=81 then age=int(calc_age);
			else age=Age_Survey;

	run;

	/* LU has permanent panel. change to appropriate value */
	data mortality_SILC_vdfix;
	set mortality_SILC_agefix;
	where (age between 16 and 79);
	if Country = "FR" then do;
		if Verweildauer < 9 then eligible = 1;
		else eligible = 0;
	end;
	else if Country = "LU" then do;
		if Verweildauer < &luyr then eligible = 1;
		else eligible = 0;
	end; 
	else if  Country = "NO" then do;
		if Verweildauer < 8 then eligible = 1;
		else eligible = 0;
	end;
	else do;
		if Verweildauer < 4 then eligible = 1;
		else eligible = 0;
	end;
	if eligible = 1;
	run;

	data eusilc.SILC_full;
set mortality_SILC_vdfix (drop= db110 rb110 Age_Survey calc_age eligible);
	IF Died = -1 then Died = 0;
	IF Dat_Death then dt_exit=Dat_Death;
	IF Dat_Cens then dt_exit=Dat_Cens;
format dt_exit Dat_Death Dat_Cens Dat_Survey Dat_Birth ddmmyy10.;
	run;

%mend dataproc2;
```

The output file is stored in your library and called `SILC_full.sas7bdat`. Additionally, a csv file is created by the `1_Application.sas` code.

To successfully run the code, simply run the whole `0_Load Macros.sas` code and then proceed to alter the `1_Application.sas` code to your needs and run it too.
