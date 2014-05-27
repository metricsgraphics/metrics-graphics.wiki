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

### List of options

The default option is shown in bold.

* <a href="List-of-Options#wiki-animate_on_load">animate_on_load</a>
* <a href="List-of-Options#wiki-top">top</a>


<a name="animate_on_load" href="List-of-Options#wiki-animate_on_load">#</a> **animate_on_load**

Determines whether or not the line chart, or set of line charts in a multi-line chart, are animated on first load. If set to true, each line is animated from a flat line that is drawn at a line's median value to the line's final shape.

Possible values: {**false**, true}

<a name="top" href="List-of-Options#wiki-top">#</a> **top**

Sets the size of the chart's top margin, in pixels.

Possible values: {**40**, integer}