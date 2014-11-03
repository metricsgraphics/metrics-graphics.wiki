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
* <a href="Axes#wiki-show_years">show_years</a> - determines whether to show the year on the x-axis below the first month of the year's label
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
* <a href="Chart#wiki-animate_on_load">animate_on_load</a>
* <a href="Chart#wiki-area">area</a>
* <a href="Chart#wiki-baselines">baselines</a>
* <a href="Chart#wiki-chart_type">chart_type</a>
* <a href="Chart#wiki-custom_line_color_map">custom_line_color_map</a>
* <a href="Chart#wiki-decimals">decimals</a>
* <a href="Chart#wiki-error">error</a>
* <a href="Chart#wiki-format">format</a>
* <a href="Chart#wiki-interpolate">interpolate</a>
* <a href="Chart#wiki-legend">legend</a>
* <a href="Chart#wiki-legend_target">legend_target</a>
* <a href="Chart#wiki-linked">linked</a>
* <a href="Chart#wiki-list">list</a>
* <a href="Chart#wiki-markers">markers</a>
* <a href="Chart#wiki-max_data_size">max_data_size (TBA)</a>
* <a href="Chart#wiki-point_size">point_size</a>
* <a href="Chart#wiki-rollover_callback">rollover_callback</a>
* <a href="Chart#wiki-show_confidence_band">show_confidence_band</a>
* <a href="Chart#wiki-show_rollover_text">show_rollover_text</a>
* <a href="Chart#wiki-target">target</a>
* <a href="Chart#wiki-transition_on_update">transition_on_update</a>

### [Data](https://github.com/mozilla/metrics-graphics/wiki/Data)
* <a href="Data#wiki-data">data</a>
* <a href="Data#wiki-missing_is_zero">missing_is_zero</a>
* <a href="Data#wiki-x_accessor">x_accessor</a>
* <a href="Data#wiki-y_accessor">y_accessor</a>

### [Layout](https://github.com/mozilla/metrics-graphics/wiki/Layout)
* <a href="Layout#wiki-buffer">buffer</a>
* <a href="Layout#wiki-bottom">bottom</a>
* <a href="Layout#wiki-height">height</a>
* <a href="Layout#wiki-left">left</a>
* <a href="Layout#wiki-right">right</a>
* <a href="Layout#wiki-small_height_threshold">small_height_threshold</a>
* <a href="Layout#wiki-small_width_threshold">small_width_threshold</a>
* <a href="Layout#wiki-top">top</a>
* <a href="Layout#wiki-width">width</a>

### [Scatterplot](https://github.com/mozilla/metrics-graphics/wiki/Scatterplot)
* <a href="Scatterplot#wiki-color_accessor">color_accessor (TBA)</a>
* <a href="Scatterplot#wiki-color_range">color_range (TBA)</a>
* <a href="Scatterplot#wiki-point_size">point_size (TBA)</a>
* <a href="Scatterplot#wiki-size_accessor">size_accessor (TBA)</a>
* <a href="Scatterplot#wiki-size_range">size_range (TBA)</a>
* <a href="Scatterplot#wiki-lowess">lowess (TBA)</a>
* <a href="Scatterplot#wiki-ls">ls (TBA)</a>


### [Histogram](https://github.com/mozilla/metrics-graphics/wiki/Histogram)
* <a href="Histogram#wiki-bar_margin">bar_margin</a>
* <a href="Histogram#wiki-binned">binned</a>
* <a href="Histogram#wiki-bins">bins</a>

### [Bar](https://github.com/mozilla/metrics-graphics/wiki/Bar)
* <a href="Bar#wiki-padding_percentage">padding_percentage</a>
* <a href="Bar#wiki-outer_padding_percentage">outer_padding_percentage</a>
