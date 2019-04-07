# Making our previous Shiny application interactive

1. We're going to use the file from exercise 3, so save a copy of it with a different filename

2. We're going to add some controls to let us change the year. In the `UI` section, after the line that puts 'Hello World', add a dropdown selector:

`selectInput("selYear", "Choose a year:", choices = c("2009/2010", "2010/2011","2011/2012")),`

3. Now below that, we want to add a button to refresh the chart with our new choice:

`actionButton("updatechart","Go!"),`

4. Run the app to make sure it looks how we'd expect it to

5. Now we need to make a listener for that button, and use the data in the dropdown list to filter the dataset used to draw the chart. To do this, below the chart, we add the following:

`observeEvent(input$updatechart, {`

`})`

6. Now inside this listener, we're going to put all the bits we need to update the chart based on what's in the drop down. First update the variable we use to filter the data:

`sel_year <- input$selYear`

7. Now we filter the dataframe again:

`recycling_data_year <- recycling_data %>%`

`    filter(Indicator..municipal.waste. == 'Waste Recycled') %>%`

`    filter(FeatureCode != 'S92000003') %>%`

`    filter(DateCode == sel_year)`

8. Push the year back to the title:

`output$yearlabel <- renderText(sel_year)`

9. And draw the chart again:

`output$recyclechart <- renderPlot({ggplot(data = recycling_data_year, aes(x = reorder(FeatureCode, Value), y = Value, fill = FeatureCode)) +`

`    geom_bar(stat = 'identity') +`

`    theme_bw() +`

`    theme(axis.text.x = element_text(angle = 90, hjust = 1))`

`})`

10. Now we can run the app, and see what happens.






