# Get data from statistics.gov.scot via the cube csv download URL

1. On statistics.gov.scot go to the Alcohol related discharges dataset
2. right click on the entire dataset csv button and copy the URL
3. In RStudio create a new script
4. type `library(ggplot2)` to add the ggplot2 charting library
5. Type `library(tidyverse)` to add the tidyverse library
6. Type `alcohol_data <- read.csv(url("https://statistics.gov.scot/downloads/cube-table?uri=http%3A%2F%2Fstatistics.gov.scot%2Fdata%2Falcohol-related-discharge"))` Where the url is the url of the cube download
7. Check that the alcohol_data dataframe has loaded correctly by looking in the environment
8. Filter the data to only show Scotland data and hospital discharges `alcohol_data_scot_disch <- alcohol_data %>%
                        filter(FeatureCode == "S92000003") %>%
                        filter(Units == "Hospital Discharges")`
9. View the dataframe `alcohol_data_scot_disch' to make sure it looks how we want it to
10 Type: `alco_chart <- ggplot(alcohol_data_scot_disch, aes(x=DateCode, y = Value, group = FeatureCode)) +
          geom_line(stat="identity")` to create the chart of the data
11. Type: `alco_chart` to view the data