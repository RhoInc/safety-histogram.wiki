**Wiki is currently being updated for the upcoming release of v2.0.0.**

#Overview
safety-histogram is a JavaScript library, built using Webcharts ([1](https://github.com/RhoInc/Webcharts), [2](https://github.com/RhoInc/webcharts-wrapper-boilerplate)), that creates an interactive histogram showing the distribution of lab measures, vital signs, and other measures related to safety in clinical trials. The chart uses [SDTM](http://www.cdisc.org/sdtm) data standards by default, but can be customized to use any data set that contains one record per person per measure. Full details about chart configuration are [here](Configuration).

Users can:
* See the histogram for a single measure of interest
* See the number and percentage of participants displayed in the current view (updates with each user interaction)
* Change the the measure of interest, and see an updated chart
* Display metadata when hovering over a bar
* Click a bars in the histogram to show a linked listing of the underlying data
* Filter the histogram for selected criteria, and see an updated chart (optional)
* Show or hide normal ranges for the selected measure (optional)

#Typical Usage
A typical chart created with safety-histogram looks like this: 

![Example](https://github.com/RhoInc/safety-histogram/wiki/img/example.PNG)

Users can filter the histogram using the controls at the top of the page and can create a linked listing by clicking a bar. In the simplest case, using a dataset matching all default requirements, the chart can be created with a single line of code.

```javascript
safetyHistogram('#chartLocation', {}).init(data);
```

The code to load a delimited data set and initialize the chart above, with filters and simple data mappings, looks like this: 

```javascript
const settings =
    {filters:
        [   {value_col: 'VISIT',    label: 'Visit'},
        ,   {value_col: 'SITEID',   label: 'Site ID'},
        ,   {value_col: 'SEX',      label: 'Sex'},
        ,   {value_col: 'RACE',     label: 'Race'}
        ,   {value_col: 'QUERYFL',  label: 'Open Query?'}
        ]
    ,start_value: 'POTASSIUM'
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
        {value_col: 'queryDetails', label: 'Query Details'}]
    };

d3.csv('../data/ADBDS.csv', function(data) {
    data.forEach(function(d) {
        d.QUERYFL = (d.STRESN < d.STNRLO || d.STRESN > d.STNRHI) ? 'Y' : 'N';
        d.queryDetails = d.QUERYFL === 'Y' ? 'Query occurred on study day ' + d.DY + '.  Participant behaved querulously, registering a query-inducing ' + d.STRESN + '.': ' ';
    });

    safetyHistogram('#safety-histogram .content', settings).init(data);
});
```

Click [here](http://bl.ocks.org/jwildfire/f33aabd9b68cbf7fab506776129f019e) to open an interactive example.

#Examples

- [Safety Histogram using Sample Data](http://bl.ocks.org/jwildfire/f33aabd9b68cbf7fab506776129f019e)
- [Safety Histogram for ChartFoundry/React](http://bl.ocks.org/jwildfire/c9e2921843bd05064d3b24e0928a0048)
