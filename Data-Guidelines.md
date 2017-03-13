# Data Guidelines
Safety Histogram is initialized with JSON data files that match the format created by [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md). The chart expects an [ADaM-esque](https://www.cdisc.org/system/files/members/standard/foundational/adam/analysis_data_model_v2.1.pdf) data structure by default, but can be customized to work with any dataset that contains one row per participant per time point per measure and includes the required columns specified below.

# Default Chart

The following columns are expected in a data file used to create an instance of AE Timelines. An example chart using this configuration is found [here](https://rhoinc.github.io/viz-library/examples/0008-safetyExplorer-default/safety-histogram/).

## Data Specification
| Settings Variable | Variable            | Default | Required? |
|-------------------|---------------------|---------|-----------|
| id_col            | Participant ID      | USUBJID | Y         |
| measure_col       | Measure             | TEST    | Y         |
| value_col         | Value               | STRESN  | Y         |
| unit_col          | Unit                | STRESU  |           |
| normal_col_low    | Normal Range - Low  | STRNLO  |           |
| normal_col_high   | Normal Range - High | STRNHI  |           |

## Settings
No customization is needed to initialize a chart when the `data` object contains all default variables above.
Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `safetyHistogram('body', {}).init(data)`.

# Customized Chart with Queries
The following data specs and chart settings can be used to create a chart with several custom filters, including Sex, Race and Query Status. An example chart using this configuration is found [here](https://rhoinc.github.io/viz-library/examples/0011-safetyExplorer-queries/safety-histogram/).

## Data Specification
| Settings Variable | Variable            | Default | Required? |
|-------------------|---------------------|---------|-----------|
| id_col            | Participant ID      | USUBJID | Y         |
| measure_col       | Measure             | TEST    | Y         |
| value_col         | Value               | STRESN  | Y         |
| unit_col          | Unit                | STRESU  |           |
| normal_col_low    | Normal Range - Low  | STRNLO  |           |
| normal_col_high   | Normal Range - High | STRNHI  |           |
| filter            | Visit               | VISIT   | Y         |
| filter            | Site ID             | SITEID  | Y         |
| filter            | Treatment Arm       | ARM     | Y         |
| filter            | Sex                 | SEX     | Y         |
| filter            | Race                     | RACE         | Y         |
| filter            | Query Flag ("Y" for yes) | QUERYFL      | Y         |
| filter            | Query Details            | QUERYDETAILS | Y         |

## Settings Object
```
  {filters:
                [   {value_col: 'VISIT',    label: 'Visit'},
                ,   {value_col: 'ARM', label: 'Arm'}
                ,   {value_col: 'SITEID', label: 'Site ID'}
                ,   {value_col: 'SEX', label: 'Sex'}
                ,   {value_col: 'RACE', label: 'Race'}
                ,   {value_col: 'QUERYFL', label: 'Open Query?'}]
            ,details: [
                {value_col: 'USUBJID'     , label: 'Subject ID'},
                {value_col: 'SITEID'      , label: 'Site ID' },
                {value_col: 'SEX'         , label: 'Sex'    },
                {value_col: 'RACE'        , label: 'Race'   },
                {value_col: 'VISIT'       , label: 'Visit'  },
                {value_col: 'DY'          , label: 'Study Day' },    
                {value_col: 'STNRLO'      , label: 'LLN' },
                {value_col: 'STRESN'      , label: 'Result'}, 
                {value_col: 'STNRHI'      , label: 'ULN' },
                {value_col: 'STRESU'      , label: 'Units' },
                {value_col: 'QUERYDETAILS', label: 'Query Details'}]
            }
```