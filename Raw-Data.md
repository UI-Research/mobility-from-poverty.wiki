Raw data for a metric should be read in using an API directly in the program whenever this is possible. Using an API in the program promotes reproducibility and reduces the risk of future confusion about the version of a given dataset being used.   



When an API is not available, we ask that metric leads download the data they are using into the Metrics_2025_round folder which can be found [here](https://urbanorg.app.box.com/folder/277418607770).  


Common APIs and Examples   


**IPUMSR**

The [IPUMSR](https://tech.popdata.org/ipumsr/articles/ipums-api.html) package allows for extracting and downloading Census microdata data directly from the [Census API.](https://www.census.gov/data/developers/data-sets.html) Using IPUMSR you can download your Census micro extract and read it in to your program all from within the code. For an example of good usage of the IPUMSR package please see the access to preschool code: 08_education/preschool_county.qmd.  


**Tidycensus ** 

[The tidycensus](https://walker-data.com/tidycensus/articles/basic-usage.html) package allows for the downloading of Census summary data directly in the body of a program. For an example of good usage of the tidycensus package please see the descriptive representation program: 08_education/digital_access.qmd  

Others include CDC Wonder and Urban's Education Data Portal.
 

## _Reading in Data saved on Box_ 

When you are using raw data that is not accessible from an API you should use a Git Ignore file to have a data file in your metric folder which users download the raw data from [Box](https://urbanorg.app.box.com/folder/277418607770?s=gpqd26sk5kqlymnfngyvjfs4qf9o2zvc) into prior to running the program. The Git Ignore will ensure that this data is not read onto the main repository, as usually data will be too large to be stored on GitHub and we do not want large data living on the repo.  

To make the code easy to run, you should have a data read argument that uses the name of the file as it is downloaded from Box with instructions that tell users where the data is being held. An example of this can be found in the transportation cost metric: 06_neighborhoods/Transportation/transit_cost_county.qmd  

Example text from that code: 

`Read data  `

`The data from HUD cannot be easily read directly into this program.  `

`Before running, please download the files below from the following [Box folder](https://urbanorg.app.box.com/folder/250262697073) into the repository folder  `

``"mobility-from-poverty\06_neighborhoods\Transportation\data"` `
   
`-   htaindex2015_data_counties.csv  `

`-   htaindex2019_data_counties.csv  `
 
`Import all the files (and/or combine into one file) with only the relevant variables and years `

`FOR COUNTIES - import the raw data files `

`Unlike for Places and Tracts, the CNT website allows you to download raw data for all counties at once so we just import the all-county file for the two available years; 2015 and 2019`

