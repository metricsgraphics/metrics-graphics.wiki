<a href="mozilla.github.io/metrics-graphics/"><img src="http://mozilla.github.io/metrics-graphics/images/logo.svg?20140528" hspace="0" vspace="0" width="400" height="63"></a>

_MetricsGraphics.js_ is a library optimized for visualizing and laying out time-series data. It provides a simple way to produce common types of charts, graphs and other visualizations in a principled, consistent and responsive way.

It was born out of a frustration—we have independently copied and pasted much of our visualization and chart functions across disparate projects, with small important changes done over and over again. To save us time and energy, we now simply pull from this repository. We made this repository public due to demand from within Mozilla. We hope that the code will be useful to all, but frankly it is useful enough for us, and that's all we need.

http://metricsgraphicsjs.org

## Quick-start guide
1. Download the latest release from [here](https://github.com/mozilla/metrics-graphics/releases).
2. Follow the examples in [index.html](https://github.com/mozilla/metrics-graphics/blob/master/index.html) and [main.js](https://github.com/mozilla/metrics-graphics/blob/master/js/main.js) to see how charts are laid out and built. The examples use json data from [/data](https://github.com/mozilla/metrics-graphics/blob/master/data), though you may easily pull the json data from elsewhere.
3. Profit!

## Dependencies
The library depends on D3 to facilitate charting, Bootstrap to facilitate layout and jQuery, which we're currently using to facilitate DOM manipulations, but may well do away with in the future.

## How to contribute
We're grateful for anyone wishing to contribute to the library. Feel free to fork the project and submit your changes as Pull Requests. If both of us r+ the Pull Request, we'll merge it into the master branch.

## Resources
* [Examples](http://metricsgraphicsjs.org)
* [List of options](https://github.com/mozilla/metrics-graphics/wiki/List-of-Options)
* [Chart types](https://github.com/mozilla/metrics-graphics/wiki/Chart-Types)  (TBA)
* [Layouts](https://github.com/mozilla/metrics-graphics/wiki/Layouts)  (TBA)
* [Best practices](https://github.com/mozilla/metrics-graphics/wiki/Best-Practices) (TBA)