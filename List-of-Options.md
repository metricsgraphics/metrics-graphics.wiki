> [Wiki](Home) ▸ **List of Options**

In _metrics-graphics.js_, a chart is built using a stateless function called moz_chart, which is initialized with a set of default options. Any options that are passed into the function replace the default ones. Here is an example of a simple chart, being built by defining a small set of options.

```
moz_chart({
    title: "Downloads",
    description: "This chart shows Firefox GA downloads for the past six months."
    data: downloads_data, \\ an array of objects, such as [{value:100,date:...},...]
    width: 600,
    height: 250,
    target: '#downloads', \\ the html element in which the chart is populated
    x_accessor: 'date',  \\ the key that accesses the x value
    y_accessor: 'value', \\ the key that accesses the y value
})
``` 

## List of options

For each option, the default value is shown in bold.

### Axes
* <a href="List-of-Options#wiki-inflator">inflator</a>
* <a href="List-of-Options#wiki-max_x">max_x</a>
* <a href="List-of-Options#wiki-max_y">max_y</a>
* <a href="List-of-Options#wiki-min_x">min_x</a>
* <a href="List-of-Options#wiki-min_y">min_y</a>
* <a href="List-of-Options#wiki-show_years">show_years</a>
* <a href="List-of-Options#wiki-small_text">small_text</a>
* <a href="List-of-Options#wiki-xax_count">xax_count</a>
* <a href="List-of-Options#wiki-xax_format">xax_format</a>
* <a href="List-of-Options#wiki-x_label">x_label</a>
* <a href="List-of-Options#wiki-xax_tick">xax_tick</a>
* <a href="List-of-Options#wiki-xax_units">xax_units</a>
* <a href="List-of-Options#wiki-yax_count">yax_count</a>
* <a href="List-of-Options#wiki-yax_tick">yax_tick</a>
* <a href="List-of-Options#wiki-y_label">y_label</a>

### Chart
* <a href="List-of-Options#wiki-animate_on_load">animate_on_load</a>
* <a href="List-of-Options#wiki-area">area</a>
* <a href="List-of-Options#wiki-baselines">baselines</a>
* <a href="List-of-Options#wiki-chart_type">chart_type</a>
* <a href="List-of-Options#wiki-decimals">decimals</a>
* <a href="List-of-Options#wiki-format">format</a>
* <a href="List-of-Options#wiki-linked">linked</a>
* <a href="List-of-Options#wiki-list">list</a>
* <a href="List-of-Options#wiki-markers">markers</a>
* <a href="List-of-Options#wiki-rollover_callback">rollover_callback</a>
* <a href="List-of-Options#wiki-show_confidence_band">show_confidence_band</a>
* <a href="List-of-Options#wiki-show_rollover_text">show_rollover_text</a>
* <a href="List-of-Options#wiki-target">target</a>
* <a href="List-of-Options#wiki-transition_on_update">transition_on_update</a>

### Data
* <a href="List-of-Options#wiki-data">data</a>
* <a href="List-of-Options#wiki-x_accessor">x_accessor</a>
* <a href="List-of-Options#wiki-y_accessor">y_accessor</a>

### Layout
* <a href="List-of-Options#wiki-buffer">buffer</a>
* <a href="List-of-Options#wiki-bottom">bottom</a>
* <a href="List-of-Options#wiki-height">height</a>
* <a href="List-of-Options#wiki-left">left</a>
* <a href="List-of-Options#wiki-right">right</a>
* <a href="List-of-Options#wiki-small_height_threshold">small_height_threshold</a>
* <a href="List-of-Options#wiki-small_width_threshold">small_width_threshold</a>
* <a href="List-of-Options#wiki-top">top</a>
* <a href="List-of-Options#wiki-width">width</a>