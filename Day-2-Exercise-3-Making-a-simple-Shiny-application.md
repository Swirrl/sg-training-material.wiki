# We are going to make a very simple Shiny application

1. Create a new script, and call it something relevant

2. Add the libraries we're going to use: 

`library(ggplot)`

`library(dplyr)`

3. To make this a Shiny app, we need to add three additional sections to the script. The first section is the `ui` section (user interface):

`ui <- navbarPage(title = 'Test')`

4. Now the `server` section (where calculations and operations go):

`server <- function(input, output, session) {}`

5. And finally the command to run the app:

`shinyApp(ui = ui, server = server)`

6. Now we can click the `Run App` button in the top to view the Shiny App

7. Once that's working, we can fill our Shiny with stuff. The first thing we'll do is sort the ui bit out. There's different ways to do this - I'm going to show one way. First we'll create a tabPanel. In the parentheses, after the navBar title, add a comma, and then:

`tabPanel("Scot Demo",`

`h3("Hello World!")`

and hit `Run App`

8. Underneath the library loaders, we now want to also load our data:

`recycling_data <– read.csv("recycling_data.csv", stringsAsFactors = F)`

9. Now we've got the data loading, we'll go to the `server` section, and start to do some stuff with it. Inside the curly braces in the server function type:Create a variable to hold the time period:

`sel_year <- "2009/2010"`

10. And filter the data frame to get just one year's worth of data, for one measure

`recycling_data_year <- recycling_data %>%`

`    filter(Indicator..municipal.waste. == 'Waste Recycled')`

`    filter(DateCode == sel_year)`

11. Now we're going to tell shiny what to do with the data. First a title:

`output$yearlabel <- renderText(paste0(sel_year))`

12. Then a chart:

`output$recyclechart <- renderPlot({ggplot(data = recycling_data_year, aes(x = reorder(FeatureCode, Value), y = Value, fill = FeatureCode)) +`

`                            geom_bar(stat = 'identity') +`
`                            theme_bw() + `
`                            theme(axis.text.x = element_text(angle = 90, hjust = 1))`
`  })`

13. So Shiny knows what it's meant to do when it runs, but it doesn't know where to put it. To the `ui` section, and add the following after `h3("Hello World!"),`:

`,`

`                          br(),`

`                          h2(textOutput("yearlabel")),`
`                          plotOutput("recyclechart")`

  
 





