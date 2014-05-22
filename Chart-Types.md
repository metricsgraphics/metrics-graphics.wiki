* [line charts](#line)
* [scatterplots](#scatterplots)
* [quantile charts](#quantiles)

# <a href='#line'>Line Charts</a>

Line charts are the most common and extensive types of charts we make, so we invested a bit of time in covering all the use cases we encounter.

Here is a list of all the various parameters

**target** This is the DOM element who will be the parent to the title and svg. *required, no default*

**top**, **bottom**, **right**, **left** These are the margins around the chart area, which are still in the svg. We keep these margins for axes, rollovers, and the like.

**width**, **height** This is the total width and height of the svg. The main plot area is defined from top, bottom, left, and right.

**buffer** the amount of space between the margin and the plot area. Usually a small amount.

**small_height_threshold**, **small_width_threshold** This is the minimum width and height where, if the thresholds are crossed, will change the text size on the axes.

**small_text** forces small text as if the width and height threshold have been crossed.

**xax_count**, **yax_count** the number of x and y axis ticks.

**xax_ticks**, **yax_ticks** the length of the x and y axis ticks.

**x_extended_ticks**, **y_extended_ticks** if set to true, then the ticks cross the entire plot area.

**data** Required. Should be an array of objects. The data is the most obviously necessary component to the chart. The format should be like this:

```javascript
var data = [
  {y:1000, date: new Date(2014,4,1)}, 
  {y:1295, date: new Date(2014,4,2)}, ... 
]
```



**max_x**,**max_y**,**min_x**, **min_y** set the max and mins for the axes.

**x_accessor**, **y_accessor** The attributes used to access the data in each object in the data array. In the data example above, the x_accessor would be 'date', and the y_accessor would be 'y'.



animate_on_load -  default is false.
        top: 40,                      // the size of the top margin
        bottom: 30,                   // the size of the bottom margin
        right: 10,                    // size of the right margin
        left: 50,                     // size of the left margin
        buffer: 8,                    // the buffer between the actual chart area and the margins
        width: 350,                   // the width of the entire graphic
        height: 220,                  // the height of the entire graphic
        small_height_threshold: 120,  // the height threshold for when smaller text appears
        small_width_threshold: 160,   // the width  threshold for when smaller text appears
        small_text: false,            // coerces small text regardless of graphic size
        xax_count: 6,                 // number of x axis ticks
        xax_tick: 5,                  // x axis tick length
        yax_count: 5,                 // number of y axis ticks
        yax_tick: 5,                  // y axis tick length
        x_extended_ticks: false,      // extends x axis ticks across chart - useful for tall charts
        y_extended_ticks: false,      // extends y axis ticks across chart - useful for long charts
        max_x: null,
        max_y: null,
        min_x: null,
        min_y: null,
        x_accessor: 'date',
        xax_units: '',
        x_label: '',
        y_accessor: 'value',
        y_label: '',
        yax_units: '',
        rollover_callback: null,
        show_rollover_text: true,
        xax_format: function(d) {
            //assume date by default, user can pass in custom function
            var df = d3.time.format('%b %d');
            return df(d);
        },

        area: true,
        chart_type: 'line',   
        data: [],
        decimals: 2,                  // the number of decimals in any rollover
        format: 'count',
        inflator: 10/9,               // for setting y axis max
        linked: false,                // links together all other graphs with linked:true, so rollovers in one trigger rollovers in the others
        list: false,
        markers: null,                // sets the marker lines
        scalefns: {},
        scales: {},
        show_years: true,

# <a href='#scatterplots'>Scatterplots</a>

Scatterplots are useful, though not necessarily as common for us as the line chart.

# <a href='#quantiles'>Quantile Plots</a>

Quantile plots arise fairly commonly for us. We are often in the position of figuring out how distributions change over time.