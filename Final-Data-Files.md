# Overview
Every metric update is required to sucesfully pass a final data evaluation function created by the Upward Mobility data team. This function needs to be applied to every final data file that is written out of a program in the mobility from poverty repository. Note that final data files are those that are complete and will ultimately be read into the main combined data files.

The function tests a series of baseline requirements for how the final data should be written out (see data expectations in this Wiki). It also looks at information from the final_data_expectations form which is filled out by a metric lead at the start of an update and must be approved by their technical reviewer. 

The function itslef lives in the "functions/testing" file in the repository and is a R script title "evaluate_final_data.R". The template for the final data expectation evaluation form is also in the "functions/testing" as a CSV document titled "final_data_evaluation_form.csv".

## Function arguments 

Metric leads will have to fill out the function with the correct arguments to evaluate their final data. These arguments should be known by the metric lead as they relate directly to the expectations for the final data. 

* exp_form_path: This should be the file path to the final_data_evaluation_form that the metric lead has filled out for this update.
* data: This should be the name of the data frame in the program that is staged to be read out as the final data file.
* geography: Either county or place depending on the content of the data file. Note the function defaults to county.
* subgroups: A logical true or false argument that tells the function whether this final data has subgroups or not.
* confidence_intervals: A logical true or false argument that tells the function whether this final data has confidence intervals or not.

## Example

A brief example QMD document showing how the function can be applied to a historical final data set is available in the "functions/testing" folder in this repository. This examples takes you step by step through how to apply the test.
