Objective: Make a scatterplot using 2 datasets downloaded from the data cart on statistics.gov.scot

## Start in your browser, on statistics.gov.scot

1. Go to Atlas, and scroll down to Council areas - Atlas is the geography browser on statistics.gov.scot
2. Click the button that says add to data cart - this will now add these council areas to the data cart
3. Click the data cart menu item in the top right to check the contents of your cart
3. Search for Aberdeen City and view that
4. Scroll down to Key Facts
5. Click on the value of population in Aberdeen City - this will take us to the observation page - every observation value on statistics.gov.scot has a similar page
6. Unlock Aberdeen City, and the year to show a spreadsheet view
7. Click the dropdown in the column header next to 2017, and select add to cart
8. Search again for Aberdeen city and change the Key Facts to Housing
9. Click the observation value for Number of dwellings
10. As before, remove the lock for Aberdeen City and the Year
11. Click the dropdown next to 2017 and select add to cart
12. Click Data Cart in the top right corner - check data
13. Click save cart - the url here is unique and persistent, so you can bookmark this, or send it someone else
14. Click csv to download the data from the cart to your project folder as `exercise_2_data_1.csv`

## Switch to RStudio

15. Create a new script in RStudio and save it as exercise_2_script.R
16. Type: `library(tidyverse)` this adds the tidyverse, which is a collection of packages designed for data science
17. Type: 'library(ggplot2)` - get the charting library
18. Type: `housing_pop <- read.csv("data/exercise_2_data_1.csv", stringsAsFactors = F)` - load in the csv data to a variable
19. Click the `housing_pop` object in the environment tab to view it in the source
20. Type: `housing_pop_clean <- housing_pop %>%
                rename(population = 3) %>%
                rename(dwellings = 4) %>%
                select(2:4)` - uses dplyr from the tidyverse package to rename the columns and select columns 2 to 4 (the area name and the two values)

21. Type: `scatterplot <-ggplot(housing_pop_clean, aes(x=population, y = dwellings)) +
                geom_point()` - create the scatterplot variable
22. Type: `scatterplot` to view the plot in the plot window
