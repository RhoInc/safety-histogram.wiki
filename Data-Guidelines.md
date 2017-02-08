# Data Guidelines
Safety histograms are initialized using JSON data files that match the format created by [d3.csv()](https://github.com/mbostock/d3/wiki/CSV). The chart is configured to use the AdAM data standards by default, but can be customized to work with any data set contains one row per measure or interest, and includes the required columns shown [here](https://github.com/RhoInc/safety-histogram/wiki/Configuration#custom-data-mappings). 

# Data Specification for Default Chart
The following columns are expected in a data file used to create a safety histogram. 

| Settings Variable | Variable            | Description                                   | Default | Required? |
|-------------------|---------------------|-----------------------------------------------|---------|-----------|
| id_col            | Participant ID      | Unique participant identifier                 | USUBJID | Y         |
| time_col          | Measure Timing      | Timing of collection                          | VISITN  | Y         |
| measure_col       | Measure             | Name of measure                               | TEST    | Y         |
| value_col         | Value               | Value of measure                              | STRESN  | Y         |
| unit_col          | Unit                | Unit of measure                               | STRESU  | Y         |
| sex_col           | Sex                 | Participant sex                               | SEX     | Y         |
| race_col          | Race                | Participant race                              | RACE    | Y         |
| normal_col_low    | Normal Range - Low  | Lower limit of expected measure normal values | STRNLO  |           |
| normal_col_high   | Normal Range - High | Upper limit of expected measure normal values | STRNHI  |           |