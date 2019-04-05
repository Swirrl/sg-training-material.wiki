# We are going to make a very simple Shiny application

1. Create a new script, and call it something relevant

2. Add the libraries we're going to use: 

`library(ggplot)`

`library(dplyr)`

3. To make this a Shiny app, we need to add three sections to the script. The first section is the `ui` section (user interface):

`ui <- navbarPage(title = 'Test')`

4. Now the `server` section (where calculations and operations go):

`server <- function(input, output, session) {}`

5. And finally the command to run the app:

`shinyApp(ui = ui, server = server)`

6. Now we can click the `Run App` button in the top to view the Shiny App



