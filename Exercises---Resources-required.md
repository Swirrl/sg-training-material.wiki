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

## Exercise 3

Objective: Use SPARQL to query data from statistics.gov.scot, and analyse the data in R

# Day 2

## Exercise 1

## Exercise 2