The aim of this exercise is to make a choropleth in RStudio using data from statistics.gov.scot

1. Create a new RStudio script

2. Add these libraries: `dplyr`, `leaflet`, `rgdal`

3. In your browser go to the [municipal recycling rates](https://statistics.gov.scot/resource?uri=http%3A%2F%2Fstatistics.gov.scot%2Fdata%2Fmunicipal-waste) page on statistics.gov.scot

4. Right click the `csv` button and copy the link address

5. In your new RStudio script, type `recycling_data <- read.csv("https://statistics.gov.scot/resource?uri=http%3A%2F%2Fstatistics.gov.scot%2Fdata%2Fmunicipal-waste", stringsAsFactors = F)` (where the URL is the url copied in step 3)

6. Run this line and check the dataframe that should have appeared in the Environment pane (1023 obs of 6 variables)

7. Filter the dataset to get a single column for just council areas, for just one year, for the recycling rate:

`recycling_data_for_map <- recycling_data %>%
                            filter(Indicator..municipal.waste. == 'Waste Recycled') %>%
                            filter(DateCode == '2011/2012') %>%
                            filter(FeatureCode != 'S92000003')`  

8. Now get the boundary data from the Open Geography Portal: https://geoportal.statistics.gov.uk/datasets/local-authority-districts-december-2018-boundaries-uk-bgc

