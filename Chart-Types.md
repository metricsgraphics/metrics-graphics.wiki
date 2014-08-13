We currently support or have plans to support four chart types.

**1. Line charts**: These are the most common types of charts that we make. As a result, we've invested a fair bit of time covering all of the use-cases that we typically encounter.

**2. Histograms**: We use histograms a fair bit in a small number of high-impact projects, and so the upcoming v0.3 will see the introduction of histograms as a new chart type.

**3. Scatter plots**: Scatter plots are useful, though not necessarily as common for us as line charts. We currently have a basic scatter plot chart type. We will fully support scatter plots in v0.4.

**4. Quantile plots**: We tend to use quantile plots a lot and often find ourselves in the position of figuring out how distributions change over time. Quantile plots are planned for v0.4.


We have a clean way of separating out code that is common to constructing all chart types from code that is idiosyncratic. This makes our framework extensible, allowing us to easily add new chart types. Each chart type in metrics-graphics.js has four functions:

* **init**: Precomputes data if necessary, builds a chart's axes and takes care of cleanly updating an existing chart's target container if it is repopulated with data.
* **mainPlot**: Constructs the SVG container and plots the data, i.e. lines for line charts, bars for histograms and so on.
* **markers**: Adds any annotations and baselines that may have been specified.
* **rollover**: Specifies the rollover functionality for elements by in turn calling _rolloverOn_ and _rolloverOff_.

Building a chart is hence as easy as this:

````javascript
charts.point(args).markers().mainPlot().rollover();
````

Our code is well-documented, so take a look at [js/metrics-graphics.js](https://github.com/mozilla/metrics-graphics/blob/master/js/metrics-graphics.js) for more. It is important to note that we don't maintain state, which means that in order to update data, one would simply call moz_chart() with new data on an existing chart's container.

To see examples of all of these charts, [take a look at the examples page](http://metricsgraphicsjs.org/). We update that pretty frequently, since it also serves as a great way for us to spot regressions.