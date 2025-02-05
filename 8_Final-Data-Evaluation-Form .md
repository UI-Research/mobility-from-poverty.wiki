# Overview

Expectations around what should be in the final data for a metric are set prior to finishing a metric update and documented in the Final Data Evaluation form. This form is a CSV template that was created by the UMF Data Team and should be filled out and reviewed by the Metric Lead for each final data file created during an update. The template form and county-level example forms filled in for each metric are accessible in the following  [box folder](https://urbanorg.box.com/s/sg4w6h58fh024cuac6h88bjzhnt8cbxn).
 
The form includes a series of questions about the metric that ask for information on what will be in final files created by metric leads. The information supplied in this form will be pulled and tested by the “final data expectation function” to confirm that these expectations match what is written out in the final data. A form is required to be filled out for the overall file and each subgroup file, at each geographic level of data update. The information in the form should match the file you are producing in your latest output, not all existing data for the metric.


_The sections below describe how many evaluation forms metric leads are expected to fill out, what information should be in each form and where forms should be saved._

**Creating Evaluation Forms**

Metric leads should fill out and save (in the appropriate folder – _see saving files below_) final evaluation forms **for each final data file they produce** during the update. Metric leads should create these forms using the template provided by the data team but will need to update the fields filled out. There should be an evaluation form for each of the following:

* Overall
> * County
> * Place 
* Each subgroup
> * County
> * Place

Subgroups will need to have their own individual evaluation forms and tests. The forms were built to look at individual subgroups (i.e. race-ethnicity). If your final data reads out subgroups in a combined file, please subset the data in your program before running the evaluation tests. We suggest taking this step as a separate section in your program prior to writing out the CSV.
If your program is designed to output each year separately, you can test just the most recent year of output data. 
 
**Filling Out the Form**

Note that the Final File Expectations Form were drafted only for the county level overall data and based on what we thought might happen, and we intend that you will tweak to accurately reflect your final data. Please give it a review before you believe you're ready to generate your final output file.
Metric leads should fill in information to meet their expectations for the data they are outputting and name (or rename) the CSV file accordingly. The information in the form should match the file you are producing in your latest output, not all existing data for the metric.

_Metric name:_ Title of the metric in your output data. If your metric includes multiple variables please includes all of them in your form and fill out all subsequent information for each.

_Years:_ Enter the years that your update is producing. If your update re-runs historical years these must be included.
Confidence intervals and data quality variables: Enter yes or no if your data has these variables

_Subgroup type:_ One subgroup per-form. Enter the name of the subgroup (i.e. race-ethnicity).

_Subgroup value:_ Excepted subgroup values (i.e. Non-Hispanic white). These will need to match the data exactly.

**Saving the form**

After downloading the template evaluation form from the box folder, you fill out the CSV with information for your metric from box and save the file in the mobility-from-poverty repository folder “10a_final-evalution” on your iss### branch. Metric leads should save evaluation files while checked out to the branch for the relevant metric and include it as part of their PR. If you do not see the folder see the 1/24/25 bulletin post on merging changes from Version2025.

For example, the evaluation form [evaluation_form_transit_trips_overall_county.csv](https://urbanorg.box.com/s/qkglwdaq9v3dg6uenptfwfmltpjscil9) (currently saved on Box), would be saved in what will be "https://github.com/UI-Research/mobility-from-poverty/tree/version2025/10a_final-evaluation". The most important part is that it is clear what data the form corresponds to so future metric leads can easily find it to read into the final expectations test.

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

## Evaluation Example

This function must be used inside the program that creates your metric. It should be ran on the final version of the data that your program will read out as a CSV and which will subsequently be read into the overall metric combined files.

### R Users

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

### STATA Users

The first step is to source the function at the top of your program using the following code. This will stage the function in your environment.

```{r}
source(here::here("functions", "testing", "evaluate_final_data.do"))
```

In order to run the function you must fill out all relevant arguments to match the specifics of your code and final data file being tested. In this example, we evaluate the 2022 subgroup data for the housing availability metric.

As a first step, this example reads in the actual final data for the housing availability metric with subgroups at the county level for 2022. Note that this data would exist as a data frame within the program you are working on so you would not need to read it in.

```{r}
SATAT equivalent: final_data <- read_csv(here("02_housing/data/available_2022_subgroups_county.csv"), show_col_types = FALSE)
```
The function's first argument asks for the path to the final data evaluation form. Note that we have filled out an example final data evaluation form for this example which you can find in the "functions/testing" folder. Generally, users should save their final data evaluation forms in the final data folder related to that metric.

Second, the function requires the name of the object containing the final metric data (in this example, `final_data`).

Third, the function asks whether there are subgroups in this data.

Finally, the function asks whether there are confidence intervals in this data.

```{r}
STATA equivelent: evaluate_final_data(exp_form_path = "functions/testing/example_final_data_evaluation_form_housing.csv",
                data = final_data,  geography = "county",
                subgroups = TRUE, confidence_intervals = FALSE)
```

It passed! Yay!