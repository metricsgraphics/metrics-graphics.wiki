> [Home](https://github.com/mozilla/metrics-graphics#resources) ▸ [List of Options](List-of-Options#graphic) ▸ **Graphic**

## Graphic Options

<a name="aggregate_rollover" href="Graphic#wiki-aggregate_rollover">#</a> **aggregate_rollover**

Links the lines in a multi-line graphic, thereby triggering the points in all of the lines that share the same x-axis value.

Possible values: {**false**, true}


<a name="animate_on_load" href="Graphic#wiki-animate_on_load">#</a> **animate_on_load**

Determines whether or not the line chart, or set of line charts in a multi-line chart, are animated on first load. If set to true, each line is animated from a flat line that is drawn at a line's median value to the line's final shape.

Possible values: {**false**, true}


<a name="area" href="Graphic#wiki-top">#</a> **area**

Determines whether to fill the area below the line. _Note: does not work on multi-line charts._

Possible values: {**true**, false}


<a name="baselines" href="Graphic#wiki-baselines">#</a> **baselines**

Specifies whether to add any baselines to the chart. Baselines are horizontal lines that may specify, say, a goal or target to be reached. The option takes an array of objects, for instance:

```javascript
var adi_baselines = [{value:160000000, label:'a baseline'}];
MG.data_graphic({
    ...
    baselines: adi_baselines
})
```

<a name="chart_type" href="Graphic#wiki-chart_type">#</a> **chart_type**

Specifies the graphic type. When a graphic is of type _missing-data_ it display a message indicating that its data is currently unavailable. If you would like the graphic to show a placeholder background image as well, you may wish to use [the one in the examples](https://github.com/mozilla/metrics-graphics/tree/master/examples/images). We will be replacing the image with a SVG placeholder soon that will be part of the library (see [issue #284](https://github.com/mozilla/metrics-graphics/issues/284)).

Possible values: {**'line'**, 'histogram', 'point', 'bar', 'missing-data'}

<a name="color" href="Graphic#wiki-color">#</a> **color** / **colors**

Specifies a color corresponding to the data array. You can use `color` or `colors` interchangeably. Takes in the usual color strings used in browsers - hex, rgba, etc. If you provide an array of strings, the position of the string corresponds to the position of the data array.

```javascript
MG.data_graphic({
  data: [[{y:...}...],[{y:...}]],
  color: ['tomato', '#CCFFFF']
})

```

Possible values: {_string_, _array of strings_}


<a name="custom_line_color_map" href="Graphic#wiki-custom_line_color_map">#</a> **custom_line_color_map**

Allows an arbitrary mapping of lines to colors, which can be useful when updating a particular graphic's container with new data, where the new data removes one or more line series and you need to maintain the existing mapping of lines to colors. For instance, setting this option to [2,3] will map line 1 to color 2 and line 2 to color 3, rather than applying the default behavior, which is to map line 1 to color 1 and line 2 to color 2.

To avoid zombie lines, make sure you also set [max_data_size](Graphic#wiki-max_data_size) to the number of possible lines.


<a name="decimals" href="Graphic#wiki-decimals">#</a> **decimals**

The number of decimals to show in a rollover.

Possible values: {**2**, _number_}


<a name="error" href="Graphic#wiki-error">#</a> **error**

If set, the graphic will show an error icon and log the error to the console.

Possible values: {_string_}


<a name="format" href="Graphic#wiki-format">#</a> **format**

Sets the format of the data object, which is to say, counts or percentages.

Possible values: {**'count'**, 'percentage'}


<a name="full_height" href="Graphic#wiki-full_height">#</a> **full_height**

Sets the graphic's height to that of the parent element's and then resizes the graphic dynamically as the window size changes.

Possible values: {**false**, true}


<a name="full_width" href="Graphic#wiki-full_width">#</a> **full_width**

Sets the graphic's width to that of the parent element's and then resizes the graphic dynamically as the window size changes.

Possible values: {**false**, true}


<a name="interpolate" href="Graphic#wiki-interpolate">#</a> **interpolate**

The interpolation function to use when rendering lines. See <a href="https://github.com/mbostock/d3/wiki/SVG-Shapes#line_interpolate">here</a>. When `missing_is_hidden` is set to `true`, the `interpolate` value is ignored.

Possible values (v2.9 and earlier): {**'cardinal'**, 'linear', 'linear-closed', 'step', 'step-before', 'step-after', 'basis', 'basis-open', 'basis-closed', 'bundle', 'cardinal-open', 'cardinal-closed', 'monotone'}

Possible values (v2.10 and later): {**d3.curveCatmullRom.alpha(0)**, d3.curveLinearClosed, d3.curveStep, d3.curveStepBefore, d3.curveStepAfter, d3.curveBasis, d3.curveBasisOpen, d3.curveBasisClosed, d3.curveBundle, d3.curveCardinal, d3.curveCardinalOpen, d3.curveCardinalClosed, d3.curveMonotoneX, d3.curveCatmullRomClosed, d3.curveCatmullRomOpen}

As of v2.10, which depends on D3 4.x, this option takes a function rather than a string. [See this](https://github.com/d3/d3/blob/master/CHANGES.md#shapes-d3-shape).


<a name="interpolate_tension" href="Graphic#wiki-interpolate_tension">#</a> **interpolate_tension**

Modifying the interpolator's tension allows you to fix lines that exhibit artifacts due to your data being irregular. See <a href="https://github.com/mbostock/d3/wiki/SVG-Shapes#line_tension">the D3 documentation</a> for more. The default tension is 0.7.

This option is available in v2.3+.

This option has been deprecated as of v2.10. You should now pass this value as an argument to <a href="Graphic#wiki-interpolate">interpolate</a> as [described here](https://github.com/d3/d3/blob/master/CHANGES.md#shapes-d3-shape).

Possible values: {**0.7**, [0, 1]}



<a name="legend" href="Graphic#wiki-legend">#</a> **legend**

An array of labels to associate with the passed-in data. If ``legend_target`` is set, the specified element is populated with the legend. Otherwise, each line will show the label beside it. The latter feature is available from v2.4 onwards.

![](http://metricsgraphicsjs.org/images/legend.png)


<a name="legend_target" href="Graphic#wiki-legend_target">#</a> **legend_target**

When set, the specified container will be populated with the generated legend. For example

```
MG.data_graphic({
    legend: ['Line 3','Line 2','Line 1'],
    legend_target: '.legend'
});
```

<a name="linked" href="Graphic#wiki-linked">#</a> **linked**

Links together all other graphs whose _linked_ option is set to true. When one graphic in that set is rolled over, the corresponding values in the other graphics are also rolled over.

Possible values: {**false**, true}


<a name="linked_format" href="Graphic#wiki-linked_format">#</a> **linked_format**

When the _linked_ option is set to true, the rollovers in a time-series graphics are set to ``roll_%Y-%m-%d`` by default. This option allows one to override the format so that graphics that have finer granularity, e.g. minutes, can also be linked.

Possible values: {**'%Y-%m-%d'**, _string_}

<a name="list" href="Graphic#wiki-list">#</a> **list**

When set to true, the first element in each object in the data file is set as the x-accessor and the second one is set as the y-accessor.

Possible values: {**false**, true}


<a name="markers" href="Graphic#wiki-markers">#</a> **markers**

Sets the marker lines, which are vertical lines that identify, say, events or dates worth annotating.  The option takes an array of objects, for instance:

```javascript
var release_markers = [
    {'date': new Date('2014-02-01'), 'label': '1st Milestone'},
    {'date': new Date('2014-03-15'), 'label': '2nd Milestone'}
];

MG.data_graphic({
    ...
    markers: release_markers
})
```

As of v2.7, markers take an optional click property, for instance:

```javascript
var clickity = function() {
    window.open('https://www.youtube.com/watch?v=dQw4w9WgXcQ', '_blank');
};

var markers = [
    {'date': new Date('2014-02-01'), 'label': 'Expedition begins'},
    {'date': new Date('2014-03-15'), 'label': 'Loch Ness Monster spotted!', 'click': clickity}
];
```

<a name="max_data_size" href="Graphic#wiki-max_data_size">#</a> **max_data_size**

Explicitly specify the maximum number of possible line series in the graphic, for use with [custom_line_color_map](Graphic#wiki-custom_line_color_map). Say you're plotting two lines, and you set your custom color map to [1,4]. Make sure you specify that as follows:

```javascript
MG.data_graphic({
    ...
    custom_line_color_map: [1,4],
    max_data_size: 4
});
```

Possible values: {**null**, _number_}


<a name="missing_text" href="Graphic#wiki-missing_text">#</a> **missing_text**

The text to display for missing graphics. By default, the text reads: Data currently missing or unavailable.


<a name="show_missing_background" href="Graphic#wiki-show_missing_background">#</a> **show_missing_background**

If set to true, a mock line chart is generated and set as the background of missing graphics.

Possible values: {**true**, false}


<a name="mouseover" href="Graphic#wiki-mouseover">#</a> **mouseover**

An optional function, called whenever a rollover is triggered. The function might perform custom formatting on the rollover text, for instance:

```javascript
MG.data_graphic({
    ...
    mouseover: function(d, i) {
        //custom format the rollover text, show days
        var prefix = d3.formatPrefix(d.value);
        $('div#custom-rollover svg .mg-active-datapoint')
            .html('Day ' + (i+1) + ' &nbsp; '
                + prefix.scale(d.value).toFixed(2) + prefix.symbol);
    }
})
```

<a name="mousemove" href="Graphic#wiki-mousemove">#</a> **mousemove**

An optional function, called whenever a rollover is triggered on mousemove.

<a name="mouseout" href="Graphic#wiki-mouseout">#</a> **mouseout**

An optional function, called whenever a rollover is triggered on mouseout.


<a name="point_size" href="Graphic#wiki-point_size">#</a> **point_size**

The radius of the dot that appears when the mouse hovers on a data point.

Possible values: {**2.5**, _number_}


<a name="rollover_callback" href="Graphic#wiki-rollover_callback">#</a> **rollover_callback**

Deprecated as of v2.0. Please refer to <a href="Graphic#wiki-mouseover">mouseover</a>, <a href="Graphic#wiki-mousemove">mousemove</a> and <a href="Graphic#wiki-mouseout">mouseout</a>.

<a name="rollover_time_format" href="Graphic#wiki-rollover_time_format">#</a> **rollover_time_format**

Custom time format to use in rollovers (using the same format as <a href="http://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html">strftime</a>), overriding the auto-detected interval. For instance:

```javascript
MG.data_graphic({
    ...
    rollover_time_format: "%b %e, %Y  %H:%M:%S" // e.g. May 21, 2018 12:43:00
})
```

<a name="show_confidence_band" href="Graphic#wiki-show_confidence_band">#</a> **show_confidence_band**

When enabled, each line in a line chart shows an optional confidence band around it. The option takes an array of two elements that specify the names of the the lower and upper elements in the data file, for instance:

```javascript
MG.data_graphic({
    ...
    show_confidence_band: ['lower', 'upper']
})
```


<a name="show_rollover_text" href="Graphic#wiki-show_rollover_text">#</a> **show_rollover_text**

Determines whether or not to show any text when a data point is rolled over.

Possible values: {**true**, false}


<a name="show_tooltips" href="Graphic#wiki-show_tooltips">#</a> **show_tooltips**

Determines whether or not to show a chart's [description], as set in ``description``, in a tooltip. Note (v2.3+): If you do not wish to use jQuery, set this to false. Only tooltips and the button layout depend on jQuery.

Possible values: {**true**, false}


<a name="target" href="Graphic#wiki-target">#</a> **target**

The ID or class name of the DOM element in which the graphic will be added, for instance _#the-chart_.

Possible values: {**'#viz'**, _string_}


<a name="transition_on_update" href="Graphic#wiki-transition_on_update">#</a> **transition_on_update**

When enabled, the set of lines in a graphic are animated from their old positions to the new ones, whenever their data is updated due to user-action.

Possible values: {**true**, false}


<a name="x_rollover_format" href="Graphic#wiki-x_rollover_format">#</a> **x_rollover_format**

A string or function that formats the x-accessor's rollover text. Strings are formatted according to D3's number or time format, depending on the object's type. See [these examples](http://metricsgraphicsjs.org/examples.htm#rollovers).


<a name="x_rug" href="Graphic#wiki-x_rug">#</a> **x_rug**

When enabled, a rug plot will be displayed along the x axis.

Possible values: {**false**, true}


<a name="y_rollover_format" href="Graphic#wiki-y_rollover_format">#</a> **y_rollover_format**

A string or function that formats the y-accessor's rollover text. Strings are formatted according to D3's number or time format, depending on the object's type. See [these examples](http://metricsgraphicsjs.org/examples.htm#rollovers).



<a name="y_rug" href="Graphic#wiki-y_rug">#</a> **y_rug**

When enabled, a rug plot will be displayed along the y axis.

Possible values: {**false**, true}


<a name="brush" href="Graphic#wiki-brush">#</a> **brush**

Add brushing function for this chart. Could be set as 'xy', 'x', 'y' to restrict axis.

Possible values: {**null**, 'xy', 'x', 'y'}


<a name="zoom_target" href="Graphic#wiki-zoom_target">#</a> **zoom_target**

Zooming target of brushing function. If not set the default is to zoom the current chart.

Possible values: {**null**, _object_}