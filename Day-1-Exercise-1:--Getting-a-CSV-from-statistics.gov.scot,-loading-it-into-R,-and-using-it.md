## Exercise 1

Objective: Make a time-series chart from csv data downloaded from statistics.gov.scot

R_Script: sg-training-exercise-1.R

### Steps

1. Navigate to the dataset `Population estimates`
2. Lock the dimensions to Age = All, Sex = All, Measure Type = Count
3. Download the slice as a csv
4. Save it into the data folder in your project
5. Open in excel and delete the metadata - top 8 rows
(Notice the shape of the data - a column for each year)
6. Save the csv file
7. Go to RStudio and create a new R script file
8. Save it as `sg-training-exercise-1.R`
9. Put the focus / curser in the source panel for the script just saved
10. Type: `population <- read.csv("data/exercise_1_data.csv",stringsAsFactors = F)`
11. Press `cmd` + `enter` (or `ctrl` and `enter` for Windows) - this will run the line of script that the curser is in.`cdm` `shift` and `enter` will run the entire script - beware!
12. `population` should have appeared in the Environment tab. Click this to view the dataframe in the source pane
13. Click the drop down next to `population` in the Environment tab - here we can see the fields in the dataframe
14. type `library(tidyr)` - this adds the tidyr package for us to use
15. type `population_tidy <- population %>%
                    gather("year","value",3:9)`
16. Click the `population_tidy` object in the environment tab - see how this is now in tidy format - one row per observation
17. type `population_tidy$year <- substr(population_tidy$year,2,6)` - a bit of string manipulation to get the year out of the date
18. type `population_tidy_scotland <- population_tidy[which(population_tidy$Reference.Area == 'Scotland'),]` - this filters the data so that we only have data for the reference area Scotland
19. `library(ggplot2)` - add the ggplot2 library - for making charts
20. `population_chart <- ggplot(population_tidy_scotland, aes(x=year, y=value, group = Reference.Area)) + 
                    geom_line()` - create a variable and put in it a very simple line chart 
21. `population_chart` - draw the line chart in the plots tab