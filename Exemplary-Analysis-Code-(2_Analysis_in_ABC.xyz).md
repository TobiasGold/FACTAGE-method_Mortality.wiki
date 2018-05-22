Here it is assumed that you have specified `HY020`, the annual total disposable household income, as the analytical variable in the `%createdata` macro. It is furthermore assumed that the final output SAS file `SILC_full` is stored in a folder `C:\path-to-silc`.

We estimate a simple Cox proportional hazards regression by comparing the mortality risk of individuals in three household income groups: (1) Less than 10,000 euros; (2) Between 10,000 and 30,000 euros; (3) More than 30,000 euros. Mortality hazard ratios of the two marginal income groups are compared with the reference middle income group. We restrict the sample to individuals aged 35-79 years and with known and positive household income at baseline. We control for differences in age distribution between the income groups.

> Note: This is only a crude model to give you a brief overview of the required syntaxes. A social scientist would probably specify the model in a more sophisticated way, such as accounting for household size, purchasing power differences between countries, adjusting for inflation over time, including additional control variables, etc.

In the following, data preparation and model estimation code is given for SAS 9.4, SPSS 20, and R 3.4.2. Note that depending on your R installation, it may or may not be required to install additional packages.

# SAS 9.4

```SAS
/* Specify the working directory */
libname eusilc “D:\path-to\silc”;

/* Data preparation */
data analysis;
	set eusilc.silc_full;
	where (age ge 30 and age le 79) and hy020 gt 0;
	if hy020 lt 10000 then income_group = 1;
		else if hy020 ge 10000 and hy020 le 30000
then income_group = 2;
		else income_group = 3;
	run;

/* Model estimation */

proc phreg data = analysis;
	class income_group (param = ref ref = "2");
	model verweildauer * died (0) = age income_group;
	run;
```

> Note: The code `2_Analysis_in_SAS.sas` contains a bit more exemplary code than the other languages.

# SPSS 20

```
* Specify the working directory.
cd “D:\path-to\silc”.

*Import the data from SAS and save the SPSS file.
set unicode on.
get sas data = "silc_full.sas7bdat".
save outfile "silc_full.sav".

* Data preparation.
select if (age >= 30 and age <= 79) and hy020 > 0.
compute income_group = 1.
   if (hy020 >= 10000 and hy020 <= 30000) income_group = 2.
   if (hy020 > 30000) income_group = 3.
save outfile "analysis.sav".

* Model estimation.
coxreg Verweildauer
   /status = died (1)
   /contrast (income_group) = indicator (2)
   /method = enter age income_group
   /print = ci (95).
```

# R 3.4.2

```R
# Set the working directory
setwd (“D:/path-to/silc”)

# (Install and) load special packages
install.packages (c("haven", "survival"))
library (haven)
library (survival)

# Import the sas file
silc_full <- read_sas ("silc_full.sas7bdat")

# Data preparation
# Attention: R is case-sensitive!

attach (silc_full)
analysis <- silc_full [ which(age >= 30 & age <= 79 & HY020 > 0),]
detach (silc_full)

attach (analysis)
analysis$income_group [HY020 < 10000] <- 1
analysis$income_group [HY020 >= 10000 & HY020 <= 30000] <- 2
analysis$income_group [HY020 > 30000] <- 3
detach (analysis)

# Model estimation
Model_I <- coxph (Surv(time=Verweildauer, event=Died) ~ age +
factor(income_group, levels = c(2,1,3)), data = analysis)
summary(Model_I)
```