# Input data from EU-SILC UDB

## Access to Required Input Data

The SAS code edits EU-SILC “User Database” (UDB) data, which are also called “Scientific Use Files” (SUF) data. This input data is not freely accessible, but you need to be approved by Eurostat to use UDB data. In the following it is assumed that your institution has already been approved and that you have access to UDB data. If not, you can apply at [http://ec.europa.eu/eurostat/web/microdata/overview](http://ec.europa.eu/eurostat/web/microdata/overview) .
> Note that application takes some time (4 + 8 weeks from Eurostat, plus your own time in completing all the required documents).

## Input Data Structure

EU-SILC UDB files are split into cross-sectional and longitudinal data. For this SAS code you need **longitudinal** data. The UDB longitudinal data are organized by release years. The release year is the latest survey year of a four-year panel period. For example, longitudinal data with release year 2010 contains observations (for the same respondents) in 2007, 2008, 2009 and 2010.

Note that data may not be available for all respondents in all four years, since some respondents withdraw from the panel earlier. Also, in a few instances, interviews are deferred in single years and then continued later. Of course, data availability for a specific country depends on the implementation of EU-SILC in this country. To give an example, UDB longitudinal data for the release year 2006 can contain observations for 2003 only for those countries which have already started EU-SILC in 2003. For details on EU-SILC implementation by country, browse the UDB section on CIRCABC (see Further Information).

## Notes

Compared to the original EU-SILC data structure regulated by _European Regulation (EC) No 1177/2003 of the European Parliament and of the Council of 16 June 2003 concerning Community statistics on income and living conditions (EU-SILC)_ and to be transmitted to Eurostat by Member States, the UDB data comes with certain restrictions. These restrictions are implemented by Eurostat to guarantee non-identifiability of particular respondents in publicly accessible micro data. To give an example, in UDB data all respondents aged 80 and over are grouped into an open final age category. An overview of restrictions may be found in the document entitled “Differences Between Original Database (as Described in the Guidelines) and the Anonymised User Database”, which again can be found on CIRCABC. Restrictions which are particularly important for differential mortality analyses are also summarized in Klotz & Göllner (2017).

EU-SILC UDB data are periodically updated by Eurostat when new information becomes available. Thus, different versions of UDB longitudinal data for the same release year may exist. The 2016 release of longitudinal UDB data contained a major revision of all prior data and should be used for analysis. 
The SAS code was written in 2017 and 2018 and reflects the state of the EU-SILC UDB longitudinal data structure at the time of its writing. Thus, the algorithm may not work for later UDB longitudinal data versions if there were changes in the data structure, such as newly implemented anonymization rules.