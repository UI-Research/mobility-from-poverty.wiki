# Overview

Expectations around what should be in the final data for a metric are set prior to submitting a metric update and documented in the Final Data Evaluation form. This form is a CSV document that will be completed by the data team and should be reviewed by the metric lead and approved by the maintainer near the start of the update process. These forms are accesible in the following [box folder](https://urbanorg.box.com/s/sg4w6h58fh024cuac6h88bjzhnt8cbxn).

 
This form includes a series of questions about the metric that ask for information on the variable title(s), the expected years, whether the metric includes confidence intervals and/or a quality variable, what subgroup types are included, and finally what the expected subgroup values are. The information supplied in this form will be pulled and tested by the final data expectation function to confirm that these expectations match what is written out in the final data. A form is required to be filled out for the overall file and each subgroup file.  

**Note that the Final File Expectations Form was drafted based on what we thought might happen**, and we intend that you will tweak it based on what actually happened. Please give it a review before you believe you're ready to generate your final output file.


## _Saving the Form_  

After reviewing the drafted form in the box folder, you should download the CSV from box and save the file in the mobility-from-poverty repository folder where you save your final data files on your iss### branch.

For example, the evaluation form [evaluation_form_transit_trips_overall_county.csv](https://urbanorg.box.com/s/qkglwdaq9v3dg6uenptfwfmltpjscil9) (currently saved on Box), would be saved in what will be "https://github.com/UI-Research/mobility-from-poverty/tree/iss417/06_neighborhoods/Transportation/final". The most important part is that it is clear what data the form corresponds to so future metric leads can easily find it to read into the final expectations test.

## Evaluation Function

Every metric update is required to successfully pass a final data evaluation function created by the Upward Mobility data team. This function needs to be applied to every final data file that is output from a program in the mobility from poverty repository.

The function tests a series of baseline requirements for how the final data should be written out (see data expectations in this Wiki). It also looks at information from the final_data_expectations form which is filled out by a metric lead at the start of an update and must be approved by their technical reviewer (see final data expectations form).

The function itself lives in the "functions/testing" file in the repository and is a R script title "evaluate_final_data.R". The template for the final data expectation evaluation form is also in the "functions/testing" as a CSV document titled "final_data_evaluation_form.csv".   

_Function Arguments _ 

Metric leads will have to fill out the function with the correct arguments to evaluate their final data. These arguments should be known by the metric lead as they relate directly to the expectations for the final data. 

exp_form_path: This should be the file path to the final_data_evaluation_form that the metric lead has filled out for this update. 
data: This should be the name of the data frame in the program that is staged to be read out as the final data file. 
geography: Either county or place depending on the content of the data file. Note the function defaults to county. 
subgroups: A logical true or false argument that tells the function whether this final data has subgroups or not. 
confidence_intervals: A logical true or false argument that tells the function whether this final data has confidence intervals or not. 

### Example

This function must be used inside the program that creates your metric. It should be ran on the final version of the data that your program will read out as a CSV and which will subsequently be read into the overall metric combined files.

The first step is to source the function at the top of your program using the following code. This will stage the function in your environment.

```{r}
source(here::here("functions", "testing", "evaluate_final_data.R"))
```

In order to run the function you must fill out all relevant arguments to match the specifics of your code and final data file being tested. In this example, we evaluate the 2022 subgroup data for the housing availability metric.

As a first step, this example reads in the actual final data for the housing availability metric with subgroups at the county level for 2022. Note that this data would exist as a data frame within the program you are working on so you would not need to read it in.

```{r}
final_data <- read_csv(here("02_housing/data/available_2022_subgroups_county.csv"), show_col_types = FALSE)
```

The function's first argument asks for the path to the final data evaluation form. Note that we have filled out an example final data evaluation form for this example which you can find in the "functions/testing" folder. Generally, users should save their final data evaluation forms in the final data folder related to that metric.

Second, the function requires the name of the object containing the final metric data (in this example, `final_data`).

Third, the function asks whether there are subgroups in this data.

Finally, the function asks whether there are confidence intervals in this data.

```{r}
evaluate_final_data(exp_form_path = "functions/testing/example_final_data_evaluation_form_housing.csv",
                data = final_data,  geography = "county",
                subgroups = TRUE, confidence_intervals = FALSE)
```

It passed! Yay!