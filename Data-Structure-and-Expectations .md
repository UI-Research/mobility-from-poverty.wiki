The ultimate goal is to be able to seamlessly transition the separate metric datasets into a collection of main [combined datasets](https://datacatalog.urban.org/dataset/mobility-metrics-data-upward-mobility-framework) which take on the several file formats described below. The structure of these combined files determines the standards set for individual final metric datasets. 


The final files are separated by geographic level (city vs county) and whether the file includes a subgroup (e.g. race/ethnicity). The combined metric files are in the ["long" format](https://www.theanalysisfactor.com/wide-and-long-data/) as opposed to a "wide" format, meaning each unique geography will account for more than one row because all the files contain multiple years of data. These data are hosted publicly on the [Urban Institute data catalog](https://datacatalog.urban.org/).

The first three variables in every file (both overall and subgroups) should be year, state, and county/place. The variable year should be a four-digit numeric variable.  

* state should be a two characters FIPS code.  

* county should be a three-character FIPS code.  

* place should the 5-digit census place FIPS. Intermediate files at the tract-level should include tract as the fourth variable.  

_Overall_  
The overall county and place files contain every mobility metric for all available years. These files have exactly one row per county/place per year. As a metric lead, you should create an overall file for your metric all available geographies with a format the matches the tables below. Note that not all variables have confidence intervals (CIs) but we encourage adding them when possible. For those that do not have CIs, these columns are not required. 

Example data: County level  

year | state | county | Var1 | Var1_lb | Var1_ub | Var1_quality
-- | -- | -- | -- | -- | -- | --
2014 | 01 | 001 | v | v_lb | v_ub | v_quality
2014 | 01 | 003 | v | v_lb | v_ub | v_quality
2014 | 01 | 005 | v | v_lb | v_ub | v_quality
2014 | 01 | 007 | v | v_lb | v_ub | v_quality


  