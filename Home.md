#Overview
safety-histogram is a JavaScript library, built using Webcharts ([1](https://github.com/RhoInc/Webcharts), [2](https://github.com/RhoInc/webcharts-wrapper-boilerplate)), that creates an interactive histogram showing the distribution of lab measures, vital signs, and other measures related to safety in clinical trials. The chart uses [AdAM](http://www.cdisc.org/adam) data standards by default, but can be customized to use any data set that contains one record per person per measure. Full details about chart configuration are [here](Configuration).


#Typical Usage
A typical chart created with safety-histogram looks like this: 

![Example](https://github.com/RhoInc/safety-histogram/wiki/img/example.PNG)

Users can filter the histogram using the controls at the top of the page and can create a linked listing by clicking a bar. The code to initialize the chart looks like this: 

```javascript

   var div = 'body';
    var settings = {
        time_col: "VISITNUM",
        measure_col: "test",
        value_col: "stresn",
        unit_col: "stresu"
    };

    var dataFile = 'labs_vitals.csv';
    d3.csv(dataFile, function (data){
        safetyHistogram(div, settings).init(data);
    });
```

Click [here](http://bl.ocks.org/jwildfire/f33aabd9b68cbf7fab506776129f019e) to open an interactive version of the chart shown here. 

#Examples

- [Safety Histogram using Sample Data](http://bl.ocks.org/jwildfire/f33aabd9b68cbf7fab506776129f019e)
- [Safety Histogram for ChartFoundry/React](http://bl.ocks.org/jwildfire/c9e2921843bd05064d3b24e0928a0048)
