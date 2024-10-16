Every metric should include a data quality indicator/flag and we strongly encourage metric leads to add confidence intervals when possible. Quality flags should be included as a variable with the suffix _quality. For example, the variable showing the air quality index is titled index_air_quality. If there is a metric with multiple variables, each variable should have a corresponding quality flag.   

All observations should receive one of the following three grades or a missing value. Please label the quality variable with the values provided in column two below. Note that the value labels changed for a score of 2 from “Marginal” to “Adequate”.  These quality flags exist for every geography that the metric is calculated for, which will represent every row. 

Score | Value in Data | Description
-- | -- | --
1 | Strong | The calculated metric for the observation is high-quality and there are no substantial concerns with measurement error, missingness, sample size, or precision.
2 | Adequate (formerly “marginal”) | There are issues with the calculated metric for the observation but the issues are limited. It is OK for a community partner to look at the metric.
3 | Weak | There are serious issues with the calculated metric for the observation. It is possible to calculate the metric but there are critical issues with measurement error, missingness, sample size, and/or precision. A community should not act on this information.
  | NA | It was not possible to calculate a metric for the county or city or the quality did not meet a basic threshold for showing the results.

In your program you should describe and document how the quality grades were determined (see survey quality method below if you are using a survey dataset). Most metrics already have a quality flags and established methodology for creating quality grades, metric leads should confirm this is still the best process for determining quality.   

## Census Micro Data Quality Method 

The data team has created a standard for how metrics that are calculated using the IPUMS micro data, including the American Community Survey (ACS), should calculate their quality grades.   

This quality designation is based on two individual tests which are outlined below:  

1. Effective sample test  

A metric result that is calculated either at the overall or subgroup level from an effective sample of IPUMS data less than 30 will be reported as NA and receive a matching data quality of NA. Effective sample refers to the unweighted sample, i.e. the number of respondents or rows in the IPUMS data. This will be determined by the number of survey responses in the micro data for each geographic level after all necessary filtering has taken place. Calculations of small subgroups and/or small places and counties will often struggle to meet this 30-sample threshold.   

2. Geographic allocation test  

When working with IPUMS data for this project you should always be using project crosswalks (either from PUMA to county or PUMA to place) which live in the geographic-crosswalks folder in the mobility-from-poverty repository. These files include a variable for quality based on the area of the destination geography that falls within the IPUMS geography (which will always be PUMA if a crosswalk is needed). The crosswalk quality flag has values 1, 2, and 3 corresponding with the quality values in the table above.  

Putting it all together, the final quality flag for a metric will take on this geographic allocation quality value unless the value fails the effective sample test from above, in which case it will be NA. The effective sample test always trumps the geographic allocation test. Note if the metric value is NA for any reason the _quality value needs to also be NA. 
 
## Standard Errors and Confidence Intervals  

If possible, construct 95 percent confidence intervals for metrics.  

Add confidence bounds as columns in the .csv files. The variables should have the suffixes _lb for lower bound and _ub for upper bound.  
  
