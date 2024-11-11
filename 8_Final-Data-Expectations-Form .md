# Overview

Expectations around what the final data for a metric will look like are determined prior to starting a metric update and documented in the Final Data Evaluation form. This form is a CSV document that will be completed by the data team and should be reviewed by the metric lead and approved by the maintainer near the start of the update process. The raw version of this form can be found in the mobility from poverty repository in the following folder [functions/testing/final_data_evaluation_form.csv](https://github.com/UI-Research/mobility-from-poverty/pull/385/files#diff-7d5871965473d5937b1e448fa77a3f0bb90db114a08570f045e011a037c8abff) 

 
This form includes a series of questions about the metric that ask for information on the variable title(s), the expected years, whether the metric includes confidence intervals and/or a quality variable, what subgroup types are included, and finally what the expected subgroup values are. The information supplied in this form will be pulled and tested by the final data expectation function to confirm that these expectations match what is written out in the final data. A form is required to be filled out for the overall file and each subgroup file.  


## _Saving the Form_  

After reviewing the form, please save it with a title that provides information on the final data set that the form describes. For example, if you filled out a form for the race-ethnicity subgroup data for the employment metric a reasonable title would be “employment_race_final_data_evaluation_form.csv”.  

For consistency, please save your forms in the data folder inside of the broader predictor folder associated with your metric. This will be the same data folder that the final data is being written out to. To continue with the employment example, the final data evaluation form would go into the following path in the repository: “09_employment/data”. The most important part is that it is clear what data the form corresponds to so metric leads can easily find it to read into the final expectations test.