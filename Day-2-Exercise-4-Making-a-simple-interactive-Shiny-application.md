# Making our previous Shiny application interactive

1. We're going to use the file from exercise 3, so save a copy of it with a different filename

2. In the server function, remove the bit that filters the year, and rename the variable to just `recycling_data`. That bit should now look like this:

`recycling_data <- recycling_data %>%
    filter(Indicator..municipal.waste. == 'Waste Recycled') %>%
    filter(FeatureCode != 'S92000003')`

