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

8. Now get the boundary data as a shapefile from the Open Geography Portal: https://geoportal.statistics.gov.uk/datasets/local-authority-districts-december-2018-boundaries-uk-bgc

9. unzip the zip file into your RStudio project (don't create a new folder)

10. Read the boundary file into a new spatial dataframe  `boundary <- readOGR(dsn=getwd(), layer="Local_Authority_Districts_December_2018_Boundaries_UK_BGC")`

11. Transform the boundary data  to WGS84 so it can be displayed on a webmap `boundary <- spTransform(boundary, 
                         CRS("+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs"))`

12. Merge the recycling data with the spatial dataframe `spatial_recycling <- merge(boundary, recycling_data_for_map, by.x = 'lad18cd', by.y = 'FeatureCode', all.x = FALSE)`

13. Define the colour palette for the choropleth `pal <- colorNumeric(palette = 'viridis', domain = spatial_recycling@data$Value)`

14. Create the map with a range of settings: `map <- leaflet(spatial_recycling) %>%
  setView(lng = -3.5, lat = 57.5, zoom = 6) %>%
  addProviderTiles('CartoDB.Positron') %>%
  addPolygons(fillColor = ~pal(Value),
              popup = ~paste0("<div><h3>",lad18nm,"</h3></div><br/>",Value,"%"),
              weight = 1.5,
              fillOpacity = 0.5,
              opacity = 1,
              color = "#555555") %>%
  addLegend(pal = pal, values = ~Value, title = "Municipal Recycling Rates 2011/12 (%)")`

15. View the map: `map`

16. Save the `recycling_data` dataframe to a csv file for us to use in the next exercise:

`write.csv(recycling_data, file = "recycling_data.csv", row.names = F)`

