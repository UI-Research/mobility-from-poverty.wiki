# Geographies 

The mobility metrics are calculated at two geographic levels: counties and Census designated places (which are cities). Metrics are provided for all US counties, which stood at 3,144 as of 2022, and all places with populations larger than 75 thousand people according to 2020 PEP data.  

The count of both counties and places changes slightly over time in the data due to changes in county definitions/boarders and the addition of South Fulton City, GA as a Census designated place in 2017. The expected count of each geographic level by year is listed below and the final data for each metric should match this count. 

_Counties over time_ 

year | counties | dropped | new
-- | -- | -- | --
2015 | 3142 | 0 | 0
2016 | 3142 | 0 | 0
2017 | 3142 | 0 | 0
2018 | 3142 | 0 | 0
2019 | 3142 | 0 | 0
2020 | 3143 | 1 | 2
2021 | 3143 | 0 | 0
2022 | 3144 | 8 | 9
2023 | 3144 | 0 | 0

Places over time 

year | places | dropped | new
-- | -- | -- | --
2015 | 485 | 0 | 0
2016 | 485 | 0 | 0
2017 | 485 | 0 | 0
2018 | 486 | 0 | 1
2019 | 486 | 0 | 0
2020 | 486 | 0 | 0
2021 | 486 | 0 | 0
2022 | 486 | 0 | 0
2023 | 486 | 0 | 0

For a deeper look at the count of geographies over time and information on the decisions around which geographies are included, you can download the [Geographic Harmonization Guide](https://github.com/UI-Research/mobility-from-poverty/blob/main/geographic-crosswalks/geographic-harmonization-guide.html) from the geographic-crosswalks folder in the main repo.  

# Crosswalks 

Crosswalks to counties and places are available in the `geographic-crosswalks/data` folder in the main repository. Crosswalks will vary depending on the geographic level of the raw input data. We suggest the following crosswalks for a given level: 
  
| Source Geography | Target Geography | File | Notes 
|-----------------|-----------------|-----------------------|-----------------
| PUMA | Place | `crosswalk-puma-to-place.csv` | For 2022 ACS and onward we use a crosswalk going from 2020 PUMA to 2020 Place. For pre-2022 ACS data, we use a crosswalk from 2012 PUMA to 2014 Place. 
| PUMA | County | `crosswalk-puma-to-county.csv` | For 2022 ACS and onward we use a crosswalk going from 2020 PUMA to 2020 County. For pre-2022 ACS data, we use a crosswalk from 2012 PUMA to 2014 county. 
| Tract | County | `tract-county-crosswalk_2018.csv`, `tract-county-crosswalk_2022.csv` 
| Tract | Place | `geocorr2022_tract_to_place.csv`, `geocorr2018_tract_to_place.csv`, `geocorr2018_2010tract_to_2014place.csv` | The `geocorr2018_tract_to_place.csv` file includes only 2010 places which pre-dates three places included on the UMI dashboard
| Other | County | 'county-populations.csv' | For other non-ACS-based data sources, use this to have a matching set of counties as the master list
| Other | City | 'place-populations.csv' | For other non-ACS-based data sources, use this to have a matching set of cities as the master list

Note that crosswalks for PUMAs include geographic allocation scores which are used for determining quality (see the Data Quality and Confidence Intervals page).  

## _Connecticut_ 

The Census Bureau used to release data based on Connecticut’s eight counties, but this shifted, and nine planning regions show as of 2022, following a 2019 request from the state’s Office of Planning and Management. Since new data products will include planning regions, we should do our best to use them instead of the historical counties as of 2022, and retain the 8 counties for 2014-2021. 

The geographic crosswalks provided in the main repository reflect this but please check that your final files reflect this. 

 