# Data Guidelines
Safety Histogram is initialized with JSON data files that match the format created by [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md). The chart expects an [ADaM-esque](https://www.cdisc.org/system/files/members/standard/foundational/adam/analysis_data_model_v2.1.pdf) data structure by default, but can be customized to work with any dataset that contains one row per participant per time point per measure and includes the required columns specified below.

# Data Specification for Default Chart
The following columns are expected in a data file used to create an instance of Safety Histogram.

| Settings Variable | Variable            | Description                                   | Default | Required? |
|-------------------|---------------------|-----------------------------------------------|---------|-----------|
| id_col            | Participant ID      | Unique participant identifier                 | USUBJID | Y         |
| measure_col       | Measure             | Name of measure                               | TEST    | Y         |
| value_col         | Value               | Value of measure                              | STRESN  | Y         |
| unit_col          | Unit                | Unit of measure                               | STRESU  |           |
| normal_col_low    | Normal Range - Low  | Lower limit of expected measure normal values | STRNLO  |           |
| normal_col_high   | Normal Range - High | Upper limit of expected measure normal values | STRNHI  |           |

No customization is needed to initialize a chart when the `data` object contains all default variables above. Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `safetyHistogram('body', {}).init(data)`.