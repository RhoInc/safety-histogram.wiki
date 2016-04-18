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

#Custom appearance Settings
Three additional custom settings not used for data mapping are included in this library

##settings.start_value

##settings.rotateX

##settings.missingValues

#Webcharts Settings

| Parameter           | default                | details                                           |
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
| marks[0].per        | See Details            | Synced to current value of `settings.value_col`   |
| marks[0].attributes | {'fill-opacity': .75 } |                                                   |
| marks[0].summarizeX | "count"                |                                                   |
| marks[0].summarizeY | "mean"                 |                                                   |
| max_width           | 800                    |                                                   |
| aspect              | 1.66                   |                                                   |

#Controls
Default controls.


| Control Type | Column/Setting       | Control Object                                                                                                             |
|--------------|----------------------|----------------------------------------------------------------------------------------------------------------------------|
| Setting      | y.sort               | {label: "Sort Ptcpts", type: "dropdown", option: "y.sort", values: ["earliest", "alphabetical-descending"], require: true} |
| Filter       | AEBODSYS             | {label: "AEBODSYS", type: "subsetter", value_col: "AEBODSYS"}                                                              |
| Filter       | Subject ID           | {label: "Subject ID", type: "subsetter", value_col: "USUBJID"}                                                             |
| Filter       | Related to Treatment | {label: "Related to Treatment", type: "subsetter", value_col: "AEREL"}                                                     |
| Filter       | Severity             | {label: "Severity", type: "subsetter", value_col: "AESEV", multiple: true}                                                 |
