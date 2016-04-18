# Data Guidelines
Safety Histograms are initialized using json data files matching the format created by [d3.csv()](https://github.com/mbostock/d3/wiki/CSV). The chart is configured to use the AdAM data standard by default, but can be customized to work with any data set contains one row per measure or interest, and includes the required columns shown below. 

| Variable            | Description                                   | settings variable | default | required? |
|---------------------|-----------------------------------------------|-------------------|---------|-----------|
| Participant ID      | Unique participant identifier                 | id_col            | USUBJID | Y         |
| Measure Timing      | Timing of collection                          | time_col          | VISITN  | Y         |
| Measure             | Name of measure                               | measure_col       | TEST    | Y         |
| Value               | Value of measure                              | value_col         | STRESN  | Y         |
| Unit                | Unit of measure                               | unit_col          | STRESU  | Y         |
| Sex                 | Participant Sex                               | sex_col           | SEX     | Y         |
| Race                | Participant Race                              | race_col          | RACE    | Y         |
| Normal Range - Low  | Lower limit of expected measure normal values | normal_col_low    | STRNLO  |           |
| Normal Range - High | Upper limit of expected measure normal values | normal_col_high   | STRNHI  |           |