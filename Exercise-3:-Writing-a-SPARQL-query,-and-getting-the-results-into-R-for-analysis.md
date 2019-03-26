Objective: Use SPARQL to query data from statistics.gov.scot, and analyse the data in R

## Start with building the sparql query

1. Open 2 browser tabs - one at `statistics.gov.scot` and one at `statistics.gov.scot/sparql`
2. In the sparql console, run the sparql query - see all the information that gets returned - see the different parts of the query, and how that relates to the stuff that we spoke about earlier on

First thing we're going to do then is build our SPARQL query, and to do this, we're going to use the API tab that we saw earlier on

3. Find the alcohol-related hospital discharges dataset - search `alcohol`
4. Lock dimensions to get to a spreadsheet view `Reference Period:2016/17` 
5. Click on an observation `Aberdeen City | Ratio : 705`
6. Click the API tab
7. The URI towards the top of the page is the `subject` of these triples. Paste the URI into the sparql console in place of the ?s, wrapped in `< >` and run query - this is the same information as what's in the API tab
8. Now copy the `Ratio` uri from the api tab in as the `predicate` of the same line (replacing ?p) and run query - _see how the only thing returned is the value of the observation from before_
_but we don't want 1 value, we want all values for a particular dataset_
_to do this, we need to remove that observation URI_
9. Change the `?o` variable to something more meaningful - `?value`
10. Remove the URI from the subject, and replace it with a variable - `?obs` - and run query
_see that we get back a load of observation URIs for a range of datasets, along with their values_
_we now want to filter this down to get the dataset that we want, for the areas we're interested in. We do this using the pattern matching we saw earlier_
11. First we'll get the dataset that we want. On the API tab copy the URI for the dataset
12. Paste this into the sparql console on a new line (ending the previous line with a semi colon)
13. Then back on the API tab, copy the uri for the alcohol dataset, and paste this into the current line in the sparql console as the `object`

At this point, our query should look like this:

`PREFIX dcat: <http://www.w3.org/ns/dcat#>`

`PREFIX dcterms: <http://purl.org/dc/terms/>`

`PREFIX owl: <http://www.w3.org/2002/07/owl#>`

`PREFIX qb: <http://purl.org/linked-data/cube#>`

`PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>`

`PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>`

`PREFIX sdmx: <http://purl.org/linked-data/sdmx/2009/concept#>`

`PREFIX skos: <http://www.w3.org/2004/02/skos/core#>`

`PREFIX void: <http://rdfs.org/ns/void#>`

`PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>`

`SELECT *`

`WHERE {`

`  ?obs <http://statistics.gov.scot/def/measure-properties/ratio> ?o ;`

`  	<http://purl.org/linked-data/cube#dataSet> <http://statistics.gov.scot/data/alcohol-related-discharge> .`

`}`

14. Go back to the api tab, and copy the URI for `Reference Area`
15. In the sparql console, paste this URI into a new line (not forgetting the semi-colon on the previous line)
16. Now we don't want to restrict the query to a particular area - we want to show all areas so we insert a variable for the object - `?area`
_we can now systematically build up the query limiting the results using URIs in objects, or getting all matching values by using variables_
17. repeating steps 10 to 12 to restrict the results by value, and steps 13-15 to get all results 
18. Reference period - restrict to 2016/17
_We now have a set of results with an area URI and a value. To get the area code (or name) we need to get the label_
19. To do this, in the query console, we put a full stop at the end of the line, and start a new one.
20. Then we need a new triple pattern to get the label for the area URI. Add `?area rdfs:label ?areaname` and run the query
21. We also need to limit the area type to council areas. add the line ` <http://statistics.data.gov.uk/def/statistical-entity#code> <http://statistics.gov.scot/id/statistical-entity/S12>` 
22. Finally - we select only the columns we're interested in. Change the asterisk in the `SELECT` statement to return the things we want - `?areaname` and `?value` and run query
SUCCESS!

## We can now use this query in R
23. Create a new R Script file called `exercise_3_1.R`
24. Type: `library(SPARQL)` - add the sparql library
25. Type: `endpoint <- "http://statistics.gov.scot/sparql"` - create a variable to hold the url of the endpoint 
26. Type: `query <- "PREFIX dcat: <http://www.w3.org/ns/dcat#>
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
}"` - Create a variable to hold the SPARQL query string
25. Type: `qd <- SPARQL(endpoint,query)` - Use the sparql library to run the query and fetch the results into a list
26. Type: `alcodataframe <- qd$results` - Extract the results from the list as a dataframe
27. Click the `alcodataframe` object in the environment tab to view the dataframe
SUCCESS!
28. Type: `alcochart <- ggplot(df, aes(x=areaname, y=value) +
               geom_bar(stat='identity')` - We can now make a simple bar chart of this data
29. Type: `alcochart` - view the chart in the plot viewer
