Objective - we're going to use the SPARQL query that we wrote earlier to get data automatically into R

## In RStudio

1. Create a new R Script file called `exercise_4_1.R`
2. Type: `library(SPARQL)` - add the sparql library
3. Type: `endpoint <- "http://statistics.gov.scot/sparql"` - create a variable to hold the url of the endpoint 
4. Type: `query <- ""`
5. Paste the query from exercise 3 in between the quotes: 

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

`SELECT ?areaname ?value`

`WHERE {`

`   ?obs  <http://purl.org/linked-data/cube#dataSet> <http://statistics.gov.scot/data/alcohol-related-discharge> ;`

`         <http://statistics.gov.scot/def/measure-properties/ratio> ?value ;`

`         <http://purl.org/linked-data/sdmx/2009/dimension#refArea> ?area ;`

`         <http://purl.org/linked-data/sdmx/2009/dimension#refPeriod> <http://reference.data.gov.uk/id/government-`year/2016-2017> .`

`  ?area rdfs:label ?areaname ;`

`  	 <http://statistics.data.gov.uk/def/statistical-entity#code> <http://statistics.gov.scot/id/statistical-`entity/S12>`        
                                                                                         
`}"`

6. Type: `qd <- SPARQL(endpoint,query)` - Use R's sparql library to run the query and fetch the results into a list
7. Type: `alcodataframe <- qd$results` - Extract the results from the list as a dataframe
8. Click the `alcodataframe` object in the environment tab to view the dataframe
9. Type: `alcochart <- ggplot(df, aes(x=areaname, y=value) +
               geom_bar(stat='identity')` - We can now make a simple bar chart of this data
10. Type: `alcochart` - view the chart in the plot viewer