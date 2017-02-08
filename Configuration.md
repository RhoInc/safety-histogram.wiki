#Custom Renderer Settings
Several custom settings that are not available in the base Webcharts library have been added to the safety histogram chart to facilitate data mapping. Default values are provided to map data from the AdAM data standard to the w
Webcharts configuration object. The defaults can be overwritten to use other data standards by the user, when initializing a chart.

#value_col: 'STRESN',
#measure_col: 'TEST',
#unit_col: 'STRESU',
#normal_range: true,
#normal_col_low: 'STNRLO',
#normal_col_high: 'STNRHI',
#id_col: 'USUBJID',
#filters: null,
#details: null,
#start_value: null,
#missingValues: ['','NA','N/A'],

# Webcharts Settings 
Many webcharts appearence settings are set by default in [this file](). Defaults are as follows, and can be overwritten by the user: 

```javascript
  //Standard webcharts settings
    x:{
        'column':null, // set in syncSettings()
        'label':null, // set in syncSettings()
        'type':'linear',
        'bin':25,
        'behavior':'flex',
        'format':'.1f'
    },
    y:{
        'label':'# of Observations',
        'type':'linear',
        'behavior': 'flex',
        'column':'',
        'domain':[0,null]
    },
    marks:[
        {
            'per':[], // set in syncSettings()
            'type':'bar',
            'summarizeY':'count',
            'summarizeX':'mean',
            'attributes':{'fill-opacity':0.75}
        }
    ],
    aspect: 3
```