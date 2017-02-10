**Wiki is currently being updated for the upcoming release of v2.0.0.**

#Overview
safety-histogram is a JavaScript library, built using Webcharts ([1](https://github.com/RhoInc/Webcharts), [2](https://github.com/RhoInc/webcharts-wrapper-boilerplate)), that creates an interactive histogram showing the distribution of lab measures, vital signs, and other measures related to safety in clinical trials. The chart uses [SDTM](http://www.cdisc.org/sdtm) data standards by default, but can be customized to use any data set that contains one record per person per measure. Full details about chart configuration are [here](Configuration).

End users can interact with the data in 5 ways:
1. Filter data by certain criteria
2. Display metadata on mouse-hover
3. Display normal ranges for certain variables
4. Display the number and percentage of participants included in the data
5. Expand data bars to show linked table containing details about individual subjects and their data

# User Requirements

## Filter by Measure
This drop-down menu is used to filter the lab variable that is displayed in the chart. The default measure is set to the first variable in the data set, but the default value can be adjusted to any measure upon the project team's request. Users can select any pre-defined measure in this filter.  Selecting a measure will display the range of the measure and the number of observations collected for this variable.
	
## Filter by Visit
This drop-down menu is used to filter the visit data that is displayed in the chart. The default visit is set to include data from all visits in the data set, but the default value can be adjusted to any visit upon the project team's request. Users can select any visit that is pre-defined in the data.  Selecting a visit will display the data collected during a particular visit.
	
## Filter by Site ID
This drop-down menu is used to filter the site data that is displayed in the chart. The default site ID is set to include data from all sites in the data set, but the default value can be adjusted to any site ID upon the project team's request. Users can select any pre-defined site ID in this filter.  Selecting a site ID will display the data collected at that site.
	
## Filter by Sex
This drop-down menu is used to filter the data that is displayed in the chart by sex. The default sex is set to include data from both female and male participants in the data set, but the default value can be adjusted to any sex upon the project team's request. Users can select any pre-defined sex in this filter.  Selecting a sex will display the data collected for either male, female, or all participants.
	
## Filter by Race
This drop-down menu is used to filter the data that is displayed in the chart by race. The default race is set to include data from all participants in the data set, but the default value can be adjusted to any race upon the project team's request. Users can select any pre-defined race in this filter.  Selecting a race will display the data collected for black, hispanic, white, other, or all participants.

## Filter by Open Queries
This drop-down menu is used to filter the data that is displayed in the chart by query status. The default query status is set to include data from all participants in the data set, but the default value can be adjusted to any sex upon the project team's request. Users can select to include data with or without open queries using this filter.  Selecting to view data with an open query will filter out records that are not tied to an open query in the data set, selecting to view data without an open query will filter out records tied to an open query, and all will present all records. 

## Total Participants Shown
Displayed under the header, this statement provides the total number of participants in the data set in integers as well as the percentage of participants shown to one decimal place. In the default view, all participant data is included in the chart, or 100%, unless the project team requests otherwise. When filters are used, the data shown in the histogram is manipulated and the number of participant records shown at the top of the page may increase or decrease, depending on the variable selected. 
	
## Normal Range Function
This feature highlights the normal ranges for the selected measure by displaying a gray rectangle behind the data. This rectangle represents the normal range for that measure and data that falls within the upper and lower limits of the range contains records of participants who are associated with results that are considered normal. Normal ranges are not shown by default , but the option can be activated by checking the normal ranges check box above the chart. If the data does not cite a normal range for a measure, the option to activate the normal range function is not available and the checkbox disappears.
	 
## Hover
By moving a mouse cursor over a bar in the chart, users can display metadata for some variables. Hovering the cursor over a particular bar will display the number of records for the measure in that bar's range in a statement below the chart.
		
## Linked Table
Clicking on a bar in the chart will open a table below the chart that contains a detailed listing of participant records. This linked table contains a standard set of default columns that appear consistently across all filters. When a bar is clicked the other available bars lighten, the table header defines the data included in the table, and the records appear in a table below the chart. When a user clicks outside of a bar, the detailed table disappears and the table header will prompt the user to "Click a bar for details."

Clicking on a bar will perform 3 actions:
* Display the raw data records, including the subject identifier, result, lower limit of normal, and upper limit of normal
* Lighten all of the bars not contained in the table
* Display the number of records for the measure underneath the chart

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
