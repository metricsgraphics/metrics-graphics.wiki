> [Home](https://github.com/mozilla/metrics-graphics#resources) ▸ **List of Options**

### [Axes](https://github.com/mozilla/metrics-graphics/wiki/Axes)
* <a href="Axes#wiki-axes_not_compact">axes_not_compact</a> - determines whether to draw compact or non-compact axes
* <a href="Axes#wiki-european_clock">european_clock</a> - determines whether to show labels using a 24-hour clock
* <a href="Axes#wiki-inflator">inflator</a> - a multiplier for inflating max_x and max_y
* <a href="Axes#wiki-max_x">max_x</a> - the maximum x-value
* <a href="Axes#wiki-max_y">max_y</a> - the maximum y-value
* <a href="Axes#wiki-min_x">min_x</a> - the minimum x-value
* <a href="Axes#wiki-min_y">min_y</a> - the minimum y-value
* <a href="Axes#wiki-min_y_from_data">min_y_from_data</a> - starts y-axis at data's minimum value
* <a href="Axes#wiki-missing_text">missing_text</a> - The text to display for missing graphics
* <a href="Axes#wiki-show_missing_background">show_missing_background</a> - Displays a background for missing graphics
* <a href="Axes#wiki-show_year_markers">show_year_markers</a> - determines whether to show year markers along the x-axis
* <a href="Axes#wiki-show_years">show_years (deprecated)</a> - determines whether to show years along the x-axis
* <a href="Axes#wiki-show_secondary_x_label">show_secondary_x_label</a> - determines whether to show years along the x-axis
* <a href="Axes#wiki-small_text">small_text (deprecated)</a> - coerces small text regardless of graphic size
* <a href="Axes#wiki-xax_count">xax_count</a> - the number of x-axis ticks
* <a href="Axes#wiki-xax_format">xax_format</a> - a function that formats the x-axis' labels
* <a href="Axes#wiki-x_axis">x_axis</a> - determines whether to display the x-axis
* <a href="Axes#wiki-x_extended_ticks">x_extended_ticks</a> - determines whether to extend the x-axis ticks across the chart
* <a href="Axes#wiki-x_label">x_label</a> - the label to show below the x-axis
* <a href="Axes#wiki-x_scale_type">x_scale_type</a> - the x-axis scale type
* <a href="Axes#wiki-xax_start_at_min">xax_start_at_min (deprecated)</a> - starts the x-axis from the left-most edge
* <a href="Axes#wiki-xax_tick_length">xax_tick_length</a> - the x-axis' tick length in pixels
* <a href="Axes#wiki-xax_units">xax_units</a> - a prefix symbol to be shown alongside the x-axis' labels
* <a href="Axes#wiki-y_axis">y_axis</a> - determines whether to display the y-axis
* <a href="Axes#wiki-y_extended_ticks">y_extended_ticks</a> - determines whether to extend the y-axis ticks across the chart
* <a href="Axes#wiki-y_label">y_label</a> - the label to show beside the y-axis
* <a href="Axes#wiki-y_scale_type">y_scale_type</a> - the y-axis scale type
* <a href="Axes#wiki-yax_count">yax_count</a> - the number of y-axis ticks
* <a href="Axes#wiki-yax_format">yax_format</a> - a function that formats the y-axis' labels
* <a href="Axes#wiki-yax_tick_length">yax_tick_length</a> - the y-axis' tick length in pixels
* <a href="Axes#wiki-yax_units">yax_units</a> - a prefix symbol to be shown alongside the y-axis' labels
* <a href="Axes#wiki-yax_units_append">yax_units_append</a> - determines whether to append rather than prepend units

### [Graphic](https://github.com/mozilla/metrics-graphics/wiki/Graphic)
* <a href="Graphic#wiki-aggregate_rollover">aggregate_rollover</a> - links the lines in a multi-line graphic
* <a href="Graphic#wiki-animate_on_load">animate_on_load</a> - determines whether lines are transitioned on first-load
* <a href="Graphic#wiki-area">area</a> - determines whether to fill the area below the line
* <a href="Graphic#wiki-baselines">baselines</a> - horizontal lines that indicate, say, goals.
* <a href="Graphic#wiki-chart_type">chart_type</a> - {line, histogram, point, missing-data}
* <a href="Graphic#wiki-color">color (or colors)</a> - maps the lines to explicit color (string) or colors (array of strings)
* <a href="Graphic#wiki-custom_line_color_map">custom_line_color_map</a> - maps an arbitrary set of lines to colors
* <a href="Graphic#wiki-decimals">decimals</a> - the number of decimals to show in a rollover
* <a href="Graphic#wiki-error">error</a> - does the graphic have an error that we want to communicate to users
* <a href="Graphic#wiki-format">format</a> - the format of the data object (count or percentage)
* <a href="Graphic#wiki-full_height">full_height</a> - sets height to that of the parent, adjusts dimensions on window resize
* <a href="Graphic#wiki-full_width">full_width</a> - sets width to that of the parent, adjusts dimensions on window resize
* <a href="Graphic#wiki-interpolate">interpolate</a> - the interpolation function to use for rendering lines
* <a href="Graphic#wiki-interpolate_tension">interpolate_tension</a> - increase the tension to fix artifacts when your data is irregular
* <a href="Graphic#wiki-legend">legend</a> - an array of literals used to label lines
* <a href="Graphic#wiki-legend_target">legend_target</a> - the DOM element to insert the legend in
* <a href="Graphic#wiki-linked">linked</a> - used to link multiple graphics together
* <a href="Graphic#wiki-linked_format">linked_format</a> - specifies the format of linked rollovers
* <a href="Graphic#wiki-list">list</a> - automatically maps the data to x and y accessors
* <a href="Graphic#wiki-markers">markers</a> - vertical lines that indicate, say, milestones
* <a href="Graphic#wiki-max_data_size">max_data_size</a> - for use with _custom_line_color_map_
* <a href="Graphic#wiki-mouseover">mouseover</a> - custom rollover function
* <a href="Graphic#wiki-mousemove">mousemove</a> - custom rollover function
* <a href="Graphic#wiki-mouseout">mouseout</a> - custom rollover function
* <a href="Graphic#wiki-point_size">point_size</a> - the radius of the dot that appears over an active data point
* <a href="Graphic#wiki-rollover_callback">rollover_callback (deprecated)</a> - custom rollover function
* <a href="Graphic#wiki-rollover_time_format">rollover_time_format</a> - custom time format for rollovers
* <a href="Graphic#wiki-show_confidence_band">show_confidence_band</a> - determines whether to show a confidence band
* <a href="Graphic#wiki-show_rollover_text">show_rollover_text</a> - determines whether to show text for a data point on rollover
* <a href="Graphic#wiki-show_tooltips">show_tooltips</a> - determines whether to display descriptions in tooltips
* <a href="Graphic#wiki-target">target</a> - the DOM element to insert the graphic in
* <a href="Graphic#wiki-transition_on_update">transition_on_update</a> - gracefully transitions the lines on data change
* <a href="Graphic#wiki-x_rollover_format">x_rollover_format</a> - a function or string that formats the x accessor's rollover text
* <a href="Graphic#wiki-x_rug">x_rug</a> - show a rug plot along the x-axis
* <a href="Graphic#wiki-y_rollover_format">y_rollover_format</a> - a function or string that formats the y accessor's rollover text
* <a href="Graphic#wiki-y_rug">y_rug</a> - show a rug plot along the y-axis
* <a href="Graphic#brush">brush</a> - add brush function
* <a href="Graphic#zoom_target">zoom_target</a> - the zooming target of brushing function

### [Data](https://github.com/mozilla/metrics-graphics/wiki/Data)
* <a href="Data#wiki-data">data</a> - the data object
* <a href="Data#wiki-missing_is_zero">missing_is_zero</a> - assume missing observations are zero
* <a href="Data#wiki-missing_is_hidden">missing_is_hidden</a> - show missing observations as missing line segments
* <a href="Data#wiki-missing_is_hidden_accessor">missing_is_hidden_accessor</a> - the accessor for identifying observations as missing
* <a href="Data#wiki-utc_time">utc_time</a> - determines whether to use a UTC or local time scale
* <a href="Data#wiki-x_accessor">x_accessor</a> - the data element that's the x-accessor
* <a href="Data#wiki-x_sort">x_sort</a> - determines whether to sort the x-axis' values
* <a href="Data#wiki-y_accessor">y_accessor</a> - the data element that's the y-accessor

### [Layout](https://github.com/mozilla/metrics-graphics/wiki/Layout)
* <a href="Layout#wiki-buffer">buffer</a> - the padding around the graphic
* <a href="Layout#wiki-bottom">bottom</a> - the size of the bottom margin
* <a href="Layout#wiki-center_title_full_width">center_title_full_width</a> - center title over entire graph
* <a href="Layout#wiki-height">height</a> - the graphic's height
* <a href="Layout#wiki-left">left</a> - the size of the left margin
* <a href="Layout#wiki-right">right</a> - the size of the right margin
* <a href="Layout#wiki-small_height_threshold">small_height_threshold</a> - maximum height for a _small_ graphic
* <a href="Layout#wiki-small_width_threshold">small_width_threshold</a> - maximum width for a _small_ graphic
* <a href="Layout#wiki-top">top</a> - the size of the top margin
* <a href="Layout#wiki-width">width</a> - the graphic's width
* <a href="Layout#wiki-title_y_position">title_y_position</a> - how many pixels from the top edge (0) should we show the title at

### [Scatterplot (experimental)](https://github.com/mozilla/metrics-graphics/wiki/Scatterplot)
* <a href="Scatterplot#wiki-color_accessor">color_accessor</a> - the data element to use to map points to colors
* <a href="Scatterplot#wiki-color_range">color_range</a> - the range used to color different groups of points
* <a href="Scatterplot#wiki-color_type">color_type</a> - specifies whether the color scale is quantitative or qualitative
* <a href="Scatterplot#wiki-point_size">point_size</a> - the radius of the dots in the scatterplot
* <a href="Scatterplot#wiki-size_accessor">size_accessor</a> - should point sizes be mapped to data
* <a href="Scatterplot#wiki-size_range">size_range</a> - the range of point sizes
* <a href="Scatterplot#wiki-lowess">lowess</a> - specifies whether to show a lowess line of best-fit
* <a href="Scatterplot#wiki-ls">least_squares</a> - specifies whether to show a least-squares line of best-fit


### [Histogram (experimental)](https://github.com/mozilla/metrics-graphics/wiki/Histogram)
* <a href="Histogram#wiki-bar_margin">bar_margin</a> - the margin between bars
* <a href="Histogram#wiki-binned">binned</a> - specifies whether the histogram data is already binned
* <a href="Histogram#wiki-bins">bins</a> - the number of bins to use

### [Barplot (experimental)](https://github.com/mozilla/metrics-graphics/wiki/Bar)
* <a href="Bar#wiki-bar_height">bar_height</a> - bar height in pixels
* <a href="Bar#wiki-bar_orientation">bar_orientation</a> - determines whether to show a vertical or horizontal barplot
* <a href="Bar#wiki-baseline_accessor">baseline_accessor</a> - the data element to map the baseline component to
* <a href="Bar#wiki-binned">binned</a> - determines whether the data is already binned
* <a href="Bar#wiki-dodge_accessor">dodge_accessor</a> - the data element to map the dodge component to
* <a href="Bar#wiki-outer_padding_percentage">outer_padding_percentage</a>
* <a href="Bar#wiki-padding_percentage">padding_percentage</a>
* <a href="Bar#wiki-predictor_accessor">predictor_accessor</a> - the data element to map the predictor component to
* <a href="Bar#wiki-truncate_x_labels">truncate_x_labels</a>
* <a href="Bar#wiki-truncate_y_labels">truncate_y_labels</a>
* <a href="Bar#wiki-rotate_x_labels">rotate_x_labels</a> - The number of degrees to rotate the x-axis' labels.
* <a href="Bar#wiki-rotate_y_labels">rotate_y_labels</a> - The number of degrees to rotate the y-axis' labels.

### [Data table (experimental)](https://github.com/mozilla/metrics-graphics/wiki/Data-table)