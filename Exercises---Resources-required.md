# Day 1

## Preparation

### Steps

1. Start RStudio
2. Check the version of R: `version` in console
3. Install relevant packages (this should already be done)
 - ggplot2
 - tidyr
 - SPARQL
 - httr
 - leaflet
 - shiny
4. Create a new project in RStudio called `sg-training-r-project.Rproj'
5. Create a new folder in the project folder called `data`

## Exercise 1

Objective: Make a time-series chart from csv data downloaded from statistics.gov.scot

R_Script: sg-training-exercise-1.R

### Steps

1. Navigate to the dataset Population estimates
2. Lock the dimensions to Age = All, Sex = All, Measure Type = Count
3. Download the slice as a csv
4. Save it into the data folder in your project
5. Open in excel and delete the top 8 rows
(Notice the shape of the data - a column for each year)
6. Save the csv file
7. Go to RStudio and create a new R script file
8. Save it as `sg-training-exercise-1.R`
9. Put the focus / curser in the source panel for the script just saved
10. `population <- read.csv("data/exercise_1_data.csv",stringsAsFactors = F)
11. Press `cmd` + `enter` (or `ctrl` and `enter` for Windows)
12. `population` should have appeared in the Environment tab. Click this to view the dataframe in the source pane
13. Click the drop down next to `population` in the Environment tab
14. `library(tidyr)`
15. `population_tidy <- population %>%
                    gather("year","value",3:9)`
16. Click `population_tidy` in the environment tab
17. `population_tidy$year <- substr(population_tidy$year,2,6)`
18. `population_tidy_scotland <- population_tidy[which(population_tidy$Reference.Area == 'Scotland'),]`
19. `library(ggplot2)`
20. `population_chart <- ggplot(population_tidy_scotland, aes(x=year, y=value, group = Reference.Area)) + 
                    geom_line()`
21. `population_chart`







## Exercise 2

Objective: Make a scatterplot using 2 datasets downloaded from the data cart on statistics.gov.scot

1. Go to atlas, and scroll down to Council areas
2. Click the button that says add to data cart
3. Click on Aberdeen City
4. Show the key facts
5. Click on the value of population in aberdeen city
6. Unlock Aberdeen City, and the year to show a spreadsheet view
7. Click the dropdown in the column header next to 2017, and select add to cart
8. Go back to the atlas, aberdeen city and change the Key Facts to Housing
9. Click the value for Number of dwellings
10. remove the lock for Aberdeen City and the Year
11. Click the dropdown next to 2017 and select add to cart
12. Click Data Cart in the top right corner - check data
13. Click save cart, note the url
14. Click csv to download the data from the cart to your project folder
15. Create a new script in RStudio
16. library(tidyverse)
17. housing_pop <- read.csv("data/exercise_2_data_1.csv", stringsAsFactors = F)
18. housing_pop_tidy <- housing_pop %>%
                rename(population = 3) %>%
                rename(dwellings = 4) %>%
                select(2:4)
19. scatterplot <-ggplot(housing_pop_tidy, aes(x=population, y = dwellings)) +
                geom_point()
20. scatterplot

## Exercise 3

Objective: Use SPARQL to query data from statistics.gov.scot, and analyse the data in R

1. Open 2 browser tabs - one to statistics.gov.scot and one to statistics.gov.scot/sparql
2. Run the sparql query - see all the information that gets returned

First thing we're going to do is build our SPARQL query

3. Find the alcohol-related discharge dataset
4. Lock dimensions to get to a spreadsheet view
5. Click on an observation
6. Click the API tab
7. The URI is the subject of these triples. Paste the URI into the sparql console in place of the ?s and run
8. Now paste the URI for the ratio in as the predicate of the same line (replacing ?o)
9. Go back to api tab, and look at the URI
10. Remove the URI from the subject, and replace it with a variable ?obs
11. 



Now we use this information to build the sparql query. As a demonstration we'll use this information to get the value we see here in the sparql query


# Day 2

## Exercise 1

## Exercise 2