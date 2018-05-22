# Exemplary Code for Loading of D File in CSV Format

Below you will find a typical import code for the D-file. Two important things: The data must follow the naming convention explained in previous sections: DFILE12, RFILE8, HFILE6, PFILE15, are all valid examples. And, the path stated after the infile must point to the correct csv file. An example path would be: `D:\DATA\SILC_UDB\2016L\2016-1\2012\UDB_l12D.csv`, but this is of course up to your data structure. The rest of the code requires (usually) no change from the user.

```SAS
data WORK.DFILE12;
     infile "C:\here\is-the\path\to-your\raw-files.csv"

delimiter = ',' MISSOVER DSD lrecl=32767 firstobs=2 ;
        informat DB010 best32. ;
        informat DB020 $2. ;
        informat DB030 best32. ;
        informat DB040 $4. ;
        informat DB040_F best32. ;
        informat DB060 best32. ;
        informat DB060_F best32. ;
        informat DB062 best32. ;
        informat DB062_F best32. ;
        informat DB070 best32. ;
        informat DB070_F best32. ;
        informat DB075 best32. ;
        informat DB075_F best32. ;
        informat DB090 best32. ;
        informat DB090_F best32. ;
        informat DB100 best32. ;
        informat DB100_F best32. ;
		informat DB110 best32. ;
        informat DB110_F best32. ;

        format DB010 best12. ;
        format DB020 $2. ;
        format DB030 best12. ;
        format DB040 $4. ;
        format DB040_F best12. ;
        format DB060 best12. ;
        format DB060_F best12. ;
        format DB062 best12. ;
        format DB062_F best12. ;
        format DB070 best12. ;
        format DB070_F best12. ;
        format DB075 best12. ;
        format DB075_F best12. ;
        format DB090 best12. ;
        format DB090_F best12. ;
        format DB100 best12. ;
        format DB100_F best12. ;
        format DB110 best12. ;
        format DB110_F best12. ;

     input
        DB010
        DB020 $
        DB030
        DB040 $
        DB040_F
        DB060
        DB060_F
        DB062
        DB062_F
        DB070 $
        DB070_F
        DB075
        DB075_F
        DB090
        DB090_F
        DB100
        DB100_F
        DB110
        DB110_F
        ;
		LABEL
		DB010 = "Year of the survey"
		DB020 = "Country"
		DB030 = "Household ID"
		DB040 = "Region"
		DB040_F = "DB040_F"
		DB060 = "PSU-1"
		DB060_F = "DB060_F"
		DB062 = "PSU-2"
		DB062_F = "DB062_F"
		DB070 = "Order of the selection of PSU"
		DB070_F = "DB070_F"
		DB075 = "Rotational group"
		DB075_F = "DB075_F"
		DB090 = "Household cross-sectional weight"
		DB090_F = "DB090_F"
		DB100 = "Degree of urbanisation"
		DB100_F = "DB100_F"
		DB110 = "Household status"
		DB110_F = "DB110_F"
;
run;
```