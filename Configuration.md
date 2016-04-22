#Custom Data Mappings
Several custom settings that are not available in the base Webcharts library have been added to the safety histogram chart to facilitate data mapping. Default values are provided to map data from the AdAM data standard to the w
Webcharts configuration object. The defaults can be overwritten to use other data standards by the user, when initializing a chart.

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

#Custom appearance Settings
Two additional custom settings, not used for data mapping, are included in this library.

| Parameter           | Default                | Details                                           |
|---------------------|------------------------|---------------------------------------------------|
| start_value            | null                   | Specifies a value of `settings.measure_col` to be displayed when the chart is loaded                                                   |
| missingValues         | ["NA",""]               | An array of values (found in `settings.value_col`) to be ignored when rendering the histogram                                        |

# Webcharts Settings 
The following Webcharts settings are provided by default, but can be overwritten by the user when initializing the chart. Additional documentation for each setting is available in the [Webcharts wiki](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) 

| Parameter           | Default                | Details                                           |
|---------------------|------------------------|---------------------------------------------------|
| x.label             | null                   |                                                   |
| x.type              | 'linear'               |                                                   |
| x.bin               | 25                     |                                                   |
| x.behavior          | flex                   |                                                   |
| x.format            | '.1f'                  |                                                   |
| x.label             | _See details_          | Synced to current value of `settings.start_value` |
| x.column            | _See details_          | Synced to current value of `settings.value_col`   |
| y.label             | '# of Measures'        |                                                   |
| y.type              | 'linear'               |                                                   |
| y.column            | null                   |                                                   |
| y.domain            | [0,null]               | Require y-axis to start at 0.                     |
| legend.mark         | "square"               |                                                   |
| legend.label        | "cohort"               |                                                   |
| marks[0].type       | "bar"                  |                                                   |
| marks[0].per        | _See details_          | Synced to current value of `settings.value_col`   |
| marks[0].attributes | {'fill-opacity': .75 } |                                                   |
| marks[0].summarizeX | "count"                |                                                   |
| marks[0].summarizeY | "mean"                 |                                                   |
| max_width           | 800                    |                                                   |
| aspect              | 1.66                   |                                                   |

#Controls
Default controls are based on columns established in the [custom data mappings](Configuration#custom-data-mappings). 


| Control Type | Column/Setting       | Control Object                                                                                                             |
|--------------|----------------------|----------------------------------------------------------------------------------------------------------------------------|
| Filter       | `settings.measure_col`| {label: "Lab test", type: "subsetter"}                                                              |
| Filter       | `settings.sex_col`           | {label: "Sex", type: "subsetter"}                                                             |
| Filter       | `settings.race_col` | {label: "Race", type: "subsetter"}                                                     |
| Filter       | `settings.time_col` | {label: "Visit", type: "subsetter",  multiple: true}                                                 |
