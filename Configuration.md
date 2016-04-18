#Custom Data Mappings
Several custom settings that are not available in the base Webcharts library have been added to the safety histogram chart to facilitate data mapping. Default values are provided to map data from the AdAM data standard to the webcharts configuration object. The defaults can be overwritten to use other data standards by the user when initializing a chart.

| Settings variable | Variable            | Description                                   | default | required? |
|-------------------|---------------------|-----------------------------------------------|---------|-----------|
| id_col            | Participant ID      | Unique participant identifier                 | USUBJID | Y         |
| time_col          | Measure Timing      | Timing of collection                          | VISITN  | Y         |
| measure_col       | Measure             | Name of measure                               | TEST    | Y         |
| value_col         | Value               | Value of measure                              | STRESN  | Y         |
| unit_col          | Unit                | Unit of measure                               | STRESU  | Y         |
| sex_col           | Sex                 | Participant Sex                               | SEX     | Y         |
| race_col          | Race                | Participant Race                              | RACE    | Y         |
| normal_col_low    | Normal Range - Low  | Lower limit of expected measure normal values | STRNLO  |           |
| normal_col_high   | Normal Range - High | Upper limit of expected measure normal values | STRNHI  |           |

#Webcharts Settings



#Controls