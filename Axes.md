> [Home](https://github.com/mozilla/metrics-graphics#resources) ▸ [List of Options](List-of-Options#axes) ▸ **Axes**

## Axes Options

<a name="axes_not_compact" href="Axes#wiki-axes_not_compact">#</a> **axes_not_compact**

Determines whether to show compact or non-compact axes. Non-compact axes cover the length of the plot area (left) whereas compact axes cover the length of the auto-generated ticks (right). This option is available as of v2.7.

![axes_not_compact](http://metricsgraphicsjs.org/images/axes_not_compact.jpg)

Possible values: {**true**, false}


<a name="european_clock" href="Axes#wiki-european_clock">#</a> **european_clock**

Determines whether to show axis labels using a 24-hour clock, rather than AM/PM. This option is available as of v2.7.


Possible values: {**false**, true}


<a name="inflator" href="Axes#wiki-inflator">#</a> **inflator**

A multiplier for inflating max_x and max_y.

Possible values: {**10/9**, _number_}


<a name="max_x" href="Axes#wiki-max_x">#</a> **max_x**

The maximum x-value. By default, the value is inferred from the dataset. 

Possible values: {**null**, _number_}


<a name="max_y" href="Axes#wiki-max_y">#</a> **max_y**

The maximum y-value. By default, the value is inferred from the dataset. 

Possible values: {**null**, _number_}


<a name="min_x" href="Axes#wiki-min_x">#</a> **min_x**

The minimum x-value. By default, the value is inferred from the dataset. 

Possible values: {**null**, _number_}


<a name="min_y" href="Axes#wiki-min_y">#</a> **min_y**

The minimum y-value. By default, the value is inferred from the dataset, though if the minimum y-value greater than 0, it is set to 0.

Possible values: {**null**, _number_}

<a name="min_y" href="Axes#wiki-min_y_from_data">#</a> **min_y_from_data**

If set, y-axis will start at the data's minimum value rather than at 0.

Possible values: {**false**, true}




<a name="show_year_markers" href="Axes#wiki-show_year_markers">#</a> **show_year_markers**

Determines whether to show the year markers along the x-axis. Year markers are vertical lines that allow you to visually segment a time-series by year. Available as of v2.3.

Possible values: {**false**, true}


<a name="show_years" href="Axes#wiki-show_years">#</a> **show_years**

Deprecatad as of v2.1. Please refer to <a href="Axes#wiki-show_secondary_x_label">show_secondary_x_label</a>.

Determines whether to show the year on the x-axis below the first month of the year's label.

Possible values: {**true**, false}


<a name="show_secondary_x_label" href="Axes#show_secondary_x_label">#</a> **show_secondary_x_label**

Determines whether to show the year, or another unit of time in the case of smaller series, on the x-axis below the x-axis labels.

Possible values: {**true**, false}


<a name="small_text" href="Axes#wiki-small_text">#</a> **small_text**

Deprecatad as of v2.8. Coerces small text regardless of graphic size.

Possible values: {**false**, true}


<a name="x_extended_ticks" href="Axes#wiki-x_extended_ticks">#</a> **x_extended_ticks**

Determines whether to extend the x-axis ticks across the chart.

Possible values: {**false**, true}


<a name="x_axis" href="Axes#wiki-x_axis">#</a> **x_axis**

Determines whether to display the x-axis.

Possible values: {**true**, false}


<a name="x_label" href="Axes#wiki-x_label">#</a> **x_label**

The label to show below the x-axis.

Possible values: {**null**, _string_}



<a name="xax_count" href="Axes#wiki-xax_count">#</a> **xax_count**

The number of x-axis ticks. The actual number of ticks will be as close to the specified number as possible. 

Possible values: {**6**, _number_}


<a name="xax_format" href="Axes#wiki-xax_format">#</a> **xax_format**

A function that formats the x-axis' labels. By default, the x-axis is assumed to be a time-series and the labels are formatted by showing the full month name followed by the day.

```javascript
// it returns function to format date objects
d3.time.format('%b %d')
```


For the full list of directives for formatting time, refer to [this list](https://github.com/mbostock/d3/wiki/Time-Formatting). A custom function may be passed in.



<a name="xax_start_at_min" href="Axes#wiki-xax_start_at_min">#</a> **xax_start_at_min**

Deprecatad as of v2.7. Please refer to <a href="Axes#wiki-axes_not_compact">axes_not_compact</a>.

Determines whether to start the x-axis from the left-most edge rather than using the auto-generated set of ticks, which evenly cover the data's domain. Available as of v2.3.

Possible values: {**false**, true}



<a name="xax_tick_length" href="Axes#wiki-xax_tick_length">#</a> **xax_tick_length**

The x-axis' tick length in pixels.

Possible values: {**5**, _number_}


<a name="xax_units" href="Axes#wiki-xax_units">#</a> **xax_units**

A prefix symbol to be shown alongside the x axis' labels. Useful for currencies, for instance.

Possible values: {**null**, _string_}



<a name="x_scale_type" href="Axes#wiki-x_scale_type">#</a> **x_scale_type**

The x-axis scale type. This option is available as of v2.9.

Possible values: {**'linear'**, 'log'}



<a name="y_axis" href="Axes#wiki-y_axis">#</a> **y_axis**

Determines whether to display the y-axis.

Possible values: {**true**, false}


<a name="y_extended_ticks" href="Axes#wiki-y_extended_ticks">#</a> **y_extended_ticks**

Determines whether to extend the y-axis ticks across the chart.

Possible values: {**false**, true}



<a name="y_label" href="Axes#wiki-y_label">#</a> **y_label**

The label to show beside the y-axis.

Possible values: {**null**, _string_}



<a name="y_scale_type" href="Axes#wiki-y_scale_type">#</a> **y_scale_type**

The y-axis scale type.

Possible values: {**'linear'**, 'log'}



<a name="yax_count" href="Axes#wiki-yax_count">#</a> **yax_count**

The number of y-axis ticks. The actual number of ticks will be as close to the specified number as possible. 

Possible values: {**5**, _number_}


<a name="yax_format" href="Axes#wiki-yax_format">#</a> **yax_format**

A function that formats the y-axis' labels. For example, to format percentages so that they have two digits of significance:

```javascript
yax_format: d3.format('2p')
```


<a name="yax_tick_length" href="Axes#wiki-yax_tick_length">#</a> **yax_tick_length**

The y-axis' tick length in pixels.

Possible values: {**5**, _number_}


<a name="yax_units" href="Axes#wiki-yax_units">#</a> **yax_units**

A prefix symbol to be shown alongside the y axis' labels. Useful for currencies, for instance.

Possible values: {**null**, _string_}



<a name="yax_units_append" href="Axes#wiki-yax_units_append">#</a> **yax_units_append**

Determines whether to append rather than prepend units. This option is available as of v2.10.

Possible values: {**false**, true}