# Adding a choropleth to a Shiny App

### Similar to exercise 3, we're going to create a basic Shiny app,  but instead put our choropleth from exercise 2 in it

1. Take the file we made in exercise 3 and save it with a new name

2. Add the leaflet library towards the top of the file:
`library(leaflet)`

3. We have the recycling data loader, but we also need to add the boundary data from exercise 2. Put this under the data loader

`boundary <- readOGR(dsn=getwd(), layer="Local_Authority_Districts_December_2018_Boundaries_UK_BGC")`

`boundary <- spTransform(boundary, 
                        CRS("+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs"))`

4. Keep the filter from the previous exercise in the `server` section:

`sel_year <- "2011/2012"`
`  recycling_data <- recycling_data %>%`
`    filter(Indicator..municipal.waste. == 'Waste Recycled') %>%`
`    filter(FeatureCode != 'S92000003') %>%`
`    filter(DateCode == sel_year)`

5. Merge the boundary and data together, as in exercise 2:

`spatial_recycling <- merge(boundary, recycling_data, by.x = 'lad18cd', by.y = 'FeatureCode', all.x = FALSE)`

6. Create the function to get the colours:

`pal <- colorNumeric(palette = 'viridis', domain = spatial_recycling@data$Value)`

7. Push the year into a title:

`output$yearlabel <- renderText(paste0(sel_year))`

8. Now we draw the map - we'll just use the script that we made in exercise 2:

`leaflet(spatial_recycling) %>%`
`      setView(lng = -3.5, lat = 57.5, zoom = 6) %>%`
`      addProviderTiles('CartoDB.Positron') %>%`
`      addPolygons(fillColor = ~pal(Value),`
`                  popup = ~paste0("<div><h3>",lad18nm,"</h3></div><br/>",Value,"%"),`
`                  weight = 1.5,`
`                  fillOpacity = 0.5,`
`                  opacity = 1,`
`                  color = "#555555") %>%`
`      addLegend(pal = pal, values = ~Value, title = "Municipal Recycling Rates 2011/12 (%)")`

9. This is what we need to make the map, but shiny needs to know that it's a map, and it needs to know where to put it. Back in the `UI` section, we add a placeholder for it. Swap the `plotHolder` line for this:

`leafletOutput("recyclemap")`

10. Now that we have somewhere for it to go, we tell Shiny this in the `server` section, by wrapping the leaflet script in a `renderLeaflet` function, and pushing it to the  container we created in step 9, so that script now looks like this:

`output$recyclemap <- renderLeaflet({leaflet(spatial_recycling) %>%`
`      setView(lng = -3.5, lat = 57.5, zoom = 6) %>%`
`      addProviderTiles('CartoDB.Positron') %>%`
`      addPolygons(fillColor = ~pal(Value),`
`                  popup = ~paste0("<div><h3>",lad18nm,"</h3></div><br/>",Value,"%"),`
`                  weight = 1.5,`
`                  fillOpacity = 0.5,`
`                  opacity = 1,`
`                  color = "#555555") %>%`
`      addLegend(pal = pal, values = ~Value, title = "Municipal Recycling Rates 2011/12 (%)")`
`    })`


