> [Home](https://github.com/mozilla/metrics-graphics#quick-start-guide) ▸ [List of Options](List-of-Options#histogram) ▸ **Histogram Options**

## Histogram Options

<a name="bar_margin" href="Histogram#wiki-bar_margin">#</a> **bar_margin**

The margin between bars.

Possible values: {**1**, _number_}


<a name="binned" href="Histogram#wiki-binned">#</a> **binned**

Specifies whether the histogram data is already binned. If not, we use [d3.histogram.layout()](https://github.com/mbostock/d3/wiki/Histogram-Layout#histogram), which defaults to Sturges' formula.

Possible values: {**false**, true}


<a name="bins" href="Histogram#wiki-bins">#</a> **bins**

The number of bins to use.

Possible values: {**null**, _number_}