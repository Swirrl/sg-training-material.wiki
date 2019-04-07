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



