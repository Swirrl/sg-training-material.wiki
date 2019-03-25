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
7. The URI towards the top of the page is the `subject` of these triples. Paste the URI into the sparql console in place of the ?s and run query
_this is the same information as what's in the API tab_
8. Now copy the ratio uri from the api tab in as the `predicate` of the same line (replacing ?p) and run query
_see how the only thing returned is the value of the observation from before_
_but we don't want 1 value, we want all values for a particular dataset_
_to do this, we need to remove that observation URI_
9. Remove the URI from the subject, and replace it with a variable - `?obs` - and run query
_see that we get back a load of observation URIs for a range of datasets, along with their values_
_we now want to filter this down. We do this using the pattern matching we saw earlier_
10. First we'll get the dataset that we want. On the API tab copy the URI for the dataset
11. Paste this into the sparql console on a new line (ending the previous line with a semi colon)
12. Then back on the API tab, copy the uri for the alcohol dataset, and paste this into the current line in the sparql console as the `object`
13. Go back to the api tab, and copy the URI for `Reference Area`
14. In the sparql console, paste this URI into a new line (not forgetting the semi-colon on the previous line)
15. Now we don't want to restrict the query to a particular area - we want to show all areas so we insert a variable for the object - `?area`
_we can now systematically build up the query limiting the results using URIs in objects, or getting all matching values by using variables_
16. repeating steps 10 to 12 to restrict the results by value, and steps 13-15 to get all results 
17. Time period - restrict to 2016/17
_We now have a set of results with an area URI and a value. To get the area code (or name) we need to get the label from that triple_
18. Back in the  query console, we put a full stop at the end of the line, and start a new one.
19. Then we need a new triple pattern to get the label for the area URI. Add ?area rdfs:label ?areaname and run the query
20. We also need to limit the area type to council areas. add the line ` <http://statistics.data.gov.uk/def/statistical-entity#code> <http://statistics.gov.scot/id/statistical-entity/S12>` 
20. Finally - we select on the columns we're interested in change the asterisk in the `SELECT` statement to return the things we want - `?areaname` and `?value` and run query
SUCCESS!
_We can now use this query in R_
21. Launch a new R Script file
22. add the sparql library `library(SPARQL)`
23. Create a variable to hold the url of the endpoint `endpoint <- "http://statistics.gov.scot/sparql"`
24. Create a variable to hold the query string `query <- "PREFIX dcat: <http://www.w3.org/ns/dcat#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX qb: <http://purl.org/linked-data/cube#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdmx: <http://purl.org/linked-data/sdmx/2009/concept#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX void: <http://rdfs.org/ns/void#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?areaname ?value
WHERE {
   ?obs  <http://purl.org/linked-data/cube#dataSet> <http://statistics.gov.scot/data/alcohol-related-discharge> ;
         <http://statistics.gov.scot/def/measure-properties/ratio> ?value ;
         <http://purl.org/linked-data/sdmx/2009/dimension#refArea> ?area ;
         <http://purl.org/linked-data/sdmx/2009/dimension#refPeriod> <http://reference.data.gov.uk/id/government-year/2016-2017> .
  ?area rdfs:label ?areaname ;
  	 <http://statistics.data.gov.uk/def/statistical-entity#code> <http://statistics.gov.scot/id/statistical-entity/S12>                                                                                                                     
}"`
25. Use the sparql library to run the query and fetch the results into a list:
`qd <- SPARQL(endpoint,query)`
26. Extract the results from the list as a dataframe
`df <- qd$results`
27. View the dataframe `df` in the source pane
SUCCESS!
28. We can now make a simple bar chart of this data
`alcochart <- ggplot(df, aes(x=areaname, y=value) +
               geom_bar(stat='identity')`
`alcochart`




# Day 2

## Exercise 1

## Exercise 2