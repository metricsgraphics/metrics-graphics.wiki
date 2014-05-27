> [Wiki](Home) ▸ [List of Options](List-of-Options#chart) ▸ **Chart**

## Chart

<a name="animate_on_load" href="Chart#wiki-animate_on_load">#</a> **animate_on_load**

Determines whether or not the line chart, or set of line charts in a multi-line chart, are animated on first load. If set to true, each line is animated from a flat line that is drawn at a line's median value to the line's final shape.

Possible values: {**false**, true}


<a name="area" href="Chart#wiki-top">#</a> **area**

Determines whether to fill the area below the line.

Possible values: {**true**, false}


<a name="baselines" href="Chart#wiki-baselines">#</a> **baselines**

Specifies whether to add any baselines to the chart. Baselines are horizontal lines that may specify, say, a goal or target to be reached. The option takes an array of objects, for instance:

```javascript
var adi_baselines = [{value:160000000, label:'a baseline'}]
moz_chart({
    ...
    baselines: adi_baselines,
})
```

<a name="chart_type" href="Chart#wiki-chart_type">#</a> **chart_type**

Specifies the chart type. When a chart of type _missing-data_ will display a message indicating that its data is currently unavailable. The [target](Chart#wiki-target) element for such a chart ought to have a class of _missing_ in order to display the background image.

Possible values: {**line**, point, missing-data}


<a name="decimals" href="Chart#wiki-decimals">#</a> **decimals**

The number of decimals to show in a rollover.

Possible values: {**2**, integer}