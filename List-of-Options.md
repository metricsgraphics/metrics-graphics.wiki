> [Home](https://github.com/mozilla/metrics-graphics#quick-start-guide) ▸ **List of Options**

In ``js/metricsgraphics.js``, a chart is built using a function called data_graphic, which is initialized with a set of default options. Any options that are passed to the function replace the default ones. Here is an example of a simple chart.

```
data_graphic({
    title: "Downloads",
    description: "This chart shows a time-series of downloads"
    data: downloads_data, \\ an array of objects
    width: 600,
    height: 250,
    target: '#downloads',
    x_accessor: 'date',
    y_accessor: 'value',
})
``` 

## List of Options

### [Axes](https://github.com/mozilla/metrics-graphics/wiki/Axes)
* <a href="Axes#wiki-inflator">inflator</a> - a multiplier for inflating max_x and max_y
* <a href="Axes#wiki-max_x">max_x</a> - the maximum x-value
* <a href="Axes#wiki-max_y">max_y</a> - the maximum y-value
* <a href="Axes#wiki-min_x">min_x</a> - the minimum x-value
* <a href="Axes#wiki-min_y">min_y</a> - the minimum y-value
* <a href="Axes#wiki-show_years">show_years</a> - determines whether to show years along the x-axis
* <a href="Axes#wiki-small_text">small_text</a> - coerces small text regardless of graphic size
* <a href="Axes#wiki-xax_count">xax_count</a> - the number of x-axis ticks
* <a href="Axes#wiki-xax_format">xax_format</a> - a function that formats the x-axis' labels
* <a href="Axes#wiki-x_label">x_label</a> - the label to show below the x-axis
* <a href="Axes#wiki-xax_tick_length">xax_tick_length</a> - the x-axis' tick length in pixels
* <a href="Axes#wiki-xax_units">xax_units</a> - a prefix symbol to be shown alongside the x axis' labels
* <a href="Axes#wiki-yax_count">yax_count</a> - the number of y-axis ticks
* <a href="Axes#wiki-yax_tick_length">yax_tick_length</a> - the y-axis' tick length in pixels
* <a href="Axes#wiki-y_label">y_label</a> - the label to show beside the y-axis
* <a href="Axes#wiki-y_scale_type">y_scale_type</a> - the y-axis scale type

### [Chart](https://github.com/mozilla/metrics-graphics/wiki/Chart)
* <a href="Chart#wiki-animate_on_load">animate_on_load</a> - determines whether the plot is transitioned on first-load
* <a href="Chart#wiki-area">area</a> - determines whether to fill the area below the line
* <a href="Chart#wiki-baselines">baselines</a> - horizontal lines that indicate, say, goals.
* <a href="Chart#wiki-chart_type">chart_type</a> - {line, histogram, point, missing-data}
* <a href="Chart#wiki-custom_line_color_map">custom_line_color_map</a> - maps an arbitrary set of lines to colors
* <a href="Chart#wiki-decimals">decimals</a> - the number of decimals to show in a rollover
* <a href="Chart#wiki-error">error</a> - does the chart have an error that we want to communicate to users
* <a href="Chart#wiki-format">format</a> - the format of the data object (count or percentage)
* <a href="Chart#wiki-interpolate">interpolate</a> - the interpolation function to use for rendering lines
* <a href="Chart#wiki-legend">legend</a> - an array of literals used to label lines
* <a href="Chart#wiki-legend_target">legend_target</a> - the DOM element to insert the legend in
* <a href="Chart#wiki-linked">linked</a> - used to link multiple charts together
* <a href="Chart#wiki-list">list</a> - automatically maps the data to x and y accessors
* <a href="Chart#wiki-markers">markers</a> - vertical lines that indicate, say, milestones
* <a href="Chart#wiki-max_data_size">max_data_size</a> - for use with _custom_line_color_map_
* <a href="Chart#wiki-point_size">point_size</a> - the radius of the dot that appears over an active data point
* <a href="Chart#wiki-rollover_callback">rollover_callback</a> - custom rollover function
* <a href="Chart#wiki-show_confidence_band">show_confidence_band</a> - determines whether to show a confidence band
* <a href="Chart#wiki-show_rollover_text">show_rollover_text</a> - should we show text for a data point on rollover
* <a href="Chart#wiki-target">target</a> - the DOM element to insert the chart in
* <a href="Chart#wiki-transition_on_update">transition_on_update</a> - gracefully transition the plot when its data changes

### [Data](https://github.com/mozilla/metrics-graphics/wiki/Data)
* <a href="Data#wiki-data">data</a> - the data object
* <a href="Data#wiki-missing_is_zero">missing_is_zero</a> - should missing observations be set to zeros
* <a href="Data#wiki-x_accessor">x_accessor</a> - the data element that's the x-accessor
* <a href="Data#wiki-y_accessor">y_accessor</a> - the data element that's the y-accessor

### [Layout](https://github.com/mozilla/metrics-graphics/wiki/Layout)
* <a href="Layout#wiki-buffer">buffer</a> - the padding around the chart
* <a href="Layout#wiki-bottom">bottom</a> - the size of the bottom margin
* <a href="Layout#wiki-height">height</a> - the chart's height
* <a href="Layout#wiki-left">left</a> - the size of the left margin
* <a href="Layout#wiki-right">right</a> - the size of the right margin
* <a href="Layout#wiki-small_height_threshold">small_height_threshold</a> - maximum height for a _small_ chart
* <a href="Layout#wiki-small_width_threshold">small_width_threshold</a> - maximum width for a _small_ chart
* <a href="Layout#wiki-top">top</a> - the size of the top margin
* <a href="Layout#wiki-width">width</a> - the chart's width

### [Scatterplot](https://github.com/mozilla/metrics-graphics/wiki/Scatterplot)
* <a href="Scatterplot#wiki-color_accessor">color_accessor</a> - the data element to use to map points to colors
* <a href="Scatterplot#wiki-color_range">color_range</a> - the range used to color different groups of points
* <a href="Scatterplot#wiki-point_size">point_size</a> - the radius of the dots in the scatterplot
* <a href="Scatterplot#wiki-size_accessor">size_accessor</a> - should point sizes be mapped to data
* <a href="Scatterplot#wiki-size_range">size_range</a> - the range of point sizes
* <a href="Scatterplot#wiki-lowess">lowess</a> - specifies whether to show a lowess line of best-fit
* <a href="Scatterplot#wiki-ls">ls</a> - specifies whether to show a least-squares line of best-fit


### [Histogram](https://github.com/mozilla/metrics-graphics/wiki/Histogram)
* <a href="Histogram#wiki-bar_margin">bar_margin</a> - the margin between bars
* <a href="Histogram#wiki-binned">binned</a> - specifies whether the histogram data is already binned
* <a href="Histogram#wiki-bins">bins</a> - the number of bins to use

### [Bar (work-in-progress)](https://github.com/mozilla/metrics-graphics/wiki/Bar)
* <a href="Bar#wiki-bar_height">bar_height</a> - bar height in pixels
* <a href="Bar#wiki-baseline_accessor">baseline_accessor</a> - the data element to map the baseline component to
* <a href="Bar#wiki-binned">binned</a> - determines whether the data is already binned
* <a href="Bar#wiki-dodge_accessor">dodge_accessor</a> - the data element to map the dodge component to
* <a href="Bar#wiki-outer_padding_percentage">outer_padding_percentage</a>
* <a href="Bar#wiki-padding_percentage">padding_percentage</a>
* <a href="Bar#wiki-predictor_accessor">predictor_accessor</a> - the data element to map the predictor component to
* <a href="Bar#wiki-predictor_proportion">predictor_proportion</a>